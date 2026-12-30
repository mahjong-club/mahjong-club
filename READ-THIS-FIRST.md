<!-- Upload: www/install/docs/READ-THIS-FIRST.md -->
<!-- Version: 2026-12-30 -->

# Read this first: what you need to start using Mahjong Club

For the club that wants its own site. You do not need to know any programming. You do need to be able to log in to a web hotel and upload a file.

**Time:** about half an hour when everything in the list below is ready.
**Cost:** Mahjong Club is free. You pay for your own domain and web hotel.

## Try it first

At [mahjong-club.se](https://mahjong-club.se) there is a made-up club to play with. The page shows how to sign in, both as an administrator and as a player. Everything is reset every night, so you cannot break anything.

## 1. Get these from your web hotel

Do you have a web hotel already? Ask them whether it has what is needed. If you are choosing one, send them this list.

- [ ] **A domain**, for example `yourclub.example`, with **https** switched on
- [ ] **PHP 8.4** (8.2 is the oldest that works, but it gets no security fixes after 31 December 2026)
- [ ] **An empty database**, MariaDB 10.11, 11.4 or 11.8. MySQL 8.4 should work too, but we test only with MariaDB
- [ ] **A way to upload files**: the web hotel's file manager, or a program such as FileZilla
- [ ] **An e-mail account** for the club, for example `info@yourclub.example`

**Do you already have a website on the domain?** Do not install on top of it. Use a new domain or a subdomain, such as `app.yourclub.example`, with a folder and a database of its own.

Write down these details. Keep them safe and never send them to anybody, not even to us:

| Database | E-mail |
|---|---|
| Server | Server for sending (SMTP) |
| Name | Port |
| User name | User name |
| Password | Password |

## 2. Decide these things in the club

- [ ] **Who is the main administrator?** One person installs the site and its updates. Choose somebody else who also knows where the passwords are kept.
- [ ] **The letters in front of the member numbers**, 2 to 6 letters. `ABC` gives ABC0001, ABC0002 and so on. Choose with care: every member gets such a number.
- [ ] **The club's own language**, and which others visitors can choose. There are eleven.
- [ ] **What the site is for:** everything, only club games and statistics, or only tournaments. You can switch parts on and off later.
- [ ] **A logo and two colours.** These can wait.

**Personal data:** the club is responsible for its members' details on its own site. Decide who may see them, and read through the site's page about personal data so that it fits your club.

## 3. Install

1. Go to the [releases page](https://github.com/mahjong-club/mahjong-club/releases). Under the newest release, open **Assets** and download **install.php**.
2. Upload that one file to the folder of your domain.
3. Open `https://yourclub.example/install.php` and follow the page. It fetches the program and then asks for the details you have collected.

Every step is explained in [INSTALL.md](INSTALL.md), and so is what to do if something stops.

## 4. The first week

- [ ] Send yourself a letter with **Forgot password**, to see that the e-mail works.
- [ ] Switch on the **sign-in code for the main administrator**.
- [ ] Add the logo, and write a few lines about the club.
- [ ] Create accounts for three or four members, and play one real game with the app before you invite everybody.
- [ ] Take the first **backup** and keep it somewhere other than the web hotel.

After that the site tells you when there is a new version, and the main administrator installs it with one press.

## Help

Write to info@mahjong-club.se, in English or Swedish. Tell us the address of the site, which step you are on and what the page says. **Never send passwords.**

Mahjong Club is provided as is, without guarantees. Each club uses it at its own risk.
