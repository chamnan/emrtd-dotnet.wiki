# Offline Chip Dumps

The raw chip files can be saved once and parsed later without a reader, for example to debug a document,
write tests or re-run Passive Authentication with a different trust store. The files are already decrypted,
so no MRZ key is needed.

## Saving a dump

From a live read, `document.RawFiles` holds every file as bytes:

```csharp
Directory.CreateDirectory("chip-dump");
foreach (var (name, data) in document.RawFiles)
    File.WriteAllBytes(Path.Combine("chip-dump", $"{name}.bin"), data);   // COM.bin, DG1.bin, ..., SOD.bin
```

The repository's console tool does the same with `EmrtdReader --mrz "..." --out chip-dump`.

## Parsing a dump

```csharp
Dictionary<string, byte[]> files = DocumentReader.LoadDump("chip-dump");
EmrtdDocument document = DocumentReader.Parse(files, trustStore: CscaStore.Load("csca"));
```

`LoadDump` recognises files by their LDS tag (first byte), not their name, so dumps from other tools
(JMRTD, ICAO test sets: `EF_COM.bin`, `DG1.bin`, `0101.bin`, ...) work as they are. Files that are not LDS files
are ignored.

`Parse` takes any dictionary keyed `"COM"`, `"SOD"`, `"DG1"`..`"DG16"`, so the files can come from a database
or a network call instead of a folder. `AccessControl` is `none (offline)` unless you pass another value.

## Sample dumps

The repository includes two dumps built from the ICAO 9303 specimens, each signed by its own test CSCA:

| Folder | Document |
|---|---|
| `samples/icao-td1-id-card` | ICAO 9303 Part 5 TD1 ID card specimen, `D23145890`, ANNA MARIA ERIKSSON |
| `samples/icao-td3-passport` | ICAO 9303 Part 4 TD3 passport specimen, `L898902C3`, ANNA MARIA ERIKSSON |

```csharp
var files = DocumentReader.LoadDump("samples/icao-td1-id-card");
var document = DocumentReader.Parse(files, trustStore: CscaStore.Load("samples/icao-td1-id-card/csca.cer"));
Console.WriteLine(document.PassiveAuthentication!.IsValid);   // True
Console.WriteLine(document.PersonalDetails["Full name"]);     // إريكسون<<آنا<ماريا
```

DG2 in the samples holds placeholder bytes, not a real photo. DG11 has an Arabic full name, to exercise
non-Latin names (see [[Names and MRZ Separators]]).

Chip dumps contain personal data and the face image. Treat real ones like the document itself.
