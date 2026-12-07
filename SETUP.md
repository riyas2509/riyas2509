# GitHub Profile Setup — Riya Shah

This setup is designed for a **root-only repository layout**. You will upload only three files to the root of your profile repository. No `assets` folder, `.github` folder, or other directories are required.

## 1. Open your profile repository

Go to https://github.com/riyas2509/riyas2509. The repository name must exactly match your GitHub username (`riyas2509`) and it must be public for the profile README to appear on your profile.

## 2. Upload these three files to the repository root

Upload the following files together: 

- `README.md` — your GitHub profile page.
- `SETUP.md` — these setup instructions.
- `echotech-pulse.gif` — the animated EchoTech waveform logo used by the README.

Your repository should look like this:

```text
riyas2509/
├── README.md
├── SETUP.md
└── echotech-pulse.gif
```

Do not put the GIF inside an `assets` folder. The README already references it from the repository root.

## 3. Commit the files

On GitHub, choose **Add file → Upload files**, select all three files, and upload them at the repository's top level. Commit the changes to your default branch (usually `main`). If `README.md` already exists, replace it with the supplied version.

## 4. Check your profile

Open https://github.com/riyas2509 and refresh the page. Check the layout in both light and dark mode. The EchoTech logo GIF should animate at the top, and the typing headline is loaded from the external readme-typing-svg service. The typing animation therefore depends on that third-party service being available.

## Important: animations and folder restrictions

- The animated EchoTech logo is a GIF stored in the repository root.
- The typing headline is an externally hosted animated SVG image.
- GitHub README files can display image-based animations, but they do not run arbitrary JavaScript or CSS.
- **The contribution-snake animation is intentionally not included.** GitHub Actions requires its workflow file to live at `.github/workflows/snake.yml`. Since you do not want to create folders or add files outside the repository root, that workflow cannot be installed in this root-only setup.
- The README links to your actual projects and prototype. Project preview screenshots/GIFs have not been fabricated.

If you later decide that you want the contribution snake, you will need to allow the `.github/workflows/` folder. Otherwise, the three-file root-only setup is complete.
