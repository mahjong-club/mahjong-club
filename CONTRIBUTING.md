<!-- Upload: www/install/docs/CONTRIBUTING.md -->
<!-- Version: 2026-12-23 -->

# Contributing to Mahjong Club

Thank you for wanting to make Mahjong Club better. Clubs all over Europe use the same code, so a change made for one club can help all of them. This page says how we work, so that your work can go into the app that everyone gets.

## Talk to us first

Before you start on something larger than a small fix, tell us what you have in mind: open an issue on GitHub or e-mail info@mahjong-club.se. Something similar may already be planned or half built, and we can agree on how it should fit in before you spend time on it.

Small fixes, such as a wrong text, a broken link or a clear bug, can go straight into a pull request.

## One shared app, with modules

We would much rather have your work in the shared app than see a separate copy (a fork) drift apart from it. Separate copies quickly stop getting each other's fixes and security updates.

What one club needs and another does not is built as a **module**, or as a **setting** within one. The main administrator switches modules on and off under Admin → Modules.

- Register a new module in `moduleCatalog()` in `includes/modules.php`, and check it everywhere with `moduleOn('your_module')`. Do not write checks of your own.
- A module that is switched off leaves no trace: nothing in the menus, on the admin page, on the start page, in My pages, in letters or in roles.
- Switching a module off never deletes data.
- A new setting gets a default that keeps today's behaviour, so that no club sees a change it did not ask for.

## The rules for code

**Language**
- All code, names and comments are in English.
- Everything a user sees comes from the language files through `t()` or `tVars()`. No text is written straight into a page.
- Every new text is added to all eleven language files in `lang/`: en, sv, da, nb, de, fr, nl, fi, it, es and zh. If you cannot write a language, add the English text there and say so in the pull request, and we will translate it.
- Texts are written in everyday words for people who are not technical: no codes, abbreviations or technical terms.

**Nothing tied to one club**
- No club names, places, colours or prefixes are written into the code. They come from settings and constants, so that every club can use the same files.

**Security**
- Every form sent with POST, and every AJAX call that changes data, is protected against CSRF with `csrfField()` and `csrfCheck()`.
- All SQL uses prepared statements.
- Everything printed in a page goes through `htmlspecialchars()`.
- Passwords are stored with `password_hash()`, and the session is renewed when someone signs in.
- Sign-in pages are protected against repeated attempts.
- All input is checked before it is used.
- Nothing secret is written to a log: no passwords, codes, tokens or full e-mail texts.
- Sign-in, sign-out and forgotten password work the same way on the club pages and in both tournament templates, and they all call the same shared functions. Security logic is never written again inside a tournament file.
- All e-mail is sent through the shared functions, so that every letter is logged and can be read afterwards.

**Phone and computer**
- Every page works on a phone (from 320 px wide) and on a computer, without scrolling sideways.
- Follow WCAG 2.2 AA: visible focus, labels on fields, enough contrast, and tap targets of at least 24 × 24 px.

**The database**
- MariaDB is the reference. Also check MySQL 8 when you can.
- MariaDB does not allow `LIMIT` inside `IN`, `ALL`, `ANY` or `SOME` subqueries.
- A change to the database is a new numbered migration in `install/migrations/`. It must do no harm when it runs twice. Never change a migration that has been released.

**Tournaments**
- Tournament pages are made from the templates in `tournament/_template/files/` (EMA tournaments) and `tournament/_template/files-club/` (club tournaments). Change the template, not a copy in a tournament's folder. Existing tournaments get the change with *Update from the template*.
- Database changes for tournaments go in the template's SQL file (`migration-club.sql.tpl` and its EMA counterpart), so that *Update from the template* can add them.
- Results, placements and statistics must never change for tournaments that have already been played.

## Every file

Each PHP file has, in its header:

```
 * Upload:      www/path/to/file.php
 * Version:     YYYY-MM-DD
```

A second version on the same day is written `YYYY-MM-DD - version 2`. A short note under the version line says what changed and why.

The very last line of each PHP file is:

```
<?php /* Upload: www/path/to/file.php */ ?>
```

Run `php -l` on every PHP file before you send it.

## Pull requests

- Keep each pull request to one subject.
- Describe in ordinary words what it does, why, and how you tested it. Use a copy of a real club's database when you can, never the live site.
- List new settings, new texts and any database migration.
- Say which pages you looked at on a phone and on a computer.

## Security problems

If you find a security problem, please do not open a public issue. E-mail info@mahjong-club.se instead, and we will fix it before anything is made public.

## Licence

Mahjong Club is free software under the GNU General Public License, version 3 (GPL-3.0). What you contribute is released under the same licence. You may use, change and share the app, and even sell it. Anyone who receives the app from you must also get the source code under the same licence.
