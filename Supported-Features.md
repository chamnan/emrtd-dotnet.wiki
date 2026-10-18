# Supported Features

| Feature | Status |
|---|---|
| PACE v2, ECDH generic mapping, 3DES / AES-128 / 192 / 256, standardized curves (parameter id 8–18) | ✅ |
| PACE chip authentication mapping (CAM) | Key agreement only; the CAM data is not verified |
| PACE integrated mapping, DH (non-EC) PACE | ❌ falls back to BAC |
| BAC + 3DES secure messaging | ✅ |
| AES secure messaging | ✅ |
| Reading COM, DG1 (MRZ), DG2 (face, JPEG / JPEG 2000), DG11, DG12, other data groups, SOD | ✅ files up to 32 KB |
| Passive Authentication: SOD signature, data group hashes, DSC → CSCA | ✅ (no validity-period or CRL checks) |
| CSCA certificates (DER / PEM) and ICAO master lists | ✅ |
| Offline parsing of chip dumps | ✅ |
| Chip Authentication (DG14) / Active Authentication (DG15) | ❌ files are read, not verified yet |
| EAC / Terminal Authentication (DG3 fingerprints, DG4 iris) | ❌ needs terminal certificates from the issuing state |
| DG11 other names (the `A0` list of `5F0F` entries) | ❌ not parsed yet |
| Parsing DG5–DG10, DG13–DG16 | Raw bytes in `RawFiles` |

Supported curves for PACE: secp192r1, brainpoolP192r1, secp224r1, brainpoolP224r1, secp256r1, brainpoolP256r1,
brainpoolP320r1, secp384r1, brainpoolP384r1, brainpoolP512r1, secp521r1.

Document formats: TD1 (ID cards), TD2 and TD3 (passports) for the MRZ key; the chip protocol is the same for all.

## Verification

- ICAO 9303 Part 11 Appendix D (BAC key derivation, mutual authentication, secure messaging APDUs) and
  Appendix G.1 (PACE ECDH-GM AES-128 on brainpoolP256r1), matched byte for byte.
- A simulated chip for end-to-end reads of a TD1 ID card and a TD3 passport over BAC and five PACE variants,
  PACE → BAC fallback, wrong MRZ, a tampered data group and an untrusted CSCA.
- Not yet tested against a wide range of real documents. Reports from real chips are welcome.

JMRTD was used as the reference implementation.
