# Personal Cyber Security Portfolio Webpage

**Course:** CS-181L Application of ICT Lab
**Assignment:** 03 – Personal Cyber Security Portfolio Webpage (HTML & CSS)
**Program:** BS Cyber Security (Semester 1), Air University, Islamabad
**Session:** Fall 2026
**Student:** [Your Full Name] | **Roll No:** [Your Roll No]

## Overview

A single-page personal portfolio built with semantic HTML5 and an external CSS stylesheet. It presents my academic background, Semester 1 courses, technical skills, and contact details.

## Project Structure

```
CS181L_<RollNo>_Assign03/
├── index.html     # HTML5 structure and content
├── style.css      # All external CSS styling
├── image.jpg      # Local image used in the About section
├── screenshot.png # Full-page screenshot of the rendered page
└── README.md      # This file
```

## How to Run

1. Download or unzip the project folder.
2. Make sure `index.html`, `style.css`, and `image.jpg` are in the same folder.
3. Double-click `index.html` to open it in any web browser (Chrome, Edge, Firefox).

No installation or internet connection is required.

## Page Sections

| Section | ID | Contents |
|---|---|---|
| Header & Navigation | `main-title` | Name heading and nav bar with links to `#about`, `#courses`, `#contact` |
| About | `about` | Introduction paragraph and local image with alt text, width, and height |
| Courses | `courses` | Table of 4 Semester 1 courses (Course Code, Course Title, Credit Hours) |
| Skills & Contact | `contact` | Unordered list of 4 skills, `mailto:` link, and Air University link (`target="_blank"`) |

## CSS Features Used

- **Selectors:** element (`body`, `p`), reusable classes (`.card`, `.nav-link`), and ID (`#main-title`)
- **Color formats:** HEX (`#14294B`), named (`white`, `gold`), and `rgb()`
- **Box model:** `* { box-sizing: border-box; }`, plus margin, padding, border, and border-radius on `.card`
- **Table styling:** `border-collapse: collapse`, cell padding, distinct header background
- **List styling:** `list-style-type: square`
- **Interactive effect:** `.nav-link:hover` changes background and text color

## Rules Followed

- All styling is in the external `style.css` file.
- No inline `style` attributes.
- No deprecated tags or attributes (`<font>`, `bgcolor`, `align`).
- Image is loaded with a relative path (`image.jpg`).

## Tools Used

- Visual Studio Code
- Google Chrome
