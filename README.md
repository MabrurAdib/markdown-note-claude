# What's New in v7
- A bottom Toolbar for one click formatting (bold, italic, highlights, tables etc.) on selected text
- Bug fixed where too long texts does not fully appears in Live Preview even though the full text is present in the editor text field

# Markdown Notes (markdown-notes-claude-7)

A private, lightweight note app that runs in your browser and can
be installed on your phone or PC like a normal app. Write in
Markdown, see a live preview, make PDFs, and send notes to another
phone using only QR codes.

No account. No ads. No server holding your notes.

---

## What makes it different

- **Your notes stay on your device.** Nothing is uploaded.
- **Phone-to-phone sharing without internet.** One screen shows
  QR codes, the other phone's camera reads them.
- **Made for study notes.** PDF options keep headings with their
  text or start each question on a new page.
- **Built for phones.** A formatting bar stays at the bottom, so
  you don't have to hunt for symbols on the keyboard.
- **Small and simple.** The app itself is one HTML file.

---

## Install

1. Open the app's web address in Brave, Chrome or a similar browser.
2. Open the browser menu.
3. Tap **Install app** or **Add to Home screen**.

Open it once while online, so it can save what it needs for
offline use.

---

## Quick start

1. Tap **+** to make a new note. Hold it for more choices
   (Markdown note, checklist, folder).
2. Type or paste your text. The first line becomes the title.
3. See the result in the live preview.
4. Go back. Your note is saved automatically.

---

## Organizing notes

- **Folders:** you can put folders inside folders.
- **Pin:** keep important items at the top.
- **Drag and drop:** reorder items or move them into folders.
- **List or grid:** choose the view you like.
- **Search:** find folders by name and notes by their content.
- **Delete:** the app asks first. A deleted note cannot be
  restored. Deleting a folder moves its contents up one level.

---

## Writing

### Markdown basics

| You type        | You get          |
|-----------------|------------------|
| `# Title`       | Big heading      |
| `**bold**`      | **bold**         |
| `*italic*`      | *italic*         |
| `~~old~~`       | ~~strikethrough~~|
| `- item`        | Bullet list      |
| `1. item`       | Numbered list    |
| `> text`        | Quote            |
| `` `code` ``    | Inline code      |

### Formatting toolbar

Select text and tap a button. With nothing selected, the cursor is
placed between the symbols.

- Undo and redo
- Bold, italic, underline, strikethrough
- Headings H1 to H5, or back to normal text
- Yellow highlight and quote
- Table (you choose rows and columns)
- Bullet, numbered and task lists
- Inline code, code block, link
- Divider line, PDF page break
- Subscript and superscript

**Make it yours:** use the sliders button to add, remove, reorder
or reset toolbar buttons.

### Checklist notes

Choose a checklist for shopping, tasks or revision. Add a title,
add items, and tick them off.

---

## Viewing

- **Live preview:** see the formatted note while you write.
- **Resize:** where your browser supports it, drag the corner of
  the editor to change its height.
- **Read mode:** the eye button hides the editor.
- **Dark preview:** the moon button is easier on the eyes.
- **Fullscreen:** more room for your text.
- **Rotation button:** a movable button to control screen
  orientation, on devices that allow it.

---

## Export to PDF

Tap **Export PDF**, then choose **Save as PDF** in the print screen.

- **New page per Q:** each question starts on a new page.
- **Keep sections:**
  - Off: text flows naturally and saves paper.
  - On: each heading stays with all of its text. This can leave
    blank space.
- **Manual page break:** put `<!-- pagebreak -->` on its own line.

---

## Share by QR code
This app has an offline Built-in QR Code based note sharing feature which uses a series of animated QR code to send or receive individual note. It is specially helpful if you and your friends both have this app installed and but can't share the md or pdf file of the notes due to slow internet connection or no internet connection.

**Sender**
1. Open a note.
2. Tap the QR button. The codes play in a loop.

**Receiver**
1. Tap **Scan** on the home screen.
2. Allow camera access.
3. Point the camera at the sender's screen until every part is
   collected.

**Tips**
- Use **Slower** / **Faster**, or the **Turbo 3x** and **4x**
  buttons. Tap a lit Turbo button to go back.
- If scanning fails, slow down or choose **Easy** code size.
- Hold the phones steady and avoid screen glare.
- A missed part is picked up on the next loop.
- For very long notes, use Export instead.

---

## Backup and restore

- **Export:** saves your notes and folders to a JSON file.
- **Import:** loads a JSON backup, or `.md` and `.txt` files.

**Back up often.** Notes live in your browser's storage. They can
be lost if you clear site data or remove the browser. They do not
sync between devices.

Moving from the single HTML file to the installed app? Export from
the old one first, then import into the new one.

---

## Privacy and safety

- Notes are stored only on your device, without encryption.
  Anyone who can use your unlocked browser may read them.
- Scripts and other risky HTML in notes are removed or shown as
  plain text.

---

## Technical details

- Plain HTML, CSS and JavaScript. No framework or build step.
- Uses `marked.js` (from the jsDelivr CDN) to read Markdown.
- Data is stored in `localStorage`.

---

## Credits

Created for **Mabrur Adib**, built with help from **Claude**.
