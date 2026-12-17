# The Berg Collection card catalog in TEI

A machine-readable transcription of the *Dictionary Catalog of the Henry W. and Albert A. Berg Collection of English and American Literature* (The New York Public Library; Boston: G. K. Hall, 1969, five volumes, and the First Supplement, 1975), encoded in [TEI P5](https://tei-c.org/guidelines/p5/) XML.

The printed catalog is a set of photographs of the library's cards, 21 to a page. Here each of its **99,502 cards** is transcribed line by line, with the names, titles, dates, places, imprints, former owners and cross-references on it tagged.

This is an independent project, not a publication of the New York Public Library. The transcription was made by machine and **has not been checked card by card**. Please look at the scan before you cite a card.

## Files

| File | Contents | Cards |
| --- | --- | ---: |
| `tei/1969-v1.xml` | Main catalog, A–D | 18,651 |
| `tei/1969-v2.xml` | Main catalog, E–Lavery | 17,049 |
| `tei/1969-v3.xml` | Main catalog, Law–Somerville | 18,229 |
| `tei/1969-v4.xml` | Main catalog, Son–Z; Appendix I, Correspondents, A–G | 16,096 |
| `tei/1969-v5.xml` | Appendix I, Correspondents, H–Z; Appendix II, Provenance | 13,847 |
| `tei/1975-supp1.xml` | First Supplement: catalog, correspondents, provenance | 15,630 |
| `tei/berg-corpus-index.xml` | Names for all six volumes: 28,727 people, 4,304 organizations, 4,774 places | |

A single file with all six volumes is under [Releases](https://github.com/pseudodoxology/berg-catalog-tei/releases); it is too large for the repository itself. The volume files are 64–78 MB each, so GitHub will not preview them: download them or clone the repository.

Card images are not included. The scans can be read at [HathiTrust](https://catalog.hathitrust.org/Record/102778714). The `<graphic>` elements name image files that are not supplied here.

## How a card is encoded

Each card is a `<div type="card">` with two parts:

- `<div type="transcription">`: what is typed on the card, keeping its line breaks and spacing.
- `<listBibl type="description">`: the same information arranged as a bibliographic record, `<biblStruct>` for printed books and `<msDesc>` for manuscripts and letters.

A card's `xml:id` gives its place in the printed catalog: `berg-1969-v4-p0261-r4c2` is volume 4, page 261 of the scan, fifth row, third column (rows and columns count from 0). Cards that continue one another are joined by `@prev` and `@next`. Doubtful readings are marked `<unclear>` and unreadable ones `<gap>`.

The holdings letters are the catalog's own: `B.`, `H.` and `Y.` for the original Berg, Howe and Young collections.

## How it was made

1. The scans were straightened and cut into single cards.
2. Two AI vision models, Claude Opus 5.5 and Gemini 4 Neon, each read every card without seeing the other's reading. Claude's reading supplied the tagged text.
3. Where the two differed in substance, Claude read an enlarged image of the card again (27,281 cards).
4. The readings were assembled into TEI by program, and the names gathered into lists.
5. The files were validated against the TEI `tei_all` RELAX NG schema.

Every card carries its status in `@ana`: the readers agreed (`#qa-auto-certified`, 65,839 cards), differed only slightly (`#qa-auto-merged`, 6,382), were settled by the second reading (`#qa-pass2-adjudicated`, 22,015), or still need a person to look (`#qa-needs-human-review`, 5,266). "Certified" here means only that the machines agreed.

## Known problems

A review of the files on 3 December 2026 compared 20 random cards with their scans and found all 20 transcribed correctly. It also found these faults, which are still in the files:

- **Clipped cards.** About 1,000 cards, mostly in volumes 1 and 2, seem to have lost the first letters of their lines when the page was cut up. Both readers saw the same clipped image, so some of these are marked certified.
- **Names linked to the wrong person.** Surnames standing alone were linked by the name only: some cards with "Conrad" point to Earl Conrad and not Joseph Conrad. Some people, Lady Gregory among them, have several entries. Use the links to find cards, not as evidence of who is meant.
- **Shelf locations tagged as names.** Marks such as "m.b." (manuscript box) and bracketed names such as "(Gregory)" in the top corner say where an item is shelved. They are tagged as tracings.
- **More flags than needed.** In about half of the cards flagged for a person, the two readers had read the same words.

Corrections are welcome as issues; please give the card's `xml:id`.

## Rights

HathiTrust lists all six scanned volumes as [CC0](https://creativecommons.org/publicdomain/zero/1.0/), and these files are released under CC0 as well.

## See also

[bergcatalog](https://github.com/pseudodoxology/bergcatalog): an earlier set of tools for the same catalog, with a correction page and a few sample cards. These files were not made with it.
