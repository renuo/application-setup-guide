# AI APIs (OpenAI, Anthropic)

This page describes how to call a large language model (LLM) from a Rails app, such as OpenAI's GPT or Anthropic's Claude.

## Budgets

> [!WARNING]
> All our apps share the organisation's spend and rate limits with each other.
> One app that loops on a failing job or gets more traffic than expected can use up the whole organisation's budget.
> Then every other app's AI features stop working too, including other customers' apps.
> Every app and environment therefore gets its **own budget**.

* Create one separate container per deployed environment, named `[project-name]-[branch]` (see [Naming Conventions](../naming_conventions.md)):
  * Anthropic: a **workspace** in the [Claude Console](https://platform.claude.com/settings/workspaces)
  * OpenAI: a **project** in the [OpenAI Platform](https://platform.openai.com/settings/organization/projects)
* Create one more for local development, named `[project-name]-local`, and share its key among the developers of the project.
* Never use Anthropic's default workspace or OpenAI's default project for an app.
  Usage there can't be told apart from other usage, and on Anthropic a spend limit on the default workspace might not stop all of it.
* Set a **monthly spend limit** on each one, sized to what the customer agreed to pay.
  Give `develop` and `local` a small one: nobody should be able to spend a lot of money by accident while trying something out.
  * Anthropic: [Spend limits](https://platform.claude.com/spending/spend-limits) → *Workspace limits* → select the workspace → *Monthly spend limit*.
  * OpenAI: project settings → *Limits* → set a hard spend limit.
    The limit stops traffic with a `429` error once it is reached. Some people have reported that project limits only sent an email.
    Check that it really blocks requests before you rely on it.
* If the provider offers them, also set **rate limits** on the workspace or project.
  Otherwise one app can still use up the organisation's requests per minute.
* Add an email notification below the limit, so we hear about it before the app stops working.
* Create the API key **inside** that workspace or project. Never use an organisation-wide key in an app.

Review apps of `develop` reuse `develop`'s key and budget if you keep its environment variables (see [Review Apps](review_apps.md)).
Size `develop`'s limit with that in mind.

## Configuration

We recommend [RubyLLM](https://rubyllm.com), which uses the same interface for OpenAI, Anthropic and others.

```ruby
# Gemfile
gem "ruby_llm"
```

```ruby
# config/initializers/ruby_llm.rb
RubyLLM.configure do |config|
  config.openai_api_key = ENV["OPENAI_API_KEY"]
  config.anthropic_api_key = ENV["ANTHROPIC_API_KEY"]
end
```

Add the keys you need to the `.env.example`:

```bash
# .env.example
# OPENAI_API_KEY="find_me_on_password_manager"
# ANTHROPIC_API_KEY="find_me_on_password_manager"
```

Store each environment's key in the password manager and set it as a sensitive environment variable on the app:

```sh
nctl update app [app-name] --project=[project-name] --sensitive-env=ANTHROPIC_API_KEY=...
```

## Running out of budget

Once a budget is used up, the provider answers every request with an error (`429` on both providers).
The app has to handle that:

* Don't let a background job retry forever: every retry costs money as soon as the budget is back.
* Show the user a message that the feature is unavailable instead of an error page.
* Make sure the error is reported to AppSignal or Sentry, so we know about it.

## Testing

Tests must never call the real API: it costs money, uses up the `local` budget and makes tests slow and flaky.
Block outgoing HTTP with WebMock and stub the responses, or record them once with VCR.
