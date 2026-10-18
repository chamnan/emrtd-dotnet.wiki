# API Reference

Everything is in the `Emrtd` namespace. Most apps only need the **high-level** types.

## High level

### `DocumentReader`

| Member | Description |
|---|---|
| `DocumentReader(ICardTransport transport, Action<string>? log = null)` | `log` receives one line per step |
| `EmrtdDocument Read(MrzKey key, ReadOptions? options = null)` | Access control, read the LDS, Passive Authentication |
| `static EmrtdDocument Parse(IReadOnlyDictionary<string, byte[]> files, string accessControl = "none (offline)", CscaStore? trustStore = null)` | Parse files already read (keys `COM`, `SOD`, `DG1`..`DG16`) |
| `static Dictionary<string, byte[]> LoadDump(string folder)` | Load a dump folder; files recognised by LDS tag |

### `ReadOptions`

| Property | Default | Description |
|---|---|---|
| `UsePace` | `true` | Try PACE when EF.CardAccess offers a supported variant, else BAC |
| `ReadFace` | `true` | Read DG2 |
| `TrustStore` | `null` | `CscaStore` for the trust-chain check |

### `EmrtdDocument`

`AccessControl`, `LdsVersion`, `DataGroupsPresent`, `Mrz` (`string[]`), `Face` (`FaceImage?`),
`PersonalDetails` (DG11), `DocumentDetails` (DG12), `PassiveAuthentication` (`PassiveAuthenticationResult?`),
`RawFiles`. See [[Reading a Document]].

### `FaceImage`

`record FaceImage(byte[] Data, string MimeType, string FileExtension)`: `image/jpeg` `.jpg`,
`image/jp2` `.jp2` or `image/j2k` `.j2k`.

### `MrzKey`

| Member | Description |
|---|---|
| `MrzKey(string documentNumber, string dateOfBirth, string dateOfExpiry)` | Dates `YYMMDD`; validates the characters |
| `static MrzKey FromMrz(string mrz)` | TD1 (3×30), TD2 (2×36), TD3 (2×44); lines split on newline or `\|` |
| `DocumentNumber`, `DateOfBirth`, `DateOfExpiry` | The fields |
| `MrzInformation` | Fields with check digits, the input to key derivation |
| `byte[] Hash()` | SHA-1 of `MrzInformation` |
| `static char CheckDigit(string data)` | ICAO 7-3-1 check digit |

### `PcscTransport : ICardTransport`

| Member | Description |
|---|---|
| `static string[] ListReaders()` | PC/SC reader names |
| `static PcscTransport WaitForCard(string? readerName, TimeSpan timeout, Action<string>? log = null)` | Wait for a card; `readerName` is a substring, `null` = any reader |
| `ReaderName`, `Atr` | Connected reader and the card's ATR |
| `Transmit`, `Reset`, `Dispose` | See `ICardTransport` |

### `ICardTransport : IDisposable`

`byte[] Transmit(byte[] apdu)` (response data + SW1 SW2) and `void Reset()`. Implement it for other NFC
stacks or simulators.

## Passive Authentication

### `CscaStore`

`static CscaStore Load(string path)` (file or folder: `.cer` `.crt` `.der` `.pem` `.ml`),
`void Add(X509Certificate)`, `void AddMasterList(byte[])`, `IReadOnlyList<X509Certificate> Certificates`,
`bool IsIssuedByTrustedCsca(X509Certificate dsc, out string? reason)`.

### `PassiveAuthentication`

`static PassiveAuthenticationResult Verify(byte[] sod, IReadOnlyDictionary<int, byte[]> dataGroups, CscaStore? trustStore)`
(keys are data group numbers).

### `PassiveAuthenticationResult`

`SignatureValid`, `ChainsToTrustedCsca`, `HashAlgorithm`, `DataGroups` (`DataGroupHash(int DataGroup, bool? Matches)`),
`DocumentSigner`, `DocumentSignerIssuer`, `DocumentSignerNotAfter`, `Errors`, `IsValid`. See [[Passive Authentication]].

## LDS parsing: `Lds`

| Member | Description |
|---|---|
| `CardAccess`, `Com`, `Sod` | File identifiers `011C`, `011E`, `011D` |
| `static ushort DataGroupFileId(int dataGroup)` | `0101` + n − 1 |
| `static string? IdentifyFile(byte[] file)` | `"COM"`, `"SOD"`, `"DG1"`..`"DG16"` from the outer tag |
| `static (string LdsVersion, IReadOnlyList<int> DataGroups) ParseCom(byte[] com)` | EF.COM |
| `static string[] ParseDg1(byte[] dg1)` | MRZ lines |
| `static FaceImage? ParseDg2(byte[] dg2)` | First face image |
| `static IReadOnlyDictionary<string, string> ParseDetails(byte[] dg)` | DG11 / DG12 name/value pairs |
| `static (string Primary, string Secondary) SplitName(string name)` | Name parts for display |
| `static (string Primary, string Secondary) SplitNameRaw(string name)` | Name parts as stored |

DG11 / DG12 keys: Full name, Primary identifier, Secondary identifier, Other name, Personal number,
Full date of birth, Place of birth, Address, Telephone, Profession, Title, Personal summary, Proof of citizenship,
Other travel document numbers, Custody information, Issuing authority, Date of issue, Endorsements / observations,
Tax / exit requirements, Image of front, Image of rear, Personalization date/time,
Personalization system serial number. Unknown tags appear as `Tag XXXX`; images as `<n bytes of image data>`.

## Low level

For custom flows (reading one file, a different access-control order, research). Not needed for normal reads.

| Type | Description |
|---|---|
| `EmrtdSession` | Chip connection: `Send`, `SelectApplet`, `SelectFile`, `ReadFile`, `ReadFileBySfi`, `TryReadFile`, `StartSecureMessaging`, `StopSecureMessaging`, `IsSecure`, `MaxReadSize` (default `0xDF`) |
| `Pace` | `Authenticate(session, key, paceInfo)` → `SecureMessaging`; `CurveName(parameterId)` |
| `PaceInfo` | Parsed EF.CardAccess entry: `Oid`, `Version`, `ParameterId`, `Mapping`, `Cipher`, `IsSupported`; `ParseCardAccess(byte[])` |
| `Bac` | `Authenticate(session, key)` → `SecureMessaging` (select the applet first) |
| `SecureMessaging` | `Wrap(CommandApdu)`, `Unwrap(byte[])`, `Cipher` |
| `CommandApdu`, `ResponseApdu` | ISO 7816-4 APDUs; `ResponseApdu.EnsureSuccess`, `IsSuccess`, `SW` |
| `CardException` | Thrown on an error status word; `SW` property |
| `StatusWords` | Common status words and `Describe(ushort)` |
| `Tlv` | BER-TLV parse / encode / find |
| `Crypto`, `SmCipher` | ICAO KDF, 3DES / AES, retail MAC / CMAC, padding |

Example: read only DG1 over BAC.

```csharp
using var transport = PcscTransport.WaitForCard(null, TimeSpan.FromSeconds(30));
var session = new EmrtdSession(transport);
session.SelectApplet();
session.StartSecureMessaging(Bac.Authenticate(session, key));
string[] mrz = Lds.ParseDg1(session.ReadFile(Lds.DataGroupFileId(1)));
```
