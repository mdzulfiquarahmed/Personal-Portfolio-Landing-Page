# Personal Portfolio Landing Page

**Md Zulfiquar Ahmed · InternCircle Fullstack Web Development · Project 01**

A responsive one-page developer portfolio with an introduction, five web development skills, two practice demos, and a contact section. The examples are part of this internship project.

## Open the project

Extract the ZIP and open `index.html` in a browser. Keep the folders and files together. The portfolio and demos run directly in the browser with the included files.

| File | Purpose |
| --- | --- |
| `index.html` | Portfolio with About, Skills, Projects, and Contact sections |
| `style.css` | Shared styling, Flexbox navigation, and responsive Grid layouts |
| `contact.js` | Public email, GitHub, and LinkedIn settings |
| `images/workspace.webp` | Compressed illustrative workspace photograph |
| `demos/study-planner.html` | Sample weekly checklist with working checkboxes |
| `demos/cedar-cafe.html` | Fictional menu with aligned prices |

## Add contact links

Open `contact.js` and fill each empty field with a public detail approved by Md Zulfiquar Ahmed. Use a full HTTPS profile URL for GitHub or LinkedIn. Any field left blank stays hidden. Reload the portfolio to check the links.

## Publish and submit

1. Create a public GitHub repository for the portfolio and upload the extracted files. Put `index.html` at the repository root and preserve the `images` and `demos` folders.
2. In the repository, go to **Settings → Pages**. Select **Deploy from a branch**, then choose the branch containing the files, usually `main`, and `/(root)`. Save the settings. [GitHub Pages publishing guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
3. When the site is ready, open the published URL on your phone. Follow both project links and check any contact links you added.
4. Submit the live page URL, repository URL, and the short design note from `DESIGN_NOTE.md` through InternCircle.

## Design decision

The navigation uses Flexbox so its four links can wrap while keeping large tap targets. The portfolio cards use CSS Grid, which lets each section change its column count as the screen narrows. The same HTML serves both desktop and mobile.

## Workspace image

The original illustration was generated for this project and compressed to `images/workspace.webp`.

<details>
<summary>Image generation prompt</summary>

Use case: photorealistic-natural. Asset type: portrait hero image for a beginner web developer portfolio. Editorial photograph of an anonymous, unoccupied web development desk by a large window. A single modern laptop at a gentle three-quarter angle displays an abstract dark code editor with plausible tiny cobalt and pale blue syntax lines, with no legible words. A closed notebook, pencil and simple matte cup sit on a warm ash-wood desk. Side daylight and muted blue reflections, deep navy and electric cobalt accents, natural grain, sharp thoughtful framing. Vertical 4:5 composition with laptop centrally framed and all key objects comfortably away from the crop edges. High-end editorial photography, realistic materials, no people, no text overlay, no logos, no watermark.

</details>
