For Wordpress, the site repos ship with support for [Lando](https://lando.dev/), which is a docker-based local development environment. Lando comes with scripts and tools to easily interact with your containerized local environment for whatever your application needs.

## Composer
For PHP projects, including Wordpress projects, we use Composer to pull in dependencies. All free wordpress plugins and themes are dependencies of the project and are pulled in via Composer and composer.json. Free plugins and themes are typically found on [WP Packagist](https://wpackagist.org/). The use of Composer makes it easy to tie plugins and themes down to a specific version with Composer's [versioning syntax](https://getcomposer.org/doc/articles/versions.md).

When running Composer, a composer.lock file will either be created or updated in the project root. If no composer.lock is present, you can just run `composer install` to get all fresh dependencies. If a composer.lock is present, you'll need to run `composer update` to update currently installed dependencies. For example, when making changes to a Colby plugin or theme, it is common to then pull those in via a `composer update` command in the site repo.

## Satis
Premium Wordpress plugins/themes are pulled in through our private Satis repository, https://satis.colby.edu/, via composer. If we pay for a new premium plugin or theme, that code will need to be committed to our Github account in a new private repo along with a new composer.json file and a git tag matching the version of the code you downloaded.

For example, see this repo: https://github.com/ColbyCommunications/advanced-custom-fields-pro

### Updating a premium plugin to a new version
1. Clone the plugin repo
2. Remove all files, minus composer.json and .git, and replace them with the new files (from downloaded zip)
3. Commit the new files and tag with the new version of the plugin. You can usually get the version number from the Readme.
4. Push to git and re-run satis build with "Run workflow" [here](https://github.com/ColbyCommunications/satis/actions/workflows/main.yml).

## Working with Lando
In order to work with Lando, you’ll need to first install [Node.js](https://nodejs.org/en/download) and [Docker](https://docs.docker.com/desktop/install/mac-install/) on your machine.

For Lando installation instructions, check [these docs](https://docs.lando.dev/getting-started/installation.html).

### Running Wordpress Locally
After cloning a Colby site repo, and running `composer update`, you’ll then run `lando start` to spin up the local environment.

You’ll want to make sure you have a fresh database from the Platform.sh project and also at least some of the images from the /uploads directory to get started.

* To download the latest database from Platform.sh, run `platform db:dump`
* To download the latest /uploads, run `platform mount:download --mount="web/wp-content/uploads" --target="web/wp-content/uploads"`

To import a database into Lando, run `lando db-import [filename].sql` after the environment has been started.

The `lando start` command will generate some urls. Click on the secure URL that takes the format `[sitename].lndo.site` to see your locally deployed site.

### .env
You will probably need to add a `.env` file to the root of the site repo on your local. This file is not to be committed and should be ignored by `.gitignore`. A basic file looks like this:

```.env
PLATFORM_VARS={}

```

The `wp-config.php` file looks for a variable called `PLATFORM_VARS` so it needs to be present in order for the site to function locally.

### Making Changes to Code
The Colby dependencies that Composer pulls in, plugins and/or themes, can be changed right in the in the site repo file tree. In fact, these are all git-enabled, so changes can be made and pushed to their respective repositories.

For example, if I have cloned the `colby-site repo` and I need to make changes to the `colby-college-theme`, I can just `cd` into `web/wp-content/themes/colby-college-theme` and make my changes there. Then I can simply commit/push my changes to the `colby-college-theme` repo right from there.

### Pulling In Changes to Dependency Code
If you’ve made changes to a Colby plugin or theme and want to push to Platform.sh, you’ll need to run `composer update "colbycommunications/*"` in your terminal inside the site repo root and push the updated composer.lock file.

### Rebuilding
If you change anything about the lando environment, ie `.lando.yaml` or `lando.env` you'll need to run the following command to see the changes:`lando rebuild -y`

### Running A Find and Replace on Production Domains
Then run a command like below:\
`$ wp search-replace 'https://some-prod-site.edu' 'https://some.lndo.site' --all-tables`

### Building Colby Theme Assets
If you're working locally and you need work with JS/SCSS, you'll need to re-run webpack in order to see your changes. Use the following commands in the `colby-college-theme` or a related child theme:

`yarn scripts:watch` - watches for changes in JS/SCSS files
`scripts:build` - builds/compiles assets for production

If you want to do a quick build for production and you're in the site root, you can run `node ./project/site_specific/scripts/dependencies-run-install-build.sh` to build everything the site needs.

### Testing SAML on Local
To test pages with SAML auth on Lando, we need to have the following:

1. A rule in the site's lando.env that points to the local config directory for SimpleSAML: `SIMPLESAMLPHP_CONFIG_DIR=/app/web/wp-content/themes/colby-college-theme/simplesaml-local`
2. A folder named simplesaml-local with the data [here](https://drive.google.com/drive/folders/1Y0tzfvxTada4gP3TBLHLiDJ10kKvDqOm?usp=sharing).

You should then be able to navigate to the url that's behind authentication as normal.

 
