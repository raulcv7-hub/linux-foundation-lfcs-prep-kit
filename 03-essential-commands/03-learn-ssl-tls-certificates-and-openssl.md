# SSL/TLS Certificates, TLS 1.3 Internals, OpenSSL 3.x, mTLS, and OS Trust Stores

## 1. X.509 Chain of Trust, Formats, and Key Hygiene

TLS authenticates a server's DNS name or IP address by binding it to a public key through digital signatures, and negotiates an ephemeral encrypted session channel.

Three distinct artifacts drive the lifecycle:

- **Private key (`*.key`):** secret kept strictly on the server (`0600` or `0400`). Signs handshake proofs (`CertificateVerify`) so the server proves possession without ever transmitting the key.
- **Certificate Signing Request (`*.csr`):** unsigned request bundling your public key, subject identity, and requested extensions (including DNS/IP SANs), self-signed with your private key to prove you hold it.
- **X.509 certificate (`*.crt` / `*.pem`):** CA-signed document binding Subject, **Subject Alternative Names (SAN)**, validity window (`notBefore` / `notAfter`), constraints/usage extensions, and public key.

Chain verification climbs from the server leaf certificate through any intermediate CAs up to a pre-trusted Root CA stored locally:

```text
[Root CA (self-signed, pre-trusted in OS trust store)]
     │ signs
     ▼
[Intermediate CA (CA:TRUE)]
     │ signs
     ▼
[Leaf / Server Certificate (CA:FALSE, serverAuth)]
```

When serving **`fullchain.pem`**, concatenate certificates strictly **leaf first, intermediate CA(s) upward**. Omit the Root CA (clients already trust it locally — including it wastes handshake bytes) and **never** append a private key inside a public certificate chain.

### 1.1 PEM vs. DER vs. PKCS#12

Extensions (`.crt`, `.pem`, `.cer`) do not guarantee internal encoding — inspect with `head -n 2` or `file`:

| Format | Common extensions | Encoding & structure | Key OpenSSL conversion commands |
| :--- | :--- | :--- | :--- |
| **PEM** | `.pem`, `.crt`, `.cer`, `.key`, `.csr` | Base64 ASCII wrapped in `-----BEGIN ...-----` lines; concatenates multiple objects | Default OpenSSL encoding |
| **DER** | `.der`, `.cer` | Raw binary ASN.1 encoding (single object only) | `openssl x509 -in cert.der -inform DER -out cert.pem -outform PEM` |
| **PKCS#12** | `.p12`, `.pfx` | Password-encrypted binary archive bundling key + leaf cert + chain | Export: `openssl pkcs12 -export -in cert.crt -inkey server.key -certfile ca.crt -out bundle.p12`<br>Cert: `openssl pkcs12 -in bundle.p12 -clcerts -nokeys -out cert.crt`<br>Key: `openssl pkcs12 -in bundle.p12 -nocerts -noenc -out server.key` |

Unattended daemons (`nginx`, `httpd`, `haproxy`, `slapd`) restart at boot with no human present to unlock encrypted keys; generate service keys unencrypted (`-noenc` in OpenSSL 3.x, replacing legacy `-nodes`) protected with mode `0600`. Always protect offline Root CA private keys with strong AES-256 passphrases.

---

## 2. Under the Hood: TLS 1.3 Handshake, PFS, and X.509 Extensions

### 2.1 TLS 1.3 1-RTT Handshake Anatomy

Understanding what is sent in **cleartext** vs **encrypted** explains SNI virtual-host errors, ALPN HTTP/2 negotiation, and why Forward Secrecy matters:

```text
Client                                                    Server
  │                                                         │
  │── ClientHello (CLEARTEXT) ─────────────────────────────►│
  │     • TLS 1.3, cipher suites                            │
  │     • SNI (server_name: api.example.com)                │
  │     • ALPN (h2, http/1.1)                               │
  │     • key_share (ephemeral X25519MLKEM768 / x25519)     │
  │                                                         │
  │◄─ ServerHello (CLEARTEXT) ──────────────────────────────│
  │     • chosen cipher + server ephemeral key_share        │
  │     ═══ Both sides derive symmetric handshake keys ═══  │
  │◄─ EncryptedExtensions, Certificate, CertificateVerify,  │
  │   Finished (ENCRYPTED; mTLS adds CertificateRequest) ───│
  │                                                         │
  │── Finished (+ client cert/verify if mTLS) ─────────────►│
  │◄────────── Encrypted Application Data (1-RTT) ─────────►│
```

