# Surfaces

Search patterns for step 1 of `SKILL.md`. Each block is a starting set, not a limit: when the repo's stack has its own crypto API, add its names. Run with `rg -n -i` (or `grep -rnEi`) from the repo root, excluding `node_modules`, `vendor`, `dist`, `build` and `.git`.

## Key exchange

```
ecdh|ECDHE|X25519|X448|curve25519|secp(256|384|521)r1|prime256v1|P-?(256|384|521)
DiffieHellman|createDiffieHellman|createECDH|DHE-|ffdhe|dhparam|modp
ML-?KEM|MLKEM|Kyber|sntrup|X25519MLKEM768|SecP256r1MLKEM768|encapsulat|decapsulat
KexAlgorithms|CurvePreferences|ssl_ecdh_curve|SSLOpenSSLConfCmd|set1_groups|set_ecdh_curve|namedGroups|ecdhCurve|supported_groups|jdk\.tls\.namedGroups
ECDH-ES|RSA-OAEP|RSA1_5
```

Also read:

- WireGuard (`*.conf` with `[Interface]`, `PresharedKey`): the handshake is X25519 only. A `PresharedKey` on every peer is the available mitigation; without one the tunnel is `flagged`.
- IPsec (`ipsec.conf`, `swanctl.conf`): `ike=`, `esp=`, `proposals` and `ke` / `dh` groups.
- Service mesh and gateway policies (Istio, Linkerd, Envoy): `ecdhCurves`, `ecdh_curves`, `tls_params`.

## Signatures

```
RSA|rsa\.GenerateKey|generateKeyPair|RSASSA|PKCS1v15|PSS|rsa_keygen_bits|modulusLength
ECDSA|ecdsa|Ed25519|Ed448|EdDSA|DSA\b
ML-?DSA|MLDSA|Dilithium|SLH-?DSA|SPHINCS|Falcon|FN-DSA
\b(RS|PS|ES)(256|384|512)\b|"alg"\s*:|algorithms?\s*[:=]
createSign|createVerify|crypto\.sign|Signature\.getInstance|KeyPairGenerator\.getInstance|SignerOpts
cosign|sigstore|gpg|--sign|signtool|jarsigner|codesign|minisign|notation sign|rpm --addsign|debsign
gpg\.format|user\.signingkey|commit\.gpgsign
```

For a JWT or JWS library, find both the signing call and the verifier's accepted-algorithms list. They are separate findings.

## Certificates

```
BEGIN CERTIFICATE|BEGIN PUBLIC KEY|BEGIN (RSA |EC |OPENSSH |ENCRYPTED )?PRIVATE KEY
openssl (req|genrsa|genpkey|ecparam|x509|ca)|keytool|cfssl|certstrap|mkcert|step (ca|certificate)
x509\.CreateCertificate|CertificateRequest|CertificateBuilder|X509v3
kind:\s*(Certificate|Issuer|ClusterIssuer)|privateKey:|algorithm:\s*(RSA|ECDSA|Ed25519)|size:\s*[0-9]+
pki/(root|intermediate)|key_type|key_bits|signature_bits
pin-sha256|certificatePinner|TrustKit|public-key-pins|SubjectPublicKeyInfo
```

File globs: `*.pem`, `*.crt`, `*.cer`, `*.der`, `*.pub`, `*.csr`, `*.p12`, `*.pfx`, `*.jks`, `*.key`.

For each checked-in certificate, record the public-key algorithm, the signature algorithm, and the expiry date. A pinned key is a finding on the client that pins it: the pin must change before or with the certificate.

## TLS config

```
ssl_protocols|ssl_ciphers|ssl_ecdh_curve|ssl_conf_command
SSLProtocol|SSLCipherSuite|SSLOpenSSLConfCmd
ssl-min-ver|ssl-default-bind-(ciphers|curves|options)|curves\s
MinVersion|MaxVersion|CipherSuites|CurvePreferences|tls\.Config
minVersion|secureProtocol|ciphers:|ecdhCurve|SSLContext|set_ciphers|ssl\.PROTOCOL|TLSv1(\.[0-3])?
https\.protocols|jdk\.tls\.|SSLParameters|enabledProtocols
ssl_policy|security_policy|minimum_protocol_version|min_tls_version|tls_security_policy|SslPolicy|SecurityPolicyName
cipherSuites|tlsMinVersion|minProtocolVersion|ssl-protocols|ssl-ciphers
```

Record the minimum TLS version beside each endpoint. Hybrid groups need TLS 1.3, so an endpoint capped at TLS 1.2 is `flagged` whatever its curve list says.

## SSH config

```
KexAlgorithms|HostKeyAlgorithms|PubkeyAcceptedAlgorithms|PubkeyAcceptedKeyTypes|CASignatureAlgorithms|HostKey\s
ssh-keygen|ssh-keyscan|ssh-(rsa|ed25519|dss)|ecdsa-sha2-nistp(256|384|521)|rsa-sha2-(256|512)|sk-(ssh|ecdsa)
mlkem768x25519-sha256|sntrup761x25519-sha512
```

Files: `sshd_config`, `ssh_config`, `sshd_config.d/*`, `ssh_config.d/*`, `authorized_keys`, `known_hosts`, `*.pub`, Ansible / Chef / Puppet templates for those, cloud-init `ssh_keys` and `ssh_authorized_keys`, deploy keys and `ssh-keygen` calls in CI workflows.

Also read SSH library use in code (`golang.org/x/crypto/ssh`, `paramiko`, `ssh2`, `JSch`, `libssh`): the `KeyExchanges` / `kex` and host-key algorithm lists.

## Dependencies

Read the manifests and lockfiles that exist: `package.json`, `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `go.mod`, `Cargo.toml`, `Cargo.lock`, `requirements*.txt`, `pyproject.toml`, `poetry.lock`, `pom.xml`, `build.gradle*`, `Gemfile.lock`, `*.csproj`, `composer.lock`, `conanfile.*`, `vcpkg.json`.

```
openssl|boringssl|aws-lc|libressl|wolfssl|mbedtls|gnutls|nss|s2n|liboqs|oqs-provider
rustls|ring|aws-lc-rs|RustCrypto|ml-kem|ml-dsa|pqcrypto
bouncycastle|bcprov|bcpkix|conscrypt|tink
cryptography|pyopenssl|pycryptodome|pynacl|paramiko|pyjwt|python-jose|authlib
node-forge|jose|jsonwebtoken|tweetnacl|noble|libsodium|elliptic|node-rsa
golang\.org/x/crypto|circl|go-jose|golang-jwt
```

Also record the runtime and base image that carry the system TLS library: the language version (`go` directive, `.nvmrc`, `.python-version`, `.tool-versions`, `java.version`), and each Dockerfile `FROM` line, since the image decides the OpenSSL and OpenSSH versions.

## Infrastructure as code

```
aws_kms_key|customer_master_key_spec|key_spec|KeySpec|key_usage|RSA_(2048|3072|4096)|ECC_NIST_P(256|384|521)|ML_DSA
google_kms_crypto_key|algorithm\s*=|azurerm_key_vault_(key|certificate)|key_type|key_size|curve
tls_private_key|rsa_bits|ecdsa_curve|tls_self_signed_cert|tls_locally_signed_cert
aws_acm|aws_acmpca|key_algorithm|signing_algorithm|google_privateca|azurerm_.*certificate
aws_lb_listener|ssl_policy|aws_cloudfront_distribution|aws_api_gateway_domain_name|google_compute_ssl_policy|azurerm_application_gateway
```

In CI workflows, read every step that generates a key, signs an artifact, or opens an SSH or TLS connection with explicit options.
