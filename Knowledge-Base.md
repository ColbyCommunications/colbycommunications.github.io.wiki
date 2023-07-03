## Integrating Material Icons with Elementor

Elementor has a Custom Icons upload feature that we'll be using to upload our standard icon set.

Note: In order for this to work, the site's wp-config.php file needs to contain these lines:

```markup
define( 'WP_TEMP_DIR', '/app/web/wp-content/uploads/tmp/');
define('FS_METHOD', 'direct');
```

Unfortunately, this is a multistep process. I'll leave the final files as downloads at the end for convenience.

1. Clone Material Icons [git repo](https://github.com/google/material-design-icons/) to your local
2. Make a folder called "final\_material\_icons" in the same directory as git repo
3. Place the move\_material\_svgs.sh into the same directory as git repo and run via `.\move_material_svgs.sh`
4. Go to [https://icomoon.io/app/](https://icomoon.io/app/) and click "Import Icons" in the upper right
5. Select all svgs in "final\_material\_icons" and import
6. Click to select all

![](https://drive.google.com/uc?export=view&id=12KrYugSrEhocQopLqJUXcTPW7habQyoz)

1. Click "Generate Font" in lower right
2. Click cog icon and make sure it looks like:

![](https://drive.google.com/uc?export=view&id=1pKBttl9Ia9_7vqp5zkVOI9__nxB6VfN9)

1. Click Download"
2. Go to Elementor site and into `wp/wp-admin/edit.php?post_type=elementor_icons`
3. Click "Create New"
4. Upload new icon set previously downloaded from Icomoon

Look [here](https://github.com/ColbyCommunications/move-material-icons) for the move_material_svgs.sh script.

## Find/Replace on a Large File with sed
`sed -i'' -e 's/https:\/\/[URL to be replaced]/https:\/\/[new URL]/g' sql_file.sql`

## Commencement Live Steams
We need to load test commencement to make sure the site can handle as much traffic we expect and more. We do this using Locust, a python-based load testing tool.

### Embed codes and Site Changes

It is important to add the embed codes before caching everything through Cloudflare. Otherwise, you'll need to manually purge the cache. Once everything is cached through Cloudflare, upon all future changes, the cache will need to be purged.

### Cloudflare Settings

![](https://drive.google.com/uc?export=view&id=18aX2kIrldMksbg-hgZogkl3MgyPs_UpV)

### Load Testing

We need to schedule a test with ITS, where they start the livestream and we can then run the load test.

Here's an example of a locust test:

```
import time
from locust import HttpUser, task, between, constant

class QuickstartUser(HttpUser):
	wait_time = constant(1200)

	@task(1)
	def homepage(self):
		home_res = self.client.get("/")

	@task(2)
	def somepage(self):
		self.client.get("/some/page")
```

&#x20;To run the test, do:

```
locust -f test.py
```

If you experience any slowness on your local machine that skew the numbers, you may need to run a bunch of workers. In that case, run a few different tabs in your terminal and have one be the master thread:

```
locust -f test.py --master
```

and the others be the workers:

```
locust -f test.py --worker
```

When prompted, enter in the site and load details in the browser. We usually try to shoot for **10000** users with **20 coming online every second**. That should emulate a ton of users all logging on over 10 minutes before an event.

### Interpreting the Results

With Cloudflare, the response time should never really take over 1 second, 2 seconds at maximum. If you see a spike, chances are something is wrong with how the site is caching.

### The Day Of

There are only two things to monitor the day of the event. The first is the Cloudflare caching performance: [https://dash.cloudflare.com/76a824499a623fd5be973fcaa4b88432/colby.edu/caching?time-window=30](https://dash.cloudflare.com/76a824499a623fd5be973fcaa4b88432/colby.edu/caching?time-window=30), the second is the live analytics in SiteImprove. Both should give you a clear picture of what is happening and how many users are coming online and when.

## Accessing the DB in Platform.sh
```
mysql -h database.internal -P 3306 -u user main
```
## Importing a SQL Dump
Locally, from a Platform.sh project directory run `platform sql < [file].sql`.

## How to do Student Account Cleanup on Colby.edu
We should do this in the summertime. We need to exclude summer student worker accounts from the cleanup. To achieve this, we should check recent requests and just make a note of what users should stay. Otherwise, all student accounts in Okta and Wordpress can go. We'll just wait for any complaints to add students back in.

Instructions:

- Delete student accounts from Okta
- Delete student accounts from Wordpress
- Attribute all content to [webmaster@colby.edu](mailto:webmaster@colby.edu)

## Summer Refresh of the Course API for colby.edu
ITS has a talend job that will do this automatically July 1st.

## How to Embed a Google Form
1. Create Google Form and add questions
2. Once done, under Settings, turn off "Restrict to users in Colby Apps and its trusted organizations"
3. Click the Send button and select Embed
4. Copy the embed code and paste it into your webpage.
5. Continue to modify the form height and width, if necessary

## ChatGPT

### Writing redirects from csv data

```
Write me a sample redirects block with two 301 redirects in routes.yml for the “type: upstream” for Platform.sh for the following data:

To,From
/foo,/bar
/baz,https://www.colby.edu/
```