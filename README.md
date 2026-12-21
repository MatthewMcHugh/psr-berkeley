# PSR @ Berkeley

The chapter site for Public School Records at Berkeley, live at **https://berkeley.publicschoolrecords.com**.

It's a plain website: `index.html` (the words), `styles.css` (the look) and `images/`. There's no build step.

## How to edit

**With code tools:** clone the repo, edit, and push to `main`. It deploys automatically. See `CLAUDE.md` for structure and rules (Claude Code reads it automatically).

**In the browser:**

1. Open `index.html` on GitHub and click the **pencil icon** (Edit this file).
2. Look for the `EDIT:` comments. Change the text between the tags.
   - New show: copy a whole `<div class="card"> ... </div>` block and change it.
   - New team member: copy a `<div class="person"> ... </div>` block.
3. Click **Commit changes**. The site updates in about a minute.

To add photos, open the `images` folder, click **Add file → Upload files**, then use them in `index.html` like `<img src="images/your-photo.jpg" alt="description">`.

## Rules

- Keep the PSR logo and the footer link back to publicschoolrecords.com.
- Don't put passwords, keys or private info in this repo. It's public.
- PSR HQ owns the repo, the hosting and the domain. Ask HQ before big changes.

Questions: team@publicschoolrecords.com
