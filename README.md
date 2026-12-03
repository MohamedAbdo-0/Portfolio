# Mohamed Abdalmawla — interactive portfolio

A sound-free, editable portfolio inspired by the interactive desktop at portfolio.rishit.site. It includes a boot animation, dotted dark desktop, fixed status bar and colorful bottom dock, a profile photo card, individually styled sections, animated section reveals, a museum-style framed certificate gallery with original certificate images and an interactive workshop pegboard for projects.

## Open and publish

- Open `index.html` in a browser.
- For GitHub Pages, keep `index.html`, `resume.pdf` and the `assets` folder together at the site root.
- The CV buttons open `resume.pdf` directly.
- All 28 certificate frames use a preview image rendered from the supplied PDF; each opens its direct verification page or the supplied PDF.
- The 14 project tools sit on an interactive workshop pegboard; each expands to show notes and a direct GitHub repository link.
- There are no sound effects, audio controls or audio playback.

## Easy edits

- **Profile photo:** replace `assets/mohamed-abdo-photo.png`, keeping the same filename.
- **Name and role:** edit the profile card in the hero and the profile card in the notebook section in `index.html`.
- **Contact and social links:** edit the `#contact` section and the social shortcuts in the hero.
- **Projects:** edit `const projects = [...]` near the end of `index.html`. Update each `repo` with the exact GitHub repository name.
- **Certificates:** edit `const certificates = [...]`. Each entry contains the provider, title and direct certificate URL or Drive file ID.
- **Skills:** edit the skill groups in the `#skills` section.
- **Colors and spacing:** edit the CSS custom properties in `:root` near the top of `index.html`.
- **CV:** replace `resume.pdf` with the updated PDF, keeping that filename.

The bottom dock scrolls to each section and marks the active one. Certificate frames use original PDF previews with gentle cursor tilt; projects sit on a pegboard and open to their repository notes. The page honors reduced-motion preferences.
