***NOTE*: I have a full repository of the publicly available newsboards, but I am waiting for permission to share them in bulk. If or when I receive permission, expect the repository to be shared.**

# The Grand Library of Sapience

The Grand Library of Sapience is a Windows desktop archive for [Achaea](https://www.achaea.com/). Read and search saved news and library texts, and organize, annotate, or edit copies of your Mudlet session logs. News and Library open in **Offline** mode by default. The online version of the library is not currently available.

## Download and run

1. Open the [latest release](https://github.com/TheRealMosr/The-Grand-Library-of-Sapience-Downloads/releases/latest).
2. Under **Assets**, download **The-Grand-Library-of-Sapience-win-x64.exe**.
3. Run the downloaded file on 64-bit Windows. The executable includes the .NET runtime and runs directly from the folder where you save it.

## News

- To use an existing collection of saved posts, open **Settings → Archive → Browse**, choose the folder containing the post files, and use **Scan all post files** for the first import. For an archive ZIP, choose **Import ZIP**.
- Choose a board, then search by title, author, body, or post number. To view a range, enter something like `1000-1150` and choose **All fields** or **Post #**.
- In Offline mode, newly added posts show **Unread**. Opening a post clears its tag. Right-click a board and choose **Mark all as read** to clear the entire board.
- Use **Check for new posts** to check the latest 40 posts per public board. To have the app repeat that check while it runs, enable the 30-minute option in **Settings → Website**.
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

Offline browsing and log imports work independently of a live Mudlet connection. **Online News** requires the optional bridge script in your Achaea Mudlet profile and an active connection to Achaea. 

Download the optional scripts from the [v0.1.3 release assets](https://github.com/TheRealMosr/The-Grand-Library-of-Sapience-Downloads/releases/tag/v0.1.3). In the Mudlet script editor for your Achaea profile, create a separate script for each file you want to use, paste in its contents, and save it.

- `NewsReader.lua` connects the application's **Online News** mode to Mudlet.
- `LibrarySaver.lua` saves readable items. Use `BLIST` to find an item and `librarysave <item-id>` to capture it. `libsave next` can check out a book and incur the in-game checkout fee.
- `CityLogSaver.lua` saves Eleusis general and ambassadorial logs that your character can read. Use `citylog save` for today, `citylog save 1` through `citylog save 10` for a previous day, or `citylog backfill` for all available days. The script writes to the app's configured log folder.

## Updates and local data

In **Settings → Updates**, select **Check version** or enable **Automatically check for updates**. Automatic checks run shortly after startup and every four hours while the app is open. When a newer stable version is available, the app can open its download page in your browser.

Settings, markers, and indexed archive data are stored locally under `%LOCALAPPDATA%\NewsReader`. Saved text and log files stay in their configured folders. Replacing the executable for an update keeps that local data.
