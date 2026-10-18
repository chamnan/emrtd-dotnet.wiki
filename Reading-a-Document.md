# Reading a Document

## The MRZ key

The chip will not answer until the reader proves it knows the MRZ. BAC and PACE derive their keys from three
fields, each with its check digit: **document number**, **date of birth** and **date of expiry**. Where these
fields sit depends on the format; the chip protocol is the same.

| | TD1: ID card | TD2 | TD3: passport |
|---|---|---|---|
| MRZ | 3 lines × 30 | 2 lines × 36 | 2 lines × 44 |
| Document number | line 1, positions 6–14 (longer numbers continue in the optional data) | line 2, 1–9 | line 2, 1–9 |
| Date of birth | line 2, 1–6 | line 2, 14–19 | line 2, 14–19 |
| Date of expiry | line 2, 9–14 | line 2, 22–27 | line 2, 22–27 |

Build the key from the full MRZ (lines separated by newlines or `|`; the format is detected from the line lengths):

```csharp
var td1 = MrzKey.FromMrz("I<UTOD231458907<<<<<<<<<<<<<<<|7408122F1204159UTO<<<<<<<<<<<6|ERIKSSON<<ANNA<MARIA<<<<<<<<<<");
var td3 = MrzKey.FromMrz("P<UTOERIKSSON<<ANNA<MARIA<<<<<<<<<<<<<<<<<<<\nL898902C36UTO7408122F1204159ZE184226B<<<<<10");
```

or from the three fields (dates are `YYMMDD`):

```csharp
var key = new MrzKey(documentNumber: "L898902C3", dateOfBirth: "740812", dateOfExpiry: "120415");
Console.WriteLine(key.MrzInformation); // "L898902C3674081221204159": each field followed by its check digit
```

`FromMrz` does not validate the MRZ check digits: validate them in the OCR step (the repository's `MrzReader`
does). `MrzKey.CheckDigit(string)` computes the ICAO 7-3-1 check digit if you need it.

## Read options

```csharp
var options = new ReadOptions
{
    UsePace = true,                        // default: PACE when EF.CardAccess offers it, else BAC
    ReadFace = true,                       // default: read DG2; false saves the largest file (15–30 KB)
    TrustStore = CscaStore.Load("csca"),   // CSCA certificates / master lists for Passive Authentication
};
var document = new DocumentReader(transport, log: Console.WriteLine).Read(key, options);
```

### PACE and BAC

1. EF.CardAccess is read from the master file. If it lists a supported PACE variant, PACE runs with the MRZ as
   the password (ECDH generic mapping, standardized curves, 3DES or AES).
2. If there is no EF.CardAccess, no supported variant, or PACE fails, the chip is reset and BAC (3DES) is used.
3. `UsePace = false` goes straight to BAC. Some newer documents no longer allow BAC, so keep PACE on.

`document.AccessControl` says which one was used, e.g. `PACE-ECDH-GM-Aes128 (brainpoolP256r1)` or `BAC (3DES)`.

## The result: `EmrtdDocument`

| Property | Content |
|---|---|
| `AccessControl` | PACE variant or `BAC (3DES)`; `none (offline)` for a parsed dump |
| `LdsVersion` | From EF.COM, e.g. `0107` |
| `DataGroupsPresent` | Data group numbers listed in EF.COM |
| `Mrz` | DG1: the MRZ as stored on the chip, one string per line |
| `Face` | DG2: first face image (`Data`, `MimeType` `image/jpeg`, `image/jp2` or `image/j2k`, `FileExtension`), or null |
| `PersonalDetails` | DG11 as name/value pairs (full name, primary / secondary identifier, date and place of birth, address, ...) |
| `DocumentDetails` | DG12 as name/value pairs (issuing authority, date of issue, ...) |
| `PassiveAuthentication` | Result of [[Passive Authentication]], or null when there is no SOD |
| `RawFiles` | Every file read, as bytes: `COM`, `SOD`, `DG1`, `DG2`, ... |

DG3 (fingerprints) and DG4 (iris) are skipped: they need Extended Access Control with terminal certificates
from the issuing state. Other data groups (DG5–DG16) are read into `RawFiles` without parsing; data groups the
chip refuses or does not have are left out.

To parse the MRZ fields (name, nationality, sex, dates, check digits) from `document.Mrz`, use your own MRZ parser
or the `MrzParser` in the repository's `MrzReader` project. Names keep the MRZ notation; see
[[Names and MRZ Separators]].

## Comparing with the printed MRZ

The chip's DG1 should match the MRZ printed on the document. A mismatch with the OCR text usually means an OCR
error; a mismatch with correct OCR is a red flag.

```csharp
string[] ocrLines = mrzText.Split(['|', '\n'], StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries);
bool same = ocrLines.SequenceEqual(document.Mrz);
```

## Errors

| Exception | When |
|---|---|
| `InvalidOperationException` from `PcscTransport.WaitForCard` | No PC/SC reader, or none matching `readerName` |
| `TimeoutException` from `PcscTransport.WaitForCard` | No document presented in time |
| `CardException` (`SW` = status word) | The chip rejected a command, e.g. `6300` for a wrong MRZ key during BAC |
| `ArgumentException` / `FormatException` from `MrzKey` | Malformed fields or MRZ text |

See [[Troubleshooting]].

## Custom transports

`DocumentReader` only needs an `ICardTransport` (send an APDU, get the response; reset the chip). Implement it
to use another NFC stack, a remote reader, or a simulator in tests:

```csharp
public sealed class MyTransport : ICardTransport
{
    public byte[] Transmit(byte[] apdu) => /* send, return response data + SW1 SW2 */;
    public void Reset() => /* power-cycle or reconnect the chip */;
    public void Dispose() { }
}
```
