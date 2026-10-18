# Emrtd

**Emrtd** is a .NET 10 library that reads the chip of ICAO 9303 identity documents (ePassports and eID cards)
over PC/SC (NFC), using the MRZ as the access key, and verifies it with Passive Authentication.

```
dotnet add package Emrtd
```

```csharp
using Emrtd;

var key = MrzKey.FromMrz(mrzText);
using var transport = PcscTransport.WaitForCard(null, TimeSpan.FromSeconds(60));
var document = new DocumentReader(transport).Read(key, new ReadOptions { TrustStore = CscaStore.Load("csca") });

Console.WriteLine(string.Join("\n", document.Mrz));
Console.WriteLine(document.PassiveAuthentication?.IsValid == true ? "GENUINE" : "NOT VERIFIED");
```

## Pages

| Page | What it covers |
|---|---|
| [[Getting Started]] | Install, supported readers and platforms, a first read |
| [[Reading the MRZ]] | OCR from a photo, typed fields, parsing the MRZ fields |
| [[Reading a Document]] | The MRZ key for TD1 / TD3, read options, PACE and BAC, the result |
| [[Passive Authentication]] | CSCA certificates and master lists, what `IsValid` means |
| [[Offline Chip Dumps]] | Saving the raw chip files and parsing them without a reader |
| [[Names and MRZ Separators]] | `<` and `<<` in DG1 and DG11 names, raw vs printout |
| [[API Reference]] | Public types and members |
| [[Supported Features]] | Protocols and data groups, what is not supported yet |
| [[Troubleshooting]] | Status words, common errors and fixes |

## How a read works

1. **Access control.** The reader proves it knows the MRZ (document number, date of birth, date of expiry).
   PACE is tried first when the chip advertises it in EF.CardAccess; otherwise, or if PACE fails, BAC.
2. **Secure messaging.** Every command after that is encrypted and MACed (3DES or AES).
3. **Reading the LDS.** EF.COM lists the data groups; DG1 (MRZ), DG2 (face), DG11, DG12, ... and EF.SOD are read.
4. **Passive Authentication.** The SOD signature, each data group hash and the Document Signer certificate
   chain to a trusted CSCA are verified.

## Status

Early release (0.x). Verified against the ICAO 9303 worked examples and a simulated chip for TD1 ID cards and
TD3 passports, but not yet against a wide range of real documents. Issues and chip dumps from real documents
are welcome.

Source, console tools (`EmrtdReader`, `MrzReader` OCR) and samples: https://github.com/chamnan/emrtd-dotnet
