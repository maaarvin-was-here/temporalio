# Automated Client mTLS Rotation via cert-manager & SPIFFE/SPIRE

This guide covers automating short-lived client certificate issuance and rotation for Temporal Cloud workers using Kubernetes native tools like [cert-manager](https://cert-manager.io/) or [SPIFFE/SPIRE](https://spiffe.io/).

Automating certificate rotation eliminates the risks of long-lived static credentials leaking while requiring zero manual intervention.

## 1. How Temporal Supports Dynamic Reloading

Temporal's internal root TLS configuration specifies a `refreshInterval`. By configuring this interval, Temporal will run a background poller that checks the disk for updated certificate and key files. 

If new certificates are detected, Temporal's `localStoreCertProvider` loads and caches the new credentials atomically. Handshake requests evaluate the updated certificate dynamically via Go's standard `tls.Config.GetClientCertificate` hook. Existing gRPC connections remain open over established HTTP/2 channels, so **no gRPC connections are dropped** and **no process restarts** are required.

## 2. Deploying with Kubernetes cert-manager

To automatically provision and rotate worker certificates on an hourly schedule, you can use `cert-manager`.

### Step 2.1: Configure Issuer and Certificate

Set up a `ClusterIssuer` (or `Issuer`) and a `Certificate` with a short duration:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: temporal-worker-mtls
  namespace: temporal-workers
spec:
  secretName: temporal-worker-mtls-secret
  duration: 1h # Short-lived certificate
  renewBefore: 15m # Renew 15 minutes before expiration
  commonName: temporal-worker
  issuerRef:
    name: internal-ca-issuer
    kind: ClusterIssuer
```

`cert-manager` will automatically manage the rotation of the `temporal-worker-mtls-secret`.

### Step 2.2: Mount the Certificate in the Worker Pod

Update your worker Deployment to mount the secret to a volume:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: temporal-worker
  namespace: temporal-workers
spec:
  template:
    spec:
      containers:
        - name: worker
          image: your-worker-image:latest
          volumeMounts:
            - name: mtls-certs
              mountPath: /etc/temporal/certs
              readOnly: true
      volumes:
        - name: mtls-certs
          secret:
            secretName: temporal-worker-mtls-secret
```

### Step 2.3: Configure Temporal

Set the `refreshInterval` in your Temporal configuration so the system monitors for updates:

```yaml
tls:
  clientCert:
    certFile: /etc/temporal/certs/tls.crt
    keyFile: /etc/temporal/certs/tls.key
  refreshInterval: 10m
```

The background poller will now scan every 10 minutes, picking up the 1h certificates well within the 15m renewal window.

## 3. Deploying with SPIFFE/SPIRE

Alternatively, you can leverage SPIFFE/SPIRE with the CSI driver to seamlessly inject Short-Lived Verifiable Identity Documents (SVIDs) directly into your worker pods.

### Step 3.1: Configure the SPIFFE CSI Driver

Ensure your cluster has the SPIFFE CSI driver installed. Update your worker Deployment to request an ephemeral volume from the SPIFFE CSI driver:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: temporal-worker
spec:
  template:
    spec:
      containers:
        - name: worker
          image: your-worker-image:latest
          volumeMounts:
            - name: spiffe-workload-api
              mountPath: /spiffe-workload-api
              readOnly: true
      volumes:
        - name: spiffe-workload-api
          csi:
            driver: "csi.spiffe.io"
            readOnly: true
```

### Step 3.2: Configure Temporal

Reference the SVIDs provisioned to the mount path and set a short `refreshInterval`:

```yaml
tls:
  clientCert:
    certFile: /spiffe-workload-api/svid.pem
    keyFile: /spiffe-workload-api/svid_key.pem
  refreshInterval: 1m
```

## 4. Connection Stability Maintenance

During a certificate swap:
- Existing gRPC client channels keep their established HTTP/2 TCP connections open, so active long-polling requests and heartbeats are unaffected.
- Any **new** TLS handshakes dynamically acquire the updated certificate via the in-memory cache, meaning the transition happens seamlessly without dropping traffic or causing worker instability.
