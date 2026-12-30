<!-- Upload: www/install/docs/INSTALL.md -->
<!-- Version: 2026-12-29 - version 2 -->

# Installing Mahjong Club

This guide is written for club members who are not programmers. You need about half an hour, the login to your web hotel, and the details of an empty database.

## Before you start

You need:

- **A domain** with a web hotel, for example `yourclub.example`, with **https** switched on (most web hotels offer a free certificate).
- **PHP 8.2 or later.** PHP 8.4 is recommended. PHP 8.2 gets no security fixes after 31 December 2026, so choose a later version if your web hotel has one. The installation checks the version for you.
- **An empty database:** MariaDB 10.10 or later, or MySQL 8.0 or later. Choose MariaDB 10.11, 11.4 or 11.8, or MySQL 8.4, if you can: they still get security fixes, which MySQL 8.0 does not. MariaDB is the recommendation, because Mahjong Club is developed and tested only with MariaDB. It is written to work with MySQL too, but we no longer have a MySQL server to test on. If something goes wrong with MySQL, please write to info@mahjong-club.se. Write down four things from your web hotel: the database server, the database name, the database user and its password.
- **An e-mail account** for the club, if the site is to send mail (sign-ups, reminders, forgotten passwords). Write down its server, port, user name and password. This can also be filled in later.
- A way to **upload files**: the web hotel's file manager, or an FTP program such as FileZilla.

## The quickest way: one file (from version 1.1)

Instead of uploading hundreds of files, you can upload a single file and let it fetch the rest:

