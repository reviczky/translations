# Welcome to the Inkscape translations repository!

This repository contains Inkscape translations.

It is synchronized with a [Weblate](https://weblate.org) instance, hosted here :

<div align="center">

---
 
# https://translate.inkscape.org

--- 
</div>


This website provides an overview of translatable strings, translation statistics, and an easy-to-use web interface to contribute to translations!


## Contacts and help
 - Chat: [#team_translation](https://chat.inkscape.org/channel/team_translation) 
 - Mailing-list : [inkscape-translators](https://lists.inkscape.org/postorius/lists/inkscape-translator.lists.inkscape.org/) - Make sure you are fully subscribed to the mailing list before sending an email or it will not be sent to the list


## Update process

### 0. Introduce yourselves to fellow translators

To coordinate with other translators for your language, please introduce yourself to the ML and join the chat mentioned above :) In some cases, we did not have a translator for your language for a long time, for other languages we have an active translator community happy to help you started!

### 1. Create a Gitlab account and login to Weblate

You will need a Gitlab account to login into Weblate. If you are unable create one for some reason, please contact us on the chat.

Then, just go to https://translate.inkscape.org and login with your account :) 


### 2a. Translate: Option 1: from Weblate

On https://translate.inkscape.org , select your language, and start translating right there online!

### 2b. Translate: Option 2: With a translation software (poedit, etc)

You can download the latest po file from Weblate and use it in your favorite translation software. You can then upload it into Weblate (`File → Upload translation` menu). 

> [!caution] MRs
> The preferred way of contribution is to upload the file in Weblate.
> You can still submit it directly in the git repository through a MR, but the behavior will be to forcibly replace the current set of translated strings, while the default behavior when uploading to weblate is to merge the newly translated strings into the already translated weblate strings (preventing accidental loss of work) - please only go that route in the absence of alternatives.

### 3. Testing your translation

 1. When you have a `.po` file (directly with a translation software, or you can download it from weblate), you can ask a translation software to produce a `.mo` file. Rename it to `inkscape.mo`

 1. Replace that file in your installation of Inkscape, usually under `<install path>/locale/$YOURLANGUAGE/LC_MESSAGES/inkscape.mo` where the install path is listed in `Edit > Preferences > System > Inkscape Data` within Inkscape.

 1. You should see your strings when launching Inkscape !

> [!note] Notes
> You cannot easily edit/replace this file in dmg, Appimage, or flatpak versions of Inkscape.
> 
> You might need admin privileges for versions installed with msi, exe, or a package manager.
> 
> Make a backup of the previous file if you want to be able to cancel that change.

### Branches

 - The `readme` branch only contains this README, as a repository landing page
 - Release branches are named after their main version, e.g. `1.4.x`
 - The `master` branch contains the latest development code, and may contain strings that will change before release.
 - The translation of different branches is an independent process, and not automated. You can import the work done in a branch into a different branch. So if you want to translate the next release (`Inkscape 1.4.3`), make sure your translations are in the `1.4.x` branch!

### Documentation

Documentation is handled in the [Documentation](https://gitlab.com/inkscape/inkscape-docs/documentation) repo, in sync with its weblate components.

## LICENCE: GPL-2.0-or-later
Just like the rest of the Inkscape source code, this repository is available under the GNU General Public License, version 2 or later.

## (for Devs) "I made a typo fix in the source and don't want to fuzzy all its translations"

If you make a change in a translatable string in the Inkscape source code, it will get a different `msgid` in the translations, and become *fuzzy*. You can avoid this and keep all previous translations active :
 - Prepare a MR to this repo with a search-and-replace of the string in all po files
 - Link this MR as a dependent MR in your MR
 - Make sure both MRs are merged at approximately the same time

If you did change the meaning, wording, or presentation of the string, DO NOT do this - You'll want translators to decide how to translate.

## (for Maintainers) — Branching

 - Once a branch is retired, we can delete the corresponding elements from Weblate.
 - When branching a new release branch (`1.5.x` for instance), one should:
   - branch master into the new branch in this repo
   - branch master into the new branch name in documentation repo
   - create the new component hierarchy on weblate pointing to the new branches.

## (for Maintainers) — Releases

The main point will be around timing coordination. At the deadline,
 - Force the translations into commits in Weblate
 - Push weblate changes to this repo
 - Wait for the translations-weekly job to happen, or force it to run (or make it manually), to update the submodule.

> [!warning]
> Weblate works with a clone of the repo it pushes to (this repo, and the documentation repo), so any operation that will conflict with this, even more so if rebase or history change is involved, will need manual intervention on the weblate side.




