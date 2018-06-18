# Release Process

This document provides rough guidelines for the process of developing NVDA releases. All current and potential developers and translators should read and follow this document. These guidelines may be broken under special circumstances. Any concerns should be discussed with the lead developers: Mick Curran (@michaelDCurran) and Reef Turner (@feerrenrut).

## Release Workflow
This is the general release workflow. Information for specific community groups is provided in later sections.

### Development
* Work should be done in topic branches.
* A topic branch should be submitted for inclusion using a pull request.
* All pull requests must be reviewed by one of the lead developers.
* "master" is the mainline branch for NVDA development. Once a pull request has been reviewed and approved by at least one lead developer and all build checks have passed, it will be squash merged into master.
* 5 weeks before a release, a "beta" branch will be created from a commit on master dated at least 1 week before the current tip. In other words, beta will be created pointing at master 1 week back, which ensures that any pr that makes it to beta has already been on master for at least 1 week. New pull requests may be considered for squash merging straight to beta, if and only if they are addressing a bug introduced in the current release cycle or a critical Operating System change out of our control.
* If it is identified that a merged pull request in the current release cycle is causing a bug, the pull request will be reverted from the highest branch it reached (e.g. if it was identified in beta then it is reverted directly from beta). The higher branch will be eventually merged back into the lower branch reverting the pull request there as well.
* If a pull request is reverted from beta or rc, it is more than likely any new pull request replacing it will not get into the current release.

### Translatable String Freeze
* 3 weeks before the release is due, the beta branch will enter a translatable string freeze for 2 weeks. That is, no changes to text strings that affect translations are allowed. Minor spelling or grammatical fixes may be made to documentation files, but gettext strings in the code should not be changed at all.
* Only critical bug fixes and translation updates should be committed to the beta branch at this stage.

### Release Candidate
* After the translatable string freeze, the "rc" branch will be created based on the beta branch.
* The first release candidate will immediately be released from the rc branch.
* After this, only critical bug fixes should be committed to the rc branch.
* Subsequent release candidates may be released.
* The final release can only be made if there have been no commits and at least 1 week since the last release candidate.

### Representation on GitHub
* For most items, an issue will be filed and discussed before a pull request is submitted.
* If priority should be given to an issue for inclusion in a specific release, its milestone should be set to the appropriate release milestone (e.g. 2014.4).
* Once a pull request is squash merged to the master branch, the milestone for the issue (if any) and pull request should be set to the next release milestone (e.g. 2013.2) and it should be closed as fixed.
* Issues/pull requests for bug fixes for an rc should have their milestone set to the relevant release (e.g. 2013.2).

### Scheduled Releases
* Generally, final releases will be due around 22 February, 22 May, 22 August and 22 November. The exact date for each release will be determined by the lead developers.

### Maintenance Release
* Under rare circumstances, a maintenance release (e.g. 2013.1.1) may be made.
* A maintenance release may only include fixes for crashes and major security issues.
* Maintenance releases are made from the rc branch.

## For Developers
* GitHub issues should be created for most issues and discussed first before submitting a pull request. However, some trivial changes might not require an issue first. See [[Contributing]] for details.
* Work should be done in a separate topic branch.
* Any relevant documentation should be included in the topic branch.
* New commands, drivers, settings, dialogs, etc. must be documented in the User Guide.
* Topic branches should be submitted as pull requests against master, unless a lead developer has specifically requested  the pull request be made against beta or rc in the case of addressing bugs introduced in the current release cycle. 

## For Translators
* All translation should be based on the beta branch.
* Translators should ensure their translation is up to date a day before the translatable string freeze ends in order for it to be included in the upcoming final release. The lead developers will announce the deadline when the freeze begins, but it will generally be close to UTC 00:00 on 14 February, 14 May, 14 August and 14 November. Work submitted after this time will not be included in the upcoming release.

## For Testers
* The beta branch is beta quality. It includes code that will be in the next release and has been tested without reported issues for at least a week.
* The master branch is bleeding edge. It includes code that is being tested for possible inclusion in upcoming releases, but it may not yet be tested much (if at all) and there may be major bugs.