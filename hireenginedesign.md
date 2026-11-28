# HireEngine Visual Design Rules

Use this document as the shared visual direction for every HireEngine page and interface. The supplied reference is a clean, editorial job-platform design: a white canvas, dark neutral typography, confident but restrained calls to action, generous spacing, human photography, and compact, carefully grouped job information. Apply its visual principles to HireEngine's own hiring workflow; do not reproduce the reference brand, logo, copy, or exact page composition.

## 1. Product character

HireEngine should feel clear, considered, capable, and human. The interface supports hiring teams with role management, candidate review, and interview coordination; AI is advisory and people remain responsible for decisions.

- Prioritize clarity over decoration. Each screen should make its purpose and next action immediately understandable.
- Use a calm, light foundation and purposeful contrast. Avoid a futuristic, neon, or overly playful presentation.
- Treat people and candidate data respectfully. Do not use imagery, labels, or copy that implies AI makes the hiring decision.
- Keep the public marketing experience inviting and spacious. Keep the recruiter workspace information-dense enough to support real work.

## 2. Colour

The reference is predominantly white and soft neutral grey with near-black text and black primary buttons. Use that as the visual baseline.

| Role | Guidance |
| --- | --- |
| Page canvas | White (`#FFFFFF`) for public and form pages; a very light neutral such as `#F7F8FA` may distinguish the recruiter workspace. |
| Raised surface | White, used for meaningful content groupings such as forms, candidate rows, and job panels. |
| Primary text | Near-black / deep slate (`#111318` or the existing `--text-primary`). |
| Supporting text | Readable mid-grey (`#5F6368` or the existing `--text-secondary`). Use lighter grey only for metadata that is genuinely secondary. |
| Primary action | Near-black fill with white text, matching the reference's high-contrast buttons. Keep the existing HireEngine indigo available as a restrained brand/action accent where the application already depends on it. |
| Borders and separators | Very light neutral (`#E7E9ED` or existing border tokens), used sparingly to clarify real grouping or control boundaries. |
| Status colours | Use the existing semantic status tokens. Status must be conveyed by text or an icon as well as colour. |

Rules:

- Keep most of each screen neutral. Use one prominent action colour at a time; don't make both indigo and cyan compete with the black/white visual language.
- Keep cyan and indigo as small, functional accents rather than broad backgrounds, gradients, or decorative glows.
- Do not use gradients, glass effects, glow, or heavy shadows as the default treatment.
- Do not use a colour alone to imply a candidate outcome, urgency, or error.
- Preserve the brand logo and existing semantic status colours. Do not recolour a status to make a screen more decorative.
- Maintain accessible text and control contrast in every theme and state.

## 3. Typography

Use **Inter** as the default typeface, consistent with the client application's existing typography. Use system sans-serif fallbacks. Do not introduce a second font unless there is a specific, documented brand need.

- Use sentence case. Keep labels short and descriptive; avoid all-caps micro-labels and excessive letter spacing.
- Use regular or medium weights for large headings; reserve bold for emphasis, button labels, and key data.
- Public-page hero heading: approximately 40–56px on desktop, scaling fluidly and remaining readable on mobile. Keep it to two lines where possible.
- Section headings: approximately 28–36px on public pages; 20–28px in the recruiter workspace depending on hierarchy.
- Body text: 15–17px with comfortable line-height (about 1.5). Keep paragraphs to a readable measure.
- Navigation and supporting metadata: usually 12–14px, never so small or low-contrast that it becomes difficult to read.
- Dashboard numbers may be larger than labels, but must be tied to meaningful, real product data.
- Use a consistent hierarchy per page. Do not create many near-identical font sizes or use decorative type for candidate or job data.

## 4. Layout and spacing

### Shared layout

- Align page content to a consistent centered container. Use the existing project container where practical; target a maximum content width around 1,200px.
- Keep balanced left and right page margins. On narrow screens, use approximately 16–20px gutters.
- Use a consistent spacing scale based on 8px increments. Give sections and major groups more space than the controls and content within them.
- Align headings, body copy, controls, and repeated data to a small number of consistent edges.
- Use whitespace to show hierarchy, not as empty filler. Each section should have a clear purpose and enough content to fulfil it.
- Prefer simple, asymmetric two-column compositions for marketing sections when the text and image support each other. Stack them intentionally on small screens.

### Public and candidate-facing pages

- Use a simple header: HireEngine brand at the left, a small set of relevant links, and one clear account or application action.
- For a marketing hero, use a large, concise headline and supporting sentence on one side, with a relevant human photograph or a genuine product-interface preview on the other. Keep both visible without forcing excessive scrolling.
- Form the hero around the real HireEngine product: role setup, candidate review, or interview coordination. Do not turn the page into a generic job-search site unless that is the page's actual purpose.
- Use editorial section layouts with different but related arrangements: workflow with an image and ordered steps; product proof with a real interface crop; role or candidate content in readable lists.
- Use employment categories, company marks, counts, or testimonials only when real and relevant. Never invent customer logos, metrics, reviews, or endorsements.
- A footer should provide a clear, compact close with the brand and relevant destinations rather than an exhaustive duplicate navigation.

### Recruiter workspace

