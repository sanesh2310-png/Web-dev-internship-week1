# Web Development Winter Internship: Week 1, Build the Page Structure

A one-page HTML portfolio with a header, navigation menu, About section, Skills list, three project cards and a contact form.

![Portfolio page](screenshots/full-page.png)

## Description

This is my Week 1 task for the Web Development Winter Internship: building the structure of a portfolio page with HTML. I started by using Visual Studio Code, a free code editor, and reading MDN's HTML basics guide, and then explained tags, attributes and semantic elements in about 100 words. Next I created index.html, a one-page portfolio with a header, a navigation menu, an About section, a Skills list, a Projects section with three cards and a Contact form with name, email and message fields. The page uses more than 25 different HTML tags, including header, nav, main, section, article, img, ul, form and footer, and every image has descriptive alt text so that screen reader users know what it shows. The menu links jump to each section using id attributes, and the form fields have labels and the required attribute. I added a small style.css file only to make the page readable and to check that it also looks right on a phone, because this week's focus is the HTML structure. I opened the page in a browser, took screenshots and checked that no image or link was broken. The form does not send messages yet because that needs a server, which comes in a later week. This report contains the full code, the screenshots and a checklist against the task requirements, and the project is also on GitHub.

## HTML tags, attributes and semantic elements (about 100 words)

HTML tags are the labels that tell a browser what each part of a page is. For example, <p> marks a paragraph and <h1> marks the main heading. Most tags come in pairs, an opening tag and a closing tag, with the content in between. Attributes add extra details inside the opening tag, such as src and alt on an image, or href on a link. Semantic elements like <header>, <nav>, <main>, <section> and <footer> describe the meaning of each block, not just how it looks. This helps screen readers and search engines understand the page, and it makes my code easier to read.

MDN guide read: [HTML basics](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/HTML_basics)

## Requirement checklist

| Requirement | Done | Where |
|---|---|---|
| Header | Yes | `<header>` with name and tagline |
| Navigation menu | Yes | `<nav>` with 4 links to the sections |
| About section | Yes | `id="about"` with photo and two paragraphs |
| Skills list | Yes | `<ul>` with 6 skills |
| Projects section with 3 cards | Yes | 3 `<article>` cards with image, heading, text and link |
| Contact form (name, email, message) | Yes | `<form>` with labels, inputs and a textarea |
| At least 10 different tags | Yes | 26 different tags, including header, nav, section, img, ul, form, footer |
| Alt text on every image | Yes | All 4 images have descriptive alt text |

Tags used: `!DOCTYPE`, `html`, `head`, `meta`, `title`, `link`, `body`, `header`, `h1`-`h3`, `p`, `nav`, `ul`, `li`, `a`, `main`, `section`, `div`, `img`, `strong`, `article`, `form`, `label`, `input`, `textarea`, `button`, `footer`, `small`.

## Files

```
web-dev-internship-week1/
├── index.html            the page (HTML structure)
├── style.css             small stylesheet for colours and layout
├── images/               profile picture and 3 project images
├── screenshots/          full page, top half, bottom half, phone view
├── report/WebDev_Week1_Report.docx
└── README.md
```

## How to run

Open the folder in VS Code and open `index.html` in a browser (or use the Live Server extension). No installation is needed.

## Notes

- The images are simple illustrations; replace `images/profile.png` with a real photo if you like and keep the alt text meaningful.
- The contact form has no backend yet. It uses `action="#"`, so it does not send messages. Sending needs a server, which comes in a later week.
