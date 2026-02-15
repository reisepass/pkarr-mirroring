# pkarr-mirroring

Mirror of pkarr DNS records from the Mainline DHT.

Each file is named after the public key (z-base32) and contains the signed record.

Format:
- `pk:` - public key (z-base32)
- `seq:` - sequence number
- `sig:` - Ed25519 signature (hex)
- `dns:` - DNS packet (base64)
