# NilePantry Orders

Sprint 1 · Networks & Web

**[Open the live order page](https://krrish-dev.github.io/nilepantry-orders/web/order-status/)** · [Eight-page report](docs/landscape_report.pdf) · [Network diagram](network/landscape-diagram.png)

The static page shows order NP-MAA-29874. The help form demonstrates native input validation and does not send messages.

## Repository map

| Directory | Contents |
| --- | --- |
| [web/order-status](web/order-status/) | Static order tracking page and its stylesheet |
| [network](network/) | Network diagram showing the path from the customer to the services |
| [network/curl](network/curl/) | DNS lookup, timing measurements and HTTP exchanges |
| [network/wireshark](network/wireshark/) | Filtered and privacy-reviewed packet exports |
| [postman](postman/) | Postman collection with API checks |
| [docs](docs/) | Final report with annotated evidence |

## Local preview

Run this command from the repository root with Python 3 installed. On Windows, use `py -3` in place of `python3` if needed.

```sh
python3 -m http.server 8080 --bind 127.0.0.1 --directory web/order-status
```

Open [the local order page](http://127.0.0.1:8080/) in a browser. Stop the server with Ctrl+C.

## Evidence and limitations

- Chrome and WebKit checks covered 360, 767, 768 and 1280 px. The local Nu checker returned no messages for the HTML and CSS. The local Lighthouse accessibility score was 100.
- The published page returned HTTP 200 without sign-in. Its Chrome screenshots at 360, 768 and 1280 px matched the local screenshots pixel for pixel.
- Files 01 and 07 contain local DNS and plain HTTP results. Local calls to JSONPlaceholder timed out. Files 02–06 come from the [live Ubuntu run](https://github.com/krrish-dev/nilepantry-orders/actions/runs/50631573090). The timed request took 34.776 ms.
- The filtered HTTPS export combines the DNS exchange and a later handshake attempt to one returned IP. Local device addresses were anonymized. The Client Hello does not prove that TLS completed.
- Newman 6.2.3 ran the [v2.1 collection](postman/nilepantry-api-exploration.postman_collection.json) against JSONPlaceholder on GitHub Actions. All 18 assertions passed across nine requests. Postman desktop imported the same file unchanged but received no response to the first request. Page 5 shows both results.
- To repeat the run, import the collection into Postman and run it once, or use the manual **Live API evidence** workflow. Run only one iteration at a time.

## Review before publishing

Save raw output in a local `private/` folder. Check each export for unrelated packets, local identifiers, cookies and credentials before copying it into the public tree. Git checks filenames only. It cannot tell whether an export is safe.

The lab folders accept the following filenames by default.

| Folder | Expected exports |
| --- | --- |
| `network/curl/` | `01-dns-lookup.txt`, `02-timing.txt`, `03-get-customer.txt`, `04-head.txt`, `05-post-task.txt`, `06-not-found.txt`, `07-plain-http.txt` |
| `network/wireshark/` | `https-to-api.pcapng`, `plain-http.pcapng` |
| `postman/` | `nilepantry-api-exploration.postman_collection.json` |

Run `git status --short --ignored` to spot a filename mismatch. Review staged text with `git diff --cached` and open both packet exports in Wireshark before pushing.

## AI assistance

ChatGPT helped interpret the brief, set up the repository and local tools, update the Git exclusions and README, and prepare a separate review checklist.
