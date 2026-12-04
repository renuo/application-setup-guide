# 📬 Send Emails

As soon as you have to send emails please follow those suggestions.
They will help you having a proper system to deliver emails and development environment.

## Configuration

* Add the following to your Gemfile and `bundle install`

```ruby
group :development do
  gem 'letter_opener'
end
```

* add the following to `.env.example`

```yml
APP_HOST="[project-name].localhost"
APP_PORT="3000"
MAIL_SENDER="yourname+<application>@example.com"
MAIL_HOST=""
MAIL_USERNAME=""
MAIL_PASSWORD=""
```

* update `app/mailers/application_mailer.rb`

```ruby
class ApplicationMailer < ActionMailer::Base
  default from: ENV.fetch('MAIL_SENDER')  # <-- change this
  layout 'mailer'
end
```

* add the following to `config/application.rb`

```ruby
config.action_mailer.default_url_options = { host: ENV.fetch('APP_HOST'), port: ENV.fetch('APP_PORT') }
```

* add the following to `config/environments/development.rb`:

```ruby
config.action_mailer.delivery_method = :letter_opener
```

* add the following `config/environments/production.rb`:

```ruby
config.action_mailer.delivery_method = :smtp
config.action_mailer.smtp_settings = {
  address: ENV.fetch('MAIL_HOST'),
  port: 587,
  enable_starttls_auto: true,
  user_name: ENV.fetch('MAIL_USERNAME'),
  password: ENV.fetch('MAIL_PASSWORD'),
  authentication: :plain,
  domain: ENV.fetch('APP_HOST')
}
```

## Sendibus

[Sendibus](https://sendibus.ch) is our mail delivery service and replaces Sparkpost for new projects. Each app gets its own mail server per environment.

We use the following Sendibus organizations:

| Organization       | Slug            | Used for                    |
|--------------------|-----------------|-----------------------------|
| Renuo (production) | `renuo`         | `main` environment          |
| Renuo (develop)    | `renuo-develop` | `develop` environment       |
| Renuo (local)      |                 | local testing               |
| onlylogs           |                 | onlylogs only, not for apps |

In the examples below, replace `[project-name]` with the name of your project.

### main environment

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

### develop environment

1. Create a mail server at <https://sendibus.ch/org/renuo-develop/servers/new>
   * Name: `[project-name]-develop`
   * Short name: `[project-name]-develop`
   * Mode: `Live`
1. Create an SMTP credential at `https://sendibus.ch/org/renuo-develop/servers/[project-name]-develop/credentials/new`
   * Type: `SMTP`
   * Name: `[project-name]-develop`
   * Save the key in 1Password, it is the `MAIL_PASSWORD`.
1. Send from a domain that is already verified in the `renuo-develop` organization (see <https://sendibus.ch/org/renuo-develop/domains>),
   or add one at `https://sendibus.ch/org/renuo-develop/servers/[project-name]-develop/domains/new`

### Set the ENV variables on Deploio

Replace the placeholders with the credential key and the sender address:

```sh
nctl update app main \
  --project renuo-[project-name] \
  --env="MAIL_HOST=sendibus.ch" \
  --env="MAIL_USERNAME=renuo/[project-name]-main" \
  --sensitive-env="MAIL_PASSWORD={CREDENTIAL_KEY}" \
  --env="MAIL_SENDER={App Name <app@yourdomain.tld>}"

nctl update app develop \
  --project renuo-[project-name] \
  --env="MAIL_HOST=sendibus.ch" \
  --env="MAIL_USERNAME=renuo-develop/[project-name]-develop" \
  --sensitive-env="MAIL_PASSWORD={CREDENTIAL_KEY}" \
  --env="MAIL_SENDER={App Name <app@yourdomain.tld>}"
```

`MAIL_USERNAME` is always `{organization slug}/{server short name}`.

### Verify

Send a test email from the Rails console of each environment:

```ruby
ActionMailer::Base.mail(to: 'yourname@renuo.ch', from: ENV.fetch('MAIL_SENDER'), subject: 'Testmail', body: 'Mail content').deliver_now!
```

* Check that it arrived in the outgoing messages of the mail server, e.g. `https://sendibus.ch/org/renuo/servers/[project-name]-main/messages/outgoing`
* Send one to <https://www.mail-tester.com> to check SPF, DKIM and DMARC

## Sparkpost & Mailtrap (legacy)

Existing projects may still use Sparkpost. Follow the [sparkpost](../sparkpost_and_mailtrap.md) section to configure Sparkpost and Mailtrap.
