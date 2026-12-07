# Install your GitHub profile README and animations

## 1. Open your profile repository

Open https://github.com/riyas2509/riyas2509. This must be the special public repository whose name exactly matches your GitHub username.

## 2. Replace README.md

Upload the included `README.md` to the repository root and commit it. Keep the `assets` folder in the repository; the animated EchoTech logo is `assets/echotech-pulse.gif`.

## 3. Add the contribution animation workflow

Upload `.github/workflows/snake.yml` to the same path in your repository and commit it.

In the repository, open **Settings → Actions → General → Workflow permissions** and ensure workflows have permission to read and write repository contents. Save if you change it.

## 4. Run the workflow once

Open **Actions → Generate contribution snake → Run workflow**. After it completes, it publishes the generated SVGs to an `output` branch. The README will then display the contribution snake. The scheduled workflow refreshes it daily.

## 5. Check the profile

Open https://github.com/riyas2509 and check both light and dark mode. The typing animation is served by readme-typing-svg; it needs an internet connection and an available third-party service.

## Notes

- GitHub README supports GIFs and SVG images, but it does not run arbitrary JavaScript/CSS animations. The typing effect and contribution snake are image-based animations.
- Project preview screenshots/GIFs are intentionally not fabricated. The project cards link to your actual live projects/prototype.
- If your EchoNote or MallMind AI project status changes, update the short descriptions so they remain accurate.
