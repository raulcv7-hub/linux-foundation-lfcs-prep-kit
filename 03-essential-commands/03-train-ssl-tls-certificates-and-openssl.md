# Lab: SSL/TLS Certificates, OpenSSL 3.x Operations, mTLS, and OS Trust Stores

Work inside `/tmp/lab03_tls` keeping mode `0600` on every private key. Remove the temporary Root CA from your OS trust store during cleanup. Run Part 5 on both `ubuntu-node` (Ubuntu 26.04 LTS, OpenSSL `3.5.x`) and `rocky-node` (Rocky / AlmaLinux 10).

---

## Setup Fixture

```bash
rm -rf /tmp/lab03_tls
mkdir -p /tmp/lab03_tls/{ca,chain,server,ec,mtls,bundles,broken}
cd /tmp/lab03_tls
openssl version
openssl list -providers
command -v update-crypto-policies >/dev/null && update-crypto-policies --show || true
```

---

## Part 1 — Encodings (`PEM`, `DER`, `PKCS#12`) and Key Hygiene

1. Generate quick self-signed cert `server/quick.crt` + `server/quick.key` (`0600`) for `CN=quick.lab.local`. Verify ASCII PEM via `head -n 2` and `file`.
2. Convert `server/quick.crt` PEM -> DER (`server/quick.der`), confirm `file` reports ASN.1 DER, convert back DER -> PEM (`server/quick_rt.pem`), and confirm identical SHA-256 fingerprints (`openssl x509 -noout -fingerprint -sha256`).
3. Bundle `server/quick.crt` + `server/quick.key` into encrypted PKCS#12 `bundles/site.p12`. Extract strictly the cert (`bundles/out.crt`) and unencrypted key (`bundles/out.key`, `0600`).
4. Generate an AES-256 encrypted key `ca/enc.key`, verify `ENCRYPTED PRIVATE KEY` header, then export unencrypted `ca/plain.key` (`0600`) with `openssl pkey`.

---

## Part 2 — Keys, `-config` CSRs, Root CA, and the Extension-Drop Trap

1. Using `openssl genpkey`, generate RSA 2048-bit `server/web.key`, RSA 4096-bit `ca/root-ca.key`, and ECDSA `P-256` `ec/api-ec.key` (all `0600`). Inspect with `openssl pkey -text -noout | head -n 5`.
2. Create `server/web.csr` non-interactively (`-subj "/CN=web.lab.local"`, SANs `DNS:web.lab.local,DNS:www.web.lab.local,IP:127.0.0.1`), and create a second CSR `server/cfg.csr` using a `-config server/csr.cnf` file holding `[req]`, `[dn]`, `[v3_req]`, and `[alt_names]`. Verify both via `openssl req -noout -text -verify`.
3. Create a single-step ECDSA key + 30-day self-signed cert `ec/api-self.{crt,key}` (`-noenc`, `DNS:api.lab.local,IP:127.0.0.1`).
4. Create self-signed Root CA `ca/root-ca.crt` valid `3650` days (`CN=LFCS Lab Root CA`, `basicConstraints=critical,CA:TRUE`, `keyUsage=critical,keyCertSign,cRLSign`, `subjectKeyIdentifier=hash`).
5. Sign `server/web.csr` into `broken/web-no-san.crt` **without** `-copy_extensions copy` or `-extfile`; verify `openssl x509 -in broken/web-no-san.crt -noout -ext subjectAltName` shows zero SANs.
6. Create `server/leaf.ext` (`CA:FALSE`, `digitalSignature,keyEncipherment`, `serverAuth`, `subjectKeyIdentifier=hash`, `authorityKeyIdentifier=keyid,issuer`). Re-sign `server/web.csr` with `-copy_extensions copy -extfile server/leaf.ext` into `server/web.crt` (`365` days, `sha256`), confirming `CA:FALSE`, `TLS Web Server Authentication`, SKI/AKI, and all three SANs.
7. Build a 3-tier chain inside `chain/` (`root.crt` -> `inter.crt` -> `leaf.crt`) and concatenate `chain/fullchain.pem` leaf-first (no private key, no root CA).

---

## Part 3 — Inspection, Algorithm-Agnostic Matching, and Verification

