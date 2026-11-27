# B2MDOCS.md — documentation of B2M

Markdown documentation of the B2M platform (an online store on Totum): how the tables of the store are worked with — what every field means,
where it is filled, what it changes on the storefront. The texts are written for people (from the comments of the authors on every table) — agents read them as they are.

- Repo: `b2mdocs/`. Server: `https://<host>/b2mdocs/B2MDOCS.md`, pages — `https://<host>/b2mdocs/<section>/<page>.md`
  (e.g. `https://<host>/b2mdocs/user/products.md`; the folder `b2mdocs/` is published as `/b2mdocs/` by the relative symlink `http/b2mdocs` of the repo).
- **Not in MCP**: `search_docs` / `read_docs` read only the documentation of Totum (`docs/`) — they do not find these pages.
  Read the B2M instructions with GET (curl / fetch) and **read them whole**: the pages are not big, the meaning of a field often depends on the other fields of the page.
  ```bash
  curl -s https://<host>/b2mdocs/B2MDOCS.md
  curl -s https://<host>/b2mdocs/user/products.md
  ```
- Language of the pages: Russian. This file is in English.
- The documentation of Totum itself (syntax, functions, fields, tables, interface) — [docs/DOCS.md](../docs/DOCS.md), over MCP `search_docs` / `read_docs`.

## Structure
| path | content |
|---|---|
| `user/` | user documentation: the tables of the store for the staff (the topics — "Pages of `user/`") |
| `b2mlinks.md` | numbered links of the texts of B2M (its own list, not `docs/links.md`) |

## Pages of `user/`
One page — one topic (a table or a group of tables that are worked with together).

| page | title | tables | what is inside · anchors |
|---|---|---|---|
| `products` | Товары | `b2m___items` «Товары» (cycles: a product is a cycle), `b2m___item` «Товар» (the card in the cycle of the product) | what is a product (also services: separate lines of the bill and documents); the columns of «Товары»: active / not active (hidden on the storefront, available inside the system), URL and full path (setting `Тип формирования путей товаров`: by category `/catalog/…/<url>` — default, flat `/p/<url>`), product type (the table of unique types, system filter of the catalog), base SKU, markers, brand, main and additional categories (path, breadcrumbs), score and reviews, elements, «may be interesting», collection, prices and stock calculated from SKU, sitemap, redirects (PHP file of redirects); the card «Товар»: main data, synonyms for search, descriptions (short, full, schema.org), SEO (H1, title, teaser, description), Open Graph and CDN, display of images (two modes of the desktop, size, show all images, grid 2/3/2, wide first image, gap, limit), usage in elements of the site; the table of `name` of the fields · `products-…` |
| `html-formatting` | Рекомендуемое форматирование HTML-полей | the HTML fields of `b2m___item`, `b2m___product_tabs`, `b2m___pages`, `b2m___brands`, `b2m___catalog`, `b2m___collection_gallery`, `b2m___banner`, `b2m___gallery` | allowed tags (`h2`–`h4`, `p`, `b`, `strong`, `a`, `ul`, `ol`, `li`, `table`; no `h1`); levels of headings by place: pages (product page, texts of pages, brand pages, SEO text of the catalog) and elements (short description of a product, collection, brand on the product page, banners, galleries, catalog); line breaks and indents like `extTidy` (button `Проверить форматирование HTML` of the panel) — agents always write HTML so; the table of `name` of the fields · `html-…` |

New pages must be added to this table.

## How to read
- First this file, then the pages of the topic of the task — whole (GET).
- Numbered links `[text][N]`: the line `[N]: /<section>/<page>#anchor` of `b2mlinks.md` → page `b2mdocs/<section>/<page>.md`, anchor `<a name="anchor">`
  (`[Активен][4]` → `[4]: /user/products#products-active` → `b2mdocs/user/products.md`, `name="products-active"`).
- The names of tables and fields for MCP: the section «Поля таблиц» at the end of a page (`<page>-fields`), the names of tables — in the page table above.

## Editing
- Pages are in Russian, the format is that of `docs/ru/totum/`: the first line `# Title`, headings `## <a name="…"></a>Title` / `### <a name="…"></a>Title`,
  one anchor per heading, unique in the page, with the prefix of the page (`products-…`); lists `+ …` separated by empty lines; notes `> …`.
- A link — only through `b2mlinks.md`: a new number for a new target (`[N]: /<section>/<page>#anchor`), do not reuse the numbers of removed links.
  `b2mlinks.md` must end with a new line — check `tail -c1 b2mlinks.md` before appending.
- Topics that have no page yet are named in the text without a link («… — отдельная тема»); when the page is written, the text gets the link.
- After changes check the links (from `b2mdocs/`; no output — everything is fine): every `[N]` of the texts (not in code) is defined, every target page / anchor exists, no duplicate anchors.
  ```bash
  python3 -c '
  import re,glob
  L={m[0]:m[1] for m in re.findall(r"^\[(\d+)\]:\s*(\S+)",open("b2mlinks.md").read(),re.M)}
  A={}
  for f in glob.glob("*/*.md"):
      s=open(f).read(); n=re.findall(r"<a\s+name=\"([^\"]+)\"",s); A[f[:-3]]=set(n)
      [print("duplicate anchor",f,x) for x in set(n) if n.count(x)>1]
      T=re.sub(r"`[^`\n]*`","",re.sub(r"^\s*(```|~~~).*?^\s*\1","",s,flags=re.S|re.M))
      [print("undefined link",f,x) for x in set(re.findall(r"\]\[(\d+)\]",T)) if x not in L]
  for k,t in L.items():
      p,_,a=t.lstrip("/").partition("#")
      if not t.startswith("http") and (p not in A or a and a not in A[p]): print("broken",k,t)'
  ```
