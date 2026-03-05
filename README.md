# Responsive Web Design Project (RWD)

**Course**: RWD (Responsive Web Design)  
**Instructor**: Eng. Omar Walid  
**Made by**: Mahmoud Awad  
**Purpose**: Educational project for ITI MERN Stack program

---

## 📁 Directory Structure

```
lab3/
├── bootStrap.html            # Main HTML page built with Bootstrap classes
├── links.txt                 # Project links and personal contact info
├── README.md                 # (this file) project description
├── assets/
│   └── img/
│       ├── bg-masthead.jpg   # Hero background image
│       └── portfolio/
│           ├── fullsize/     # Larger versions of portfolio images
│           │   ├── 1.jpg
│           │   ├── 2.jpg
│           │   └── ...
│           └── thumbnails/   # Small preview images used in grid
│               ├── 1.jpg
│               ├── 2.jpg
│               └── ...
└── bootstrap/                # Local Bootstrap package directory
    ├── node_modules/
    │   └── bootstrap/        # CSS/JS files imported in HTML
    ├── package.json          # npm metadata for Bootstrap dependency
    └── package-lock.json     # locked dependency tree
```

> Note: only the key folders and files are shown; images are included to support layout.

---

## 🚀 Project Features & Main Points

This is a single-page responsive landing page implemented with Bootstrap. The goal is to demonstrate core RWD principles using the Bootstrap framework.

### 🔹 Layout and Structure
- **Bootstrap CSS loaded locally** from `bootstrap/node_modules` to avoid CDN reliance.
- **Fixed-top navbar** with smooth scrolling anchors to sections: About, Services, Portfolio, Contact.
- **Hero section** (`header.masthead`) with full viewport height, background image, overlay, and centered text + CTA button.
- **Responsive grid system** used for the services section (four cards) and portfolio gallery (three-column layout that collapses on smaller screens).
- **Contact form** utilizing Bootstrap 5 `form-floating` classes for floating labels and responsive form controls.

### 🔹 Styling & Utilities
- Color scheme and spacing managed through Bootstrap utility classes and inline styles where necessary (e.g., colored backgrounds, divider lines).
- Images are made fluid (`img-fluid`) so they scale with the viewport.
- Components like buttons, navbar, and cards adhere to Bootstrap design for consistency.

### 🔹 Responsiveness
- The page layout adjusts at various breakpoints (`col-lg-4`, `col-sm-6`) to ensure readability on mobile, tablet, and desktop.
- The navbar collapses gracefully on smaller screens due to `navbar-expand` class.
- Media queries are handled by Bootstrap out of the box.

### 🔹 Educational Objectives
1. **Understand Bootstrap structure** by customizing a template (`Start Bootstrap - Creative`).
2. **Apply responsive grid concepts** to real content.
3. **Use utilities and components** for rapid prototyping.
4. **Organize static assets** (images, CSS) within a project.
5. **Practice semantic HTML** and accessible markup (e.g., `aria` roles inherent in Bootstrap components).

---

## 📝 How to Run / View
1. Clone/download the repository or open the folder in a local environment.
2. Open `bootStrap.html` in a web browser.
3. No build tools are required; everything is static and uses local Bootstrap assets.

---

## 📌 Additional Notes
- This page is based on a free Bootstrap template; the footer contains a link to the original source.
- All images are included for demonstration; you can replace them or extend the gallery as needed.
- No JavaScript is required for basic navigation and layout, though Bootstrap JS could be added later if interactive components are needed.


---

*Project completed for ITI MERN Stack laboratory assignment.*
