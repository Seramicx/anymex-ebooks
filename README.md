# anymex-ebooks

Legado-format ebook sources for AnymeX. Import by URL:

```
https://raw.githubusercontent.com/Seramicx/anymex-ebooks/main/bookSource.json
```

Sources:

- **ReadFrom** (readfrom.net) - modern published ebooks, the living GrayCity platform. Each book is split into ~700-word pages, listed as Chapter 1..N in true reading order. AnymeX flips Legado chapter lists, so by default the last page sits on top and reading runs backwards. To read from the beginning: pick **All** in the chapter ranges, tap **Order** and choose **Descending** so Chapter 1 sits on top, then tap it — swiping advances 1 to N. Chapter 1 opens on the story text with the cover, contents list, title page and copyright stripped. Search returns up to ~100 results per query in one page.
- **ReadOnlineFreeBook** (readonlinefreebook.com) - classics and published books, split into page chunks (a few chapters each) and listed as Page 1..N. Same flip: pick All in the ranges and Order Descending to read page 1 first. Search matches titles by keyword.
- **Project Gutenberg** (readonlinefreebook.com mirror) - public-domain classics, read per chapter. gutenberg.org serves every ebook as one HTML file, which AnymeX cannot split into chapter pages, so this source reads the Gutenberg corpus from a mirror that splits each book into page chunks of a few chapters (Pride and Prejudice = 46 pages). Each page opens on the story text. Same flip: pick All in the ranges and Order Descending to read page 1 first. Search matches titles by keyword; try a distinctive word or an author.

Downloads in AnymeX save each chapter as an HTML file; there's no EPUB export.