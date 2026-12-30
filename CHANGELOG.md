<!-- Upload: www/install/docs/CHANGELOG.md -->
<!-- Version: 2026-12-30 -->

# Changelog

What has changed in each version of Mahjong Club. The newest version is at the top.

## 1.5.1 - 2026-12-30

- Fixed: visitors who were not signed in saw no standings on the big screen, in the live results on the phone or in the prize ceremony.
- Fixed: archived tournaments can show their standings and prize ceremony on those pages again.
- Fixed: PHPMailer 7.5.3, the tool that sends the letters.
- Updating: nothing to do after the update. The database is not changed, and your tournaments do not have to be updated from the template.

## 1.5.0 - 2026-12-28

- New: notices in the phone or computer - a game waiting for your OK, an event tomorrow, a changed seat or time. Everything is off until each player turns it on.
- New: put the site on the home screen of a phone, with the club's own icon.
- New: upload the club's logo - the tab icon, the home screen icon and the picture for shared links are made from it.
- New: bold, headings, lists and links in blog posts and events, and a "Choose picture" button.
- New: a list of clubs to choose from, and a question when a name is written in capitals or small letters only.
- New: tournament players without membership - they can play tournaments without counting as members or in the club statistics.
- New: for national organisations - pages of your own in the menu, a page with local clubs, tournaments held by others, and the word federation instead of club.
- New: the club's own backup, which can be put back when Mahjong Club is installed on a new web hotel.
- New: a backup without personal data, for when somebody else needs to look at a problem.
- New: an email to the administrators who want it when there is a new version.
- New: "Is that right?" when a hand of more than 100 points is entered.
- New: an administrator can start the game for any table, also in EMA tournaments and club championships.
- New: safer copying of an earlier tournament, and administrators can create club championships.
- New: a warning when PHP or the database no longer gets security fixes.
- Privacy: visitors who only read the site get no cookie. The files that keep people signed in are cleaned up every hour.
- Security: an address on the page Games could be used to put code into the page. Fixed.
- Security: PHPMailer 7.5.2 and Chart.js 4.6.4, technical errors go to the log instead of the page, and links to other sites are checked.
- Fixed: merging two accounts brings along everything that belongs to them.
- Changed: accounts with a Club-ID but without the box for member can no longer open the pages for members.
- Updating: press "Update the database" (migrations 0021-0025), then run "Update from the template" for your tournaments.

## 1.4.1 - 2026-12-28

- Fixed: the picture shown when it is time to change seats could be misread. The names now stand where the players sit before the change, every arrow has the colour of its player, and the table is turned the same way as in the scoring apps.
- Updating: nothing to do after the update. The database and the tournaments are not changed.

## 1.4.0 - 2026-12-27

- New: Modules - choose which parts of the site you use, with five ready-made choices, also during installation.
- New: a simpler menu, built from the parts that are switched on.
- New: larger text in the scoring apps, and the hand list opens after every hand with a button back to the table.
- New: winning hu, seat change and the Edit button in the club app, and a statistics page for winning hu.
- New: every combination has a button of its own when you choose the winning hu, so the statistics can tell them apart.
- New: finances - expense claims with receipts, travel allowance, one receipt on several verifications, a year-end report to print, a choice of currency and of who may read the finances.
- New: players from outside the club can be left out of the club statistics.
- New: placement points in club tournaments.
- New: a free game can be ended and removed from the phone.
- New: permissions for a tournament are removed when it is archived.
- Accessibility: visible keyboard focus, better contrast, room for small phones, error messages that are read out, and scoring with the keyboard only.
- Security: names in the club statistics are escaped, hidden players are never named in the records, stricter file permissions, no secrets in backups made without passwords.
- Security: player names are always shown as plain text in the scoring apps.
- Fixed: new accounts, applications and registrations suggest the club's own country instead of Sweden.
- Updating: press "Update the database" (migrations 0019-0020), then run "Update from the template" for your tournaments.

## 1.3.0 - 2026-12-17

Recommended update. Includes security fixes.

### New
- Winning hu: in the free score counter and the tournament app you can mark the combination(s) a hand was won with (optional, several allowed). The table shows the last winning hand, the list the best hand and the highest winning hu, and each tournament's statistics page lists the combinations taken and by whom.
- Seat change: after hands 4, 8 and 12 a box shows who moves to which seat.
- Edit button: the hand list opens read-only; "Edit" shows the pencil and bin on each hand and penalty, "Done" hides them again.
- Late OK: a player can confirm a game also after it has been approved.
- Gallery: films in albums.
- Team page with player profiles for the club's competition team.
- Awards for earlier years.
- Members can stop playing (hidden when registering games, kept in the statistics), and the main administrator can anonymise an account that has a history.
- Deleting a tournament can also remove the test accounts used only in it.
- Event reminders give up after three failed tries and administrators get a notice.
- Better titles and descriptions for search engines, robots.txt with the sitemap, compression and caching of static files.
- The release build page lists every file changed since the last release before you sign.

### Security
- Names and places are cleaned of code-like characters when an account is created.
- Older pages in some tournaments escape player names.
- The release build page checks the role against the database.
- Less personal data is kept: meal answers, allergies and registration comments are removed 60 days after a tournament's last day; letters to deleted accounts are removed from the logs; names are no longer put in the subject of sign-up notices.

### Fixed
- Approving a game in tournaments with older hand tables.
- Awards could only show the current month of the current year.

### Updating
- Use "Update" in the administration, then press "Update the database" (migrations 0014–0018) and run "Update from the template" for your tournaments.

## 1.2.1 - 2026-12-06

- Minor corrections

## 1.2.0 - 2026-12-04

## 1.1.0 - 2026-11-30

## 1.0.0 - 2026-11-27

The first public release of Mahjong Club.

Version 1.0.0 is a starting point and a club starts by installing 1.0.0 from scratch with install/docs/INSTALL.md. README.md describes what the program does.

### Security
- The main administrator can be asked for a six-digit code by e-mail every time they sign in, besides the password. It is switched on under Admin > Administration > "Sign-in code for the main administrator", only after a test code has arrived. The code is good for 10 minutes and never appears in the mail log.
- "Failed sign-ins" on the Administration page lists accounts where the wrong password has been typed 10 times or more in 48 hours without a correct sign-in in between, whichever name the account was typed with (username, e-mail, Club-ID or EMA number). The main administrator gets an e-mail about such an account, at most once every six hours.
- The secret key that signs releases is no longer kept on the server that builds them. It is pasted in from a password manager for each build.

### Languages
- Nine languages: French, German, Dutch, Danish, Norwegian, Finnish, Italian, Spanish and Chinese (simplified). A club turns on the ones it wants under System settings. Mahjong words follow each language: the fan names are the Green Book names in English, except in Chinese, which uses the original Chinese names.