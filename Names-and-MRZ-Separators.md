# Names and MRZ Separators

Names on the chip use MRZ notation, in DG1 (the MRZ) and in the DG11 full name (tag `5F0E`), even when the
name is in a non-Latin script:

| Separator | Meaning |
|---|---|
| `<<` | Between the **primary identifier** (surname) and the **secondary identifier** (given names) |
| `<` | Between words within one part |

For example, the ICAO specimen name ANNA MARIA ERIKSSON is stored as `ERIKSSON<<ANNA<MARIA`, and the sample
dumps' Arabic DG11 full name as `إريكسون<<آنا<ماريا`.

## In `PersonalDetails`

`document.PersonalDetails` keeps the full name exactly as stored and adds the two parts with spaces:

| Key | Value |
|---|---|
| `Full name` | `إريكسون<<آنا<ماريا` (as stored on the chip) |
| `Primary identifier` | `إريكسون` |
| `Secondary identifier` | `آنا ماريا` |

Other DG11 / DG12 fields (place of birth, address, ...) also use `<` between components on the chip; in
`PersonalDetails` and `DocumentDetails` they are returned with `<` replaced by a space.

## Splitting a name yourself

```csharp
Lds.SplitNameRaw("ERIKSSON<<ANNA<MARIA");   // ("ERIKSSON", "ANNA<MARIA")  parts as stored
Lds.SplitName("ERIKSSON<<ANNA<MARIA");      // ("ERIKSSON", "ANNA MARIA")  parts for display
```

Both split at the first `<<`. A name without `<<` is all primary identifier (secondary = `""`).
`SplitName` also drops filler: `"ERIKSSON<<ANNA<MARIA<<<<<<"` from a DG1 MRZ line gives `("ERIKSSON", "ANNA MARIA")`.

For a display string of the whole name, replace each `<` or `<<` with one space:

```csharp
string printout = string.Join(' ', fullName.Split('<', StringSplitOptions.RemoveEmptyEntries));
// "إريكسون آنا ماريا"
```

## `<` that looks like `>`

The chip only ever stores `<` (`0x3C`). In right-to-left text (Arabic, Hebrew, ...), `<` is a mirrored
character under the Unicode bidirectional algorithm, so terminals and UI controls may draw it as `>`.
The data is unchanged; compare bytes or code points, not what is on screen.

## Console output

The repository's `EmrtdReader` prints each name both ways:

```
Personal details (DG11):
  Full name
    on chip               : إريكسون<<آنا<ماريا
    printout              : إريكسون آنا ماريا
  Primary identifier
    on chip               : إريكسون
    printout              : إريكسون
  Secondary identifier
    on chip               : آنا<ماريا
    printout              : آنا ماريا
  Full date of birth      : 19740812
```
