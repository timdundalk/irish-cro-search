# Irish CRO Company Search

A single-file website to look up Irish companies in the **Companies Registration Office (CRO)** register:

- **Name → CRO number** — type a company name, pick from live autocomplete results.
- **CRO number → company** — type a number and it resolves the matching company.
- One smart search box auto-detects which you mean (all digits = number lookup, otherwise name).

## How it works

Everything is in **`index.html`** — no build step, no backend, no API key.

It queries the official **[CRO Open Data Portal](https://opendata.cro.ie/dataset/companies)** (a CKAN
data service) live, using **JSONP** (`&callback=`). JSONP loads via a `<script>` tag, which sidesteps
the portal's restrictive CORS policy that would otherwise block a browser from calling it directly —
so it works as a plain static file with no proxy.

- Name search: indexed full-text prefix query — `q={"company_name":"<TOKENS>:*"}&plain=false`
- Number search: exact filter — `filters={"company_num":<n>}`
- Endpoint: `https://opendata.cro.ie/api/3/action/datastore_search`
- Dataset resource id: `3fef41bc-b8f4-4b10-8434-ce51c29b1bba`

## Running it

Just open `index.html` in a browser, or host the file anywhere static (GitHub Pages, Netlify,
Cloudflare Pages, S3, etc.). For local testing:

```bash
python3 -m http.server 8099
# then visit http://localhost:8099/
```

## Data, licence & commercial use

Company data is from the **CRO Open Data Portal** and is licensed under
**[Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)**,
which **permits commercial use** provided you give attribution. The required attribution to the CRO
is shown in the page footer — keep it if you reuse or deploy this.

The register is updated daily. This is an unofficial tool; for legal/official purposes verify on the
[CRO register](https://core.cro.ie/).
