# Getting Started

## Install

```
dotnet add package Emrtd
```

Target framework: `net10.0`. Dependencies: `BouncyCastle.Cryptography` (CMS, X.509, elliptic curves) and
`PCSC` (smart-card access).

## Readers and platforms

The library talks to the chip through PC/SC, so any reader the OS exposes as a smart-card reader works:

- **Windows**: the built-in NFC reader of devices such as Microsoft Surface (it shows up as a PC/SC reader),
  and USB CCID readers such as ACS ACR1252U, HID Omnikey 5022, Identiv uTrust 3700F. Runs natively on
  `win-x64` and `win-arm64`.
- **macOS**: the system PC/SC framework, with a USB reader.
- **Linux**: `pcsc-lite` (`apt install pcscd libpcsclite1`), with a USB reader.

List the readers the library can see:

```csharp
foreach (string reader in PcscTransport.ListReaders()) Console.WriteLine(reader);
```

## A first read

You need the MRZ of the document: the two or three lines of `<`-padded text at the bottom of the data page
(passport) or on the back (ID card). Type it, or read it with OCR (the repository's `MrzReader` tool does this).

```csharp
using Emrtd;

var key = MrzKey.FromMrz(
    "I<UTOD231458907<<<<<<<<<<<<<<<|7408122F1204159UTO<<<<<<<<<<<6|ERIKSSON<<ANNA<MARIA<<<<<<<<<<");

Console.WriteLine("Place the document on the reader...");
using var transport = PcscTransport.WaitForCard(readerName: null, TimeSpan.FromSeconds(60), log: Console.WriteLine);

var reader = new DocumentReader(transport, log: Console.WriteLine);
EmrtdDocument document = reader.Read(key, new ReadOptions { TrustStore = CscaStore.Load("csca") });

Console.WriteLine($"Access control : {document.AccessControl}");
Console.WriteLine($"LDS version    : {document.LdsVersion}");
foreach (string line in document.Mrz) Console.WriteLine(line);
foreach (var (name, value) in document.PersonalDetails) Console.WriteLine($"{name}: {value}");

if (document.Face is { } face) File.WriteAllBytes("face" + face.FileExtension, face.Data);

var pa = document.PassiveAuthentication;
Console.WriteLine(pa?.IsValid == true ? "GENUINE" : $"NOT VERIFIED: {string.Join("; ", pa?.Errors ?? ["no SOD"])}");
```

Keep the document still on the reader for the whole read; a read with the face image typically takes a few
seconds. `log` is optional and receives one line per step (PACE / BAC, each data group, fallbacks).

Without a trust store, the SOD signature and data group hashes are still checked, but `IsValid` stays false
because the Document Signer cannot be tied to a trusted country. See [[Passive Authentication]].

## Try it without a reader

The repository has two sample chip dumps (an ICAO TD1 ID card and a TD3 passport specimen), each with its test CSCA:

```csharp
var files = DocumentReader.LoadDump("samples/icao-td3-passport");
var document = DocumentReader.Parse(files, trustStore: CscaStore.Load("samples/icao-td3-passport/csca.cer"));
Console.WriteLine(document.PassiveAuthentication!.IsValid); // True
```

See [[Offline Chip Dumps]].
