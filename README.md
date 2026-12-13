***NOTE*: I have a full repository of the publicly available newsboards, but I am waiting for permission to share them in bulk. If or when I receive permission, expect the repository to be shared.**

# The Grand Library of Sapience

The Grand Library of Sapience is a Windows desktop archive for [Achaea](https://www.achaea.com/). Read and search saved news and library texts, and organize, annotate, or edit copies of your Mudlet session logs. News and Library open in **Offline** mode by default. The online version of the library is not currently available.

## Download and run

1. Open the [latest release](https://github.com/TheRealMosr/The-Grand-Library-of-Sapience-Downloads/releases/latest).
2. Under **Assets**, download **The-Grand-Library-of-Sapience-win-x64.exe** for the smaller, compressed build. The optional **The-Grand-Library-of-Sapience-win-x64-uncompressed.exe** has the same features.
3. Run the downloaded file on 64-bit Windows. The executable includes the .NET runtime and runs directly from the folder where you save it.

## News

- To use an existing collection of saved posts, open **Settings → Archive → Browse**, choose the folder containing the post files, and use **Scan all post files** to index the files already on your PC. This scan makes no website requests. For an archive ZIP, choose **Import ZIP**.
- Choose a board, then search by title, author, body, or post number. To view a range, enter something like `1000-1150` and choose **All fields** or **Post #**.
- In Offline mode, newly added posts appear in italics until opened. When screen reader support is enabled, the news list exposes their unread status to assistive technology. Right-click a board and choose **Mark all as read** to clear the entire board.
- Use **Check for new posts** to check the latest 40 posts per public board on the Achaea website. This check skips posts already in your archive. To have the app repeat that check while it runs, enable the 30-minute option in **Settings → Website**.
- Use **New collection** to group posts. Drag a post to a collection or add it through the right-click menu. **Settings → Archive** also offers ZIP export for public boards and PDF export for a board and post range. Each post starts on a fresh PDF page, and longer posts continue across pages.

## Library

Open **Library** to browse locally captured journals, manuscripts, books, and scrolls. Pick an item type, search or filter the saved items, then select a written page to read it. Use **Refresh Library** after saving more items in Mudlet. Library items can also be grouped into collections.

## Logs

1. Open **Logs → Log actions**. Choose a folder to browse existing logs, import a file, or paste plain text or Mudlet HTML.
2. Use **Refresh logs** from the same menu after Mudlet writes new files. Importing or pasting places the new copy in the selected folder, or at the root when no folder is selected.
3. Use the search bar to find text across logs and **Previous match** or **Next match** to navigate within the open log. HTML logs retain their formatting, and the viewer shows line numbers in the left margin.
4. Use **Filter or replace** for literal text or regular expressions. The viewer saves the result as a branch when you start from an original log. If you start from a branch, you can update that branch directly.
5. Use **Branch → Branch selection** to save an excerpt, or **Branch → Branch file** to make an editable copy of the whole file. Expand and collapse folders or branches in the sidebar. To remove multiple eligible saved copies, check their boxes and select **Delete saved logs**.

## Line markers and preferences

Click the left margin next to a line in **News**, **Library**, or **Logs** to toggle a marker. You can also put the cursor on a line and press **Ctrl+F2**. Markers are saved locally by line number, so edits above a marker can shift which text it points to.

**Settings → Appearance** controls fonts, themes, and the log viewer background. **Settings → Accessibility** has screen reader announcements, a color blindness friendly palette, and keyboard shortcuts. **Settings → Archive → Stats for nerds** shows counts for your saved material.

## Mudlet integration

Offline browsing and log imports work independently of a live Mudlet connection. From the [latest release assets](https://github.com/TheRealMosr/The-Grand-Library-of-Sapience-Downloads/releases/latest), download `SapienceMudlet.zip` and install the ZIP directly through **Package Manager** in your Achaea Mudlet profile. If you previously installed separate packages or pasted in their Lua scripts, remove the old packages or disable the old scripts before installing the bundle.

- **NewsReader** connects the desktop app’s **Online News** view to Mudlet. Online News requires an active Achaea connection.
- **LibrarySaver** saves readable items. Type `librarysave help` to see the commands. `libsave next` can check out a book and incur an in-game fee.
- **NameDB export** requires Svof NameDB in the same profile. Type `ndb exportjson` to save `namedb.json` to the profile folder. Open **NameDB** in the desktop app to browse records by name, fields, or tags. After another export, click **Refresh** in the viewer. Use **Fields** to choose which details appear.

The separate `NewsArchiveExample.mpackage` contains a disabled READNEWS trigger with comments and example metadata for manual archiving.

## Saving files for offline use

### News posts

**Check for new posts** adds eligible public posts to the app’s offline index. Use **Settings → Archive → Export archive ZIP** to get portable text files for supported public boards. The Mudlet bridge serves Online News and does not create an offline text file when you open a post.

To save a post yourself, run `READNEWS <board> <post-number>` in Achaea and save its body as a UTF-8 `.txt` file with the metadata below at the top. Use one file per post. Put each board in its own folder and name each file with the post number, such as `News/Public/12345.txt`. Numeric filenames let a regular refresh find the latest files. To index files with older post numbers, use **Settings → Archive → Scan all post files**.

```text
{{post_number = 12345; post_section = public; post_author = Example Author;
  post_target = Everyone; post_date = 2026-12-07; post_time = 08:03;
  post_gamedate = 7th of Glacian, 1020 AF; post_subject = Example announcement}}
This is the body of the post.
```

Include `post_number` (a positive integer) and `post_section` (the board name). The author, recipient, real-world date and time, game date, and subject fields are optional. The text after the closing metadata line can be the post body or the full `READNEWS` output.

### Library items

Use `BLIST` to find an item ID and run `librarysave <item-id>` with the optional LibrarySaver script installed. It creates one text file per item under your Achaea Mudlet profile’s `Library` folder, organized by type and author. Use **Refresh Library** after saving. The script writes the metadata and page lengths for you.

If you create a library file by hand, use UTF-8 without a BOM and LF line endings. Start with the item metadata, then add a header and body for each written page. Use `journal`, `manuscript`, `book`, or `scroll` for `item_type`. An item needs an `item_id` and at least one written page. The `bytes` value is the length of the page body in UTF-8 bytes, including any newlines within it and excluding the final LF separator after it. Leave the final LF separator in the file. You can skip unwritten pages.

```text
{{item_metadata = {"item_id":"journal12345","item_type":"journal","item_author":"Example Author","item_title":"Field notes"}}}
{{page_number = 1; bytes = 9}}
Page one.
{{page_number = 50; bytes = 11}}
Later note.
```

### Session logs

Save a Mudlet session as plain text or HTML, then open its folder or import the file from **Logs → Log actions**. Logs need no metadata header. The viewer uses the file extension to decide whether to render HTML or display plain text.

## Updates and local data

In **Settings → Updates**, select **Check version** or enable **Automatically check for updates**. Automatic checks run shortly after startup and every four hours while the app is open. When a newer stable version is available, the app can open its download page in your browser.

Settings, markers, and indexed archive data are stored locally under `%LOCALAPPDATA%\NewsReader`. Saved text and log files stay in their configured folders. Replacing the executable for an update keeps that local data.
