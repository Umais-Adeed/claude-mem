## Symptom
A private key in a PEM block is redacted, but the same key in base64 is stored readable. That is how a kubeconfig (`client-key-data`) and a Kubernetes TLS Secret (`tls.key`) hold it, so `cat ~/.kube/config`, `kubectl config view --raw` and `kubectl get secret -o yaml` leave the key in memory.

## Cause
`private_key_pem` looks for the `-----BEGIN … PRIVATE KEY-----` text, which base64 hides. The start of the encoded text is fixed, though.

## Fix
Add a built-in pattern for base64 that starts with an encoded private key header (PKCS#8, RSA, EC, OpenSSH, encrypted). Certificates and public keys encode differently and stay readable. Added to the worker, the Cowork hook, the eve provider and the docs table.

## Tests
`tests/utils/redaction-base64-private-key.test.ts` covers each header, and a certificate and a public key that are kept. Both parity lists are extended. They fail on main and pass here.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