1. On the releases page (https://github.com/mahjong-club/mahjong-club/releases), under the newest release, open **Assets** and download **install.php**.
2. Upload **install.php** to the web hotel's folder for your domain - the same folder where the site's start page should be. Upload only this file, not the folder www from the zip file as well: you use one or the other.
3. Open `https://yourclub.example/install.php` in your browser.
4. The page asks for an **installation code**. It has just made a file called `setup-code.php` in the same folder. Open that file with your FTP program and type the code that stands after `CODE:`. This proves that it is you who has access to the website's files - otherwise a stranger who found the address could install first.
5. The page checks that the web hotel can do the job, fetches the newest version from GitHub, checks that it really is signed by the makers, and puts every file in place. Then it removes itself.
6. Click **Continue to the installation** and go on with Step 3 below (the code is already done).

If the page says something is missing (for example that it may not fetch files from the internet), use the ordinary way below instead.

## Step 1: Download

1. Go to the releases page: https://github.com/mahjong-club/mahjong-club/releases
2. Under the newest release, open **Assets** and download **mahjong-club-X.Y.Z.zip** (X.Y.Z is the version number). Do not take "Source code" - that is not the program.
3. Unpack the zip file on your computer. You get a folder `mahjong-club-X.Y.Z` with a folder `www` in it, and these documents.

## Step 2: Upload

1. Open the folder **www**.
2. Upload **everything inside www** to the web hotel's folder for your domain - the folders `admin`, `includes`, `lang` and so on, and the files such as `index.php`. Do not upload the folder `www` itself.
3. It is many hundreds of files, so it can take several minutes. Wait until the upload has finished completely before you go on.

If your domain shows a page from the web hotel saying the domain is "reserved" or "parked", the domain is not yet connected to the folder. Connect it in the web hotel's domain settings and wait a few minutes.

## Step 3: Run the installation

Open `https://yourclub.example/setup.php` in your browser.

First the page asks for the **installation code**: it makes a file called `setup-code.php` in the same folder as setup.php. Open that file with your FTP program and type the code that stands after `CODE:`. Only somebody who can see the website's files can read it, so nobody else can install your site before you. The file is removed when the installation is done. (If the web hotel does not let the page make files, it asks you instead to create an empty file with a name it shows you.)

Then the page takes you through six steps:

1. **The server** - the page checks PHP and its parts, and that it may write to the folders it needs. Everything marked as required must be green.
2. **The database** - fill in the four database details. The page tries them at once.
3. **The club** - the club's name (in your language and in English), the letters in front of member numbers (2 to 6 letters, for example `ABC`, giving ABC0001, ABC0002 ...), town, country, the club's own language and which other languages visitors may choose, time zone, colours, the site's address, your country's EMA number series if you know it, and what the site will be used for: a club with everything, only club games and statistics, only tournaments, one single tournament, a national organisation, or your own choice of parts. You can change this later under Admin > Administration > Modules. The EMA ranking is off from the start; switch it on there when EMA has given you permission.
4. **E-mail** - the address the site sends from, and the e-mail server's details (server, port, encryption, user name and password). You can skip this step and fill it in later.
5. **The main administrator** - the first account: name, e-mail, user name and password (at least 10 characters). This account can do everything, including installing updates.
6. **Install** - the page shows a summary. When you press Install it builds the database, creates the main administrator, puts in the standard logo and writes the settings file `config.local.php`.

If the web hotel does not let the page write `config.local.php`, the page lets you download it instead. Upload it to the same folder as `index.php`.

When the page says it is done, the installation page closes itself for good. Log in with the main administrator.

## Step 4: First things to do

Everything is reached from **Admin > Administration**, a page of cards in groups.

- **Logo:** Admin > Administration > The logo (as main administrator). Choose one picture and the site makes every size it needs, also for the browser tab, the home screen and shared links.
- **On the home screen of a phone:** members can add the site as an icon that opens without the address bar. `home-screen.php` shows how, and there is a link to it at the bottom of every page. The name under the icon is chosen on the same page as the logo. The address must begin with https.
- **Notices in the phone:** nothing to set up. Everybody turns them on for themselves under My pages > Notices, and can send a test there. The server must be allowed to reach the browser makers' servers (Apple, Google, Mozilla, Microsoft) over https. The key the site signs with is made by itself and kept in the database; if it is lost, everybody has to turn notices on again.
- **Colours:** System settings. Text in the menus and headings is made readable automatically, whatever colours you choose; you can also choose those colours yourself.
- **Languages:** The site's languages, under System settings. Changing the club's own language later needs an extra confirmation.
- **E-mail:** if you skipped it during the installation, fill it in under System settings, and send yourself a test (for example with Forgot password).
- **Texts:** the start page and About the club are edited from The start page and the page itself; the standard letters under Letter texts.
- **Members:** create accounts under Users.

## Keep it safe

- `config.local.php` holds your passwords. Never send it to anybody, and keep a copy in a safe place.
- Take **the club's own backup** now and then: Admin > Backup (as main administrator). It holds the database, the pictures, the documents and the settings, but not the program, and is what you need if the site is lost. Keep it somewhere safe that is not the web hotel. When you ask for help, send the "Copy without personal data": the people in it are made up. The other copies hold your members' names and addresses.
- **Switch on the sign-in code for the main administrator:** Admin > Administration > "Sign-in code for the main administrator". After that, signing in as main administrator also needs a six-digit code that the site e-mails to the account. The page sends you a test code first, so it can only be switched on when the site's e-mail works.
- **If the e-mail stops working** while the code is switched on, the main administrator cannot finish signing in. Whoever looks after the files on your web hotel can then open `config.local.php` and add this line just above the last line of the file:

  `define('MAINADMIN_LOGIN_CODE_OFF', true);`

  Signing in then works with the password alone. Remove the line again once the e-mail works.
- Admin > Administration > "Failed sign-ins" lists accounts where somebody has typed the wrong password 10 times or more in 48 hours. The main administrator also gets an e-mail about it.

## If the site is lost, or moves to another web hotel

You need the club's own backup (above) and an **empty** database.

1. Install the newest version as in steps 1 to 3. An older backup is brought up to date by itself; a backup from a newer version is refused.
2. When the installation asks for the club's details, press **I have a backup** and choose the zip file. Do not unpack it. It is sent in small pieces, so the web hotel's limit for uploaded files does not matter. A very large file can instead be put in `www/install/restore/` with your file program.
3. Check the club's name and the date, and press **Put back the backup**. Leave the page open until it says it is done.
4. Log in as before, with the same user names and passwords.

The password to the mail server is never in the backup. Fill it in when the page asks, or later under System settings. If you leave it out, the sign-in code by e-mail is switched off so that nobody is locked out; switch it on again when the e-mail works.

What does not come back: changes you have made yourselves in the program files or in a tournament's pages (the pages are made anew from the template), the club's logs outside the database, and the gallery's films unless you ticked them when the backup was made. If you change program files yourselves, take the full backup as well.

## Updates

New versions are announced inside the app. See UPGRADE.md.

## Help

Use Support and suggestions under Admin > Administration, the GitHub page, or e-mail info@mahjong-club.se. Mahjong Club is provided as is, without guarantees; each club uses it at its own risk.
