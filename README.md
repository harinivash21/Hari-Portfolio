# Harinivash D K | Portfolio

Personal portfolio website of **Harinivash D K**, a Computer Science Student focused on DevOps and Cloud Engineering (AWS, Docker, Kubernetes, Linux and CI/CD automation). Based in Salem, Tamil Nadu, India, and open to entry-level roles.

## Features

- Single-page, responsive design with a dark and gold theme
- Animated handwritten signature in the navigation bar (draws itself on load and replays on hover)
- Sections for About, Skills, Projects, Experience, Education and Contact
- Copy-to-clipboard buttons and a contact form that opens your email app
- Works on desktop and mobile, and respects reduced-motion settings

## Project structure

```
.
├── index.html     # The whole site (HTML, CSS and JavaScript in one file)
├── imgggg.jpeg    # Portrait photo
└── README.md
```

> The signature is embedded inside `index.html`, so it needs no separate file.

## Run locally

No build step or install is needed.

1. Download or clone this repository.
2. Open `index.html` in any browser.

Keep `imgggg.jpeg` in the same folder as `index.html`, or the portrait will not show.

## Deploy with GitHub Pages

1. Push `index.html` and `imgggg.jpeg` to the root of the repository.
2. Go to **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**, then select `main` and `/ (root)`.
4. Click **Save**. The site will be live at `https://<your-username>.github.io/<repo-name>/` after a minute or two.

File names are case-sensitive on GitHub, so `imgggg.jpeg` must match exactly.

## Customise

- **Text and details:** edit the content directly in `index.html`.
- **Colours:** change the CSS variables at the top of the `<style>` block (`--gold`, `--bg`, `--text`).
- **Portrait:** replace `imgggg.jpeg`, or update the `src` of the image inside the `.photo` block.

## Contact

- Email: harinivashdk@gmail.com
- LinkedIn: https://www.linkedin.com/in/harinivash-dk-52209a25b/
- Location: Salem, Tamil Nadu, India
