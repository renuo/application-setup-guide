# Sendibus

[Sendibus](https://sendibus.ch) is our self-hosted mail delivery service. Each app gets its own mail server per environment.

For the Rails configuration see [Send Emails](ruby_on_rails/send_emails.md).

We use the following Sendibus organizations:

| Organization       | Slug            | Used for                    |
|--------------------|-----------------|-----------------------------|
| Renuo (production) | `renuo`         | `main` environment          |
| Renuo (develop)    | `renuo-develop` | `develop` environment       |
| Renuo (local)      |                 | local testing               |

In the examples below, replace `[project-name]` with the name of your project.

## main environment

1. Create a mail server at <https://sendibus.ch/org/renuo/servers/new>
   * Name: `[project-name]-main`
   * Short name: `[project-name]-main`
   * Mode: `Live`
1. Create an SMTP credential at `https://sendibus.ch/org/renuo/servers/[project-name]-main/credentials/new`
   * Type: `SMTP`
   * Name: `[project-name]-main`
   * Save the key in 1Password, it is the `MAIL_PASSWORD`.
1. Add the sending domain of the app at `https://sendibus.ch/org/renuo/servers/[project-name]-main/domains/new`.
   Add the SPF, DKIM and return path records it shows to your DNS, then click "Check my records are correct".

## develop environment

1. Create a mail server at <https://sendibus.ch/org/renuo-develop/servers/new>
   * Name: `[project-name]-develop`
   * Short name: `[project-name]-develop`
   * Mode: `Live`, so testers receive the emails. Use `Development` instead if the emails should
     only show up in Sendibus and never reach real recipients (e.g. when develop holds production data).
1. Create an SMTP credential at `https://sendibus.ch/org/renuo-develop/servers/[project-name]-develop/credentials/new`
   * Type: `SMTP`
   * Name: `[project-name]-develop`
   * Save the key in 1Password, it is the `MAIL_PASSWORD`.
1. Send from a domain that is already verified in the `renuo-develop` organization (see <https://sendibus.ch/org/renuo-develop/domains>),
   or add one at `https://sendibus.ch/org/renuo-develop/servers/[project-name]-develop/domains/new`

## Set the ENV variables on Deploio

Replace `[credential-key]` with the key from 1Password and set the sender address of the app:

```sh
nctl update app main \
  --project renuo-[project-name] \
  --env="MAIL_HOST=sendibus.ch" \
  --env="MAIL_USERNAME=renuo/[project-name]-main" \
  --sensitive-env="MAIL_PASSWORD=[credential-key]" \
  --env="MAIL_SENDER=App Name <app@yourdomain.tld>"

nctl update app develop \
  --project renuo-[project-name] \
  --env="MAIL_HOST=sendibus.ch" \
  --env="MAIL_USERNAME=renuo-develop/[project-name]-develop" \
  --sensitive-env="MAIL_PASSWORD=[credential-key]" \
  --env="MAIL_SENDER=App Name <app@yourdomain.tld>"
```

`MAIL_USERNAME` is always `{organization slug}/{server short name}`.

## Verify

Send a test email from the Rails console of each environment:

```ruby
ActionMailer::Base.mail(to: 'yourname@renuo.ch', from: ENV.fetch('MAIL_SENDER'), subject: 'Testmail', body: 'Mail content').deliver_now!
```

* Check that it arrived in the outgoing messages of the mail server, e.g. `https://sendibus.ch/org/renuo/servers/[project-name]-main/messages/outgoing`
* Send one to <https://www.mail-tester.com> to check SPF, DKIM and DMARC
