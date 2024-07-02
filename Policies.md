These are not official Colby policies, as in they're not represented in the College's [Policy Library](https://www.colby.edu/people/offices-directory/general-counsel/colby-policy-library/), but they are policies that operationally we abide by.

## **Browser Support**
Colby College will support the latest two (2) versions of Chrome, Firefox, Safari, Edge, and browsers with greater than 1% of global market share (iOS, Android, Opera, etc).

## **Device and Operating System Support**
Colby College will support any device that can run a supported browser. Although Colby’s web features are built to support the latest in responsive design, devices with small screens may have limited functionality.

## Semantic Versioning
We will use [semantic versioning](https://semver.org/) via git tags to provide version information for software. Semantic versioning follows the structure `1.0.0` or _major_._minor_._patch_ to bring more meaning to the differences between each version. Semantic versioning works extremely well with Composer and NPM.

## **Secrets**
Secrets like API keys and other tokens should not be stored in the code. Instead, they should be injected from an external source into a project to then be used by the code.

Platform.sh (if using) has a way to add variables through the project UI. For instructions on how variables work, visit [https://docs.platform.sh/development/variables.html](https://docs.platform.sh/development/variables.html).

## **Code Reuse**
To keep code modular, we should try to break functionality out into reusable components wherever and whenever possible. The type of component may vary depending on context. For example, we may choose to use JS in some contexts and PHP in others.

## **Quality Assurance, Manual & Automated Testing**
Quality assurance testing, manual and/or automated, is to be done on each new feature, bug fixes, and updates of any kind (dependency/plugin/theme).

## **Documentation**
* **Developer**
  * Developer documentation should include all the instructions that a developer needs in order to use a feature or piece of software. Examples of this can be installation instructions, examples of function calls and arguments, component props, changelogs, general usage examples. Comprehensive developer documentation should be completed before a feature is released, ideally. Developer documentation should be stored in a readme alongside the code in GitHub.
* **User**
  * User documentation includes all usage instructions for editors and other non-technical administrators in order for them to use a particular feature inside content or a CMS. User documentation is to be stored on another site, like Google Drive or Storybook, and then linked to.


