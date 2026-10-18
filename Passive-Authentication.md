# Passive Authentication

Passive Authentication (ICAO 9303 Part 11 §5.1) proves that the data on the chip was written by the issuing
state and not changed since. It runs automatically at the end of `DocumentReader.Read` and `DocumentReader.Parse`
whenever EF.SOD is present.

It checks three things:

1. **SOD signature.** EF.SOD is a CMS SignedData signed by the Document Signer (DS); its certificate (DSC) is
   embedded in the SOD.
2. **Data group hashes.** The SOD holds a hash of every data group. Each data group that was read is hashed
   again and compared.
3. **Trust chain.** The DSC must be signed by a Country Signing CA (CSCA) in your trust store.

## The trust store: `CscaStore`

```csharp
var store = CscaStore.Load("csca");                    // a folder (searched recursively) or a single file
store.AddMasterList(File.ReadAllBytes("extra.ml"));    // add an ICAO master list
store.Add(certificate);                                // add an Org.BouncyCastle.X509.X509Certificate

var document = reader.Read(key, new ReadOptions { TrustStore = store });
```

`Load` accepts:

| Extension | Content |
|---|---|
| `.cer`, `.crt`, `.der`, `.pem` | One or more X.509 certificates, DER or PEM |
| `.ml` | ICAO CSCA master list (CMS SignedData containing a set of certificates) |

Where to get CSCA certificates:

- The **ICAO PKD** (Public Key Directory), for participating states.
- **Published master lists**, e.g. the German BSI master list, which covers many countries.
- The **issuing state** directly, for documents you need to accept.

Load the trust store once and reuse it across reads.

## The result: `PassiveAuthenticationResult`

| Property | Meaning |
|---|---|
| `SignatureValid` | The SOD signature verifies with the embedded DSC |
| `ChainsToTrustedCsca` | `true` / `false` when a trust store was given; `null` without one |
| `HashAlgorithm` | e.g. `SHA-256` |
| `DataGroups` | One `DataGroupHash(DataGroup, Matches)` per data group in the SOD: `true` = match, `false` = **mismatch**, `null` = not read |
| `DocumentSigner`, `DocumentSignerIssuer`, `DocumentSignerNotAfter` | DSC subject, issuer and expiry |
| `Errors` | Human-readable reasons for every failed check |
| `IsValid` | `SignatureValid` **and** `ChainsToTrustedCsca == true` **and** no data group mismatch |

```csharp
var pa = document.PassiveAuthentication;
if (pa is null) Console.WriteLine("No SOD on the chip");
else
{
    Console.WriteLine($"Signature : {pa.SignatureValid}");
    Console.WriteLine($"Trusted   : {pa.ChainsToTrustedCsca?.ToString() ?? "no trust store"}");
    foreach (var dg in pa.DataGroups) Console.WriteLine($"  {dg}");   // "DG1: OK", "DG2: not read", ...
    foreach (string error in pa.Errors) Console.WriteLine($"  ! {error}");
    Console.WriteLine(pa.IsValid ? "GENUINE" : "NOT VERIFIED");
}
```

Data groups that were not read (for example DG2 with `ReadFace = false`, or DG3 / DG4) are `null` and do not
make `IsValid` false. A data group that was read but is not covered by the SOD is reported in `Errors`.

## What it does not check

- **Certificate validity periods and revocation.** The DSC's expiry is reported (`DocumentSignerNotAfter`)
  but not enforced, and CRLs are not consulted. Apply your own policy if you need it.
- **Cloning.** Passive Authentication proves the data is genuine, not that the chip is the original:
  a copied chip passes. Chip Authentication (DG14) and Active Authentication (DG15) address this and are
  not verified yet (see [[Supported Features]]).
