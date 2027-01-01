# Personal Website Template

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![Font Awesome](https://img.shields.io/badge/Font%20Awesome-528DD7?style=flat-square&logo=fontawesome&logoColor=white) ![Live Demo](https://img.shields.io/badge/Live%20Demo-2F855A?style=flat-square&logo=githubpages&logoColor=white)

🌐 [العربية](README.ar.md)

A static personal-site template: a hero, an about section, services, experience and a contact form, in plain HTML and CSS.

**[Open the live demo](https://mohamedalnatsh.github.io/Personal-Website/)**

---

## Overview

A one-page personal site you can fill in for yourself. It opens with a photo and an intro, then an about section, a services list, an experience block and a contact form, all in a single `index.html` and one stylesheet. The copy that ships with it is placeholder text.

## Features

- **Sectioned one-pager**, about, services, experiences and contact, each with its own anchor (`#about`, `#services`, `#experiences`, `#contact`).
- **Hero with portrait**, a photo block beside the intro text.
- **Contact form** with a styled layout ready for a backend.
- **No dependencies** beyond Font Awesome for the icons, and no build step.

## Tech Stack

| Area | Stack |
| :--- | :--- |
| Markup | HTML5 |
| Styling | CSS3 |
| Icons | Font Awesome 6 |
| Hosting | GitHub Pages |

## Screenshots

![Home](images/1.png)
![About](images/2png.png)

## Getting Started

No build step and no dependencies. Clone the repository:

```bash
git clone https://github.com/mohamedalnatsh/Personal-Website.git
cd Personal-Website
```

Open `index.html` directly in a browser, or serve the folder locally:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Customization

- **Copy**: the page ships with placeholder text ("I am Anderson Coper"); replace it in `index.html`.
- **Images**: swap the files in `images/`, or point the markup at new ones.
- **Sections**: each block is a `<section>` with its own id. Delete what you do not need and update the nav links.
- **Contact form**: it has no backend; set the form `action` to your endpoint or a form service.
- **Colours and type**: everything is in `style.css`, with no framework to fight.

## Project Structure

```text
Personal-Website/
├── index.html      # hero, about, services, experiences, contact
├── style.css
└── images/         # portrait and section screenshots
```

## Author

**Mohamed Abdalnabi (AL-Natsha)**, front-end and software developer.

- GitHub: [@mohamedalnatsh](https://github.com/mohamedalnatsh)
- Portfolio: [mohamedalnatsh.github.io/portfolio](https://mohamedalnatsh.github.io/portfolio/)
- Email: [mohamed.alnatsh@gmail.com](mailto:mohamed.alnatsh@gmail.com)

## License

No license file is included in this repository. Ask the author before reusing the code.