- **Perfect Forward Secrecy (PFS):** because session keys derive from *ephemeral* ECDHE / hybrid post-quantum (`X25519MLKEM768` in OpenSSL `3.5`) shares discarded after the session ends, stealing the server's RSA/ECDSA private key later **cannot** decrypt past captured traffic (unlike legacy TLS 1.2 RSA key transport).
- **SNI (`server_name`):** arrives in `ClientHello` so one IP hosting 20 domains knows which leaf certificate to present.
- **ALPN (`h2,http/1.1`):** negotiates HTTP/2 vs HTTP/1.1 inside the TLS handshake with zero extra round trips.

### 2.2 Critical X.509 v3 Extensions and Revocation

- `basicConstraints`: `critical,CA:TRUE` for CAs (optional `pathlen:0` on intermediates to prevent creating sub-CAs); `CA:FALSE` on leaf certs.
- `keyUsage`: `keyCertSign,cRLSign` on CAs; `digitalSignature` (plus `keyEncipherment` for legacy RSA) on leaves.
- `extendedKeyUsage`: `serverAuth` (TLS servers), **`clientAuth`** (mTLS clients).
- `subjectAltName` (SAN): mandatory list of `DNS:` and `IP:` identities — modern TLS clients ignore `CN=` when validating hostnames.
- `subjectKeyIdentifier=hash` (`SKI`) and `authorityKeyIdentifier=keyid,issuer` (`AKI`): accelerate chain building during key rotation.
- **Revocation:**
  - **CRL:** periodic signed list of revoked serial numbers downloaded from CA URLs (`crlDistributionPoints`).
  - **OCSP:** live per-certificate status check (adds latency and leaks browsing metadata to the CA).
  - **OCSP stapling:** server fetches and caches a timestamped CA-signed OCSP response and attaches ("staples") it directly inside the TLS handshake.

### 2.3 OpenSSL 3.x Providers and EL10 Crypto Policies

OpenSSL 3.x loads cryptographic algorithms through pluggable **providers** (`openssl list -providers`): `default` (modern TLS), `fips` (validated module if enabled), and `legacy` (obsolete algorithms such as RC2/MD4/3DES). If extracting an old PKCS#12 bundle fails with `unsupported: Algorithm`, pass **`-legacy`** to `openssl pkcs12`.

On **Rocky / AlmaLinux 10**, host-wide minimum TLS versions and ciphers across OpenSSL, OpenSSH, and GnuTLS are governed centrally by `/etc/crypto-policies/` (`update-crypto-policies --show`, e.g., `DEFAULT` or `FUTURE`).

---

## 3. Generating Keys, CSRs (`-config`), Local CAs, and mTLS

OpenSSL 3.x standardizes key generation under `openssl genpkey`:

```bash
# RSA 2048-bit key
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out server.key

# ECDSA P-256 key (smaller keys, faster handshakes)
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out server-ec.key

chmod 0600 server.key server-ec.key
```

### 3.1 Quick CLI CSR vs. Reproducible `-config openssl.cnf`

