# Reading the MRZ

The chip only opens with the MRZ key (document number, date of birth, date of expiry), so every read starts
with the MRZ: the two or three lines of `<`-padded text at the bottom of the passport data page or on the back
of an ID card. There are three ways to get it:

| Source | When |
|---|---|
| [OCR from a photo](#1-ocr-from-a-photo) | Kiosk / desktop eKYC with a camera or scanner |
| [Typed by the user or operator](#2-typed-fields) | No camera; the three fields are enough |
| [The chip itself (DG1)](#3-parsing-the-mrz-fields) | After the read, to get the name, nationality, sex, ... |

## 1. OCR from a photo

The OCR is not part of the `Emrtd` package. The repository's `MrzReader` console app does it with Tesseract 5
(install the native library and the OCR-B model first; see the
[README](https://github.com/chamnan/emrtd-dotnet#mrz-reader-ocr)).

```
dotnet run --project src/MrzReader -- image/docBack.jpg
```

```
Image  : image/docBack.jpg
Format : TD1

MRZ:
  IDIRQAF00000000000000000000<<<
  0000000M0000000IRQ<<<<<<<<<<<7
  CITIZEN<<JOHN<<<<<<<<<<<<<<<<<

MRZ String:
IDIRQAF00000000000000000000<<<|0000000M0000000IRQ<<<<<<<<<<<7|CITIZEN<<JOHN<<<<<<<<<<<<<<<<<

Document code   : ID
Issuing state   : IRQ
Document number : AF0000000
Surname         : CITIZEN
Given names     : JOHN
...
Check digits:
  Document number : FAILED
  Date of birth   : OK
  Date of expiry  : OK
  Composite       : FAILED
```

Exit code: `0` = all check digits OK, `2` = no MRZ found, `3` = MRZ found but some check digits failed.
(This specimen's printed check digits are invalid, so it exits with `3`.) The `MRZ String` line goes straight
into `MrzKey.FromMrz` or `EmrtdReader --mrz`.

### When some check digits fail

The chip key only uses the **document number**, **date of birth** and **date of expiry**. If those three pass,
the MRZ still opens the chip even when other check digits fail. A typical case is glare over one character of
the personal number. Here, an `8` in the ICAO specimen's personal number is read as `B`:

```
MRZ:
  P<UTOERIKSSON<<ANNA<MARIA<<<<<<<<<<<<<<<<<<<
  L898902C36UTO7408122F1204159ZE1B4226B<<<<<10
...
Check digits:
  Document number : OK
  Date of birth   : OK
  Date of expiry  : OK
  Personal number : FAILED
  Composite       : FAILED
```

The exit code is `3`, but `MrzKey.FromMrz` gives the right key. Read the misread fields (here the personal number)
from the chip's DG1 instead of the OCR. If the document number or a date fails, retake the photo: the key would
be wrong.

### Speed

OCR takes about 0.2–0.8 s per photo on an Apple M3 Max; slower CPUs and x64 emulation on ARM64 take longer.
The tool tries up to 18 crop and scale variants, 4 at a time. It stops when every check digit passes, or when two
variants read the same best MRZ. So a photo where one check digit can never pass (glare, or a specimen with wrong
check digits) usually stops after the first 4 variants instead of running all 18.

- Run the published executable. `dotnet run --project ...` checks and rebuilds the project first, which adds
  1.5–2 s to every call.
- `--debug` prints each variant (crop, scale, check digits, time) and the `OCR total`.
- Without the OCR-B model the tool falls back to `eng`, which is slower and less accurate. See the
  [README](https://github.com/chamnan/emrtd-dotnet#mrz-reader-ocr) to download it.

### Calling `MrzReader` from your app

Publish it once (`dotnet publish src/MrzReader -c Release -r win-x64 -o mrzreader`; the models in
`src/MrzReader/tessdata` are copied next to the executable), then run it per photo and read the `MRZ String` line:

```csharp
using System.Diagnostics;
using Emrtd;

/// <summary>
/// Runs MrzReader on a photo and returns the one-line MRZ, or null when no MRZ was found or the
/// fields the chip key needs (document number, date of birth, date of expiry) failed their check digits.
/// </summary>
static string? ReadMrzFromImage(string mrzReaderPath, string imagePath)
{
    var start = new ProcessStartInfo(mrzReaderPath) { RedirectStandardOutput = true, RedirectStandardError = true };
    start.ArgumentList.Add(imagePath);
    using var process = Process.Start(start)!;
    string[] output = process.StandardOutput.ReadToEnd().Split('\n', StringSplitOptions.TrimEntries);
    process.WaitForExit();

    // Exit code: 0 = all check digits OK, 2 = no MRZ found, 3 = MRZ found but some check digits failed
    int index = Array.IndexOf(output, "MRZ String:");
    if (process.ExitCode == 2 || index < 0) return null;

    // With exit code 3, the MRZ is still usable for the chip when the three key fields passed
    // (e.g. glare over one character of the personal number).
    string[] keyFields = ["Document number", "Date of birth", "Date of expiry"];
    bool keyFieldsOk = keyFields.All(field => output.Any(line => line.StartsWith(field) && line.EndsWith(": OK")));
    return process.ExitCode == 0 || keyFieldsOk ? output[index + 1] : null;
}

string? mrz = ReadMrzFromImage(@"mrzreader\MrzReader.exe", "photo.jpg");
if (mrz is null)
{
    Console.WriteLine("MRZ not readable: retake the photo (flat, sharp, no glare on the MRZ).");
    return;
}

var key = MrzKey.FromMrz(mrz);
using var transport = PcscTransport.WaitForCard(null, TimeSpan.FromSeconds(60));
var document = new DocumentReader(transport).Read(key, new ReadOptions { TrustStore = CscaStore.Load("csca") });

// The chip's DG1 should be the same MRZ as the one printed on the document.
bool same = mrz.Split('|').SequenceEqual(document.Mrz);
```

Only pass an MRZ whose document number and dates passed their check digits: a wrong character there gives a
wrong key, and the chip answers `6300` (see [[Troubleshooting]]). Some chips block after several failed attempts.
If other check digits failed, `same` is false even when the chip read worked; DG1 has the correct MRZ.

Tips for the photo: the whole MRZ in frame, flat, in focus, no glare or shadow across the lines. The tool crops
the bottom of the image, so a photo of just the MRZ side works best. `--debug` shows every OCR attempt.

## 2. Typed fields

The chip only needs three fields, so an operator can type them from the document. Check them with the check
digits printed in the MRZ before trying the chip:

```csharp
// From the TD3 specimen: L898902C3 6 ... 740812 2 . 120415 9
bool ok = MrzKey.CheckDigit("L898902C3") == '6'
       && MrzKey.CheckDigit("740812") == '2'
       && MrzKey.CheckDigit("120415") == '9';

var key = new MrzKey(documentNumber: "L898902C3", dateOfBirth: "740812", dateOfExpiry: "120415");
```

Dates are `YYMMDD`. Common typing (and OCR) mistakes in the document number: `O`/`0`, `I`/`1`, `S`/`5`, `B`/`8`.
For TD1 document numbers longer than 9 characters, pass the full number.

## 3. Parsing the MRZ fields

`document.Mrz` holds the MRZ lines from DG1, as stored on the chip. The package does not parse the fields;
this record does it for TD1, TD2 and TD3 by position (ICAO 9303 Parts 4–6):

```csharp
using Emrtd;

public sealed record MrzFields(
    string DocumentCode, string IssuingState, string DocumentNumber, string Surname, string GivenNames,
    string Nationality, string DateOfBirth, string Sex, string DateOfExpiry)
{
    public static MrzFields Parse(string[] lines) => lines switch
    {
        // TD1 (ID card): 3 lines of 30
        [{ Length: 30 } l1, { Length: 30 } l2, { Length: 30 } l3] =>
            Create(l1[0..2], l1[2..5], l1[5..14], l3, l2[15..18], l2[0..6], l2[7..8], l2[8..14]),
        // TD2 / TD3 (passport): 2 lines of 36 / 44
        [{ Length: 36 or 44 } l1, { Length: 36 or 44 } l2] =>
            Create(l1[0..2], l1[2..5], l2[0..9], l1[5..], l2[10..13], l2[13..19], l2[20..21], l2[21..27]),
        _ => throw new FormatException("MRZ must be 3 lines of 30 (TD1) or 2 lines of 36/44 (TD2/TD3) characters."),
    };

    private static MrzFields Create(string code, string state, string number, string name,
        string nationality, string dateOfBirth, string sex, string dateOfExpiry)
    {
        var (surname, givenNames) = Lds.SplitName(name);
        return new MrzFields(code.TrimEnd('<'), state, number.TrimEnd('<'), surname, givenNames,
            nationality, dateOfBirth, sex.Replace('<', 'X'), dateOfExpiry);
    }
}
```

```csharp
var files = DocumentReader.LoadDump("samples/icao-td3-passport");
var fields = MrzFields.Parse(DocumentReader.Parse(files).Mrz);
// MrzFields { DocumentCode = P, IssuingState = UTO, DocumentNumber = L898902C3, Surname = ERIKSSON,
//             GivenNames = ANNA MARIA, Nationality = UTO, DateOfBirth = 740812, Sex = F, DateOfExpiry = 120415 }
```

The same record parses OCR output: `MrzFields.Parse(mrz.Split('|'))`.

Notes:

- Names use the MRZ notation (`SURNAME<<GIVEN<NAMES`); `Lds.SplitName` turns it into surname and given names.
  The MRZ name is transliterated to Latin letters and may be truncated; DG11's full name, when present, is the
  complete one (see [[Names and MRZ Separators]]).
- Dates are `YYMMDD` with a two-digit year: pick the century yourself (a date of expiry is in the future,
  a date of birth in the past).
- TD1 document numbers longer than 9 characters continue in the optional data of line 1 (this record keeps
  the first 9; `MrzKey.FromMrz` handles the full number).
