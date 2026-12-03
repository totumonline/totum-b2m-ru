# B2MUSER.md — B2M for the staff of the store

B2M is an online store platform on Totum. The staff of the store (managers, content managers, operators of orders) work in the tables of B2M;
an agent works in the same tables over MCP with the rights of its user, like web (see [AGENTS.md](AGENTS.md) "Working with MCP").

## Instructions of B2M — read them whole, with GET
The instructions of B2M for the staff are markdown pages on the server (repo `b2mdocs/`, index [b2mdocs/B2MDOCS.md](b2mdocs/B2MDOCS.md)):
- index: `https://<host>/b2mdocs/B2MDOCS.md` — the list of the topics (pages) and the tables of every topic;
- pages: `https://<host>/b2mdocs/user/<page>.md` (in Russian).

**Before working with a table of the store read the index and the page of its topic whole with GET** (curl / fetch) — the pages are not big,
and the meaning of a field often depends on the other fields of the page (what is filled in the list and what in the card, what is calculated, what it changes on the storefront).
```bash
curl -s https://<host>/b2mdocs/B2MDOCS.md
curl -s https://<host>/b2mdocs/user/products.md
```
The instructions of B2M are **not in MCP**: `search_docs` / `read_docs` find only the documentation of Totum (`docs/`), not these pages.

Links `[text][N]` in the pages — the line `[N]: /<section>/<page>#anchor` of `https://<host>/b2mdocs/b2mlinks.md`
(e.g. `[4]: /user/products#products-active` → `https://<host>/b2mdocs/user/products.md`, the heading with `<a name="products-active">`).
The section «Поля таблиц» at the end of a page gives the `name` of the fields for the MCP tools, the section «Префильтры» before it — the `name` and the values of the prefilters (`filters` of the MCP tools; common rules — `user/prefilters`).

## Topics
| topic | page | tables |
|---|---|---|
| Products and services | `user/products` | `b2m___items` «Товары», `b2m___item` «Товар» |
| Product images and videos | `user/product-images` | `b2m___product_images` «Картинки товаров» |
| Product documents (files of the product page) | `user/product-documents` | `b2m___product_documents` «Документы товаров» |
| Packaging: places, dimensions, weight, fragile | `user/shipping-dimensions` | `b2m___shipping_dimensions` «Размеры упаковки» |
| Product features and catalog filters | `user/product-features` | `b2m___product_features`, `b2m___features`, `b2m___features_group`, `b2m___features_uniq_values` |
| Product options, wild options, SKU show | `user/product-options` | `b2m___product_options`, `b2m___options`, `b2m___options_group`, `b2m___option_values` |
| SKU: creating from options, prices, level and quantity prices, points, stock and its tracking | `user/sku` | `b2m___sku` «SKU / Цены» |
| HTML fields: allowed tags, headings by place, line breaks and indents (always format the HTML you write) | `user/html-formatting` | HTML fields of products, pages, brands, catalog, collections, banners, galleries |

Before writing HTML into any field read `user/html-formatting`: only the allowed tags, the headings of the place, line breaks and indents like `extTidy`.

The full list with what is inside — [b2mdocs/B2MDOCS.md](b2mdocs/B2MDOCS.md) "Pages of `user/`".
