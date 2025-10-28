# Inkscape translations

This repository contains Inkscape translations.

It is synchronized with a [Weblate](https://weblate.org) instance, hosted here :

<div align="center">

---
 
# https://translate.inkscape.org

--- 
</div>


This website provides an overview of translatable strings, translation statistics, and an easy-to-use web interface to contribute translations!


## Contacts and help
 - Chat: [#translators](https://chat.inkscape.org/channel/team_translation) 
 - Mailing-list : [inkscape-translators](https://lists.inkscape.org/postorius/lists/inkscape-translator.lists.inkscape.org/)


## Update process

> [!warning] Coordination
> Make sure to coordinate your work with the other translators for your language!

### Option 1: from Weblate

Just login on https://translate.inkscape.org with your gitlab account, select your language, and start translating!

### Option 2: With a translation software (poedit, etc)

You can download the latest po file from this repo and use it in your favorite translation software. You can then upload it into Weblate (`File → Upload translation` menu). 

> [!caution] MRs
> You can still submit it directly in the git repository through a MR, but the behavior will be to forcibly replace the current set of translated strings, while the default behavior when uploading to weblate is to merge the newly translated strings into the already translated weblate strings (preventing accidental loss of work)

### Branches

 - Release branches are named after their main version, e.g. `1.4.x`
 - The `master` branch contains the latest development code, and may contain strings that will change before release.
 - The translation of different branches is an independent process, and not automated. You can import the work done in a branch into a different branch. So if you want to translate the next release (`Inkscape 1.4.3`), make sure your translations are in the `1.4.x` branch!

## LICENCE: GPL-2.0-or-later
Just like the rest of the Inkscape source code, this repository is available under the GNU General Public License, version 2 or later.

