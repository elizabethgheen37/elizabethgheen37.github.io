# Grace Gheen's portfolio site

A plain HTML site: `index.html`, `visual-merchandising.html`, `creative-work.html`, `modeling.html`. No build step, no framework. Double-clicking `index.html` opens it. Explain things in plain words, and show the page after a change.

## How it works
- Each page holds its own styles. The header, menu, footer, colors and fonts are repeated in all four files, so change shared things in all four.
- Photos go in `photos/` with the names in `photos/PHOTO NAMES.txt`. A photo fills its box by itself. Main spots with no photo show a labeled box; the extra spots (`-2`, `-3`, and Madewell floor set, before, after, detail) never show on the page itself. They appear in the preview that opens when the main photo is clicked, so a job needs its main photo first.
- The preview's words come from the hidden `det` block under each job in `visual-merchandising.html` and `creative-work.html`. Its script and styles are repeated in both files. A job can have sections (Les Miss has In store and E-commerce): photos and words with the same `data-sec` go together. A cover marked `data-cover` (the Les Miss logo) only opens the folder and is not one of its photos.
- Before adding a photo, make a JPEG copy about 2000px wide and remove its location data. iPhone HEIC photos need converting.
- The CV is `Grace-Gheen-CV.pdf`. Replace it with a file of the same name.

## Still to do
- `modeling.html` has `[YOUR HEIGHT]`, `[YOUR SIZES]` and `[YOUR SHOE]`. Ask Grace for these; never guess.
- Main photo spots are empty.
- Once the site has a web address, change `og:image` on all four pages from `images/share.jpg` to the full address, so links sent in texts show the picture.

## Choices already made (change only if asked)
- No animation, and no hover effects on the drawings.
- The big line drawing is only on the home page. The other pages have just the flowers along the bottom.
- Plum `#55264a`, paper `#f1ede3`, tint `#d2c5c4`, beige `#ddd5c4`. Font: Courier Prime.
- No phone number on the site or in the CV.
- Job titles, dates and claims come from the CV. Don't invent or upgrade any. Keep the credit to Emily Perez.
- After a layout change, check phone, tablet and laptop widths.

## Putting it online: GitHub Pages
First time:
1. Check that `git` and the GitHub command line tool `gh` are installed. If not, explain what they are and ask before installing.
2. Sign in with `gh auth login` in the browser. Grace signs in; never ask for a password or token in the chat.
3. Use Grace's GitHub no-reply address for commits in this folder, so no personal email ends up in the history.
4. Create one public repository in Grace's own account named `<username>.github.io`, all lowercase. This folder is the repository, with `index.html` at the top. Say that it will be public, and get a yes first.
5. Push to `main` and set Pages to deploy from `main`, root folder. Keep `.nojekyll`; it tells GitHub to serve the files as they are.
6. Wait a few minutes, open the address, and click through all four pages and the CV.

After that:
- Always update the same repository. Show Grace the change and ask before pushing, because a push goes live.
- Write short, plain commit messages, so older versions are easy to find. To undo something, revert the commit; don't rewrite history.
- Everything pushed is public and stays in the history. Check for phone numbers, home addresses, contracts and other people's private photos before committing.
