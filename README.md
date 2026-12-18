# Case Study No. 21 – KONKANSTAY – MULTI-PAGE WEBSITE FOR A COASTAL HOMESTAY

A responsive three-page homestay website built with HTML5 and CSS3. The pages share one stylesheet and the same header and footer. The wireframes were planned at 360 px and 1280 px before the page markup was written.

## Screenshots

The requested screenshot file names are:

| Page | Mobile (360 px) | Desktop (1280 px) |
| --- | --- | --- |
| Home | `home-mobile.png` | `home-desktop.png` |
| Rooms | `rooms-mobile.png` | `rooms-desktop.png` |
| Contact / enquiry | `contact-mobile.png` | `contact-desktop.png` |

These six browser screenshots still need to be captured. The browser available in this session blocked local page URLs, so I could not inspect or save the rendered pages here. The 768 px tablet layout is also part of the responsive rules but is not in the screenshot list.

The brief specifies three pages (Home, Rooms, Contact), while its screenshot list mentions a separate Gallery page. This submission follows the three-page specification; Contact is the enquiry page and there is no separate Gallery page.

## Tech info

- HTML5 pages with semantic landmarks, descriptive titles, and labelled form fields.
- CSS3 in one shared file: responsive navigation with current-page state, reusable room cards, CSS Grid and Flexbox, and mobile-first layouts with breakpoints for 360 px, 768 px, and 1280 px.
- Enquiry form uses native HTML5 validation (`required`, email type, minimum lengths, and an optional phone pattern). It demonstrates browser-side validation. The example `.example` email address must be replaced with the family's real booking inbox; a static HTML/CSS site cannot store or route enquiries on its own.
- Browser rendering and native form interaction still need manual verification because local page URLs were blocked in this session.
- Original generated image assets are local, so the main photographs do not depend on a third-party image host. The embedded OpenStreetMap and map directions need an internet connection.

## Outcome

Consistent three-page homestay site with shared navigation, a highlighted current page, four reusable room cards, and a form with browser-native validation rules. The form's empty and completed submission states still need browser verification.

## Folder structure

```text
.
├── index.html                 # Home
├── rooms.html                 # Four room cards
├── contact.html               # Enquiry form, map, and directions
├── styles.css                 # Shared responsive stylesheet
├── wireframes.md              # Mobile and desktop layout sketches
├── assets/
│   ├── konkan-coast-hero.jpg  # Home hero photograph
│   └── room-photo-grid.jpg    # Four room photos, cropped per card
└── screenshots/               # Capture checklist; PNG screenshots still pending
```

## Class-naming approach

The stylesheet uses block, element, modifier naming. A component starts with a block such as `.card`; its parts use element names such as `.card__image` and `.card__price`; a variation uses a modifier such as `.card--garden`. All four rooms share the same `.card` markup pattern and base styles. Their modifier classes choose one of the four image crops. Page-level sections use descriptive names such as `.hero`, `.room-grid`, and `.contact-grid`.

## Add a room card

1. In `rooms.html`, duplicate one `<article class="card ...">` inside `.room-grid`.
2. Change its modifier class, room number, image description, title, features, and sample nightly price.
3. For a new photograph, add an image asset and a matching modifier rule for that card's `.card__image` in `styles.css`. If the four-panel image sheet is reused, assign the new room one of its available crops.
4. Keep `.card` on every room so the shared spacing, borders, and typography remain consistent.

## Analytical answers

**Q1. How did one shared stylesheet reduce repetition, and what problem arises because the header markup is copied into three files?**

One stylesheet defines the colors, type, shared header and footer, card pattern, form controls, and responsive breakpoints once. Updating a shared rule updates every page. Since the header HTML is copied into three documents, a later markup change (such as a new link or logo) has to be repeated in each file; missing one can make the pages inconsistent. Plain HTML has no built-in include system for shared fragments.

**Q2. Which layout technique did you use for the room cards, and why?**

CSS Grid. The cards form one column on narrow screens and two equal columns from tablet width upward. Grid gives the cards aligned rows and consistent gaps while making the responsive column change a single rule. Flexbox is used for smaller one-dimensional groups such as navigation and card feature chips.

**Q3. What are the main limitations of a purely static site for this business, and how would you improve it for real-world use?**

The static form cannot safely save enquiries, confirm availability, or send an owner notification; rates and directions also need manual updates. Before launch, connect the form to a secure booking service or a small server-side endpoint, add spam protection and a privacy notice, confirm room rates and the exact map pin, and give the family an easy way to update availability and guest information. A booking calendar and analytics could be added if the owners need them.

## Validation and browser testing

- Nu HTML Checker 26.12.12: all three pages pass with no errors or warnings.
- W3C CSS Validator: `styles.css` passes CSS Level 3 + SVG with no errors. It reports eight informational notes that custom properties are not statically checked.
- Local structure checks: page nesting, unique IDs, internal links, image files, shared stylesheet references, current-page navigation, and the four room cards pass.
- Browser screenshots and visual checks at the requested viewport widths are pending because the browser session could not open the local pages.

## Sample content to confirm

The brief did not include the owners' actual guest comments, exact homestay address, or confirmed room rates. The guest notes and rates on these pages are sample copy. The map and directions currently use a sample point near Ganpatipule; replace them and the example form inbox with owner-approved details before publishing.
