# pho65middletown.com: WordPress site for a restaurant in New York

![Menu page of the Phở 65 website](images/pho65-menu.jpg)

- **Site:** https://pho65middletown.com
- **Client:** Phở 65, a Vietnamese restaurant, café and bakery in Middletown, New York
- **My role:** I coded this site myself: the custom theme and the plugins listed below. Claude helped with parts of it.
- **Stack:** WordPress, custom theme, Flatsome UX Builder, PHP, SCSS, JavaScript, Contact Form 7, ChowNow, Square API

## What the restaurant needed

A site where guests can read the menu, order online, ask for a table or catering, and buy a gift card. Staff also needed to change the menu and opening notices without a developer.

## What I built

- **Custom theme:** the layout and styling are coded for this site. Flatsome is used only for its page builder, so staff can edit pages. The theme has separate styles for each page and phone layouts.
- **Menu plugin**, [pho-menu-grid](https://github.com/vannamhh/pho-menu-grid): dishes are edited in the WordPress admin and shown in category tabs.
- **Square sync plugin:** brings dishes, prices, descriptions, categories and photos from the restaurant's Square account into the website menu. Staff can preview every change before it is applied, and dishes removed from Square are hidden, not deleted.
- **Online ordering plugin:** one switch turns every "Order Online" button on or off. When it is on, the buttons open ChowNow. When it is off, guests see a "Coming soon" message.
- **Announcement plugin:** a pop-up for holiday hours or events that starts and ends on set dates.
- **Reservation form** for large parties, private events and catering, with fields that change with the type of request.
- **Speed work:** critical CSS, font and image preloading, and lazy loading.
