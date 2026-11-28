# A new site's first content

How a new site gets its real pages and photos, from planning them to launch. It follows the DTS
Operations Handbook, chapter 12 (the site standard), items 3.9, 7.4, 8.2, 9.5 and 9.6.

The dev site never holds real content. Its pages are test pages (`docs/DEVELOPER_GUIDE.md`,
"The dev site"). The real content is built on the host.

## Where the content is built

It depends on whether something is already live at the site's address.

- **A new site at a new address: on the future live site, behind a password.** The live site is
  set up first and closed to the public. The content is built there, and the customer approves it
  there. At launch the password comes off. Nothing has to be moved.
- **A site replacing one already live** (a redesign, or a site DTS takes over): **on a temporary
  preview at the host.** The old site stays live while the new one is built. At launch the
  content is exported from the preview and imported into live. The preview is then removed
  (handbook decision H102).

## 1. Plan each page

Before a page is written, it gets an entry in the site's search record, `records/search.md`
(chapter 12, 9.6). The entry names:

- the page's purpose, one per page;
- the phrase people search for to find it;
- its search title and description;
- its address, which never contains a town;
- the pages it links to, and its pictures.

## 2. Gather the text and photos

- The customer supplies the text and photos, and holds the rights to them (chapter 10).
- They are kept in the project's `data/` folder: the text in `data/content/`, the original photos
  in `data/photos/`. Git ignores `data/`, so nothing there is committed. The folder has its own
  off-computer copy (`docs/ROUTINES.md`, monthly check).

## 3. Prepare the photos

- **Sized for their place** on the page, and in WebP format where that makes them smaller
  (chapter 12, 8.2).
- **Alt text** for every photo that carries meaning, and an empty alt text for a decorative one
  (7.4).
- **A new file name for a replaced photo,** never the old name over the old file
  (`docs/ROUTINES.md`, "When replacing a picture").

## 4. Set up the place where the content is built

**On the future live site** (a new site at a new address):

1. Create the site at its host, behind a site-wide password set at the server. Every address
   (home, login, admin, the REST API, `xmlrpc.php`) must ask for the password (3.9).
2. In WordPress, Settings, then Reading: tick "Discourage search engines from indexing this
   site" (9.5).
3. In `site.json`, set `deploy.live.isBehindPassword` to `true`, and put the password's login in
   `.env` as `LIVE_CHECK_USER` and `LIVE_CHECK_PASSWORD`, so the page check can get in.
4. Deploy the code with `bin/deploy live`.

**On a temporary preview** (a site replacing one already live): the same four steps, for a
separate preview site at the host. It is set up in `site.json` as `deploy.staging`.

## 5. Build the pages

- Each page uses one of the theme's page templates. The site sheet, `records/site-sheet.md`,
  says when to use each one. It is written as the templates are chosen.
- The content guide in the admin (the Editing Help plugin) covers headings, links, pictures,
  videos and the ready-made sections.
- Videos are pasted as YouTube links (`docs/ROUTINES.md`, "When adding a video").

## 6. Check the pages

- **The SEO plugin:** every check green, or its reason recorded in the page's entry in the
  search record (9.6).
- **`bin/accessibility-scan <address>`:** no accessibility problems on any page.
- **`bin/site-check <address>`:** every page loads with the theme.

## 7. The customer approves

The customer visits the site on their own devices, in their own time, and approves it (H102).
Their approval is kept in writing; an email reply is enough.

## 8. Launch

**A new site at a new address:**

1. Remove the site-wide password at the server.
2. In WordPress, Settings, then Reading: untick "Discourage search engines".
3. In `site.json`, remove `deploy.live.isBehindPassword`. Remove `LIVE_CHECK_USER` and
   `LIVE_CHECK_PASSWORD` from `.env`.
4. Check from outside: the home page opens without a password, and `robots.txt` allows search
   engines.

**A site replacing one already live:**

1. On the preview, Tools, then Export: all content.
2. On live, Tools, then Import: the export file. Photos cannot be fetched from a
   password-protected preview, so they are uploaded to live by hand.
3. Live's own settings are set by hand: the SEO plugin, the site icon, the contact form's keys
   and addresses, mail, the security plugin.
4. Every old address that changes is redirected to its new one (chapter 12, 9.4), through
   `site-facts.json`'s old addresses.
5. The preview is removed, with its `deploy.staging` section in `site.json`.

**Then, for both:**

- Record the search baseline: for every page, a screenshot of the SEO plugin's panel (the panel
  only, never the admin bar) and, in its entry, the date, the plugin's version and the reason for
  each check that is not green (9.6).
- Show the customer the results, and note their written acknowledgment and its date in the
  search record (9.6).
- Make the first content export, as the monthly check's step 4 does (`docs/ROUTINES.md`).
- Finish chapter 7's step 6: the uptime monitor, the activity log, the monthly routine, the
  backups and the status sheet.