1. On `ec/api-self.crt` (30-day lifetime), verify `openssl x509 -noout -checkend 604800` exits `0` while `5184000` exits `1`.
2. Confirm `openssl rsa -noout -modulus -in ec/api-ec.key` fails on ECDSA. Match public keys via `-pubkey` / `-pubout` piped to `openssl sha256` across RSA (`server/web.*`), ECDSA (`ec/api-self.*`), and intentionally mismatched (`server/quick.key` vs `server/web.crt`).
3. Run `openssl verify`:
   - `server/web.crt` with `-CAfile ca/root-ca.crt` (`OK`) vs without (fail).
   - `broken/web-no-san.crt` vs `server/web.crt` with `-verify_hostname web.lab.local`, `bad.lab.local`, and `-verify_ip 127.0.0.1`.
   - `chain/leaf.crt` without `-untrusted` (fail) vs `-CAfile chain/root.crt -untrusted chain/inter.crt` (`OK`).

---

## Part 4 — Live TLS 1.3 Diagnostics (`s_client`) and mTLS Loopback

1. Start `s_server` in Pane 1:
   ```bash
   openssl s_server -accept 127.0.0.1:4443 -cert /tmp/lab03_tls/server/web.crt -key /tmp/lab03_tls/server/web.key -www
   ```
2. Probe from Pane 2:
   - Subject/issuer/dates with `-servername web.lab.local` piped to `openssl x509`.
   - Inspect TLS 1.3 cipher, key-share group (note `X25519MLKEM768` on OpenSSL `3.5.x`!), and ALPN negotiation via `-tls1_3 -alpn h2,http/1.1 -brief`.
   - Compare exit code `$?` without vs with `-verify_return_error` before trusting `ca/root-ca.crt`.
   - Pass `-CAfile ca/root-ca.crt -verify_hostname web.lab.local -verify_return_error` (`Verify return code: 0 (ok)`).
3. **mTLS client-certificate check:** generate `mtls/client.key` (`0600`) + CSR (`CN=client01`), sign with `ca/root-ca.{crt,key}` using `extendedKeyUsage=clientAuth`. Run a second `openssl s_server -accept 127.0.0.1:4445 -cert server/web.crt -key server/web.key -CAfile ca/root-ca.crt -Verify 1 -www` in Pane 1. Confirm connecting **without** `-cert`/`-key` fails handshake, while connecting **with** `-cert mtls/client.crt -key mtls/client.key` succeeds! Stop both `s_server` processes (keep `4443` briefly if running `curl` in Part 5).
4. Inspect `man 1 openssl-s_client` for `-starttls` protocol options.

---

## Part 5 — Installing Custom Root CAs in OS Trust Stores

1. **`ubuntu-node`:** copy `ca/root-ca.crt` to `/usr/local/share/ca-certificates/lfcs-lab.pem` (wrong suffix!) -> run `sudo update-ca-certificates` (`0 added`). Remove `.pem`, copy as `.crt`, re-run `update-ca-certificates`, verify `openssl verify -verify_hostname web.lab.local server/web.crt` passes without `-CAfile`, and verify `curl --resolve web.lab.local:4443:127.0.0.1 https://web.lab.local:4443/` succeeds without `-k` while `s_server` runs.
2. **`rocky-node`:** copy `ca/root-ca.crt` to `/etc/pki/ca-trust/source/anchors/lfcs-lab.crt`, run `sudo update-ca-trust`, verify via `trust list --filter=ca-anchors | grep -i -C 2 "LFCS Lab"`, confirm `openssl verify` passes without `-CAfile`, and verify `curl --resolve` succeeds without `-k`.
3. Remove the temporary CA cleanly on both nodes (`update-ca-certificates --fresh` / `update-ca-trust`) and confirm `openssl verify server/web.crt` fails again.

---

## Part 6 — Broken Endpoint Repair Drill

Using `ca/root-ca.{crt,key}` and `server/web.key`, build a fresh CSR for `CN=portal.lab.local` (`DNS:portal.lab.local,IP:127.0.0.1`), sign a 90-day leaf cert with `CA:FALSE`, `serverAuth`, `SKI`, and `AKI`, verify public-key SHA-256 parity and `-checkend 2592000`, launch `openssl s_server` on `127.0.0.1:4444`, and confirm `echo | openssl s_client -connect 127.0.0.1:4444 -servername portal.lab.local -CAfile ca/root-ca.crt -verify_hostname portal.lab.local -verify_return_error` exits `0`. Stop `s_server` afterward.

---

## Cleanup Checklist

```bash
pkill -f 'openssl s_server' 2>/dev/null || true
sudo rm -f /usr/local/share/ca-certificates/lfcs-lab.* /etc/pki/ca-trust/source/anchors/lfcs-lab.*
command -v update-ca-certificates >/dev/null && sudo update-ca-certificates --fresh >/dev/null 2>&1 || true
command -v update-ca-trust >/dev/null && sudo update-ca-trust >/dev/null 2>&1 || true
rm -rf /tmp/lab03_tls
```