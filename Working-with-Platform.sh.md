## Getting Started

### Installing the Platform.sh CLI through Homebrew
You can install the CLI to your machine by running `brew install platformsh/tap/platformsh-cli`. To update the CLI in the future you can run `brew update && brew upgrade platformsh-cli`.

### Setting Up a New WordPress Site
1. Use this repo https://github.com/ColbyCommunications/platformsh-wp-starter as a template.\
    1a. Click the "Use repo as template" button\
    1b. Create a new public repo under the convention `[something]-site\`
2. `git clone [your new repo]` to your machine
3. Add upstream: `git remote add upstream https://github.com/ColbyCommunications/platformsh-wp-starter`
4. Create blank project in Platform.sh console
5. Add `webmaster@colby.edu` to Platform.sh project
6. Add common variables in Platform.sh UI. Reference another project for those.
7. `cd` into your Platform.sh project and add Platform.sh repo as remote: `platform project:set-remote [project_id]`

#### Initial Code Changes on a Fresh Repo
1. Rename `example.lando.env` to `lando.env`
2. Paste your Platform.sh API token into `PLATFORMSH_CLI_TOKEN=***`
3. Change the site name in `.lando.yml` from `some-site` to whatever you want

### Pulling Changes From the Upstream Repo
**Note**: In order to keep your new repo with the upstream template, you'll need to pull changes from the upstream with the allow-unrelated-histories flag turned on.\
`git pull upstream master --allow-unrelated-histories`

### Colby.edu Stubbing Out Menus
run the command: `wp menu create "Main Menu";wp menu create "Action Menu";wp menu create "Footer Menu";wp menu create "People Menu";wp menu create "Utility Menu"`

## Wordpress Multisite
### Multisite Set-up
When it comes to setting up a multi-site, there are few extra edits we need to make in the site repo files before getting started. It's very important to do these steps in order.

#### .lando.yml
There is a section at the bottom of this file that is commented out by default. Follow the instructions in the file to properly set this up. Here is an example:

```
proxy:
   appserver_nginx:
       - site.colby.edu
```
Uncomment the whole section including `site.colby.edu` and add your own subdomain. One suggestion is to use the convention `[site]-local.colby.edu.` You will see why later. This change will alter the local URL you see when developing in Lando.

#### multisite-domains.json
This is a simple change. The file is blank by default. What we need to do here is create a simple JSON array that includes your root domain. For example:

```
[
  "site-local.colby.edu"
]
```

#### variables.env.yaml
Change the `PRIMARY_DOMAIN` variable in project/platform/variables.env.yaml to the domain you expect your PRODUCTION to have.

#### multisite-routes.yaml
Replace the `routes.yaml` file in .platform with the `multisite-routes.yaml` by naming `multisite-routes.yaml` to r`outes.yaml` . There is some special logic and instructions inside of the multisite-routes.yaml file on how to set your site for deployment on platform.sh.

### Hosts File
Add the new domain to your hosts file:\
`127.0.0.1	localhost site-local.colby.edu`

### CLI Magic
Okay, it's time to fire up Lando. For the un-initiated, head to your command line, `cd` into your local site repo, create and switch to a branch that is _not_ `master`, and then type:\
`$ lando start`

Let that run for a while. Once that is done, we have a bigger command to run. Here is a template for it:\
`lando wp core multisite-install --url=site-local.colby.edu --admin_user=<admin-user-name> --admin_password=<admin-password> --admin_email=<admin-email> --title="<some title>" --skip-email --skip-config`

And because I know that can be confusing, here is a real-world example:\
`lando wp core multisite-install --url=site-local.colby.edu --admin_user=webmaster@colby.edu --admin_password="somecrazypassword" --admin_email=youremail@colby.edu --title="Colby Multisite" --skip-email --skip-config`

A couple things to note:
* It's best to choose a simple password here and change it to something more complex once you have access to the Dashboard. Passwords with special characters at this stage tend to throw errors.
* The `""` are only needed around your site title if the title is more than one word

### Editing More Files
We now have one more file to edit before we're done and that is lando.env.

#### lando.env
This is a simple edit. Follow the directions in this file and un-comment line #11\
`MULTISITE=true`

### Finishing Up
After editing the final file, the final step is to rebuild Lando.\
`$ lando rebuild`

If this is a new site you are building, without an existing Platform presence, you can answer `n` to the Platform setup question for now to skip it. Once this is done, you should have a functioning sub-directory multisite running locally in Lando.

## Going Live

### Notify ITS Sysadmins
1. In terminal inside the Platform.sh project run `platform environment:info edge_hostname`
2. Take the output and send an email to support-sysadmins@colby.edu notifying ITS that a new DNS CNAME needs to be added
 
### Cloudflare
1. Once ITS does the DNS and adds the site to Cloudflare, add domain to Platform.sh in the console
2. Add CF minted certs to Platform.sh through the console (talk to Keith or Brandon for these)
3. Create a `pki-validation` folder in the root of the project
4. Add CF .txt file, provided by ITS, to the `pki-validation` directory an run `platform mount:upload --mount web/.well-known/pki-validation --source ./pki-validation`
5. Wait for CF validation
6. Verify that content is hitting CF cache

### Okta
1. Turn on WP SAML Auth plugin the new site
2. ITS should provide the Wordpress Okta configuration
3. Take the cert provided by ITS, create an `okta` folder in the root of the project and place the cert in it
4. Then run `platform mount:upload --mount web/wp-content/okta --source ./okta`
5. Enter the rest of the information provided into `/wp/wp-admin/options-general.php?page=wp-saml-auth-settings`
6. Change default role to Administrator. It may be Editor in some cases.

### Database Cleanup
1. If using Elementor, go to `/wp/wp-admin/admin.php?page=elementor-tools#tab-replace_url` to replace the dev domain with the new production domain.
2. If not using Elementor, ssh into the project and run a find and replace with the WP CLI, for example:\
`wp search-replace 'https://master-7rqtwti-vzguznjotqfs2.us-2.platformsh.site' 'https://news.colby.edu' --all-tables --dry-run`

### Finishing Up
1. Change Wordpress Timezone setting to New York.
2. Let Platform.sh support know that they need to enable "High SLA" for the new site. They monitor the _healthcheck pages
3. Add new site to Google Search Console
4. Add a new site in SiteImprove and add analytics script to site through Header/Footer plugin

## Sunsetting a Site
1. Pull a Platform.sh DB and put it in a folder named `final_database`
2. Pull the latest files and put them in a folder named `final_uploads`
3. Install GIT LFS (large file storage) with `git lfs install;git lfs track "*.mp4";git lfs track "*.jpg";git lfs track "*.jpeg";git lfs track "*.png";git lfs track "*.pdf";git lfs track "*.sql"`
4. Remove .sql from .gitignore
5. Commit/push
6. Delete project from Platform.sh