- Favor a practical, light workspace with a clear page title, visible primary task, and predictable navigation.
- Use compact, aligned data rows and panels for roles, candidates, and interviews. A slightly denser rhythm is appropriate here than on the marketing site.
- Make status, ownership, dates, and next actions easy to scan. Use consistent labels and align repeated values in columns where useful.
- Use borders or subtle surface changes only where they clarify groups, selection, or interactive boundaries. Keep shadows minimal and reserved for genuinely floating layers such as menus and dialogs.
- Avoid converting every metric, filter, or action into a separate decorative card. Keep related information together.
- Keep tables and candidate lists usable at tablet and phone sizes through responsive columns, deliberate wrapping, or an alternate stacked layout; never allow important actions to disappear off-screen.

## 5. Surfaces, controls, and interaction

- Use rounded corners consistently: subtle-to-moderate rounding on panels and controls, with stronger rounding only where it suits a large call to action. Avoid mixing many unrelated corner radii.
- Primary buttons should be high contrast, clearly named, and visually dominant over secondary actions. Secondary actions should not compete with the primary one.
- Inputs should have persistent labels, clear focus states, and helpful validation text. Placeholder text is not a label.
- Use a neutral surface for cards and job/candidate groupings; avoid nested cards and repeated box-in-box patterns.
- Use icons only when they clarify an action or familiar status. Pair unfamiliar icons with text or an accessible name.
- Every interactive element needs visible hover, focus, active, disabled, loading, and error states appropriate to its behavior.
- Do not make decorative content look clickable. Use semantic buttons and links for actual interactions.

## 6. Photography and product imagery

- Use imagery to make hiring feel human and to explain the product, not as generic decoration.
- Prefer authentic, professional, inclusive images of people in a work or interview context. Use natural expressions and believable settings; avoid clichéd stock-photo poses.
- In marketing sections, place the image beside the content it supports. Use a consistent crop and avoid placing text over a busy photograph.
- For product features, prefer genuine HireEngine screens or faithful interface captures over invented dashboards. Keep examples clearly marked as sample data if they are not real.
- Never copy the reference's image, logo, company marks, or exact text. Use only assets that the project owns or is licensed to use.
- Provide useful alternative text for informative images. Use empty alt text for purely decorative imagery.
- If no suitable, authorized image is available, use a real product view or a restrained neutral treatment; do not substitute unrelated images or emoji.

## 7. Content and messaging

- Write in plain, direct language. Prefer specific actions such as “Create a role,” “Review applicants,” or “Schedule an interview.”
- Explain AI as support for organization, structured review, or interview workflows. State clearly that hiring decisions remain with the human team.
- Keep headings concise and specific to the page. Put essential context in visible text, not in tiny labels or hover-only hints.
- Show accurate candidate, role, interview, and status information. Use clearly identified sample data in demos and empty states.
- Error, empty, loading, and success states should explain what happened and what the user can do next.
- Avoid claims about bias elimination, guaranteed hiring outcomes, or autonomous selection unless they are demonstrably true and approved.

## 8. Responsive behavior

- Design from the actual content and task, not by scaling down the desktop layout.
- On phones, stack hero text and imagery in a deliberate order, keep the primary action easy to reach, and reduce oversized typography without losing hierarchy.
- Collapse navigation into a keyboard-accessible menu when needed; do not hide the only route to a core task.
- Keep touch targets comfortably usable (aim for at least 44px in each dimension).
- Allow candidate names, job titles, and status text to wrap without overlap or truncation that hides meaning.
- Forms, interview controls, and dialogs must fit within the viewport and remain usable with the on-screen keyboard.
- Check layout at narrow phone, tablet, and desktop widths; prevent horizontal scrolling except for intentionally scrollable data regions.

## 9. Accessibility and motion

- Use semantic headings in order, landmarks, labels, and accessible names. Provide a skip link on pages with repeated navigation.
- Ensure all workflows are usable by keyboard, with a visible focus indicator and a logical focus order.
- Do not rely on colour, hover, or motion alone to communicate information.
- Respect `prefers-reduced-motion`. Keep transitions short and subtle; never animate essential content into an inaccessible or permanently hidden state.
- Preserve readable contrast and scalable text. Support zoom and reflow without loss of content or functionality.

## 10. Consistency and implementation

- Treat `src/client/src/index.css` as the current source for shared design tokens and base styles. Reuse its token names and existing components where possible; avoid scattering one-off colors and spacing values across pages.
- Keep page-specific layout styles close to their existing page or feature stylesheets, and use shared tokens for cross-page decisions.
- Before introducing a new pattern, check existing pages and components for an established equivalent.
- Apply this document to public pages, authentication, candidate application and interview flows, recruiter dashboards, job management, and interview rooms. Adapt density and interaction to each task while preserving shared typography, color, controls, and accessibility.
- When this document conflicts with functional or accessibility requirements, preserve functionality and accessibility, then make the smallest visual adjustment needed.

## Reference summary

The supplied image uses a bright white base, charcoal typography, light grey surfaces, large clean sans-serif headings, small restrained navigation, black rounded primary controls, generous page margins, and alternating text/image compositions. Its content uses a large human-led hero, process explanation, category browsing, and compact job listings. HireEngine should carry over this clarity, contrast, warmth, and compositional rhythm while centering its own recruiter workflow and real product capabilities.
