# Making an Official Release

The following instructions are for the release manager and detail how to make an official release.

 * If this is rc1, update translations. See [[MergingTranslations]].
 * If this is rc1, reset the rc branch to master. Otherwise, merge rc into master if necessary.
 * If this is a final release, remove the "dev" suffix from the version in source/versionInfo.py and commit this to the rc branch.
 * Create an annotated tag for the release with a "release-" prefix; e.g. release-2011.1beta1.
 * Build and publish the release. On exbi, su to the nvaccess user and do, for example: `nvdaRelease 2011.1beta1`
 * Make a blog post on www.nvaccess.org, placing it in the Development category but not the News category.
  * Use a previous blog post as a base.
  * If this is not the first pre-release, include a list of changes since the last pre-release.
 * Spread the word via the nvda-devel and nvda-translations lists and Twitter.
 * Scan the launcher executable with [VirusTotal](http://www.virustotal.com/). Just submit the direct download URL.

If this is a final release:
 * Mark the release milestone as done on GitHub.
 * Make a blog post on www.nvaccess.org in the News and Releases categories.
 * Post on Facebook.
 * Post to the NV Access News email list.