```bash
# Quick non-interactive CSR with SAN
openssl req -new -key server.key -out server.csr \
  -subj "/C=ES/ST=Madrid/O=LabOrg/CN=web.example.com" \
  -addext "subjectAltName=DNS:web.example.com,DNS:www.web.example.com,IP:192.168.56.20"

# Single-step key + CSR (-noenc skips passphrase encryption)
openssl req -new -newkey rsa:2048 -noenc -keyout server.key -out server.csr \
  -subj "/CN=web.example.com" \
  -addext "subjectAltName=DNS:web.example.com"

# Reproducible multi-SAN CSR using a config file (preferred for complex certs)
cat <<'EOF' > web-csr.cnf
[req]
default_bits       = 2048
prompt             = no
default_md         = sha256
req_extensions     = v3_req
distinguished_name = dn

[dn]
O  = LabOrg
CN = web.example.com

[v3_req]
subjectAltName = @alt_names

[alt_names]
DNS.1 = web.example.com
DNS.2 = www.web.example.com
IP.1  = 192.168.56.20
EOF

openssl req -new -key server.key -out server.csr -config web-csr.cnf
openssl req -in server.csr -noout -text -verify
```

Single-step self-signed test certificate:

```bash
openssl req -x509 -noenc -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/selfsigned.key \
  -out /etc/ssl/certs/selfsigned.crt \
  -subj "/O=LabOrg/CN=app.local" \
  -addext "subjectAltName=DNS:app.local,IP:127.0.0.1"
```

### 3.2 Internal Root CA and the CSR Extension-Drop Trap

1. Generate the Root CA (`CA:TRUE` + `keyCertSign`):
   ```bash
   openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -out ca.key
   chmod 0600 ca.key
   openssl req -x509 -new -key ca.key -sha256 -days 3650 -out ca.crt \
     -subj "/O=InternalRootCA/CN=Internal Root CA" \
     -addext "basicConstraints=critical,CA:TRUE" \
     -addext "keyUsage=critical,keyCertSign,cRLSign" \
     -addext "subjectKeyIdentifier=hash"
   ```
2. **Sign the CSR:** by default, `openssl x509 -req` **drops every extension from the incoming CSR**, silently stripping `subjectAltName`. In OpenSSL 3.x, pass **`-copy_extensions copy`** paired with a leaf policy extension file (`SKI`/`AKI` included):
   ```bash
   cat <<'EOF' > leaf.ext
   basicConstraints=CA:FALSE
   keyUsage=digitalSignature,keyEncipherment
   extendedKeyUsage=serverAuth
   subjectKeyIdentifier=hash
   authorityKeyIdentifier=keyid,issuer
   EOF

   openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
     -out server.crt -days 365 -sha256 -copy_extensions copy -extfile leaf.ext
   ```
   *(For a client certificate used in **mTLS**, replace `extendedKeyUsage=serverAuth` with `extendedKeyUsage=clientAuth`, sign with the trusted CA, and configure the server to require client verification — e.g., `openssl s_server -CAfile ca.crt -Verify 1` or Nginx `ssl_verify_client on;`.)*

---

## 4. Inspecting, Matching Keys, and Validating Chains

### 4.1 Decoding Fields and Scriptable Expiry Checks

```bash
openssl x509 -in server.crt -noout -text                  # Full decoded certificate
openssl x509 -in server.crt -noout -dates                 # notBefore / notAfter (-enddate only)
openssl x509 -in server.crt -noout -subject -issuer -serial
openssl x509 -in server.crt -noout -ext subjectAltName,extendedKeyUsage
openssl x509 -in server.crt -noout -fingerprint -sha256

# Exit 0 if valid for >= 30 days (2592000s), exit 1 if expiring sooner or expired
openssl x509 -in server.crt -noout -checkend 2592000
```

### 4.2 Algorithm-Agnostic Key Matching (`-pubkey` vs `-pubout`)

Comparing `openssl rsa -modulus` fails on ECDSA and Ed25519 keys. Always hash the extracted **public key** instead — works identically across RSA, ECDSA, and Ed25519:

```bash
openssl x509 -in server.crt -pubkey -noout | openssl sha256
openssl pkey -in server.key -pubout        | openssl sha256
openssl req  -in server.csr -pubkey -noout | openssl sha256
# All three SHA-256 digests must match identically
```

### 4.3 Trust Chain and Hostname Verification

```bash
openssl verify -CAfile ca.crt server.crt
openssl verify -CAfile root.crt -untrusted intermediate.crt leaf.crt
openssl verify -CAfile ca.crt -verify_hostname web.example.com -verify_ip 192.168.56.20 server.crt
openssl verify server.crt    # Validates against OS default CA trust bundle
```

