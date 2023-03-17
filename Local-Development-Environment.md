For Wordpress, the site repos ship with support for [Lando](https://lando.dev/), which is a docker-based local development environment. Lando comes with scripts and tools to easily interact with your containerized local environment for whatever your application needs.

## Composer
For PHP projects, including Wordpress projects, we use Composer to pull in dependencies. All free wordpress plugins and themes are dependencies of the project and are pulled in via Composer and composer.json. Free plugins and themes are typically found on [WP Packagist](https://wpackagist.org/). The use of Composer makes it easy to tie plugins and themes down to a specific version with Composer's [versioning syntax](https://getcomposer.org/doc/articles/versions.md).

When running Composer, a composer.lock file will either be created or updated in the project root. If no composer.lock is present, you can just run `composer install` to get all fresh dependencies. If a composer.lock is present, you'll need to run `composer update` to update currently installed dependencies. For example, when making changes to a Colby plugin or theme, it is common to then pull those in via a `composer update` command in the site repo.

## Satis
Premium Wordpress plugins/themes are pulled in through our private Satis repository, https://satis.colby.edu/, via composer. If we pay for a new premium plugin or theme, that code will need to be committed to our Github account in a new private repo along with a new composer.json file and a git tag matching the version of the code you downloaded.

For example, see this repo: https://github.com/ColbyCommunications/advanced-custom-fields-pro