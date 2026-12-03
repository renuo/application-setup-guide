# Cloudflare

On Cloudflare you will set up the DNS records for your application.

Setup Cloudflare: <https://www.cloudflare.com/a/dns/renuoapp.ch>
by adding the following records to renuoapp.ch

| Name                     | Type   | Content                |
|--------------------------|--------|------------------------|
| [project-name]-develop   | CNAME  | [develop-app-host]     |
| [project-name]-main      | CNAME  | [main-app-host]        |

* Now open
  * <http://[project-name]-main.renuoapp.ch/home/check>
  * <http://[project-name]-develop.renuoapp.ch/home/check>

Check that you:
* see "1+2=3" in each app.
* have been redirected to https.

## Crypto settings

When setting up a new site on Cloudflare, make sure you set SSL to "Full" under Crypto settings. You may end up in endless loop of redirects if it stays on the default setting ("Flexible")
