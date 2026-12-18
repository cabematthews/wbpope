# Editorial conventions

## Markup
| Feature | Markup |
| --- | --- |
| Pope's headings | `#` part, `##` chapter or main section, `###` sub-section, `####` minor head |
| Large-type summary statement | `::: thesis` ... `:::` |
| Pope's smallest run-in heads (when a fifth heading level is already in use) | `[Wonderful Works of God]{.minor-head}` |
| Margin topic note | `[Spirituality.]{.side}` at the point where it stands |
| Margin scripture reference | `[John iv. 24.]{.ref}` after the words it stands beside |
| Small capitals | `[God is Spirit]{.sc}` |
| Italic (scripture quotations, emphasis) | `*...*` as printed |
| Greek / Hebrew | `[...]{lang=grc}` / `[...]{lang=he}` |
| Original page break | `[]{.pb n="288"}` at the first word of the page |
| Paragraph label (for 1875 comparison) | `[]{#label}` at the start of the paragraph, or at the word where a passage matching 1875 begins; the same label in both editions ; two labels together (`[]{#a}[]{#b}`) mark two 1875 paragraphs joined in the second edition; a second-edition paragraph with no 1875 match still gets its own label (from its margin note) |
| Editorial note | footnote beginning `Ed.:` |
| Translation | footnote beginning `Tr.:` |
| New York 1881 difference | footnote beginning `NY:` |

## Rules (decided with Rev. Matthews, Dec. 2026)
1. Keep Pope's spelling, capitals, punctuation and his form of scripture references ("2 Chron. vi. 18.").
2. Rejoin words broken at line ends; keep Pope's own hyphens.
3. Fix OCR misreadings silently. Every change to what the printer set is footnoted.
4. Every editorial judgment call is footnoted where it is made, with the evidence.
5. Every difference between London and New York is footnoted. Where New York corrects a slip, its reading goes in the text and the London reading in the note.
6. Greek, Hebrew and Latin are translated in `Tr.` footnotes.
7. Keep all margin notes and the original page numbers.
8. Sharpest scan is the final check; doubts are footnoted.
9. A full stop missing at the end of a side-note (where the printer dropped it) is supplied without a note.
10. Running heads, printer's signatures and the volume contents pages are not reproduced (contents are regenerated).
11. Where the editor is sure the text is wrong (for example a scripture reference that does not match the verse quoted), it is corrected in the text even if both printings agree, and the original reading is given in the note. Where there is doubt, the text is left as printed and the doubt noted.

## How New York is collated
Every page of New York is compared word for word with London by machine (OCR text of both scans), and every word that differs is checked against the page images. Differences in punctuation alone, or a stop missing through worn type, are hard to catch this way: where one is noticed on the images it is footnoted, but the collation does not claim to be complete for punctuation. The OCR reads the margins poorly, so margin references are compared by machine only roughly; any margin reference that looks wrong in London is checked on the New York page image.

## Work in progress
While a chapter is being transcribed, its footnotes are collected in a `.notes` file beside it and moved to the end of the chapter when the chapter is finished.