---

## 5. Live Endpoint Testing (`openssl s_client`)

```bash
# Always pass -servername for SNI virtual hosts
echo | openssl s_client -connect web.example.com:443 -servername web.example.com 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates

# Concise TLS 1.3 handshake, cipher, key-share group (e.g. X25519MLKEM768), and ALPN check
echo | openssl s_client -connect web.example.com:443 -servername web.example.com \
  -tls1_3 -alpn h2,http/1.1 -brief

# Show full chain and return non-zero shell exit code on trust failure
echo | openssl s_client -showcerts -verify_return_error \
  -connect web.example.com:443 -servername web.example.com

# mTLS client presentation test
echo | openssl s_client -connect 127.0.0.1:4445 -CAfile ca.crt \
  -cert client.crt -key client.key -verify_return_error

# Opportunistic StartTLS probes (LDAP, SMTP, PostgreSQL)
echo | openssl s_client -starttls ldap -connect ldap.example.com:389 -showcerts
echo | openssl s_client -starttls smtp -connect mail.example.com:25
```

Without **`-verify_return_error`**, `openssl s_client` prints the trust error yet still exits `0` whenever TCP connected.

Frequent `Verify return code` diagnostics:
- `0 (ok)`: chain, dates, and hostname valid.
- `9 (certificate is not yet valid)`: `notBefore` is in the future (usually clock skew — check `timedatectl`).
- `10 (certificate has expired)`: `notAfter` passed.
- `18 (self-signed certificate)`: self-signed leaf not in trust store.
- `19 (self-signed certificate in certificate chain)`: untrusted root sent in chain.
- `20 (unable to get local issuer certificate)`: missing Root CA locally, or server omitted Intermediate CA.
- `62 (Hostname mismatch)`: neither SAN nor CN matches `-verify_hostname`.

---

## 6. Installing Custom Root CAs into OS Trust Stores

### 6.1 Ubuntu 26.04 LTS (`update-ca-certificates`)

1. Ensure the Root CA file is ASCII **PEM**.
2. Copy into `/usr/local/share/ca-certificates/` with a mandatory **`.crt`** extension (`.pem` and `.cer` are silently skipped):
   ```bash
   sudo cp internal-ca.crt /usr/local/share/ca-certificates/internal-ca.crt
   sudo update-ca-certificates
   ```
3. Rebuilds `/etc/ssl/certs/ca-certificates.crt`. Remove cleanly later by deleting the `.crt` file and running `sudo update-ca-certificates --fresh`.

### 6.2 Rocky / AlmaLinux 10 (`update-ca-trust`)

1. Copy PEM or DER CA cert into `/etc/pki/ca-trust/source/anchors/`:
   ```bash
   sudo cp internal-ca.crt /etc/pki/ca-trust/source/anchors/
   sudo update-ca-trust
   ```
2. Rebuilds `/etc/pki/ca-trust/extracted/pem/tls-ca-bundle.pem` (symlinked at `/etc/pki/tls/certs/ca-bundle.crt`). Verify with:
   ```bash
   trust list --filter=ca-anchors | grep -i -C 2 "Internal"
   ```

Some runtimes carry separate bundles unless overridden via env vars: Python `requests`/`certifi` (`REQUESTS_CA_BUNDLE`), Node.js (`NODE_EXTRA_CA_CERTS`).

---

## 7. Cross-Distro Matrix and Common Failures

