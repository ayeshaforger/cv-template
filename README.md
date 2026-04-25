# HTML/CSS Resume Template

A clean, professional, single-page resume template built with pure HTML and CSS. No frameworks, no dependencies, no build tools required.

![Resume Template Preview](preview.png)

## Features

- Two-column layout with a main content area and sidebar
- Metric cards to highlight measurable achievements
- Skill tags with primary and secondary (in-progress) styles
- Optional note box for a personal message to hiring managers
- Print-ready, exports cleanly to PDF via the browser
- Fully customizable accent color via a single CSS variable

## How to Use

### 1. Download the template

Click the green **Code** button on this page, then select **Download ZIP**. Extract the folder.

### 2. Open in a code editor

Open the project folder in VS Code (or any editor of your choice).

### 3. Edit your content — `index.html`

Replace the placeholder text with your own information. Each section in the HTML has a comment explaining what to edit, duplicate, or remove.

### 4. Change the accent color — `style.css`

Find the `:root` block near the top of `style.css` and update `--accent`:

```css
:root {
  --accent: #c8442a; /* Change this to any color you like */
}
```

That one change updates the header stripe, section titles, skill tags, and metric cards all at once.

### 5. Export to PDF

Open `index.html` in your browser, then:

```
File → Print → Save as PDF
```

Set margins to **None** or **Minimum** for the cleanest result.

---

## Customization Tips

**Add a new job:** Duplicate the `<!-- Job -->` block inside the Experience section and fill in your details.

**Add a new project:** Duplicate the `<!-- Project -->` block inside the Projects section.

**Remove a section:** Delete the entire `<div class="section">` block for any section you don't need (e.g. Certifications, Note Box).

**Remove metric cards:** If a job has no measurable results, delete the `<div class="metrics">` block inside that job, the layout adjusts automatically.

---

## Built With

- HTML5
- CSS3 (Custom Properties, Grid, Flexbox)
- [Google Fonts](https://fonts.google.com/) — Playfair Display + DM Sans

---

## License

Free to use and modify for personal and commercial use. No credit required, but appreciated.
