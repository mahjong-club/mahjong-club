<!-- Upload: www/install/docs/UPGRADE.md -->
<!-- Version: 2026-11-24 -->

# Updating Mahjong Club

## How you find out

Once a day the site asks GitHub whether there is a newer version. When there is, every administrator sees a yellow box at the top of the pages: "Version X.Y.Z of Mahjong Club is available".

- The **main administrator** gets the button **Install the update**.
- Other administrators are told that the main administrator should install it as soon as possible.

The button **Check now** (Admin > Update the database, or the update page) asks GitHub straight away.

## Installing an update with the button

Choose a time when nobody is playing - never in the middle of a tournament.

1. Press **Install the update** in the yellow box. The page tells you what will happen.
2. Tick the box that you have chosen a time when nobody is playing, and press the button.
3. The site then, all by itself:
   - downloads the new version and checks that it really comes from the makers of Mahjong Club and that nothing in it has been changed - if anything is wrong it stops, and nothing on the site has changed
   - closes the site for everybody except you; visitors see "yourclub.example is being updated. Please wait a moment - we'll be right back!"
   - keeps a copy of every program file it replaces or removes
   - puts the new files in place - if something goes wrong, the old files are put back
   - makes the database changes that come with the new version, after saving a copy of the database
   - opens the site again and shows what was done

It usually takes less than a minute.

**Never touched:** the settings file `config.local.php`, the club's pictures (`img/`, `uploads/`), members, games, sign-ups, and the club's tournaments. A tournament keeps its own pages; when the update brings better tournament pages, a box tells the administrators, and **Update from template** gives the tournaments the new pages when it suits you - never during a tournament.

Program files that are no longer part of the new version are removed, unless they have been changed on your server.

## Undo the update

If something stopped working after an update, the main administrator can press **Undo the update** on the update page. The program files of the previous version are put back. The database is left as it is, so nothing saved since the update is lost.

Some updates change the database in a way the previous version cannot handle. Then the update cannot be undone, and the update page says so instead of offering the button. If something is wrong after such an update, report it, and it is put right in the next version instead.

Then please tell the makers what stopped working (Support and suggestions, under Admin > Administration), so it can be put right in a coming version.

## If an update stopped half way

If the server stopped in the middle of changing the files, the site stays closed for everybody except the main administrator. Log in, open the update page and press **Restore the previous version**.

If the files were all in place but the database step never ran (for example because the browser was closed), the site opens again by itself after five minutes, and the orange box "The database needs updating" appears. Press **Update the database**.

## Updating by hand

If the web hotel lacks the parts the button needs (zip and signature checking), update by hand:

1. Take a copy of the site: Admin > Backup.
2. Download the new zip file from https://github.com/mahjong-club/mahjong-club/releases
3. Upload everything inside `www` over the old files. Never upload a `config.local.php` - there is none in the zip, and yours must stay.
4. Log in as main administrator and press **Update the database** in the orange box.

## Switching updates off

A club that wants to develop the app on its own can switch off the daily look at GitHub in System settings. Updates are then never offered.
