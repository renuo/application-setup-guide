# Release a Gem

All our gems are released the same way: pushing a version tag to GitHub releases the gem.
Semaphore runs the tests on the tag and, when they pass, promotes the `release` pipeline,
which builds the gem and pushes it to [rubygems.org](https://rubygems.org).

* The tag is the bare gem version, e.g. `1.2.3` (no `v` prefix). Other tags are not released.
* The release fails if the tag does not match the version in the gemspec.
* Nobody pushes gems from their own machine.

In the examples below, replace `[gem-name]` with the name of your gem.

## Setup

### Gem

Make sure the gem has:

* a `.ruby-version` file, used by Semaphore to pick the Ruby version
* a single `[gem-name].gemspec` in the root folder, which reads its version from `lib/[gem-name]/version.rb`
* a committed `Gemfile.lock`
* a `bin/check` script that runs the linters and the tests

### Semaphore

1. Create the Semaphore project as described in [Configure the CI](ruby_on_rails/configure_ci.md) (steps 1 to 3).
1. Copy the gem templates into the `.semaphore` folder of the gem:
   * [`semaphore.yml`](templates/gem/.semaphore/semaphore.yml) runs `bin/check` and promotes the release on
     version tags
   * [`release.yml`](templates/gem/.semaphore/release.yml) builds and pushes the gem
   * [`bin/cache_restore`](templates/gem/.semaphore/bin/cache_restore) and
     [`bin/cache_store`](templates/gem/.semaphore/bin/cache_store) cache the installed gems
1. Replace `[gem-name]` in `semaphore.yml`. `release.yml` needs no changes.
1. If the tests need a secret, create a project secret and add it to the `tests` block.
1. Check in the project settings that Semaphore builds tags.

The `release` pipeline uses the organization-wide `rubygems-deploy` secret, which holds the RubyGems API key
(`GEM_HOST_API_KEY`) of the Renuo RubyGems account.

### RubyGems

The Renuo RubyGems account must be an owner of the gem:

```sh
gem owner [gem-name] --add [renuo-rubygems-account]
```

For a new gem, push the first version from Semaphore too. RubyGems creates the gem with the Renuo account as owner.

## Release a new version

### Gems with a `develop` branch

1. Open a pull request against `develop` which:
   * bumps the version in `lib/[gem-name]/version.rb`, following [Semantic Versioning](https://semver.org)
   * updates `Gemfile.lock` (`bundle install`)
   * adds the changes to `CHANGELOG.md`
1. Once it is merged, release it with [renuo-cli](https://github.com/renuo/renuo-cli):

   ```sh
   renuo release [gem-name] custom 1.2.3
   ```

   It shows you the changes between `main` and `develop`, merges `develop` into `main`,
   tags the merge with `1.2.3` and pushes both branches and the tag.

> [!NOTE]
> `renuo release` with `major`, `minor` or `patch` can bump the version itself, but only in `.rb` files.
> `Gemfile.lock` and `CHANGELOG.md` would stay outdated, which is why we bump the version in a pull request.

### Gems without a `develop` branch

1. Bump the version, update `Gemfile.lock` and `CHANGELOG.md` and merge it to `main`.
1. Tag the commit and push the tag:

   ```sh
   git tag -a 1.2.3 -m 1.2.3
   git push origin 1.2.3
   ```

### Afterwards

1. Watch the tag build on Semaphore. The `release` promotion starts automatically once the tests pass.
1. Check that the new version is listed on `https://rubygems.org/gems/[gem-name]`.
1. Create a [GitHub release](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)
   for the tag with the release notes.

## Troubleshooting

* **The release promotion did not start**: the tag must look like `1.2.3`. A tag like `v1.2.3` is tested but not released.
* **`test "$VERSION" = "$SEMAPHORE_GIT_TAG_NAME"` failed**: the tag does not match the gemspec version.
  Delete the tag (`git push --delete origin 1.2.3`), fix the version and tag again.
* **`gem push` failed with `Repushing of gem versions is not allowed`**: this version is already released.
  Bump the version and release again.
