# ALTCHA

We use [ALTCHA](https://altcha.org) to keep bots away from public forms, such as sign-up, login or contact forms.
The browser solves a small proof-of-work challenge that our app signs and later checks. No outside service is
involved, so there are no keys to register, nothing to add to the privacy policy and no cookie banner to update.

## Setup

Follow the [ALTCHA docs](https://altcha.org/docs/) for the server and the widget.
We use the [`altcha`](https://rubygems.org/gems/altcha) gem on the server and the widget from the `altcha` npm
package, vendored with importmap.

Some choices we make in every project:

* Derive the HMAC key from `secret_key_base` with `Rails.application.key_generator`.
  There is then no extra secret to manage.
* Remember each verified challenge in `Rails.cache` until it expires, and reject it the second time.
  Otherwise one solved challenge can be replayed as often as a bot likes.
* Embed the challenge in the form when the page is rendered, instead of fetching it from an extra endpoint.
  Give it a generous expiry (one hour) so slow users can still submit the form.
* Load the widget translations for the locales of the project, it speaks English out of the box.
* Show a translated error message when the check fails, and render the form again.

## Testing

Keep the proof of work cheap in the test environment, for example with a low `cost` and `counter`, so tests can
solve the challenge in Ruby with `Altcha::V2.solve_challenge` and send it with the form.
A system test running in a real browser solves it by itself.

Test at least that a request without a solved challenge, with a wrong solution, with an expired challenge and with
a reused challenge is rejected. The test cache is usually a `:null_store`, so use a `MemoryStore` for the replay test.

## Examples

* [onlylogs-saas](https://github.com/renuo/onlylogs-saas/pull/129)
