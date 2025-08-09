
# Bootstrap & Responsive Web Development Full Course Notes 

**This course covers everything you need to confidently design responsive, modern, and visually appealing websites using Bootstrap. Ideal for beginners who know basic HTML & CSS.**


## Table of Contents


### Module 1: Getting Started with Bootstrap
- [Lesson 1.1: Introduction to Bootstrap](#lesson-11-introduction-to-bootstrap)
- [Lesson 1.2: History and Versions](#lesson-12-history-and-versions)
- [Lesson 1.3: Setting Up Bootstrap](#lesson-13-setting-up-bootstrap)
- [Lesson 1.4: First Bootstrap Page](#lesson-14-first-bootstrap-page)

### Module 2: Layout & Design Fundamentals
- [Lesson 2.1: The Grid System](#lesson-21-the-grid-system)
- [Lesson 2.2: Containers & Rows](#lesson-22-containers--rows)
- [Lesson 2.3: Typography](#lesson-23-typography)
- [Lesson 2.4: Colors & Background Utilities](#lesson-24-colors--background-utilities)
- [Lesson 2.5: Images](#lesson-25-images)

### Module 3: Core Bootstrap Components
- [Lesson 3.1: Buttons & Badges](#lesson-31-buttons--badges)
- [Lesson 3.2: Navbar](#lesson-32-navbar)
- [Lesson 3.3: Cards](#lesson-33-cards)
- [Lesson 3.4: Alerts & Progress Bars](#lesson-34-alerts--progress-bars)
- [Lesson 3.5: List Groups & Pagination](#lesson-35-list-groups--pagination)

### Module 4: Forms, Interactivity & Advanced Components
- [Lesson 4.1: Forms & Input Styles](#lesson-41-forms--input-styles)
- [Lesson 4.2: Checkboxes, Radios & Switches](#lesson-42-checkboxes-radios--switches)
- [Lesson 4.3: Input Groups & Floating Labels](#lesson-43-input-groups--floating-labels)
- [Lesson 4.4: Modals & Offcanvas](#lesson-44-modals--offcanvas)
- [Lesson 4.5: Carousel & Accordion](#lesson-45-carousel--accordion)

### Module 5: Utilities, Customization & Final Project
- [Lesson 5.1: Spacing & Sizing Utilities](#lesson-51-spacing--sizing-utilities)
- [Lesson 5.2: Flexbox & Alignment](#lesson-52-flexbox--alignment)
- [Lesson 5.3: Visibility & Display Helpers](#lesson-53-visibility--display-helpers)
- [Lesson 5.4: Customizing Bootstrap](#lesson-54-customizing-bootstrap)
- [Lesson 5.5: Final Project – Personal Portfolio Website](#lesson-55-final-project--personal-portfolio-website)




## 🌟 Module 1: Getting Started with Bootstrap

### Lesson 1.1: Introduction to Bootstrap

**What is Bootstrap?**

Bootstrap is a free, open-source front-end framework that helps you build responsive, mobile-first websites quickly. It provides prebuilt HTML, CSS, and JavaScript components like navigation bars, buttons, forms, modals, and more.

Instead of writing every style from scratch, you can use Bootstrap’s ready-made classes to design faster while ensuring a professional and consistent look.

**Key Benefits:**

- Saves development time
- Mobile-friendly design from the start
- Consistent design across browsers
- Large community and documentation

**Example:**

```html
<button class="btn btn-primary">Click Me</button>
```

This creates a styled blue button instantly without writing CSS.

**Assignment:**

Write a short paragraph explaining why Bootstrap is useful for web development.

---

### Lesson 1.2: History and Versions

Bootstrap was created in 2011 by Twitter developers Mark Otto and Jacob Thornton to solve the problem of inconsistent design.

**Major releases:**

- **Bootstrap 3:** Fully responsive, mobile-first
- **Bootstrap 4:** Flexbox support, better grid system
- **Bootstrap 5:** Removed jQuery dependency, added more utilities, improved customization options

> Currently, Bootstrap 5 is the latest and most widely used.

**Assignment:**

List 3 major differences between Bootstrap 4 and Bootstrap 5.

---

### Lesson 1.3: Setting Up Bootstrap

You can use Bootstrap in three ways:

1. **CDN (Content Delivery Network)** – The fastest and easiest way:

     ```html
     <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
     <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
     ```

2. **Download Files** – Download CSS and JS files and link them locally.
3. **NPM / Yarn** – For advanced projects with package managers.

**Assignment:**

Create an empty HTML file and link Bootstrap using the CDN method.

---

### Lesson 1.4: First Bootstrap Page

Let’s build your first Bootstrap webpage:

```html
<!DOCTYPE html>
<html>
<head>
  <title>My First Bootstrap Page</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>
  <div class="container text-center mt-5">
     <h1 class="text-primary">Hello Bootstrap!</h1>
     <button class="btn btn-success">Click Me</button>
  </div>
</body>
</html>
```

This creates a responsive container with a styled heading and button.

**Assignment:**

Make a "Hello Bootstrap" page with a styled heading, paragraph, and a primary button.

---

## 🌟 Module 2: Layout & Design Fundamentals

### Lesson 2.1: The Grid System

Bootstrap uses a 12-column grid system to create responsive layouts. You divide the screen into columns and arrange content inside them.

- `.container` or `.container-fluid` → holds everything
- `.row` → creates a horizontal group
- `.col` → defines columns that adjust with screen size

**Example:**

```html
<div class="container">
  <div class="row">
     <div class="col-md-4 bg-light">Column 1</div>
     <div class="col-md-4 bg-secondary text-white">Column 2</div>
     <div class="col-md-4 bg-light">Column 3</div>
  </div>
</div>
```

This creates 3 equal-width columns on medium+ screens, stacking on small screens.

**Assignment:**

Create a 3-column layout that stacks vertically on small devices.

---

### Lesson 2.2: Containers & Rows

- `.container` → fixed-width container (responsive breakpoints)
- `.container-fluid` → full-width across all devices
- `.row` → wraps columns, removes side padding (gutters) for alignment

Think of `.container` as the frame, `.row` as the row of boxes, and `.col` as the boxes themselves.

**Assignment:**

Make a container with one row containing two columns.

---

### Lesson 2.3: Typography

Bootstrap styles headings, paragraphs, and text automatically:

- Headings: `<h1>` to `<h6>` or `.h1–.h6` classes
- Display headings: `.display-1` to `.display-6` (larger than normal headings)
- Lead text: `.lead` (slightly bigger, softer)
- Text alignment: `.text-start`, `.text-center`, `.text-end`
- Text colors: `.text-primary`, `.text-success`, etc.

**Assignment:**

Create a heading, lead paragraph, and a centered link styled with `.text-danger`.

---

### Lesson 2.4: Colors & Background Utilities

Bootstrap includes ready-to-use colors:

- Text colors: `.text-primary`, `.text-warning`, `.text-info`
- Backgrounds: `.bg-dark`, `.bg-light`
- Opacity: `.bg-opacity-25` to `.bg-opacity-100`

**Example:**

```html
<p class="text-success bg-dark p-3">Success message</p>
```

**Assignment:**

Create three sections, each with a different background color.

---

### Lesson 2.5: Images

Bootstrap’s image utilities:

- `.img-fluid` → makes image responsive
- `.rounded`, `.rounded-circle` → shapes
- `.img-thumbnail` → bordered image look

**Example:**

```html
<img src="photo.jpg" class="img-fluid rounded" alt="Sample">
```

**Assignment:**

Add a responsive profile image with rounded corners.

## 🌟 Module 3: Core Bootstrap Components

### Lesson 3.1: Buttons & Badges

Bootstrap provides a variety of button styles and badge utilities for counts and labels.

- **Buttons:** `.btn` + style class (e.g., `.btn-primary`, `.btn-outline-danger`)
- **Sizes:** `.btn-lg`, `.btn-sm`
- **Badges:** `.badge` for counts and labels

**Example:**

```html
<button class="btn btn-warning">
    Click <span class="badge bg-dark">4</span>
</button>
```

**Assignment:**  
Create three different styled buttons, each with a badge.

---

### Lesson 3.2: Navbar

Navbars help you create responsive site navigation easily.

- `.navbar` + `.navbar-expand-lg` for responsive behavior
- `.navbar-light` or `.navbar-dark` for color themes
- `.navbar-toggler` + `data-bs-toggle="collapse"` for mobile menu

**Assignment:**  
Build a navbar with a brand name and three navigation links.

---

### Lesson 3.3: Cards

Cards are flexible containers for content such as images, text, and links.

- `.card` for the wrapper
- `.card-body` for the content area
- `.card-img-top` for a top image

**Example:**

```html
<div class="card" style="width: 18rem;">
    <img src="img.jpg" class="card-img-top" alt="...">
    <div class="card-body">
        <h5 class="card-title">Title</h5>
        <p class="card-text">Some text.</p>
        <a href="#" class="btn btn-primary">Read More</a>
    </div>
</div>
```

**Assignment:**  
Create a card with an image, title, and button.

---

### Lesson 3.4: Alerts & Progress Bars

- **Alerts:** `.alert` + color class (e.g., `.alert-success`)
- **Dismissible alerts:** `.alert-dismissible` + close button
- **Progress bars:** `.progress` + `.progress-bar`

**Assignment:**  
Create a success alert and a progress bar showing 75% completion.

---

### Lesson 3.5: List Groups & Pagination

- **List groups:** `.list-group` for styled lists
- **Pagination:** `.pagination` + `.page-item` + `.page-link`

**Assignment:**  
Make a list of 4 items and a pagination bar.



## 🌟 Module 4: Forms, Interactivity & Advanced Components

### Lesson 4.1: Forms & Input Styles

Forms in Bootstrap are built using `.form-control` for input fields, `.form-label` for labels, and `.mb-*` for spacing. You can create quick, responsive, and visually consistent forms without writing custom CSS.

**Example:**

```html
<form>
    <div class="mb-3">
        <label class="form-label">Email address</label>
        <input type="email" class="form-control" placeholder="name@example.com">
    </div>
</form>
```

**Assignment:**  
Create a contact form with name, email, and message fields.

---

### Lesson 4.2: Checkboxes, Radios & Switches

Bootstrap makes checkboxes, radio buttons, and switches consistent and modern-looking:

- `.form-check` – wrapper for each checkbox/radio
- `.form-check-input` – the input itself
- `.form-check-label` – label text
- Switch style: `.form-switch`

**Example:**

```html
<div class="form-check form-switch">
    <input class="form-check-input" type="checkbox" checked>
    <label class="form-check-label">Enable notifications</label>
</div>
```

**Assignment:**  
Make a form with two checkboxes, one radio button group, and one switch.

---

### Lesson 4.3: Input Groups & Floating Labels

**Input Groups:** Combine inputs with text, buttons, or icons.

```html
<div class="input-group mb-3">
    <span class="input-group-text">@</span>
    <input type="text" class="form-control" placeholder="Username">
</div>
```

**Floating Labels:** Label appears inside the input until you type.

```html
<div class="form-floating mb-3">
    <input type="email" class="form-control" placeholder="Email">
    <label>Email address</label>
</div>
```

**Assignment:**  
Create a login form with floating labels and an input group for a username.

---

### Lesson 4.4: Modals & Offcanvas

**Modals:** Pop-up dialogs for alerts, forms, or messages.

- Trigger with `data-bs-toggle="modal"` and `data-bs-target="#myModal"`
- `.modal` – wrapper
- `.modal-dialog` – positions modal
- `.modal-content` – modal box

**Example Trigger Button:**

```html
<button class="btn btn-primary" data-bs-toggle="modal" data-bs-target="#exampleModal">
    Launch Modal
</button>
```

**Offcanvas:** Side panel for menus or extra content.

- `.offcanvas` + `.offcanvas-start` or `.offcanvas-end`

**Assignment:**  
Create a button that opens a modal with a welcome message.

---

### Lesson 4.5: Carousel & Accordion

**Carousel:** Sliding image/content presentation.

- `.carousel` wrapper
- `.carousel-item` for each slide
- `.carousel-control-prev` / `.carousel-control-next` for navigation

**Example:**

```html
<div id="carouselExample" class="carousel slide">
    <div class="carousel-inner">
        <div class="carousel-item active">
            <img src="slide1.jpg" class="d-block w-100" alt="Slide 1">
        </div>
        <div class="carousel-item">
            <img src="slide2.jpg" class="d-block w-100" alt="Slide 2">
        </div>
    </div>
</div>
```

**Accordion:** Collapsible panels for FAQs or content.

- `.accordion` wrapper
- `.accordion-item` for each section
- `.accordion-button` for toggle

**Assignment:**  
Create an accordion with three sections: About, Services, Contact.


## 🌟 Module 5: Utilities, Customization & Final Project



### Lesson 5.1: Spacing & Sizing Utilities

Bootstrap’s spacing system uses `.m-*` for margin and `.p-*` for padding (0–5 scale).

- Example: `.mt-3` → margin top of size 3
- Width & height: `.w-50` → 50% width, `.h-100` → 100% height

**Example:**

```html
<div class="p-4 m-3 bg-light">Box with padding and margin</div>
```

**Assignment:**  
Create three boxes with different padding and margin values.

---

### Lesson 5.2: Flexbox & Alignment

Bootstrap uses flexbox utilities for layout control:

- `.d-flex` → enable flexbox
- `.justify-content-center` → horizontal centering
- `.align-items-center` → vertical centering

**Example:**

```html
<div class="d-flex justify-content-center align-items-center" style="height:200px;">
    <p>Centered text</p>
</div>
```

**Assignment:**  
Center a button both vertically and horizontally in the browser window.

---

### Lesson 5.3: Visibility & Display Helpers

Control element display and visibility:

- `.d-none` → hide element
- `.d-block` → show element as block
- `.d-lg-none` → hide only on large screens and above

**Example:**

```html
<p class="d-none d-md-block">Visible on medium+ screens</p>
```

**Assignment:**  
Hide a heading on small screens and show it only on medium+ screens.

---

### Lesson 5.4: Customizing Bootstrap

You can customize Bootstrap by:

- **Overriding CSS:** Add your own styles after Bootstrap’s link.
- **Changing SCSS Variables:** Modify Bootstrap’s source variables (advanced).
- **Using CSS Variables:** Change colors without touching SCSS.

**Example override:**

```css
.btn-primary {
    background-color: darkorange;
    border-color: darkorange;
}
```

**Assignment:**  
Change the primary button color in your project to a custom color.

---

### Lesson 5.5: Final Project – Personal Portfolio Website

#### Project Requirements

- **Navbar:** with logo and menu
- **Hero Section:** intro text & call-to-action button
- **Skills Section:** cards or list group
- **Portfolio Gallery:** responsive grid of projects
- **Testimonial Carousel:** rotating feedback
- **Contact Form:** styled with floating labels
- **Footer:** with links and copyright

#### Self-Checklist

- Fully responsive across all devices
- Uses Bootstrap grid system effectively
- Multiple components (cards, carousel, forms) included
- Custom colors or styles applied for uniqueness

**Bonus:**  
Host your site on GitHub Pages or Netlify.

---

🎓 **Congratulations!** You’ve completed the Bootstrap Beginner-to-Advanced course. You now have the skills to create beautiful, responsive websites quickly and professionally.

---

_All rights reserved © 2025 SkillsSikhao.com_

