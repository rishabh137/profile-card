# Personal Profile Card

A modern, responsive personal profile card built with HTML, CSS, and
vanilla JavaScript. It introduces Rishabh Raj, a Full Stack Developer,
and provides an easy way to save his contact details.

## Features

-   Responsive layout for desktop, tablet, and mobile devices.
-   Light and dark themes, with light mode enabled by default.
-   Theme preference persistence using localStorage.
-   Technical skills: React.js, Node.js, and PostgreSQL.
-   Downloadable digital contact card (.vcf).
-   Direct email contact through a mailto link.
-   Keyboard-friendly controls, accessible status messages, and
    reduced-motion support.
-   No external libraries or dependencies.

## Technologies Used

-   HTML5 --- semantic page structure.
-   CSS3 --- responsive layouts, custom properties, and theme styling.
-   Vanilla JavaScript --- theme switching, preference persistence, and
    vCard generation.

## Project Structure

``` text
personal-profile-card/
├── index.html
└── README.md
```

All application code is contained in a single HTML file.

## Getting Started

1.  Clone or download this repository.
2.  Open `index.html` in a modern web browser.
3.  Explore the profile, switch themes, and try the contact download.

No installation, build process, or server is required.

## Digital Contact Card

The **Save contact** button generates a vCard 3.0 file directly in the
browser using the Blob API. The downloaded file contains the profile
owner's name, professional role, email address, and location, and can be
imported into compatible contact applications.

## Testing Checklist

-   Verify the layout at desktop and mobile screen sizes.
-   Switch between light and dark modes.
-   Refresh the page to verify theme persistence where local storage is
    available.
-   Download and import the vCard file.
-   Verify the email link and keyboard navigation.

## Author

**Rishabh Raj** --- Full Stack Developer
