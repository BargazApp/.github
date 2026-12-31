Last Updated: December 31, 2026 at 2:15 AM PST

# Changelog Formatting and Uses
Often, individual repositories can become outdated relative to current regulations because just because rules are changed doesn't mean individual files like the changelog will be updated to display them. Ideally, they will be updated the next time the repository is updated, but there is a chance that some projects won't need updates for a long period of time or that the developer who edited it didn't know to add the new changes. This changelog gives the most current versioning and changelog format rules, as well as some general document rules.

## General Format:
* All changelogs, readmes, legal files, and other readable files in GitHub should have a "Last Updated: Month Day, Year at TI:ME ?M PST" at the very top. The only exception is copyright licenses since those should not be edited on most occasions, and any edits should have an additional date listed where the "Last Updated" is replaced by "Date Created" and "Date Updated".
* All .md documents should use # for the title or ideas of the document, as well as any headers it uses.
* Any usage of ##, ###, #### is allowed and can be used as a way to make the document easier to understand or organize

## Changelog-specific formatting:
* Version format should be at the top of the document as a direct copy-paste of the version formatting below unless required to be different
* All entries should use ## with "v##.##.## - Mnth DD" and have bullet points rather than paragraphs
* All documents should be, to the best of your ability, easy to read, and not include a bunch of confusing terms or terminology unless needed

### Version formatting: YY.FEATURE.PATCH-NOTE.V.W
- YY = The 2-digit year the feature was introduced
- FEATURE = The feature number from that year
  - When a new feature is released after a new year has started, the feature number restarts at 1
- PATCH = The number of bug fixes, patches, and minor updates since the last feature was added
- NOTE = Optional development status "alpha", "beta", or "error" to indicate an in-progress version
  - "alpha" refers to a version of code yet to be deployed in its proper environment
    - This has been named "dev" in the past but was renamed to comply with SemVer formatting
  - "beta" refers to a version of code actively being tested in its proper environment
  - "error" refers to a version of deployed code that is creating system errors preventing part or all of a system from functioning
- V = Version number of NOTE version, starting at 0
- W = Work-in-progress number, referring to a version that has unfinished code

A feature is when something is added/removed/edited in a major way that changes what the user can do.
- A feature can also refer to a large background change such as a bit migration or a system rework
- A feature can also refer to smaller background changes depending on scale if a project doesn't have a defined "user", such as the core system

Note: A version can still be released with an untested feature as long as said feature is tested to the best of the developer's ability. For example, a feature like BargazBot's livestream alerts for kick might not be able to be 100% tested since a user being monitored would need to start a livestream, and so the version can still be released.

## Repositories and Commits
All repositories should have 2 branches:
* "main"
* "development"
The main branch should include the code actively running on a device.  
The development version should either match the main branch or have more commits while on a "-dev" version  
The only changes that don't require a changelog update or version update are .md file updates
- The change cannot impact services other than displayed information
Note: If you forget to update CHANGELOG.md, package.json, or package-lock.json with a new version, you do not need to make a new version to update it. Just update the forgotten files with the new version information and make sure that if the version is deployed, you ensure your changes are actually deployed.

## Changelog entry format examples and rules:

## v27.1.0-alpha.1.1 - Jan 3
- 1st feature of a new year resets the version, regardless of type of version

## v26.3.2 - Jan 2
- Even though it's a new year, only feature version changes will update the year number

## v26.3.1 - Dec 30
- Hey, the version was released!

## v26.3.1-beta.1.1 - Dec 18
- This means someone deployed code and is in the middle of an update
  - Since this is mid-update, you shouldn't update this project unless you discuss it with the person previously updating it

## v26.3.1-alpha.1 - Dec 17
- This means someone started to develop a minor patch

## Skiping versions for demonstration

## v26.0.0 - Dec 16
- This version should only exist when setting up the very start of a project
