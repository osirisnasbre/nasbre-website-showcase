[Portfolio](https://github.com/osirisnasbre)  /  [Web](https://github.com/users/osirisnasbre/projects/9)

# NASBRE Website

NASBRE is a bilingual portfolio for visitors who want to explore completed work, meet the team and discuss a project. The site works in Brazilian Portuguese and English. Readers can switch languages while looking at a particular case study, change the color scheme and return later with their preferences intact.

One of the most interesting problems was what happens to the rest of a page when just a few words change. A translated heading might need a second line. A longer button label can push its neighbors sideways. On a phone, a small movement can put a different control under someone's finger just as they reach for it. Those details influenced how I built the cards, navigation, language switch and animations.

**Built with** · Next.js 16, React 19, TypeScript, Tailwind CSS 4 and Framer Motion

<table>
<tr>
<td width="33%" valign="top"><strong>Environment</strong><br>Next.js and React</td>
<td width="33%" valign="top"><strong>Focus</strong><br>Bilingual portfolio</td>
<td width="33%" valign="top"><strong>Highlight</strong><br>Responsive case studies</td>
</tr>
</table>

<details>
<summary><strong>Contents</strong></summary>

1. [A visitor's path through the portfolio](#a-visitors-path-through-the-portfolio)
1. [Designing a project card for different screens](#designing-a-project-card-for-different-screens)
1. [Keeping two languages in the same layout](#keeping-two-languages-in-the-same-layout)
1. [Navigation across input methods](#navigation-across-input-methods)
1. [Motion that leaves controls usable](#motion-that-leaves-controls-usable)
1. [Answering a question without losing the reader](#answering-a-question-without-losing-the-reader)
1. [From an inquiry to a conversation](#from-an-inquiry-to-a-conversation)
1. [Review checklist for a new case study](#review-checklist-for-a-new-case-study)

</details>

## A visitor's path through the portfolio

A visitor arriving on the home page can move from the opening introduction directly to selected projects. Each card leads to a dedicated case study. Someone who already has a project in mind can open the full collection instead and choose from there. A case study has its own address, so two people discussing a particular piece of work can share the page they mean.

The rest of the home page brings together partners, contact options and frequently asked questions. The team page gives people a place to learn about the individuals behind the work. Shared navigation stays available across these routes, making it possible to move between a project, its broader context and the contact options without starting the visit over.

On phones, the home page keeps a proposal button at the bottom of the screen. It opens WhatsApp and uses the language selection to choose the opening message. This matters when a reader decides to reach out halfway through browsing. The same action remains within reach even if the contact section is several screens away.

## Designing a project card for different screens

The featured selection and the larger collection share a card component. Each instance receives the project content in both languages, its position in the list and a setting that controls how many early images receive loading priority. The card derives its destination and display title from the project data. Its entire surface acts as one link, so clicking the image and clicking the project title lead to the same destination.

<p align="center">
  <img src="assets/musa-rio.jpg" width="240" alt="Musa Rio tote, sunglasses and drink arranged on a sunlit table">
  <img src="assets/the-simple-gym.jpg" width="240" alt="Rows of white The Simple Gym bags against a warm gold backdrop">
  <br><em>Musa Rio and The Simple Gym. Both photographs start in portrait orientation before the card crops them to fit the screen.</em>
</p>

A narrow phone gives a card nearly the entire width of the screen. A desktop grid gives each project a fraction of a much larger window. The image frame switches from a wide video proportion on small screens to a four-to-three proportion as the layout widens. The image fills the available space, so a visitor may see a different crop of the same artwork on each device.

When a project has a cover image, a gradient darkens the lower portion where text sits over the artwork. The upper part remains clear. That distinction lets a bright photograph or illustration keep its character while giving the title a more predictable background. The gradient is decorative and stays out of the accessibility tree.

The page also tells the browser how much space a card image is likely to occupy. A high-resolution image that makes sense for a wide feature may be excessive in a narrow column. Providing that size information helps the browser select a suitable image, while loading priority goes to the first items a visitor is likely to encounter.

### What happens when a reader shares a case

A portfolio card has two jobs. It needs to earn a click in a collection, and it needs to describe the same work accurately when a reader shares its destination. I use the same project information for both jobs. The project title helps identify the route, the display title supplies the human-readable name, and the first available image can become the preview on a shared link.

```mermaid
flowchart TD
    A[Project content] --> B[Localized display title]
    A --> C[Case identifier]
    A --> D[First available image]
    B --> E[Project card]
    D --> E
    E --> F[Case page]
    C --> F
    F --> G[Page title and description]
    D --> H[Optional sharing image]
    G --> I[Link preview]
    H --> I
```

When a request reaches a case route, the page checks whether its identifier belongs to the catalog. A stale or mistyped address reaches the site's missing-page handling. That gives a reader a clear outcome even if the link came from an old conversation and the current navigation no longer points there.

The metadata generator looks up the entry for the selected language. It combines the category and description into a short summary and tries to end on a word boundary when it reaches the length limit. The page also declares a canonical address. When a cover exists, it supplies an absolute image URL for the sharing preview. Without an image, the title and description still give the recipient a useful introduction.

The distinction between an identifier and a display title matters when editing content. Correcting the way a brand appears on a card should leave the route usable. A change to the underlying identifier deserves a separate review because it can affect saved links, language lookups and metadata at the same time.

## Keeping two languages in the same layout

Consider two neighboring cards. In English, both titles fit on one line. In Portuguese, one needs two. If the browser measures only the visible title, switching languages can change the height of that card and move the next row just as the reader is trying to follow it.

For text that needs stable dimensions, a shared React component places the two translations in the same CSS grid cell. Both participate in layout, so the browser reserves enough room for the larger version at the current width. The alternate translation remains invisible, cannot intercept pointer events and cannot be selected. Screen readers receive only the active wording.

This approach has a visible cost. The shorter translation may have a little extra space below it. In a row of interactive cards, I prefer that space to a row that jumps when a visitor changes languages. The component can skip the extra markup when both versions are identical and no special line styling is needed.

### From a first visit to a returning visit

The language choice travels through several parts of the site. On a fresh request, the server can read a preference cookie and set the document language in the initial HTML. A shared language provider supplies the selected copy and the alternate translation to the components that need them.

When a visitor changes languages, the client updates the document language and saves the preference. The browser tab also reflects the page being read. The team page uses its translated page name. An individual case study looks up the current project and uses its localized display title. The home page retains the NASBRE name in both languages.

| Where the visitor is | What changes |
| --- | --- |
| Project collection | Titles, supporting text and link labels use the selected language. |
| Individual case study | Project copy and the browser tab title follow the active translation. |
| Mobile home page | The proposal action uses the corresponding WhatsApp greeting. |
| Returning visit | The stored language is available when the server builds the page. |

## Navigation across input methods

On a wide screen, navigation groups can appear next to one another. On a phone, the same destinations live behind a menu trigger. The hard part of the mobile menu is deciding where keyboard focus belongs while the drawer is visible, how the page behind it behaves and where the visitor lands when the drawer closes.

Opening the drawer temporarily prevents the page behind it from scrolling. Focus moves to the first destination, giving a keyboard user an immediate starting point. The menu handles Tab and Shift+Tab at the boundaries so the next key press stays among the visible controls. Escape closes the menu and returns focus to its trigger. The desktop menus also remember the button that opened them.

### A resize during navigation

A useful test is to open the mobile menu, leave focus inside it and then widen the window until the desktop controls appear. The mobile trigger may disappear while it still has keyboard focus. Without an explicit handoff, the reader can lose track of the current selection.

The header watches for the desktop breakpoint and can transfer focus to a visible desktop control. Closing the drawer restores the earlier scrolling behavior. This detail matters on tablets that move between portrait and landscape, and on desktops where a narrow browser window expands while someone is using it.

A separate distinction concerns where a navigation item goes. Some destinations point to a section on the home page, while others open a dedicated route. For a visitor on a case study, reaching the contact section requires getting back to the correct page before moving to the section. The header and footer share navigation data so those destinations can be maintained together. The active page link also carries a programmatic current-page indicator.

## Motion that leaves controls usable

The language transition can animate individual letters separately from their containers. The effect uses a temporary visual layer, hidden from assistive technology, while the underlying layout keeps its dimensions. Editable areas, form fields and text intended only for screen readers are excluded. If the window changes size during the effect, the old letter positions may no longer match the page, so the transition cleans up its temporary layer.

The theme switch has a different job. On browsers that support the View Transitions API, a radial reveal carries the new color scheme across the page. The toggle coordinates this reveal with its icon animation. The site can apply the colors immediately when the document is hidden, the browser lacks the required API or the reader has requested reduced motion or forced colors.

Framer Motion also follows the user's motion preference through a shared configuration. The language and theme effects have their own checks because some of their animation runs through browser APIs outside that shared component tree.

## Answering a question without losing the reader

The FAQ uses a button for each question. Opening one answer closes the previous one, and selecting the open question again collapses it. A rotating indicator gives visual feedback while the answer expands. The button also exposes its expanded state and identifies the answer it controls, so understanding the interaction does not depend on seeing the indicator rotate.

This is a particularly useful place to examine how the pieces work together. A visitor can open a long answer on a phone, switch languages and decide to contact the team. The answer needs room for the translated text, the controls need to communicate their state, and the proposal button needs to use the language the reader just selected. Those small interactions connect decisions made in the content model, the layout and the browser's native controls.

## From an inquiry to a conversation

A visitor who wants to discuss a project has several choices. One route opens WhatsApp directly. Another copies the displayed email address so the visitor can use a preferred mail client. A third lets the visitor write a short inquiry on the site and carry it into WhatsApp. Each option asks for a different level of commitment, so the page keeps them distinct.

### Preparing the message

The form reads the visitor's name, email address and message. It trims surrounding whitespace, adds a greeting in the current language and places each field on its own line. The field labels come from the same language selection as the form. The result is a draft that the visitor can review in WhatsApp before sending.

Opening a conversation and delivering a message are separate events. The site can prepare the link and ask the browser to open it. Only the visitor can finish sending the message in the destination application. The form therefore needs a useful response even when the browser cannot confirm that another window opened.

### Handling uncertain browser feedback

A browser can open a new tab successfully and still return an empty window reference when the new tab is isolated from the original page. Treating every empty response as a blocked popup would give some visitors a false warning. The component keeps the prepared destination available so the visitor has a manual route to the same conversation.

Copying an email address has a different interaction pattern. The address remains visible, the button describes its purpose in the selected language, and its feedback uses a polite live region. The visitor can stay on the current page while deciding which communication tool to use.

## Review checklist for a new case study

A new case touches more than its detail page. These are the checks I would use when reviewing an addition to the collection.

- **Identity and routing.** Open the card from both the featured selection and the collection. Copy the resulting address, open it in a fresh tab and confirm that the same case appears.
- **Language.** Compare a long Portuguese title with its English counterpart at a narrow width. Switch languages on the detail page, then inspect the tab title and the document language. Repeat after a reload.
- **Artwork.** Look at the image crop on a phone and in a wider grid. Check that the subject remains identifiable and the title stays legible over the brightest part of the photograph.
- **Input and motion.** Reach the card with the keyboard, open the menu and dismiss it with Escape. Repeat the language and theme changes with reduced motion enabled.
- **Sharing.** Inspect the generated title, canonical address and description. For a case without artwork, verify that the metadata omits the missing image.

These checks describe how to review a change. They do not establish a performance score or certify accessibility across devices. A final review still needs real content, several viewport sizes and the input methods the intended audience uses.
