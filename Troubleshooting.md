# Troubleshooting

## No reader / no card

| Symptom | Fix |
|---|---|
| `No PC/SC readers found` | Windows: check that NFC is turned on in Settings and that the reader appears under *Smart card readers* in Device Manager. Linux: start `pcscd`. Check `PcscTransport.ListReaders()`. |
| `No PC/SC reader matching '...'` | `readerName` is a case-insensitive substring of the reader name; the message lists the available names |
| `TimeoutException: No document presented` | Place the document flat and still. ID cards: the antenna covers the whole card. Passports: try the data page and the cover |
| Read stops half way (transmission error) | The document moved or the field is weak. Keep it still; use `ReadFace = false` to test with a shorter read |

## MRZ OCR (`MrzReader`)

| Symptom | Cause / fix |
|---|---|
| Exit code `3`, `Personal number` or `Composite` FAILED, the other checks OK | Usually glare or a smudge over one character. The MRZ still opens the chip; see [[Reading the MRZ]] |
| `Document number` or a date FAILED | The key would be wrong: retake the photo flat, sharp and without glare, or type the fields |
| Slow (several seconds) | Use the published executable, not `dotnet run`; check `--debug` for the `OCR total`; install the OCR-B model |
| `Image too small to scale!!` / `Line cannot be recognized!!` on stderr | Tesseract warnings about tiny specks in the image; harmless |

## Access control fails

| Status word / message | Cause |
|---|---|
| `6300` authentication failed (BAC) | Wrong MRZ key. Check the document number for O/0, I/1, S/5, B/8 mix-ups and that the MRZ check digits pass |
| `PACE failed (...); falling back to BAC` in the log | PACE was rejected or is not supported; BAC is tried next. If BAC then fails with `6300`, the key is wrong |
| `6983` authentication method blocked | The chip refuses further attempts, usually after repeated wrong keys. Check the MRZ before retrying |
| `6982` security status not satisfied | Reading a file that needs more access (e.g. DG3 / DG4 need EAC) |

A TD1 document number longer than 9 characters continues in the optional data of line 1; `MrzKey.FromMrz`
handles this; with `new MrzKey(...)`, pass the full document number.

## Passive Authentication

| `Errors` entry | Meaning |
|---|---|
| `No CSCA in the trust store matches the DSC issuer '...'` | Add the issuing country's CSCA (or a master list that includes it) |
| `The DSC signature does not verify with any CSCA whose name matches its issuer` | Wrong CSCA generation: add the newer / older certificate |
| `SOD signature is invalid.` | The SOD was altered or is corrupt: do not trust the document |
| `DG<n>: MISMATCH` in `DataGroups` | The data group does not match its signed hash: do not trust the document |
| `DG<n> was read but is not covered by the SOD.` | An unexpected data group; treat as suspicious |

`ChainsToTrustedCsca` is `null` (and `IsValid` false) when no `TrustStore` was given.

## Names look wrong

Names keep the MRZ `<` separators, and in right-to-left scripts a `<` may be drawn as `>`.
See [[Names and MRZ Separators]].

## Debugging

- Pass `log: Console.WriteLine` to `PcscTransport.WaitForCard` and `DocumentReader` to see each step.
- Save `document.RawFiles` and parse them later with `DocumentReader.Parse` (see [[Offline Chip Dumps]]).
- `StatusWords.Describe(sw)` turns a status word into text.
- When reporting an issue, include the log and the reader model, never a real chip dump (it holds personal data).
