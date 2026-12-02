# Cloudflare

In Cloudflare you will set up the DNS to your application.

Setup Cloudflare: <https://www.cloudflare.com/a/dns/renuoapp.ch>

After the link add the following records to renuoapp.ch

<table>
<tr>
 <td> Name
 <td> Type
 <td> Content
<tr>
 <td> [project-name]-develop
 <td> CNAME
 <td> [develop-app-host]
<tr>
 <td> [project-name]-main
 <td> CNAME
 <td> [main-app-host]
</table>

* Now open
  * <http://[project-name]-main.renuoapp.ch/home/check>
  * <http://[project-name]-develop.renuoapp.ch/home/check>

Check that you:
* see "1+2=3" in each app.
* have been redirected to https.

## Crypto settings

When setting up a new site on Cloudflare, make sure you set SSL to "Full" under Crypto settings. You may end up in endless loop of redirects if it stays on the default setting ("Flexible")
