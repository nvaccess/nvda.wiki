# Note this process is no longer necessary, the rest of this document is kept as an archive


The documentation files of NVDA (`userGuide.html`, `keyCommands.html` and `changes.html`) are generated from txt2tags source files (`*.t2t`). For each language, a configuration file `locale.t2tconf` allows to perform additional customization of the generated html files.
More specifically, a file allowing to define the language of the html page (used by screen reader's voice when reading it) and its text direction has been introduced for the English locale and should be adapted for the other ones.

Here are some indications on how to adapt this file to your language.

### Get the file
Copy the English `locale.t2tconf` file as a startup point.

You can get the file `locale.t2tconf` from the beta branch in NVDA's Git repository. The file is located at `user_docs\en\locale.t2tconf`.

If you do not use Git, you may also get the file from another language in the SVN screenreadertranslations (SRT) repo, e.g. `fr\locale.t2tconf`, or use [this direct link](https://raw.githubusercontent.com/nvaccess/nvda/beta/user_docs/en/locale.t2tconf).

Copy this file to your language folder in the SRT repo: `<langCode>\locale.t2tconf`

### Edit the content
The file contains the following line:
`%!PostProc(html): ^<HTML>$ <HTML lang="en" dir="ltr">`

The "lang" attribute defines the language of the HTML. Replace "en" with your language code, e.g. "es" for Spanish, "tr" for Turkish, etc.

The "dir" attribute defines the writing direction of your language. It may be "ltr" for left-to-right or "rtl" for right-to-left. Update it if needed.

When you're done, commit your files on SVN.

### Going further

The `.t2tconf` allows much more customization. Some languages have already taken advantage of it, e.g. Arabic. However it is out of the scope of this wiki. If you perform additional customization, please add comments to your file (using `%`)
