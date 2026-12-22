# Compatibility report — lead — Dolibarr 25

- **Version:** 2.8.2 → 2.8.3
- **Branch:** `FIX/COMPATV25`, based on `2.8`
- **Date:** 2026-12-22

## Checklist

Numbers are the ids of the Doliboard compliance checklist.

| # | Breaking change | Status | Evidence / fix |
|---|---|---|---|
| 145 | Webportal hooks renamed | N/A | No webportal hook |
| 147 | TakePOS hook renamed | N/A | `completeAjaxReturnArray` not used |
| 148 | Trigger `BILL_SUPPLIER_CANCELED` renamed | N/A | Not used |
| 149 | `getRights()` / `hasUserWritePermissionOnField()` renamed | N/A | Not used on business objects |
| 150 | `img_object()` no longer adds `object_` | **Fixed** | `img_object('', 'lead@lead')` would show `img/lead.png` (48 px): the global search now asks for `object_lead@lead`, the 16 px picture, on every version. The export pages take it from Dolibarr 25. `img/module.svg` added for the descriptor |
| 151 | `^` picto prefix removed | N/A | Not used |
| 152 | MathPHP removed | N/A | Not used |
| 153 | Smartphone menu manager removed | N/A | Not used |
| 154 | Creation date columns renamed | N/A | No query on the renamed tables |
| 157 | Lists: draggable columns | **Fixed** | `lead/list.php`: the columns can be moved by drag and drop from Dolibarr 25. The filters, titles and lines loop on `$arrayfields` and the amounts total follows its column. The actual amount stays next to the expected one. Before Dolibarr 25 the order and the menu stay as they were |
| 158 | MCP tools (AI assistant) | N/A | No REST API, no blocking business rule in a card hook |
| 159 | Core `note.php` pages removed | N/A | `lead/note.php` is a page of the module |
| 160 | Core `*_extrafields.php` pages unified | N/A | `admin/lead_extrafields.php` is a page of the module |
| 161 | `savekanbanfield.php` removed | N/A | Not used |
| 162 | Contracts API `subprice_excl_tax` | N/A | Not used |
| 164 | `#id-right` is the scroll area | N/A | No sticky element, no scroll listener |
| 165 | MCP: no data about natural persons | N/A | No MCP tool declared |
| 166 | PHP 8.5 | **Fixed** | `class/techatm.class.php` regenerated from the team skeleton, `strftime()` replaced by `dol_print_date()`, implicit nullable parameter of `getNextNumRef()` made explicit, unused `special` removed, `dictionnaries` renamed `dictionaries`, `menus` renamed `menu` |
| Extra | `$dolibarr_allow_download_external_modules` renamed | N/A | Not used |
| Extra | CSRF token | N/A | Every form and every action link carries a token |
| Extra | `Societe::$code_compta` | N/A | Not used |

## Checks

| Check | Result |
|---|---|
| `php -l` with PHP 8.5 | 0 error, 0 deprecation |
| PHPCompatibility 7.1-8.5 | 0 finding on the changed code. `lib/php-markdown` is not PHP 8 ready, but nothing loads it |
| Lists rendered on Dolibarr 25 with PHP 8.5, default then reversed column order | Filters, titles, lines and totals follow the same order, 0 alert |
| Same lists rendered on Dolibarr 24, before and after | Same display |
| Classes loaded on Dolibarr 25.0.0-beta with PHP 8.5 | 0 alert |

## Notes

- `phpmin` raised from 7.0 to 7.1: the regenerated `TechATM` class uses nullable types.
- `admin/about.php` renamed `admin/lead_about.php`, the name the team gates expect.
- No test suite. Pages were rendered without a browser: the mouse drag itself was not tried.
