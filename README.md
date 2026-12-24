# ثروة فكرية — archive source

Static site: one page per scientist, generated from structured records.
Live: https://s-ahmedahmed36-ai.github.io/scientists/

## Layout

```
index.html            the archive (generated)
<slug>.html           one page per record (generated)
scientists.json       all records in one bundle (generated)
fonts.css, *.woff2    IBM Plex Sans Arabic, self-hosted
*.jpg                 public-domain plates used by records
_src/build.py         the generator
_src/style.css        the design system, inlined into every page
_src/app.js           archive search / filters / views, inlined into index.html
_src/migrate.py       one-off: pulls a legacy hand-written page into a record
_src/records/*.json   the records — this is the source of truth
```

## Adding a scientist

1. Create `_src/records/<slug>.json` (copy `al-khwarizmi.json` as the shape).
2. Fill the fields below. `slug` becomes the page name: `alkhwarizmi.html`.
3. Run `python3 _src/build.py`. It writes the page, rebuilds `index.html`
   (search, filters, counts, timeline) and `scientists.json`.
4. Upload the changed files.

## Record shape

```jsonc
{
  "slug": "alkhwarizmi",           // page name, latin, unique
  "n": 1,                          // archive order number
  "name_ar": "الخوارزمي",           // headline
  "name_full_ar": "محمد بن موسى الخوارزمي",
  "name_en": "al-Khwārizmī",       // used in titles and the index
  "name_en_full": "Muḥammad ibn Mūsā al-Khwārizmī",
  "epithet": "أبو الجبر",           // optional, shown next to the name
  "born": {"y": 780, "approx": true, "label": "نحو ٧٨٠"},
  "died": {"y": 850, "approx": true, "label": "نحو ٨٥٠"},
  "era": {"id": "abbasid", "label": "العصر العباسي"},
  "century": "القرن الثالث الهجري",   // timeline grouping label
  "fields": ["الرياضيات", "الفلك"],   // filter + index tags
  "countries": ["خوارزم", "العراق"],  // filter
  "places": {"birth": "...", "death": "...", "work": ["..."]},
  "education": ["بيت الحكمة في بغداد"],
  "patrons": ["المأمون، الخليفة العباسي (٨١٣–٨٣٣)"],
  "subfields": ["الجبر", "الحساب", "الفلك الرياضي"],
  "contribution": "the one line the record is remembered for",
  "images": [{"file": "baghdad-map.jpg", "caption": "...",
              "licence": "ملكية عامة", "source": "Wikimedia Commons"}],
  "dek": "one line for the index and the page head",
  "lead": "opening paragraph, HTML allowed",
  "quick": [{"k": "من هو", "v": "..."}],          // optional fact box
  "sections": [{"id": "s1", "n": "٠١", "title": "...", "html": "..."}],
  "works": [{"title": "...", "date": "...", "what": "...",
             "state": "باقٍ", "state_id": "keep"}],   // keep | lost | part
  "timeline": [{"y": "٧٥١", "e": "..."}],
  "unknowns": ["..."],                              // the honesty box
  "sources": [{"name": "...", "desc": "...", "url": "https://..."}],
  "source_note": "caveats about translation and contested reports",
  "updated": "2026-12-24"
}
```

`y` (birth year) and `century` are what the timeline view and the sort use,
so a record without them will still render but will sort oddly.

Every image carries its licence and its source in `images`, so the page can
state the rights next to the picture and the archive can be audited later.

`unknowns` is not optional in practice: it is what separates a reference
entry from a fan page. If nothing is contested, say so in one line.

## Rules the records follow

- No invented quotations and no invented dates. Approximate dates are marked.
- Contested claims go in `unknowns`, and the text says which side says what.
- Every record carries its own sources; a claim without one does not ship.
