<!-- Upload: www/install/docs/README.md -->
<!-- Version: 2026-12-30 -->

# Welcome to Mahjong Club

**Do you want it for your club?** Start with [READ-THIS-FIRST.md](READ-THIS-FIRST.md): what you need, what to decide and how to begin. You can try a made-up club at [mahjong-club.se](https://mahjong-club.se).

Mahjong Club is a web application for mahjong clubs around Europe. It follows the Chinese Official rules (MCR) as set out in the WMO Green Book of 2006, together with the additions made by the EMA (European Mahjong Association).

## What it does

Mahjong Club handles a number of parts of a mahjong club's work:

- Scoring during club games
- Scoring for casual games
- The club's own statistics
- The club's blog
- Sign-up for the club's game sessions
- Running the club's own tournaments, including Swiss tournaments and cups
- Running EMA tournaments
- The club's documents, such as minutes and meeting papers
- The club's finances, with membership fees and tournament fees
- A picture gallery, and a page where members buy and sell

Every part can be switched on or off, so a club sees only what it uses.

The app is written in English and comes in eleven languages: English, Swedish, French, German, Dutch, Danish, Norwegian, Finnish, Italian, Spanish and Chinese. A site can offer several languages at once: the main administrator chooses the club's own language and which others visitors may pick, and each member reads the pages and gets the letters in their own language. More languages are added with a language file.

## Translations

Every language except English and Swedish was translated with the help of Claude AI. These translations are temporary: they have not yet been read through by people who speak the language, so some wordings may sound odd or be wrong.

Improvements are very welcome. In the app, administrators find a button for it under Admin → Help → Support and suggestions → Improve a translation, which sends the suggestion straight to us. You can also e-mail info@mahjong-club.se. Tell us the language, where in the app the text is, and how it should read.

## Planned

Riichi, alongside MCR, is planned for a coming version, with no promised date.

## What you need

- A domain of your own
- PHP 8.2 or later; PHP 8.4 is recommended (8.2 gets no security fixes after 31 December 2026)
- A database: MariaDB 10.10 or later, or MySQL 8.0 or later (MySQL 8.0 itself no longer gets security fixes; choose 8.4 if you can). MariaDB is the recommendation, because Mahjong Club is developed and tested only with MariaDB. It is written to work with MySQL too, but we no longer have a MySQL server to test on. If something goes wrong with MySQL, please write to info@mahjong-club.se.

## Updates

Mahjong Club gets updates through GitHub on a running basis. When a new version is out, the club's administrators are told inside the app, and the main administrator installs it with one press. It is also fine to switch the updates off and go on developing the app on your own.

Reporting problems and suggesting improvements is built into the app.

## Who made it

Mahjong Club is built by Claude AI under the lead of Johan Eklund of Varbergs Mahjongsällskap in Sweden. It is distributed free of charge under the GNU General Public License, version 3 (GPL-3.0).

The logos of the EMA and the WMO that come with the app belong to those organisations.

The charts, flags and typefaces in the app were made by others and are free to use. Who made them and on what terms is listed in CREDITS.md.

## No guarantees

Mahjong Club is provided as is, without any guarantees. Each club uses it at its own risk.

## Questions and suggestions

Questions and suggestions for improvements can be sent from inside the app, through GitHub, or by e-mail to info@mahjong-club.se.
