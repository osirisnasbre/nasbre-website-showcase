[Portfolio](https://github.com/osirisnasbre)  /  [Web](https://github.com/users/osirisnasbre/projects/9)

# NASBRE Website

A bilingual portfolio built with **Next.js 16, React 19, TypeScript, Tailwind CSS 4 and Framer Motion**.

## From the home page to a case study

Visitors can browse featured work, open a project card and read the technical case study on its own page. Team profiles, partner information, frequently asked questions and contact options give visitors context before they get in touch.

The home page puts selected work near the top and follows it with partners, contact options and common questions. The header and other shared navigation stay in place across routes. On mobile, a persistent WhatsApp button lets visitors request a proposal from anywhere on the home page.

## Switching languages without losing the page

A short English heading may take another line in Brazilian Portuguese. Shared text components handle those differences as the navigation, cards and headlines change language.

| User action | Interface response |
| --- | --- |
| Switch between Portuguese and English | Visible copy, localized page titles and the document language update together. |
| Return to the site | The saved language preference is restored. |
| Change the theme | The transition takes reduced-motion and forced-color preferences into account. |

### Making room for both translations

Consider a row of cards where an English label fits on one line and its Portuguese equivalent takes two. If the label changes height during a language switch, the rest of the row moves with it.

For text that needs a stable footprint, a shared React component places both translations in the same CSS grid cell. Both contribute to its dimensions. Only the selected language is visible. The alternate text is hidden from screen readers and cannot intercept a click or be selected. As the viewport narrows, the browser can measure the two translations again without a fixed height for every breakpoint.

### Keeping the browser in sync

The language preference is stored in a cookie so the server can set the document language on the first response. After a switch, the client updates that attribute and the browser tab title. A case study gets its own localized title based on the current route.

### A theme switch with a fallback

On supported browsers, the theme toggle uses the View Transitions API for a radial reveal. If the API is unavailable, the page is hidden or the visitor prefers reduced motion, the new colors can take effect immediately. The preference persists across visits. Framer Motion also follows the user's motion setting across the component tree.
