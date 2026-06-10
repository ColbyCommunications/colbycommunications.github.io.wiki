## Workflow Concepts & Benefits

### Git/Github
* Better change management
* Merge Requests/Pull Requests
* More developer collaboration
* More flexible versioning and rollbacks
* Fewer DB and file system inconsistencies
* Separation of code and content

### Local Development
* Instant Feedback
* Developer Tools that are not on production
* Quick starting point for all development
* Safe sandbox - who cares if you break it?

### Software Testing
* Automated best practice and functional checks
* Higher confidence in deployments
* Working software = happy users = better reputation for the institution 

### Composer/App Configuration (Platform.sh)
* Better definition of your application
* Easier to duplicate and update
* Explicit versions of dependencies make application more stable

### Environments/Git Branches (Platform.sh)
* More confidence in changes
* Optimized for team workflows (development and approval)

### Coding Standards
* Everyone plays from the same rulebook
* Code is predicable and more easily readable

## Tooling

For our web development process, there are some general tools that every Colby developer needs to be familiar with. Some you'll need to have installed on your local machine.

### CMS
#### WordPress
[Wordpress](https://wordpress.org/) is our CMS of choice. It provides easy customization and site spin-up.

### Version Control
#### Git/GitHub
Git comes pre installed on Mac computers. If you would like to install git through something like homebrew, you can follow the instructions [here](https://drive.google.com/uc?export=view&id=1s_9VTD7F9GGeNpcNZvX_754ok8PBwoqD).

### Dependency Management
#### Composer
We use composer to manage our PHP dependencies. To install composer, follow the instructions [here](https://getcomposer.org/).

#### NPM (Node Package Manager)
[NPM](https://www.npmjs.com/) is the package manager that comes standard with Node.js, we use it to work with javascript dependencies.

#### GitHub Package Registry
Our own package registry hosted on GitHub.

### Programming Languages and Frameworks
* PHP
* SQL/MySQL
* JS
* Bash
* YAML
* SCSS
* [JSX/React](https://reactjs.org/)
* [Vue.js](https://vuejs.org/)
* [Node.js](https://nodejs.org/en/)
* [Bootstrap](https://getbootstrap.com/)
* [TailwindCSS](https://tailwindcss.com/)

### Development Tools and CLI
#### WP CLI
We use the WP CLI quite a bit to manage pieces of WordPress through the command line. To install WP CLI, you can follow the instructions [here](https://wp-cli.org/).

#### Webpack
We use [webpack](https://webpack.js.org/) to build, bundle, and compile JS and SASS code.

#### Prettier
[Prettier](https://prettier.io/) is an automated code formatter. We use it to consistently format our code so it is more predictable and more easily understood.

#### ESLint
[ESLint](https://eslint.org/) is our JS linting framework. It is highly configurable which allows us to define custom coding patterns for Colby that drive code consistency.

#### Browsersync
[Browsersync](https://www.browsersync.io/) allows us to sync devices and browsers to facilitate development and testing.

#### Storybook
[Storybook](https://storybook.js.org/) is a JS UI component demo platform with built-in development tools. Allows for quick prototyping.\
[Colby Communications Storybook Library](https://colbycommunications.github.io/colby-storybook/?path=/story/image--single)

#### Lando
We use [Lando](https://lando.dev/) for our local development of sites compatible with platform.sh. Check the [getting started guide](https://docs.lando.dev/basics/) to install.

### Content Editing Tools
#### Elementor
[Elementor](https://elementor.com/) is a popular (perhaps the most popular) and extensible WP page builder.

### Logging and Monitoring
#### Sentry.io
[Sentry](https://sentry.io/) is the service we use to log browser javascript errors.

#### SiteImprove
[SiteImprove](https://my2.siteimprove.com/Dashboard/5765905975/21639886311/Dashboard/Index) will monitor many aspects of site health, analytics, performance, as well as SEO.

### Testing
#### SiteImprove Accessibility Checker Chrome Extension
Checks for accessibility issues on a webpage and runs from your browser.\
[https://chrome.google.com/webstore/detail/siteimprove-accessibility/efcfolpjihicnikpmhnmphjhhpiclljc?hl=en-US](https://chrome.google.com/webstore/detail/siteimprove-accessibility/efcfolpjihicnikpmhnmphjhhpiclljc?hl=en-US)

#### Jest
[Jest](https://jestjs.io/) is the leading JS unit testing framework. We use it to test our javascript code.

#### PHPUnit
The tried and true PHP unit testing framework.\
[https://phpunit.de/](https://phpunit.de/)

#### BrowserStack
Cross-browser, cross-device compatibility testing service.\
[https://www.browserstack.com/](https://www.browserstack.com/)

#### Google Lighthouse
‌Google Lighthouse is embedded inside Chrome Dev Tools under "Lighthouse". This tool is used to check key page health statistics, like accessibility, SEO and performance.\
https://developers.google.com/web/tools/lighthouse

### Hosting and Deployment
#### Platform.sh
A sophisticated and modern cloud hosting environment with a set of robust development and deployment tools.\
[https://platform.sh/](https://platform.sh/)

#### Netlify
A static site hosting platform. Typically sites deployed on Netlify are driven by HTML, CSS, JS and don't require a database.
[https://www.netlify.com/](https://www.netlify.com/)

## Editor
Feel free to use whatever editor you like. However, if you are looking for a place to start, here is a suggested editor and configuration.

### VS Code
[Visual Studio Code](https://code.visualstudio.com/) is a fantastic editor that is currently gaining [incredible popularity](https://triplebyte.com/blog/editor-report-the-rise-of-visual-studio-code). The editor allows for you to add custom extensions and configuration. Find out how it may be able to help your workflow on the company website:\
https://code.visualstudio.com/.

### Extensions
#### ESLint
[ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) integrates linting for JS into VS Code. When configured, it can notify you when your code has errors or doesn't adhere to your agreed-upon ruleset.

#### Prettier
[Prettier](https://github.com/prettier/prettier-vscode) is an opinionated code formatter. When configured, it will auto-format your code on save, in the way you specify.

### Sample VS Code Configuration
```
// settings.json
{
    "window.zoomLevel": 1,
    "explorer.confirmDragAndDrop": false,
    "editor.multiCursorModifier": "ctrlCmd",
    "emmet.includeLanguages": {
        "html": "html",
        "javascript": "javascriptreact"
    },
    "prettier.tabWidth": 4,
    "prettier.singleQuote": true,
    "prettier.trailingComma": "es5",
    "editor.formatOnSave": true,
    "emmet.triggerExpansionOnTab": true,
    "files.autoSave": "afterDelay",
    "files.autoSaveDelay": 5000,
    "prettier.disableLanguages": [
        "yaml"
    ],
    "prettier.printWidth": 100
}
```

### Emmet
Emmet is a text-expander tool for your code, which is build right into VS Code. Check out all the documentation at the link below:\
[https://code.visualstudio.com/docs/editor/emmet](https://code.visualstudio.com/docs/editor/emmet)

## Git/GitHub
We use git and GitHub for our version control system and GUI. Within our repos we aspire to use the [GitFlow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) workflow to manage, in a semantic way, our git branches, features, releases and PRs.
![image](https://user-images.githubusercontent.com/55949483/220399871-42074ab3-96b5-473c-8271-c299bc189cfa.png)

### Open Source Software
Colby repos will be open source, unless for a good reason. Enriching the development community with open source software is a good way to check the code we write against industry standards and to require us to deliver code that is good in quality.

### Git Workflow
When starting a new project, it is essential that we create a master branch and a dev branch.

#### Dev Branches
Dev branches will be the base branch for on-going development, bug fixes and feature work. Dev branches will have many feature branches sprouting from them.

#### Feature Branches
For each new feature we add a feature branch by the naming convention “feature/feature-x”. Once the feature is deemed code-complete a new PR to dev branch is made.

#### Release Branches
When a sprint or feature set is complete a release branch is created from dev. The release branch is what is released to QA. All bugs from QA are committed to release branches. Once the release branch is ready, it is merged, tagged and released to master AND merged with dev branch.

*In the future it may be nice to de-necessitate release branches and lean toward automatic testing of PRs of dev and master.

#### Hot Fix Branches
If a bug is found on prod and a bug fix is necessary, a hot fix branch is created from master at the head of prod and worked in. Once the bug is deemed fixed by the developer, a new PR is created for code review and test. Once the PR is accepted, the hot fix branch is merged, tagged and released to master AND merged with dev branch.

### GitHub Actions
GitHub Actions is a great tool for introducing automation into development processes. We should feel empowered to use GH Actions to automate things in a standard way. In other words, we should agree on when/where we will be using GH Actions and what format they will take. This standardization will help us build more predictable processes.
Note: We need to add the WEBMASTER_SECRET token to the repos in which we want to use github actions. Instructions can be found here: https://help.github.com/en/github/authenticating-to-github/creating-a-personal-access-token-for-the-command-line. If you need the token associated with the webmaster account, please email bkwaltz@colby.edu.

#### WordPress
Since plugins and themes will use most of the same underlying technologies and paradigms, we've created a simple and standard actions file for testing to be used in both:

```
name: CI

on: [push]

jobs:
  test_js:
    name: Test Javascript
    runs-on: ubuntu-latest

    steps:
    - name: Checkout
      uses: actions/checkout@v1
    - name: Authenticate GitHub Package Registry
      run: echo "//npm.pkg.github.com/:_authToken=${{ secrets.WEBMASTER_SECRET }}" > ~/.npmrc
    - name: Install NPM Dependencies
      run: npm install
      env:
        NODE_AUTH_TOKEN: '${{ secrets.WEBMASTER_SECRET }}'
    - name: Run Jest
      run: npm run testjs
  test_php:
    name: Test PHP
    runs-on: ubuntu-latest

    steps:
    - name: Checkout
      uses: actions/checkout@v1
    - name: Install Composer Dependencies
      run: composer install
    - name: PHPUnit
      run: npm run testphp
```

Since many of our WP apps will use platform.sh, where there's also a mechanism for CI/CD, we don't need to use GitHub actions on WP applications.

### Github Packages 
Colby packages developed for javascript should be registered in the GitHub package registry under [ColbyCommunications](https://github.com/ColbyCommunications). To do this, you need to configure NPM.

#### ~/.npmrc
Make sure in your home directory you have an `.npmrc` file with the following:
```
//npm.pkg.github.com/:_authToken=****
registry=https://npm.pkg.github.com/ColbyCommunications
```

#### Repo .npmrc
Make sure there's an `.npmrc` file inside the repo at the top level with the following:
```
registry=https://npm.pkg.github.com/ColbyCommunications
```

#### Repo package.json
Make sure you have a section in your `package.json` with:
```
"publishConfig": {
    "registry": "https://npm.pkg.github.com/"
},
```

### Template Repos and Upstreams
Wherever necessary, we should develop and keep template repos that other repos can derive from. Derived repos should use the template repo as an upstream to keep changes made to the upstream coming in consistently

Helpful links on template repos and upstreams:

https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/configuring-a-remote-for-a-fork

https://medium.com/sweetmeat/how-to-keep-a-downstream-git-repository-current-with-upstream-repository-changes-10b76fad6d97

## Code Review/Quality Assurance
It is essential to include code review, testing and QA into our workflow to produce and deliver working software.

### Code Review/PRs
Each new feature or significant change warrants a new feature branch and subsequent pull request

### Unit Tests vs. Integration Tests vs. End-to-End Tests
![image](https://drive.google.com/uc?export=view&id=1t32fthxOhXzLpxZlkQHzFZ7qTBcWcF79)

### Accessibility Checker: Axe or SiteImprove
We are committed to writing accessible code. One way we can check our code against accessibility standards is to run accessibility audits. The standard tools chosen for this is Axe by Deque or SiteImprove Chrome plugins. You can find these in the Chrome extension store:

[https://chrome.google.com/webstore/detail/axe-devtools-web-accessib/lhdoppojpmngadmnindnejefpokejbdd?hl=en-US](https://chrome.google.com/webstore/detail/axe-devtools-web-accessib/lhdoppojpmngadmnindnejefpokejbdd?hl=en-US)

[https://chrome.google.com/webstore/detail/siteimprove-accessibility/djcglbmbegflehmbfleechkjhmedcopn?hl=en-US](https://chrome.google.com/webstore/detail/siteimprove-accessibility/djcglbmbegflehmbfleechkjhmedcopn?hl=en-US)

### Google Lighthouse
We use the Lighthouse tool inside of Chrome to check the quality of the pages we create. This tool can also be employed as a CI/CD tool.

## Visual Regression Testing

**Visual Regression Testing** is a type of testing that focuses on identifying unintended visual changes in a web application's user interface (UI) or graphical elements. The goal is to detect any discrepancies or visual regressions between the current version of the UI and a baseline or reference version.

For sites like News.colby.edu that are susceptible to markup changes caused by Wordpress version updates, we need to use visual regression testing to verify Wordpress blocks have not been broken or changed. This process involves running a script that will take screenshots of specific web pages and then compare those screenshots to a set of reference images.

### Testing with Percy and Puppeteer
The current tool we use for visual regression testing is [Percy](https://www.browserstack.com/percy) in conjunction with [Puppeteer](https://github.com/percy/percy-puppeteer). Percy is BrowserStack tool, so we have access to it through our existing account.

**Steps**
* Create a New Project in Percy
* Install Packages
* Configuration
* Script Structure
* Running and Testing

**Create a New Project in Percy**

Sign in to the Percy dashboard in BrowserStack and create a new project. Under **Project settings** you will find the Percy API token. Add the token to your system's .zshrc file:
```
export PERCY_TOKEN="<your token here>"
```

**Install Packages**

Install the Percy/Puppeteer SDK in the project theme:
```
$ npm install --save-dev @percy/cli @percy/puppeteer
```
Additional packages may be required to optimize the testing process. For example, lazy loaded images may not be captured in the screenshots unless the page is scrolled. We can install the [scroll-to-bottomjs](https://www.npmjs.com/package/scroll-to-bottomjs) package which will allow us to add scrolling with Puppeteer before the screenshots are taken.
```
npm install scroll-to-bottomjs
```
**Configuration**

Once the project has been linked to Percy and the required packages are installed, we then need to create the script that will run the tests.
Create a new JavaScript file in the root of the theme or inside a tests folder.

Below is an example of how you may write a few tests for news.colby.edu.

```
const puppeteer = require('puppeteer');
const percySnapshot = require('@percy/puppeteer');
const scrollToBottom = require('scroll-to-bottomjs');

(async () => {
  const browser = await puppeteer.launch({ headless: false });

  const scrollOptions = {
    frequency: 100,
    timing: 200, // milliseconds
  };

  // Test Page
  const testPage = await browser.newPage();
  await testPage.goto('https://news.lndo.site/story/news-release-test-story/');

  await testPage.evaluate(scrollToBottom, scrollOptions);

  await percySnapshot(testPage, 'Snapshot of test page', {
    percyCSS: `.relatedSection { display:none; } .highlightsSection { display: none; } .read-time { display: none; }`,
  });

  // Main Menu
  const homePage = await browser.newPage();
  await homePage.goto('https://news.lndo.site/');

  await homePage.waitForSelector('.open-menu');
  await homePage.click('.open-menu');

  const mainMenuSelector = '#main-menu';
  await homePage.waitForSelector(mainMenuSelector);

  await percySnapshot(homePage, 'Snapshot of main menu', {
    scope: mainMenuSelector,
  });

  // Newsletter Page
  const newsletterPage = await browser.newPage();

  await newsletterPage.goto('https://news.lndo.site/newsletter/');

  await percySnapshot(newsletterPage, 'Snapshot of newsletter page');

  await browser.close();
})();

```

***

**Here's a breakdown of the script:**

At the top of the file, we require the dependencies.

```
const puppeteer = require('puppeteer');
const percySnapshot = require('@percy/puppeteer');
const scrollToBottom = require('scroll-to-bottomjs');
```

We then write an asynchronous function that will contain the logic for handling the screenshots for each specified page. Within this function, we define two variables: `browser` and `scrollOptions`.

```
(async () => {
  const browser = await puppeteer.launch({ headless: false });

  const scrollOptions = {
    frequency: 100,
    timing: 200, // milliseconds
  };
......
```
The `browser` variable is initializing Puppeteer. We are also passing an optional argument `headless: false` which causes a browser window to open up when Puppeteer runs. By doing so, you will see what Puppeteer is doing directly in the browser as the script is running.

The `scrollOptions` variable is an object with two properties (frequency and timing) that we have set with specific measurements.


Next we write our first test for a post on News for "Test Page".

```
  // Test Page
  const testPage = await browser.newPage();
  await testPage.goto('https://news.lndo.site/story/news-release-test-story/');

  await testPage.evaluate(scrollToBottom, scrollOptions);

  await percySnapshot(testPage, 'Snapshot of test page', {
    percyCSS: `.relatedSection { display:none; } .highlightsSection { display: none; } .read-time { display: none; }`,
  });
......
```
Here we define `testPage` as await [browser.newPage()](https://pptr.dev/api/puppeteer.browser.newpage/), which creates a new browser tab or page and returns a Page instance, allowing you to interact with and control the page.

We then call the [goto](https://pptr.dev/api/puppeteer.page.goto/) method on `testPage` and pass in the url that we want the browser to navigate to. In this case it's `https://news.lndo.site/story/news-release-test-story/`. We are using the local environment (Lando) url.

On the next line, we invoke the [evaluate](https://pptr.dev/guides/evaluate-javascript) method on `testPage` and pass in two arguments: `scrollToBottom` which is the scrolling library we required, and `scrollOptions` which is the object containing the scrolling properties we defined earlier.

Lastly, we call the [percySnapshot](https://www.browserstack.com/docs/percy/take-percy-snapshots/snapshots-via-scripts#percy-snapshot-method) method which requires the driver and a name for the snapshot as parameters. You may optionally pass in OPTIONS as a third argument (which we are doing in this example). In the example, we provide an optional percyCSS argument and target specific elements that we want to set to `display: none`. By doing so, we are able to hide those dynamic elements when the screenshot is taken.

In the next block of code, we have our second test, which is for the main menu on the News site. For this test, instead of scrolling the page, we perform a click action to open up the main menu before taking the snapshot.
```
  // Main Menu
  const homePage = await browser.newPage();
  await homePage.goto('https://news.lndo.site/');

  await homePage.waitForSelector('.open-menu');
  await homePage.click('.open-menu');

  const mainMenuSelector = '#main-menu';
  await homePage.waitForSelector(mainMenuSelector);

  await percySnapshot(homePage, 'Snapshot of main menu', {
    scope: mainMenuSelector,
  });
......
```
As with the previous test, we also call the `browser.newPage` method here. In this case, defined as 'homePage`.

We then call the `goto` method to navigate to the News homepage.

Then in the next two lines of code we perform the click action.

First we invoke the [waitForSelector() method](https://pptr.dev/api/puppeteer.page.waitforselector/#parameters) which will return the method immediately if the selector passed to it is rendered. If not, it will wait. In this case we pass in the `.open-menu` selector.

Then we invoke the [click()](https://pptr.dev/api/puppeteer.page.click/) method on `homePage` and pass in the selector. This will perform a mouse click event on the first element with a class of `.open-menu`.

Lastly we assign the `#main-menu` selector as `mainMenuSelector` and wait for it to render. Then we call the `percySnapshot` method to take the snapshot. We pass an OPTIONS argument - mainMenuSelector as the scope. This will limit the scope of the snapshot to encapsulate only the main menu.

Finally, the last block of code is the test for the "Newsletter Page" and the end of the async function.
```
  // Newsletter Page
  const newsletterPage = await browser.newPage();

  await newsletterPage.goto('https://news.lndo.site/newsletter/');

  await percySnapshot(newsletterPage, 'Snapshot of newsletter page');

  await browser.close();
})();
```
This block is similar to the previous two tests, except we don't pass any options to the `percySnapshot` method.

**Running and Testing**

Run the script with the following command:
```
npx percy exec -- node tests/percy.js
```
Make sure that the path matches for your file.

## Typical QA Process

1. You have a new feature or site or concept ready for launch -- congrats!
2. Set up the new code on a staging server and configure it as it would be live for testing
3. Run through all _representative pages_ with your main browser and test all the features for each page. This should reveal any glaring issues. Pay attention to your browser and browser version as you won't need to test that browser/version combination again.
4. Once glaring issues have been resolved, it's time for a full browser compatibility test of _representative pages_ with BrowserStack in accordance with our [Supported Browser Policy](https://github.com/ColbyCommunications/colbycommunications.github.io/wiki/Policies#browser-support).
5. Regression testing - if you're releasing a new feature, we should run a visual regression test with Percy, AND test normal backend content administration. For backend administration, it's important to exhaustively test all the larger functions, like adding blocks, writing text, adding images, publishing/unpublishing, etc.
6. Run automated tests - if the project has automated tests, those should be run/updated. As new features may impact the validity of tests, those tests should be kept up to date. If automated testing runs fail it could be because the proposed feature has affected the state of the app in an intended way, but either way, further investigation of test failure and test updating will need to take place.
6. Google Lighthouse or an equivalent tool should be run to make sure web quality, performance, accessibility, and SEO best practices are being adhered to. During feature releases, it is good to run Lighthouse audits to confirm the new code didn't cause regressions in the performance, SEO, and accessibility scores.

### How to Run Routine Site Maintenance
1. Make sure the [starter](https://github.com/ColbyCommunications/platformsh-wp-starter) is up-to-date. You'll probably need to find out what current versions of global composer packages are and up the versions [here](https://github.com/ColbyCommunications/platformsh-wp-starter/blob/master/project/global/composer.json)
2. Make sure the siteMaintenance.sh file is in your dev root directory locally, where all your Colby site projects are located. You can find the script here: [https://github.com/ColbyCommunications/colby-scripts](https://github.com/ColbyCommunications/colby-scripts)
3. Run the script with the command `./siteMaintenance.js`. It will go through the projects and run the maintenance script in each, pulling in the starter changes
3. Unfortunately some of the sites continue to be slightly unique, so the script may throw errors, like for Admission for example. The maintenance script will automatically pull the starter and create a new maintenance branch in the site.
4. Go through each site folder in git and push the new maintenance branch.
5. After the new maintenance staging site builds successfully, go in and check to see if any of the site specific packages need to be upgraded. The best place to check for these are at `/wp/wp-admin/update-core.php`
5b. Up the versions of the site specific packages in the site repo at `/project/site_specific/composer_requirements.json` and re-run `node scripts/composer_update.js` to pull in the changes to the main composer file in the root of the project. Re push
6. After all deps are upgraded, go into the GH action and check to see if Percy and Cypress ran successfully. If they didn't, maintenance was not a success and we need to figure out why and remediate. Additionally, we need to check the Percy snapshots to see if any differences are found.
7. After everything is looking good, create a new PR dev <- [maintenance branch] and review. You can even use Copilot as the reviewer as well.
8. If everything looks good, merge. The maintenance branch will be deleted automatically.
9. Then merge dev into master after you confirm everything looks good on dev.

* FYI - if you encounter merge conflicts when merging, you may need to reconcile, however, in most cases, you should just accept the changes from the maintenance branch
* sometimes you may need to run `./node_modules/.bin/cypress run --config-file project/site_specific/config/cypress/cypress.config.js --spec project/global/tests/cypress/*` or similar to see why a cypress test is failing in the screenshots at `/cypress/screenshots` in your local site filesystem
* in the case of the Museum, we need to set up a new maintenance git branch in the frontend repo as well, with the same name as the backend. So for example, the new branch will be like `maintenance-06-3-2026`. The reason, is that there are test scripts in the Museum backend repo that assume there is a corresponding FE branch.  

