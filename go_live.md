# Go Live

## DNS, SSL & SMTP

* Check your DNS records, for example
  * `CNAME` to Heroku ([see their docs](https://devcenter.heroku.com/articles/custom-domains))
  * SPF, DKIM and return path records for the [Sendibus sending domain](ruby_on_rails/send_emails.md#sendibus)
  * `CAA` records ([see Cloudflare](https://developers.cloudflare.com/ssl/edge-certificates/caa-records/#create-caa-records))
* If the app has been sending from the renuoapp.ch domain and the project has its own domain now, add the own domain to the
  `[project-name]-main` mail server in Sendibus and update `MAIL_SENDER`
* Verify that emails are delivered and the sending domain is verified in Sendibus
  (`https://sendibus.ch/org/renuo/servers/[project-name]-main/domains`)
* Projects still on Sparkpost: see [Sparkpost & Mailtrap (legacy)](sparkpost_and_mailtrap.md)
* Verify that SSL is working correctly

If the final domain isn't already in use, you can configure it also already:
Add a CNAME DNS record pointing to the app (`[project-name]-main.renuoapp.ch`).

### URL rewriting on Cloudflare

For user comfort we redirect HTTP calls to <https://example.com> to <https://www.example.com>.
This is done via page rules in Cloudflare.

1. Add a new page rule
1. Enter `example.com/*`
1. Choose "Forwarding URL"
1. Choose "301 - Permanent Redirect"
1. Enter `https://www.example.com/$1`
1. Click "Save and Deploy"

## Deploio (Preferred Deployment Method)

We now recommend deploying applications using [Deploio](https://deplo.io), moving away from Heroku.

When preparing your app for production on Deploio, ensure the following:

* Verify the machine type of the PostgreSQL database in the PostgreSQL resource view.
* Confirm the configured application size in the application configuration tab.
* Ensure the application replica count is correctly set in the application configuration tab.

For detailed instructions and best practices, including quick start guides for a variety of frameworks, please refer to the [Deploio deployment documentation](https://guides.deplo.io/user-guide/network-and-deployment.html#network-deployment).

## Heroku

* Check the size and amount of dynos on Heroku
* Check the database size plan on Heroku and upgrade if it is foreseeable that 10'000 rows are exceeded in a short time
* Check additional addons and according plans on Heroku

## Other

* Reset admin credentials, seeds, ... if necessary
* Test the whole application by hand if everything is working as it should