| Component | Ubuntu 26.04 LTS | Rocky / AlmaLinux 10 |
| :--- | :--- | :--- |
| OpenSSL baseline | OpenSSL `3.5.6 LTS` (`X25519MLKEM768` native) | OpenSSL `3.x` (`/etc/crypto-policies/`) |
| Custom CA drop-in directory | `/usr/local/share/ca-certificates/` *(must end `.crt` PEM)* | `/etc/pki/ca-trust/source/anchors/` |
| Rebuild trust command | `sudo update-ca-certificates` | `sudo update-ca-trust` |
| System CA bundle | `/etc/ssl/certs/ca-certificates.crt` | `/etc/pki/tls/certs/ca-bundle.crt` |
| Standard cert / key dirs | `/etc/ssl/certs/` & `/etc/ssl/private/` | `/etc/pki/tls/certs/` & `/etc/pki/tls/private/` |

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `update-ca-certificates` reports `0 added` for `ca.pem` | Wrong extension or binary DER | Convert to PEM, rename to `*.crt`, re-run |
| Hostname check fails despite matching `CN=` | SAN stripped (`x509 -req` ran without `-copy_extensions copy`/`-extfile`) | Re-sign with `-copy_extensions copy` + `leaf.ext` |
| `s_client` presents wrong virtual-host cert | Omitted `-servername <fqdn>` (SNI) | Pass `-servername <fqdn>` |
| `Verify return code: 20` despite Root CA trusted | Server omitted Intermediate CA from `fullchain.pem` | Concatenate `leaf.crt` then `intermediate.crt` |
| `openssl rsa -modulus` fails on ECDSA key | `modulus` is RSA-only | Compare `x509 -pubkey -noout \| openssl sha256` vs `pkey -pubout` |
| `openssl pkcs12` fails with `unsupported: Algorithm` | Legacy RC2/3DES `.p12` under OpenSSL 3.x | Pass `-legacy` (or re-export with modern AES) |
| `Verify return code: 9` on fresh cert | Host clock lags behind CA signing time | Sync clock (`chronyc makestep` / `timedatectl`) |

---

## 8. Worked End-to-End Scenario

**Situation:** Clients hitting `https://vault.internal:8443/` (ECDSA `P-256`) receive `Verify return code: 20` and hostname mismatch. `/tmp/pki_fix` contains `root-ca.crt`, `inter-ca.{crt,key}`, and `vault.{key,csr}`.

```bash
# 1. Verify ECDSA private key matches CSR and inspect SAN
openssl pkey -in /tmp/pki_fix/vault.key -pubout | openssl sha256
openssl req  -in /tmp/pki_fix/vault.csr -pubkey -noout | openssl sha256
openssl req  -in /tmp/pki_fix/vault.csr -noout -text | grep -A1 "Subject Alternative Name"

# 2. Re-sign preserving CSR SANs with SKI/AKI + CA:FALSE + serverAuth
cat <<'EOF' > /tmp/pki_fix/leaf.ext
basicConstraints=CA:FALSE
keyUsage=digitalSignature
extendedKeyUsage=serverAuth
subjectKeyIdentifier=hash
authorityKeyIdentifier=keyid,issuer
EOF

openssl x509 -req -in /tmp/pki_fix/vault.csr \
  -CA /tmp/pki_fix/inter-ca.crt -CAkey /tmp/pki_fix/inter-ca.key -CAcreateserial \
  -out /tmp/pki_fix/vault.crt -days 365 -sha256 -copy_extensions copy -extfile /tmp/pki_fix/leaf.ext

# 3. Assemble leaf-then-intermediate fullchain (no Root CA, no private key)
cat /tmp/pki_fix/vault.crt /tmp/pki_fix/inter-ca.crt > /tmp/pki_fix/fullchain.pem

# 4. Install root-ca.crt in OS trust store, then verify offline + live
openssl verify -untrusted /tmp/pki_fix/inter-ca.crt -verify_hostname vault.internal /tmp/pki_fix/vault.crt
openssl x509 -in /tmp/pki_fix/vault.crt -noout -checkend 2592000
echo | openssl s_client -connect 127.0.0.1:8443 -servername vault.internal -tls1_3 -verify_return_error
```

---

## 9. Offline Manual References

- `man 1 openssl`, `man 1 openssl-genpkey`, `man 1 openssl-req`, `man 1 openssl-x509`, `man 1 openssl-pkcs12`
- `man 1 openssl-verify`, `man 1 openssl-s_client`, `man 1 openssl-s_server`, `man 5 x509v3_config`
- `man 8 update-ca-certificates`, `man 8 update-ca-trust`, `man 7 crypto-policies` *(Rocky 10)*