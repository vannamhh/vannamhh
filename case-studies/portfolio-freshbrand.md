# portfolio.freshbrand.co: a 119-page PDF turned into an interactive website

![Cover of the FreshBrand portfolio website](images/portfolio-cover.jpg)

- **Site:** https://portfolio.freshbrand.co (in Vietnamese)
- **My role:** I built the website, from the first prototype to launch and hosting. The content and page design come from FreshBrand's portfolio PDF.
- **How I work:** I use AI agents for much of the hands-on work. I set the task, approve the changes and answer for the result.
- **Stack:** Next.js, React, TypeScript, GSAP, Tailwind CSS, Python, Cloudflare Workers and R2

## The problem

FreshBrand, a branding agency, had its portfolio in a 66 MB PDF with 119 pages and ten client cases. A file that size is slow to open from a link and hard to read on a phone. The website had to keep the printed design, page by page.

## What I did

- Wrote scripts that read the position of text, images and shapes from the PDF, so the web pages follow the printed layout.
- Kept the text as real text. Visitors can select it, and search engines and screen readers can read it.
- Added motion: an animated cover, moving planets and star trails, and transitions between pages.
- Made two layouts. Laptops show one page per screen. Phones show the pages stacked, with free scrolling.
- Added a menu to jump between chapters and cases, keyboard navigation, and a reduced-motion mode.
- Published it as static files on Cloudflare, so there is no server to maintain. The original PDF is still available to download.

## How it is checked

Automated checks compare the text on the site with the PDF and test the menu, keyboard, layout and motion at desktop and phone sizes. Before launch, the site was also tested by hand on an iPhone and an Android phone.

## Result

All ten cases are live on one page, at https://portfolio.freshbrand.co. The source code is private, but I can walk you through it on request.
