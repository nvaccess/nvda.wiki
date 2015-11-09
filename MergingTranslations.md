# Merging Translations

These instructions are for the translation coordinator and detail how to merge translations from srt into NVDA.

1. Log into pebi and su to nvdal10n; e.g. `sudo su - nvdal10n`
2. `cd ~/mr/srt`
3. Run: `mr up`
4. Run: `mr svn2nvda`[[br]]
 This will generate a fair bit of output, so you may want to capture it in case anything goes wrong; e.g. using `script`.
5. This will create an l10n branch in ~/mr/mainNVDACode. You'll probably want to pull this to a local branch on your system.
 * If you haven't already, you'll need to make sure your ssh public key is registered with nvdal10n. Then:
  {{{
  git remote add l10n nvdal10n@git.nvaccess.org:mr/mainNVDACode
  git fetch l10n
  git checkout -t l10n/l10n
  }}}
 * Otherwise, just checkout and pull the l10n branch.
6. Make any tweaks to the l10n branch if necessary. For a release, you should probably check that it builds just to be safe, although critical errors should be excluded from the merge now.
7. Merge it into master with the --no-ff option. Include the svn revision in the merge commit message. You can get this from the message of any commit of the l10n branch.
8. As nvdal10n on pebi:
 {{{
 cd ~/mr/srt
 svn commit -m "Update metadata after merge to NVDA." */settings
 }}}