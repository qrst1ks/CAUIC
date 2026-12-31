# Fenix UI

**React components that look like yours.** A collected archive of the Fenix UI registry source.

## Provenance

- Author: Amine Ben Moussa
- Upstream repository: https://github.com/BenMousaAmine/Fenix-ui
- Live site: https://fenix-ui.aminehub.com
- Upstream commit: `cbb6afbcf11a8deb1a7596540f78e2175b83941b`
- Collected: 2026-12-31
- License: MIT (Copyright (c) 2026 Amine Ben Moussa) — see [LICENSE](LICENSE), kept verbatim. This collection does not relicense the work.

## What is collected

The canonical library source from upstream `registry/fenix-ui/`, mirrored byte-for-byte: UI components, blocks, effects, templates, loaders, hooks, libraries, and design tokens. The upstream Next.js documentation site (`app/`, docs/showcase components, `design/`, `public/`, `skills/`, package files) is not collected; the generated shadcn registry JSON under upstream `public/r/` is also excluded because it is generated from this source.

Stack: Next.js 16, React 19, Tailwind CSS 4, TypeScript, shadcn registry conventions, Base UI primitives for some components. Upstream, items are installed with the shadcn CLI (`npx shadcn@latest add @fenix-ui/<name>`, starting with `@fenix-ui/base`); here they are archived as plain source files for reference and reuse under the MIT license. Items may depend on the base tokens and on each other — see `registryDependencies` in the upstream `registry.json`.

## Counts

Registry items: **408**. Source files: **480** (plus `LICENSE` and this README). Every file referenced by upstream `registry.json` is present, and every collected file is referenced by an item (480 file references, 480 files, no mismatches).

| Registry type | Items |
| --- | ---: |
| UI components (`registry:ui`) | 62 |
| Blocks and templates (`registry:block`) | 168 |
| Components and effects (`registry:component`) | 170 |
| Hooks (`registry:hook`) | 5 |
| Libraries (`registry:lib`) | 2 |
| Base style (`registry:style`) | 1 |

| Directory | Files |
| --- | ---: |
| `blocks/` | 209 |
| `components/` | 8 |
| `effects/` | 124 |
| `hooks/` | 6 |
| `lib/` | 6 |
| `loaders/` | 7 |
| `templates/` | 48 |
| `tokens/` | 10 |
| `ui/` | 62 |

Note on advertised counts: upstream describes 62 components, 161–162 blocks, 124 effects, and 6 templates. The registry actually contains 62 `registry:ui` items, 162 block items under `blocks/` plus 6 template items under `templates/` (168 `registry:block` total), and 124 effect items under `effects/` (part of the 170 `registry:component` items, which also cover loaders and shared pieces).

## Index

### UI components (62)

| Name | Title | Description | Files |
| --- | --- | --- | --- |
| `accordion` | Accordion | Expandable sections with animated height. | [accordion.tsx](ui/accordion.tsx) |
| `alert` | Alert | Alert in 5 tones, soft, outline or solid, with title, actions and dismiss. | [alert.tsx](ui/alert.tsx) |
| `alert-dialog` | Alert Dialog | Confirmation for destructive actions. | [alert-dialog.tsx](ui/alert-dialog.tsx) |
| `avatar` | Avatar | Profile picture in 6 sizes, round or square, with status and a group with +N. | [avatar.tsx](ui/avatar.tsx) |
| `badge` | Badge | Label with 8 tones, soft, solid, outline or glass look, 3 sizes, 2 shapes and a dot. | [badge.tsx](ui/badge.tsx) |
| `breadcrumb` | Breadcrumb | Page path with truncation. | [breadcrumb.tsx](ui/breadcrumb.tsx) |
| `button` | Button | Button with 9 variants, 6 sizes, pill shape, full width, loading state and a liquid glass variant. | [button.tsx](ui/button.tsx) |
| `calendar` | Calendar | Calendar with single or range selection, localizable. | [calendar.tsx](ui/calendar.tsx) |
| `card` | Card | Card with 4 variants and 7 materials, also interactive. | [card.tsx](ui/card.tsx) |
| `carousel` | Carousel | Snapping carousel with arrows, dots, keyboard, swipe, loop and autoplay that pauses on hover. | [carousel.tsx](ui/carousel.tsx) |
| `chart` | Chart | Container, tooltip and legend for Recharts with Fenix colors. | [chart.tsx](ui/chart.tsx) |
| `checkbox` | Checkbox | Checkbox with an indeterminate state and an animated check. | [checkbox.tsx](ui/checkbox.tsx) |
| `choice-card` | Choice Card | Selectable cards that work like radios or checkboxes, with icon, description and price. | [choice-card.tsx](ui/choice-card.tsx) |
| `collapsible` | Collapsible | Section that opens and closes with animated height. | [collapsible.tsx](ui/collapsible.tsx) |
| `combobox` | Combobox | Searchable select, single or multiple with chips. | [combobox.tsx](ui/combobox.tsx) |
| `command` | Command | Command palette with search, groups and shortcuts. | [command.tsx](ui/command.tsx) |
| `context-menu` | Context Menu | Menu on right click or long press. | [context-menu.tsx](ui/context-menu.tsx) |
| `data-table` | Data Table | Full-featured table: sorting, filters, selection, pagination (4 styles), server side, pinned and resizable columns, expandable rows, totals, cards on mobile and virtualization. | [data-table.tsx](ui/data-table.tsx) |
| `date-picker` | Date Picker | Pick a date or a range in a popover. | [date-picker.tsx](ui/date-picker.tsx) |
| `dialog` | Dialog | Modal window in frosted glass with a smooth spring. | [dialog.tsx](ui/dialog.tsx) |
| `drawer` | Drawer | Panel you drag from the bottom or the sides, with snap points. | [drawer.tsx](ui/drawer.tsx) |
| `dropdown-menu` | Dropdown Menu | Menu with groups, shortcuts, checkboxes and submenus. | [dropdown-menu.tsx](ui/dropdown-menu.tsx) |
| `empty` | Empty | Empty state with icon, text and actions. | [empty.tsx](ui/empty.tsx) |
| `field` | Field | Label, description and error connected to the control. | [field.tsx](ui/field.tsx) |
| `file-tree` | File Tree | Keyboard-navigable tree of folders and files, with animated expand and selection. | [file-tree.tsx](ui/file-tree.tsx) |
| `file-upload` | File Upload | Upload with drag and drop, format and size checks, previews, progress, errors and retry. | [file-upload.tsx](ui/file-upload.tsx) |
| `hover-card` | Hover Card | Glass preview on hover. | [hover-card.tsx](ui/hover-card.tsx) |
| `input` | Input | Text field in 3 sizes, with filled and glass versions, connected to Field. | [input.tsx](ui/input.tsx) |
| `input-group` | Input Group | Field with icons, text and buttons before and after, a single border and a single focus ring, also in glass. | [input-group.tsx](ui/input-group.tsx) |
| `kbd` | Kbd | Shortcut keys, solid or glass. | [kbd.tsx](ui/kbd.tsx) |
| `label` | Label | Label for form controls. | [label.tsx](ui/label.tsx) |
| `menubar` | Menubar | Desktop app style menu bar. | [menubar.tsx](ui/menubar.tsx) |
| `meter` | Meter | Usage indicator with warning thresholds. | [meter.tsx](ui/meter.tsx) |
| `navbar` | Navbar | Navigation bar that turns to glass on scroll and hides when scrolling down. | [navbar.tsx](ui/navbar.tsx) |
| `navigation-menu` | Navigation Menu | Mega menu that moves and resizes between items. | [navigation-menu.tsx](ui/navigation-menu.tsx) |
| `number-input` | Number Input | Numeric field with plus and minus buttons. | [number-input.tsx](ui/number-input.tsx) |
| `otp-input` | OTP Input | Code in separate boxes with automatic paste. | [otp-input.tsx](ui/otp-input.tsx) |
| `pagination` | Pagination | Link or button pagination: numbers with ellipsis, simple, and compact with jump to page. | [pagination.tsx](ui/pagination.tsx) |
| `popover` | Popover | Anchored panel that grows out of the button that opens it. | [popover.tsx](ui/popover.tsx) |
| `progress` | Progress | Progress bar in 3 sizes and 4 colors, also in glass and indeterminate, plus a circular ring. | [progress.tsx](ui/progress.tsx) |
| `radio-group` | Radio Group | Single choice between options. | [radio-group.tsx](ui/radio-group.tsx) |
| `rating` | Rating | Star rating, also with halves, by mouse and keyboard, or read only. | [rating.tsx](ui/rating.tsx) |
| `resizable` | Resizable | Panels resizable by dragging or from the keyboard. | [resizable.tsx](ui/resizable.tsx) |
| `scroll-area` | Scroll Area | Scrollable area with subtle scrollbars. | [scroll-area.tsx](ui/scroll-area.tsx) |
| `segmented-control` | Segmented Control | Choice between a few options with a sliding indicator, also in liquid glass. | [segmented-control.tsx](ui/segmented-control.tsx) |
| `select` | Select | Pick from a list in frosted glass. | [select.tsx](ui/select.tsx) |
| `separator` | Separator | Horizontal or vertical divider, also with a label. | [separator.tsx](ui/separator.tsx) |
| `sidebar` | Sidebar | Sidebar that collapses to icons and becomes a drawer on mobile. | [sidebar.tsx](ui/sidebar.tsx) |
| `skeleton` | Skeleton | Shimmering placeholder while content loads. | [skeleton.tsx](ui/skeleton.tsx) |
| `slider` | Slider | Single or range slider, solid or glass. | [slider.tsx](ui/slider.tsx) |
| `spinner` | Spinner | Loading indicator as a ring, dots, bars, orbit or pulse. | [spinner.tsx](ui/spinner.tsx) |
| `stepper` | Stepper | Horizontal or vertical steps with status, error and return to completed steps. | [stepper.tsx](ui/stepper.tsx) |
| `switch` | Switch | Switch in 3 sizes, solid or glass. | [switch.tsx](ui/switch.tsx) |
| `table` | Table | Table with 4 styles (lines, striped, grid, borderless) and 3 densities. | [table.tsx](ui/table.tsx) |
| `tabs` | Tabs | Segment, line, pill or glass tabs, 3 sizes, horizontal or vertical. | [tabs.tsx](ui/tabs.tsx) |
| `textarea` | Textarea | Text area that grows with its content. | [textarea.tsx](ui/textarea.tsx) |
| `timeline` | Timeline | Vertical timeline with icons, tones and times. | [timeline.tsx](ui/timeline.tsx) |
| `toast` | Toast | Glass notifications with swipe, actions and promises. | [toast.tsx](ui/toast.tsx) |
| `toggle` | Toggle | Button that turns on or off. | [toggle.tsx](ui/toggle.tsx) |
| `toggle-group` | Toggle Group | Group of toggles with single or multiple selection. | [toggle-group.tsx](ui/toggle-group.tsx) |
| `toolbar` | Toolbar | Command bar, solid, frosted glass or liquid. | [toolbar.tsx](ui/toolbar.tsx) |
| `tooltip` | Tooltip | Hint with a delay only on the first one, solid or glass. | [tooltip.tsx](ui/tooltip.tsx) |

### Blocks and templates (168)

| Name | Title | Description | Files |
| --- | --- | --- | --- |
| `about` | About | About: mission, numbers, photos, values and investors. | [about.tsx](blocks/about.tsx) |
| `account-switcher` | Account Switcher | Menu to switch between accounts with their balances. | [account-switcher.tsx](blocks/account-switcher.tsx) |
| `agent-run` | Agent Run | Agent at work with steps, log, pause, stop and result. | [agent-run.tsx](blocks/agent-run.tsx) |
| `ai-chat` | AI Chat | Full AI chat with conversations, live replies, stop and regenerate. | [ai-chat.tsx](blocks/ai-chat.tsx) |
| `animated-list` | Animated List | List where new items enter at the top and push the others down. | [animated-list.tsx](blocks/animated-list.tsx) |
| `announcement-bar` | Announcement Bar | Dismissible announcement bar that remembers the choice. | [announcement-bar.tsx](blocks/announcement-bar.tsx) |
| `app-download` | App Download | Phone with the app, store buttons and QR code. | [app-download.tsx](blocks/app-download.tsx) |
| `app-shell` | App Shell | Collapsible sidebar, breadcrumb, ⌘K search, notifications and user menu. | [app-shell.tsx](blocks/app-shell.tsx) |
| `article-page` | Article Page | Article page with table of contents, progress and related articles. | [article-page.tsx](blocks/article-page.tsx) |
| `artifact-workspace` | Artifact Workspace | Chat side by side with a resizable preview with versions and code. | [artifact-workspace.tsx](blocks/artifact-workspace.tsx) |
| `audit-log` | Audit Log | Audit log by day with categories and search. | [audit-log.tsx](blocks/audit-log.tsx) |
| `balance-card` | Balance Card | Balance with 30-day trend, privacy and quick actions. | [balance-card.tsx](blocks/balance-card.tsx), [balance-chart.tsx](blocks/balance-chart.tsx) |
| `bento-grid` | Bento Grid | Bento with animated previews in every cell. | [bento-grid.tsx](blocks/bento-grid.tsx) |
| `blog` | Blog | Featured article and latest articles. | [blog.tsx](blocks/blog.tsx) |
| `book-demo` | Book Demo | Demo booking with calendar and time slots. | [book-demo.tsx](blocks/book-demo.tsx) |
| `browser-mockup` | Browser Mockup | Browser window with an address bar around any content. | [browser-mockup.tsx](blocks/browser-mockup.tsx) |
| `budget` | Budget | Budget by category with spending pace and editable limits. | [budget.tsx](blocks/budget.tsx) |
| `calendar-view` | Calendar View | Calendar with month and week views, colored events and details. | [calendar-view.tsx](blocks/calendar-view.tsx), [calendar-view-skeleton.tsx](blocks/calendar-view-skeleton.tsx) |
| `card-controls` | Card Controls | Card with 3D tilt, freeze, hidden details, limits and permissions. | [card-controls.tsx](blocks/card-controls.tsx) |
| `careers` | Careers | Filterable open positions and benefits. | [careers.tsx](blocks/careers.tsx) |
| `case-studies` | Case Studies | Case studies with results and quotes. | [case-studies.tsx](blocks/case-studies.tsx) |
| `category-page` | Category Page | Catalog with filters, sorting, active filters and quick view. | [category-page.tsx](blocks/category-page.tsx) |
| `category-preview` | Category Preview | Mosaic grid of categories. | [category-preview.tsx](blocks/category-preview.tsx) |
| `changelog` | Changelog | Releases with date, preview and changes. | [changelog.tsx](blocks/changelog.tsx) |
| `chat` | Chat | Team chat with channels, reactions, attachments and typing indicator. | [chat.tsx](blocks/chat.tsx) |
| `checkout` | Checkout | Three-step checkout with validation, shipping, payment and confirmation. | [checkout.tsx](blocks/checkout.tsx) |
| `code-section` | Code Section | Code samples with language tabs, highlighting and copy. | [code-section.tsx](blocks/code-section.tsx) |
| `coming-soon` | Coming Soon | Launch page with countdown and waitlist. | [coming-soon.tsx](blocks/coming-soon.tsx) |
| `comments-thread` | Comments Thread | Comments with nested replies, likes and sorting. | [comments-thread.tsx](blocks/comments-thread.tsx) |
| `community` | Community | Community numbers and a wall of faces. | [community.tsx](blocks/community.tsx) |
| `comparison` | Comparison | Us versus the alternatives table. | [comparison.tsx](blocks/comparison.tsx) |
| `connected-integrations` | Connected Integrations | Connected integrations with authorization and disconnect. | [connected-integrations.tsx](blocks/connected-integrations.tsx) |
| `contact` | Contact | Contact form, channels and map. | [contact.tsx](blocks/contact.tsx) |
| `content-section` | Content Section | Long-form text with image, list and quote. | [content-section.tsx](blocks/content-section.tsx) |
| `cookie-banner` | Cookie Banner | Cookie consent with preferences by category. | [cookie-banner.tsx](blocks/cookie-banner.tsx) |
| `creator-stats` | Creator Stats | Creator stats: KPIs, top posts and audience. | [creator-stats.tsx](blocks/creator-stats.tsx) |
| `crud-admin` | CRUD Admin | Create, edit and delete with a drawer form and undo. | [crud-admin.tsx](blocks/crud-admin.tsx) |
| `cta` | CTA | Closing band with the main action. | [cta.tsx](blocks/cta.tsx) |
| `currency-converter` | Currency Converter | Currency exchange with swap, fee and rate trend. | [currency-converter.tsx](blocks/currency-converter.tsx), [rate-chart.tsx](blocks/rate-chart.tsx) |
| `customer-account` | Customer Account | Customer area with loyalty points, orders, wishlist and addresses. | [customer-account.tsx](blocks/customer-account.tsx) |
| `dashboard-overview` | Dashboard Overview | KPIs with trends, charts, top customers and recent activity. | [dashboard-overview.tsx](blocks/dashboard-overview.tsx), [dashboard-charts.tsx](blocks/dashboard-charts.tsx), [dashboard-overview-skeleton.tsx](blocks/dashboard-overview-skeleton.tsx) |
| `data-import` | Data Import | CSV import with column mapping, errors and progress. | [data-import.tsx](blocks/data-import.tsx) |
| `device-screen` | Device Screen | Screen that scales real React content and tilts with the pointer, for mockups. | [device-screen.tsx](blocks/device-screen.tsx) |
| `document-editor` | Document Editor | Rich text editor on Tiptap with autosave. | [document-editor.tsx](blocks/document-editor.tsx) |
| `error-page` | Error Page | 404, 500, offline and maintenance error pages with the right actions. | [error-page.tsx](blocks/error-page.tsx) |
| `event-log` | Event Log | Live log with level and service filters and JSON details. | [event-log.tsx](blocks/event-log.tsx) |
| `event-schedule` | Event Schedule | Event schedule split by day. | [event-schedule.tsx](blocks/event-schedule.tsx) |
| `experience` | Experience | Resume timeline and skills. | [experience.tsx](blocks/experience.tsx) |
| `faq` | FAQ | Frequently asked questions in an accordion. | [faq.tsx](blocks/faq.tsx) |
| `feature-flags` | Feature Flags | Flags per environment with production confirmation and gradual rollout. | [feature-flags.tsx](blocks/feature-flags.tsx) |
| `feature-grid` | Feature Grid | Feature grid with icons. | [feature-grid.tsx](blocks/feature-grid.tsx) |
| `feature-tabs` | Feature Tabs | Feature tabs with a changing preview. | [feature-tabs.tsx](blocks/feature-tabs.tsx) |
| `feed-post` | Feed Post | Post with photo grid, like with a burst, double tap and share. | [feed-post.tsx](blocks/feed-post.tsx) |
| `file-manager` | File Manager | Folders, grid or list, drag-and-drop upload and preview. | [file-manager.tsx](blocks/file-manager.tsx) |
| `footer` | Footer | Large footer with columns, newsletter and brand. | [footer.tsx](blocks/footer.tsx) |
| `forgot-password` | Forgot Password | Password reset with resend after a wait. | [forgot-password.tsx](blocks/forgot-password.tsx) |
| `form-states` | Form States | Profile form with errors on each field, saving, a locked field, view only, a server error with retry and undo. | [form-states.tsx](blocks/form-states.tsx) |
| `glass-bottom-sheet` | Glass Bottom Sheet | iOS style bottom sheet with peek, half and full heights and a drag handle that snaps. | [glass-bottom-sheet.tsx](blocks/glass-bottom-sheet.tsx) |
| `glass-control-center` | Glass Control Center | Control center with glass tiles, toggles, do not disturb, brightness and volume. | [glass-control-center.tsx](blocks/glass-control-center.tsx) |
| `glass-dock` | Glass Dock | Glass dock with spring magnification, labels, open apps, notifications and arrow key navigation. | [glass-dock.tsx](blocks/glass-dock.tsx) |
| `glass-format-toolbar` | Glass Format Toolbar | Floating formatting toolbar with marks, alignment, lists, link and a rewrite action. | [glass-format-toolbar.tsx](blocks/glass-format-toolbar.tsx) |
| `glass-menu-bar` | Glass Menu Bar | Glass menu bar with app name, menus, status and clock. | [glass-menu-bar.tsx](blocks/glass-menu-bar.tsx) |
| `glass-notifications` | Glass Notifications | Lock screen style notification stack that expands, opens and dismisses. | [glass-notifications.tsx](blocks/glass-notifications.tsx) |
| `glass-now-playing` | Glass Now Playing | Glass music player with artwork, position, controls, favorites and volume. | [glass-now-playing.tsx](blocks/glass-now-playing.tsx) |
| `glass-photo-card` | Glass Photo Card | Photo card with a glass caption, location, author, badge and like button. | [glass-photo-card.tsx](blocks/glass-photo-card.tsx) |
| `glass-sidebar` | Glass Sidebar | macOS style floating sidebar with sections, counts and a highlighted current item. | [glass-sidebar.tsx](blocks/glass-sidebar.tsx) |
| `glass-spotlight` | Glass Spotlight | Spotlight style search with grouped results, keyboard navigation and a real listbox. | [glass-spotlight.tsx](blocks/glass-spotlight.tsx) |
| `glass-tab-bar` | Glass Tab Bar | Floating iOS style tab bar with a glass lens that slides to the active tab and a separate action button. | [glass-tab-bar.tsx](blocks/glass-tab-bar.tsx) |
| `glass-widgets` | Glass Widgets | Weather, calendar, stocks and battery widgets in liquid glass. | [glass-widgets.tsx](blocks/glass-widgets.tsx) |
| `help-center` | Help Center | Help center with instant search and categories. | [help-center.tsx](blocks/help-center.tsx) |
| `hero-centered` | Hero Centered | Centered hero with announcement, gradient title, two CTAs and social proof. | [hero-centered.tsx](blocks/hero-centered.tsx) |
| `hero-product` | Hero Product | Hero with a 3D product that straightens on scroll. | [hero-product.tsx](blocks/hero-product.tsx) |
| `hero-shader` | Hero Shader | Hero on a WebGL shader with liquid glass buttons and stats. | [hero-shader.tsx](blocks/hero-shader.tsx) |
| `hero-split` | Hero Split | Split hero with key points and a product screen with a border beam. | [hero-split.tsx](blocks/hero-split.tsx) |
| `hero-video` | Hero Video | Hero with background video, animated fallback and the full video in a dialog. | [hero-video.tsx](blocks/hero-video.tsx) |
| `hero-waitlist` | Hero Waitlist | Hero with waitlist sign-up and animated confirmation. | [hero-waitlist.tsx](blocks/hero-waitlist.tsx) |
| `how-it-works` | How It Works | Numbered steps connected by a line. | [how-it-works.tsx](blocks/how-it-works.tsx) |
| `image-compare` | Image Compare | Before and after comparison with a draggable, keyboard-friendly divider. | [image-compare.tsx](blocks/image-compare.tsx) |
| `image-generator` | Image Generator | Image generator with styles, formats, variations and preview. | [image-generator.tsx](blocks/image-generator.tsx) |
| `inbox` | Inbox | Resizable list and reading pane, keyboard navigable. | [inbox.tsx](blocks/inbox.tsx), [inbox-skeleton.tsx](blocks/inbox-skeleton.tsx) |
| `install-command` | Install Command | Install command with tabs and copy. | [install-command.tsx](blocks/install-command.tsx) |
| `integrations-directory` | Integrations Directory | Integrations directory with filters and details. | [integrations-directory.tsx](blocks/integrations-directory.tsx) |
| `integrations-orbit` | Integrations Orbit | Logos orbiting around the product. | [integrations-orbit.tsx](blocks/integrations-orbit.tsx) |
| `invoice-editor` | Invoice Editor | Invoice with reorderable lines, tax by rate and withholding tax. | [invoice-editor.tsx](blocks/invoice-editor.tsx) |
| `kanban` | Kanban | Board with columns and cards to drag with mouse, touch and keyboard, plus quick add. | [kanban.tsx](blocks/kanban.tsx), [kanban-skeleton.tsx](blocks/kanban-skeleton.tsx) |
| `landing-navbar` | Landing Navbar | Transparent navbar that turns to glass on scroll, with mega menu and mobile menu. | [landing-navbar.tsx](blocks/landing-navbar.tsx) |
| `laptop-mockup` | Laptop Mockup | CSS 3D laptop with real React content on the screen. | [laptop-mockup.tsx](blocks/laptop-mockup.tsx) |
| `legal-page` | Legal Page | Legal page with summary and numbered table of contents. | [legal-page.tsx](blocks/legal-page.tsx) |
| `login-form` | Login Form | Sign in with password, email link, passkey and SSO. | [login-form.tsx](blocks/login-form.tsx) |
| `logo-cloud` | Logo Cloud | Customer logos in a marquee or a grid. | [logo-cloud.tsx](blocks/logo-cloud.tsx) |
| `media-gallery` | Media Gallery | Mosaic gallery with lightbox, swiping and zoom. | [media-gallery.tsx](blocks/media-gallery.tsx) |
| `mini-cart` | Mini Cart | Side cart with quantity, free shipping and subtotal. | [mini-cart.tsx](blocks/mini-cart.tsx) |
| `multi-step-loader` | Multi Step Loader | Multi-step loader, inline or full screen. | [multi-step-loader.tsx](blocks/multi-step-loader.tsx) |
| `newsletter` | Newsletter | Newsletter sign-up with confirmation. | [newsletter.tsx](blocks/newsletter.tsx) |
| `onboarding-checklist` | Onboarding Checklist | Getting started checklist with a progress ring. | [onboarding-checklist.tsx](blocks/onboarding-checklist.tsx) |
| `onboarding-wizard` | Onboarding Wizard | Step-by-step onboarding with progress and invites. | [onboarding-wizard.tsx](blocks/onboarding-wizard.tsx) |
| `order-history` | Order History | Orders with status, tracking, reorder and invoice. | [order-history.tsx](blocks/order-history.tsx), [order-history-skeleton.tsx](blocks/order-history-skeleton.tsx) |
| `order-tracking` | Order Tracking | Step-by-step shipping status with carrier updates. | [order-tracking.tsx](blocks/order-tracking.tsx) |
| `page-header` | Page Header | Header for inner pages with breadcrumb. | [page-header.tsx](blocks/page-header.tsx) |
| `phone-mockup` | Phone Mockup | CSS 3D phone with real React content on the screen. | [phone-mockup.tsx](blocks/phone-mockup.tsx) |
| `plan-usage` | Plan Usage | Current plan and usage with thresholds and a limit warning. | [plan-usage.tsx](blocks/plan-usage.tsx) |
| `podcast-player` | Podcast Player | Podcast player with waveform, chapters, skips and speed. | [podcast-player.tsx](blocks/podcast-player.tsx) |
| `portfolio` | Portfolio | Value, chart by period, allocation and sortable holdings. | [portfolio.tsx](blocks/portfolio.tsx), [portfolio-chart.tsx](blocks/portfolio-chart.tsx), [portfolio-skeleton.tsx](blocks/portfolio-skeleton.tsx) |
| `post-composer` | Post Composer | New post with ring counter, photos, audience and scheduling. | [post-composer.tsx](blocks/post-composer.tsx) |
| `press` | Press | Press quotes and awards. | [press.tsx](blocks/press.tsx) |
| `pricing` | Pricing | Plans with an animated monthly or yearly price. | [pricing.tsx](blocks/pricing.tsx) |
| `pricing-calculator` | Pricing Calculator | Sliders that update the price in real time. | [pricing-calculator.tsx](blocks/pricing-calculator.tsx) |
| `pricing-table` | Pricing Table | Full plan comparison table. | [pricing-table.tsx](blocks/pricing-table.tsx) |
| `product-compare` | Product Compare | Comparison table with add, remove and differences only. | [product-compare.tsx](blocks/product-compare.tsx) |
| `product-page` | Product Page | Product page with gallery and zoom, variants, quantity and details. | [product-page.tsx](blocks/product-page.tsx) |
| `profile-header` | Profile Header | Profile header with cover, follow, notifications and tabs. | [profile-header.tsx](blocks/profile-header.tsx) |
| `promo-popup` | Promo Popup | Exit-intent discount popup with countdown. | [promo-popup.tsx](blocks/promo-popup.tsx) |
| `promo-section` | Promo Section | Limited-time offer with countdown and product bundle. | [promo-section.tsx](blocks/promo-section.tsx) |
| `prompt-input` | Prompt Input | Growing prompt field with attachments, / commands, microphone and stop. | [prompt-input.tsx](blocks/prompt-input.tsx) |
| `purchase-benefits` | Purchase Benefits | Shipping, returns, payments and support in a row or in cards. | [purchase-benefits.tsx](blocks/purchase-benefits.tsx) |
| `quick-view` | Quick View | Product quick view in a dialog with colors, sizes and quantity. | [quick-view.tsx](blocks/quick-view.tsx) |
| `recent-purchases` | Recent Purchases | Subtle notifications of recent purchases. | [recent-purchases.tsx](blocks/recent-purchases.tsx) |
| `recently-viewed` | Recently Viewed | Carousel of recently viewed products. | [recently-viewed.tsx](blocks/recently-viewed.tsx) |
| `resource-detail` | Resource Detail | Detail page with tabs, history and side panel. | [resource-detail.tsx](blocks/resource-detail.tsx) |
| `resource-list` | Resource List | List page with saved views, filters and bulk actions. | [resource-list.tsx](blocks/resource-list.tsx), [resource-list-skeleton.tsx](blocks/resource-list-skeleton.tsx) |
| `resources` | Resources | Library of guides, ebooks and webinars with filters. | [resources.tsx](blocks/resources.tsx) |
| `returns` | Returns | Guided return: products, reason, refund and label. | [returns.tsx](blocks/returns.tsx) |
| `reviews-summary` | Reviews Summary | Average, filterable star distribution and helpful reviews. | [reviews-summary.tsx](blocks/reviews-summary.tsx) |
| `roadmap` | Roadmap | Public roadmap in columns with votes. | [roadmap.tsx](blocks/roadmap.tsx) |
| `roles-permissions` | Roles and Permissions | Permissions matrix by role with groups. | [roles-permissions.tsx](blocks/roles-permissions.tsx) |
| `scroll-features` | Scroll Features | Features told on scroll with a sticky image. | [scroll-features.tsx](blocks/scroll-features.tsx) |
| `search-results` | Search Results | Search results with filters, sorting and highlighting. | [search-results.tsx](blocks/search-results.tsx) |
| `security` | Security | Certifications and security features. | [security.tsx](blocks/security.tsx) |
| `send-money` | Send Money | Three-step bank transfer with keypad and press-and-hold confirmation. | [send-money.tsx](blocks/send-money.tsx) |
| `services` | Services | Service packages with price, timeline and deliverables. | [services.tsx](blocks/services.tsx) |
| `settings-account` | Settings Account | Email, password, two-step verification, sessions and danger zone. | [settings-account.tsx](blocks/settings-account.tsx) |
| `settings-api-keys` | Settings API Keys | Create, copy once and revoke API keys. | [settings-api-keys.tsx](blocks/settings-api-keys.tsx) |
| `settings-billing` | Settings Billing | Plan, usage, payment methods and invoices. | [settings-billing.tsx](blocks/settings-billing.tsx) |
| `settings-notifications` | Settings Notifications | Events and channels matrix, frequency and do not disturb. | [settings-notifications.tsx](blocks/settings-notifications.tsx) |
| `settings-profile` | Settings Profile | Profile with photo, personal details and preferences. | [settings-profile.tsx](blocks/settings-profile.tsx) |
| `settings-team` | Settings Team | Invites, members and roles with available seats. | [settings-team.tsx](blocks/settings-team.tsx) |
| `shop-the-look` | Shop the Look | Image with clickable hotspots and a list of the items in the look. | [shop-the-look.tsx](blocks/shop-the-look.tsx) |
| `signup-form` | Signup Form | Sign up with real-time password requirements. | [signup-form.tsx](blocks/signup-form.tsx) |
| `social-feed` | Social Feed | Feed with tabs, incoming new posts and infinite loading. | [social-feed.tsx](blocks/social-feed.tsx) |
| `spending-categories` | Spending Categories | Spending donut by category compared with the previous month. | [spending-categories.tsx](blocks/spending-categories.tsx), [spending-chart.tsx](blocks/spending-chart.tsx) |
| `stats` | Stats | Large numbers that count up to their value. | [stats.tsx](blocks/stats.tsx) |
| `status-page` | Status Page | Service status with 90-day uptime and incidents. | [status-page.tsx](blocks/status-page.tsx) |
| `store-locator` | Store Locator | Store search with list, map and store details. | [store-locator.tsx](blocks/store-locator.tsx) |
| `stories` | Stories | Stories with rings, full-screen viewer, progress bars and pause. | [stories.tsx](blocks/stories.tsx) |
| `task-list` | Task List | Tasks by due date with quick add and drag to reorder. | [task-list.tsx](blocks/task-list.tsx) |
| `team` | Team | Team members with role and contacts. | [team.tsx](blocks/team.tsx) |
| `template-assistant` | Template Assistant | AI app: full-page chat, images, agents, voice and usage with a narrow sidebar. | [assistant-shell.tsx](templates/assistant/assistant-shell.tsx), [layout.tsx](templates/assistant/layout.tsx), [assistant-chat.tsx](templates/assistant/assistant-chat.tsx), [assistant-images.tsx](templates/assistant/assistant-images.tsx), [assistant-agents.tsx](templates/assistant/assistant-agents.tsx), [assistant-voice.tsx](templates/assistant/assistant-voice.tsx), [assistant-usage.tsx](templates/assistant/assistant-usage.tsx) |
| `template-bank` | Template Bank | Fintech app: account, cards, payments and exchange, investments and invoices, with bottom tabs on mobile. | [bank-shell.tsx](templates/bank/bank-shell.tsx), [layout.tsx](templates/bank/layout.tsx), [bank-account.tsx](templates/bank/bank-account.tsx), [bank-cards.tsx](templates/bank/bank-cards.tsx), [bank-payments.tsx](templates/bank/bank-payments.tsx), [bank-investments.tsx](templates/bank/bank-investments.tsx), [bank-invoices.tsx](templates/bank/bank-invoices.tsx) |
| `template-creator` | Template Creator | Social and media: feed with stories, profile, explore, podcasts and videos, stats. | [creator-shell.tsx](templates/creator/creator-shell.tsx), [layout.tsx](templates/creator/layout.tsx), [creator-feed.tsx](templates/creator/creator-feed.tsx), [creator-profile.tsx](templates/creator/creator-profile.tsx), [creator-explore.tsx](templates/creator/creator-explore.tsx), [creator-media.tsx](templates/creator/creator-media.tsx), [creator-analytics.tsx](templates/creator/creator-analytics.tsx) |
| `template-startup` | Template Startup | SaaS marketing site: home, pricing, changelog, blog with article, contact and sign in. | [startup-shell.tsx](templates/startup/startup-shell.tsx), [startup-plans.ts](templates/startup/startup-plans.ts), [layout.tsx](templates/startup/layout.tsx), [startup-home.tsx](templates/startup/startup-home.tsx), [startup-pricing.tsx](templates/startup/startup-pricing.tsx), [startup-changelog.tsx](templates/startup/startup-changelog.tsx), [startup-blog.tsx](templates/startup/startup-blog.tsx), [startup-article.tsx](templates/startup/startup-article.tsx), [startup-contact.tsx](templates/startup/startup-contact.tsx), [startup-login.tsx](templates/startup/startup-login.tsx) |
| `template-store` | Template Store | E-commerce: home, category, product, checkout, customer area and returns with a shared cart. | [store-shell.tsx](templates/store/store-shell.tsx), [layout.tsx](templates/store/layout.tsx), [store-home.tsx](templates/store/store-home.tsx), [store-category.tsx](templates/store/store-category.tsx), [store-product.tsx](templates/store/store-product.tsx), [store-checkout.tsx](templates/store/store-checkout.tsx), [store-account.tsx](templates/store/store-account.tsx), [store-returns.tsx](templates/store/store-returns.tsx) |
| `template-workspace` | Template Workspace | SaaS app: overview, customers with details, integrations and webhooks, billing and settings. | [workspace-shell.tsx](templates/workspace/workspace-shell.tsx), [layout.tsx](templates/workspace/layout.tsx), [workspace-overview.tsx](templates/workspace/workspace-overview.tsx), [workspace-customers.tsx](templates/workspace/workspace-customers.tsx), [workspace-customer-detail.tsx](templates/workspace/workspace-customer-detail.tsx), [workspace-integrations.tsx](templates/workspace/workspace-integrations.tsx), [workspace-billing.tsx](templates/workspace/workspace-billing.tsx), [workspace-settings.tsx](templates/workspace/workspace-settings.tsx) |
| `terminal` | Terminal | Terminal that types commands and output when it scrolls into view. | [terminal.tsx](blocks/terminal.tsx) |
| `testimonials-carousel` | Testimonials Carousel | Carousel of quotes that advances automatically. | [testimonials-carousel.tsx](blocks/testimonials-carousel.tsx) |
| `testimonials-marquee` | Testimonials Marquee | Two moving rows of testimonials. | [testimonials-marquee.tsx](blocks/testimonials-marquee.tsx) |
| `testimonials-wall` | Testimonials Wall | Expandable wall of testimonials in columns. | [testimonials-wall.tsx](blocks/testimonials-wall.tsx) |
| `ticker` | Ticker | Quote ticker that flashes on every change. | [ticker.tsx](blocks/ticker.tsx) |
| `transaction-list` | Transaction List | Transactions by day with search, filters and details in a drawer. | [transaction-list.tsx](blocks/transaction-list.tsx) |
| `trial-banner` | Trial Banner | Free trial notice as a bar or a card with days left. | [trial-banner.tsx](blocks/trial-banner.tsx) |
| `trust-strip` | Trust Strip | Ratings and certifications below the CTA. | [trust-strip.tsx](blocks/trust-strip.tsx) |
| `upgrade-dialog` | Upgrade Dialog | Upgrade to a higher plan with billing, confirmation and confetti. | [upgrade-dialog.tsx](blocks/upgrade-dialog.tsx) |
| `use-cases` | Use Cases | Use cases filtered by industry. | [use-cases.tsx](blocks/use-cases.tsx) |
| `verify-code` | Verify Code | Verification with a 6-digit code and resend. | [verify-code.tsx](blocks/verify-code.tsx) |
| `video-player` | Video Player | Video player with full controls, captions, shortcuts and full screen. | [video-player.tsx](blocks/video-player.tsx) |
| `voice-mode` | Voice Mode | Voice mode with a sphere that reacts to sound and a transcript. | [voice-mode.tsx](blocks/voice-mode.tsx) |
| `webhooks` | Webhooks | Endpoints, events, signing secret, deliveries and retry. | [webhooks.tsx](blocks/webhooks.tsx) |
| `workspace-switcher` | Workspace Switcher | Workspace switcher with plan, role and shortcuts. | [workspace-switcher.tsx](blocks/workspace-switcher.tsx) |
| `world-map` | World Map | Dotted world map with animated arcs between locations. | [world-map.tsx](blocks/world-map.tsx) |

### Components and effects (170)

| Name | Title | Description | Files |
| --- | --- | --- | --- |
| `action-panel` | Action Panel | Panel with a setting and its action, also in a danger version. | [action-panel.tsx](blocks/action-panel.tsx) |
| `ai-demo-data` | AI Demo Data | Models, conversations, replies, sources, tools and agent steps for the AI blocks. | [ai-demo-data.ts](blocks/ai-demo-data.ts) |
| `animated-amount` | Animated Amount | Amount that rolls to the new value and can be hidden. | [animated-amount.tsx](blocks/animated-amount.tsx) |
| `animated-beam` | Animated Beam | Animated line that connects two elements. | [animated-beam.tsx](effects/animated-beam.tsx) |
| `animated-tooltip` | Animated Tooltip | Avatars with a tooltip that follows the cursor and tilts, also from the keyboard. | [animated-tooltip.tsx](effects/animated-tooltip.tsx) |
| `app-demo-data` | App Demo Data | Sample data shared by the screens: team, customers, activity and notifications. | [app-demo-data.ts](blocks/app-demo-data.ts) |
| `app-page-header` | App Page Header | App page header with actions, metadata and tabs. | [app-page-header.tsx](blocks/app-page-header.tsx) |
| `ascii-art` | ASCII Art | Image or animated scene rendered in ASCII characters. | [ascii-art.tsx](effects/ascii-art.tsx) |
| `aurora` | Aurora | Moving bands of light. | [aurora.tsx](effects/aurora.tsx) |
| `auth-layout` | Auth Layout | Split layout for sign-in pages, with a brand panel on a shader. | [auth-layout.tsx](blocks/auth-layout.tsx) |
| `background-beams` | Background Beams | Beams of light that fall and burst when they hit the bottom. | [background-beams.tsx](effects/background-beams.tsx) |
| `balance-loader` | Balance Loader | Banking and finance: digits roll column by column and settle where the balance will be. | [balance-loader.tsx](loaders/balance-loader.tsx) |
| `border-beam` | Border Beam | Beam of light that travels along the border. | [border-beam.tsx](effects/border-beam.tsx) |
| `box-reveal` | Box Reveal | A colored block uncovers the content. | [box-reveal.tsx](effects/box-reveal.tsx) |
| `calendar-loader` | Calendar Loader | Bookings and calendars: days fill in across the month and the free ones stand out. | [calendar-loader.tsx](loaders/calendar-loader.tsx) |
| `card-stack` | Card Stack | Stack of cards that cycles on its own and pauses on hover. | [card-stack.tsx](effects/card-stack.tsx) |
| `cart` | Cart | Cart provider with lines per variant, quantity and subtotal. | [cart.tsx](blocks/cart.tsx) |
| `chart-loader` | Chart Loader | Analytics: bars look for their height and settle into a chart. | [chart-loader.tsx](loaders/chart-loader.tsx) |
| `chat-message` | Chat Message | User or assistant message with reasoning, tools, sources and actions. | [chat-message.tsx](blocks/chat-message.tsx) |
| `circular-text` | Circular Text | Text laid out in a rotating circle. | [circular-text.tsx](effects/circular-text.tsx) |
| `click-spark` | Click Spark | Sparks that burst from the click point. | [click-spark.tsx](effects/click-spark.tsx) |
| `color-swatches` | Color Swatches | Color picker with an animated ring and sold out variants. | [color-swatches.tsx](blocks/color-swatches.tsx) |
| `commerce-demo-data` | Commerce Demo Data | Catalog, orders and price formatting for the e-commerce blocks. | [commerce-demo-data.ts](blocks/commerce-demo-data.ts) |
| `confetti` | Confetti | Confetti from a button or from code. | [confetti.tsx](effects/confetti.tsx) |
| `cover-flow` | Cover Flow | 3D carousel of covers. | [cover-flow.tsx](effects/cover-flow.tsx) |
| `cursor-reveal` | Cursor Reveal | Circle under the cursor that uncovers a second layer. | [cursor-reveal.tsx](effects/cursor-reveal.tsx) |
| `cursor-trail` | Cursor Trail | Trail or sparks behind the cursor. | [cursor-trail.tsx](effects/cursor-trail.tsx) |
| `custom-cursor` | Custom Cursor | Custom cursor that grows over links and shows a label. | [custom-cursor.tsx](effects/custom-cursor.tsx) |
| `demo-logos` | Demo Logos | Ten made-up brands to use as placeholders in blocks. | [demo-logos.tsx](blocks/demo-logos.tsx) |
| `depth-stack` | Depth Stack | Cards in depth to scroll through with the wheel or arrow keys. | [depth-stack.tsx](effects/depth-stack.tsx) |
| `direction-aware-card` | Direction Aware Card | Overlay that enters from the side of the cursor. | [direction-aware-card.tsx](effects/direction-aware-card.tsx) |
| `discount-code` | Discount Code | Discount code field with validation, error and applied code. | [discount-code.tsx](blocks/discount-code.tsx) |
| `dither` | Dither | Dithered background with Paper Shaders. | [dither.tsx](effects/dither.tsx) |
| `dot-reveal` | Dot Reveal | Colored dots that expand from the cursor on hover. | [dot-reveal.tsx](effects/dot-reveal.tsx) |
| `draggable-card` | Draggable Card | Draggable card that bounces off the edges. | [draggable-card.tsx](effects/draggable-card.tsx) |
| `draw-text` | Draw Text | Text whose outline draws itself and then fills in. | [draw-text.tsx](effects/draw-text.tsx) |
| `dynamic-island` | Dynamic Island | Pill that changes shape and content with a spring between states. | [dynamic-island.tsx](effects/dynamic-island.tsx) |
| `electric-border` | Electric Border | Border that crackles like an electric discharge, with an SVG filter. | [electric-border.tsx](effects/electric-border.tsx) |
| `encrypted-card` | Encrypted Card | Random characters under the cursor. | [encrypted-card.tsx](effects/encrypted-card.tsx) |
| `expandable-card` | Expandable Card | Card that expands into a dialog with a shared element. | [expandable-card.tsx](effects/expandable-card.tsx) |
| `expandable-toolbar` | Expandable Toolbar | Toolbar that expands into a panel for the selected tool. | [expandable-toolbar.tsx](effects/expandable-toolbar.tsx) |
| `fintech-demo-data` | Fintech Demo Data | Accounts, transactions, contacts, securities, rates and amount formatting. | [fintech-demo-data.ts](blocks/fintech-demo-data.ts) |
| `flickering-grid` | Flickering Grid | Grid of small squares that flicker gently. | [flickering-grid.tsx](effects/flickering-grid.tsx) |
| `flip-card` | Flip Card | Card that flips in 3D. | [flip-card.tsx](effects/flip-card.tsx) |
| `flip-words` | Flip Words | Word that changes letter by letter with a container that adapts. | [flip-words.tsx](effects/flip-words.tsx) |
| `fluted-glass` | Fluted Glass | Image behind fluted glass, with Paper Shaders. | [fluted-glass.tsx](effects/fluted-glass.tsx) |
| `focus-cards` | Focus Cards | Grid where the other cards blur. | [focus-cards.tsx](effects/focus-cards.tsx) |
| `focus-words` | Focus Words | One sharp word at a time with a moving frame. | [focus-words.tsx](effects/focus-words.tsx) |
| `folder-reveal` | Folder Reveal | Folder that opens and shows its files. | [folder-reveal.tsx](effects/folder-reveal.tsx) |
| `free-shipping-bar` | Free Shipping Bar | Bar that shows how much is left for free shipping. | [free-shipping-bar.tsx](blocks/free-shipping-bar.tsx) |
| `glass-lens` | Glass Lens | Glass lens to drag over content, also with the arrow keys. | [glass-lens.tsx](effects/glass-lens.tsx) |
| `glass-scene` | Glass Scene | WebGL2 scene with draggable glass drops that refract a background or an image in every browser, with a fallback without WebGL. | [glass-scene.tsx](effects/glass-scene.tsx) |
| `glass-surface` | Glass Surface | Glass surface with refraction, dispersion and glare in Chromium, and blur with a rim in other browsers. | [glass-surface.tsx](components/glass-surface.tsx) |
| `glitch-text` | Glitch Text | Text with RGB glitch. | [glitch-text.tsx](effects/glitch-text.tsx) |
| `globe` | Globe | Draggable 3D globe with office locations. | [globe.tsx](effects/globe.tsx) |
| `glow-card` | Glow Card | Card with a colored glow on hover. | [glow-card.tsx](effects/glow-card.tsx) |
| `gooey` | Gooey | SVG filter that merges nearby elements. | [gooey.tsx](effects/gooey.tsx) |
| `gradient-border` | Gradient Border | Border with a rotating conic gradient. | [gradient-border.tsx](effects/gradient-border.tsx) |
| `gradient-text` | Gradient Text | Text with an animated gradient. | [gradient-text.tsx](effects/gradient-text.tsx) |
| `grain` | Grain | Grain texture over any background. | [grain.tsx](effects/grain.tsx) |
| `hero-parallax` | Hero Parallax | Rows of cards that straighten and slide with the scroll. | [hero-parallax.tsx](effects/hero-parallax.tsx) |
| `highlighter` | Highlighter | Hand-drawn highlight, underline, circle or box. | [highlighter.tsx](effects/highlighter.tsx) |
| `holo-card` | Holo Card | Holographic card with foil that changes with the angle. | [holo-card.tsx](effects/holo-card.tsx) |
| `horizontal-scroll` | Horizontal Scroll | Section that scrolls sideways as you scroll down. | [horizontal-scroll.tsx](effects/horizontal-scroll.tsx) |
| `icon-cloud` | Icon Cloud | CSS 3D sphere of icons that rotates and can be dragged. | [icon-cloud.tsx](effects/icon-cloud.tsx) |
| `interactive-grid` | Interactive Grid | Grid with cells that light up under the cursor and slowly fade. | [interactive-grid.tsx](effects/interactive-grid.tsx) |
| `intro-loader` | Intro Loader | Full-screen intro loader with a percentage. | [intro-loader.tsx](effects/intro-loader.tsx) |
| `kinetic-text` | Kinetic Text | Large text that moves and skews with the scroll. | [kinetic-text.tsx](effects/kinetic-text.tsx) |
| `lamp` | Lamp | Cone of light from above. | [lamp.tsx](effects/lamp.tsx) |
| `laptop-scroll` | Laptop Scroll | Laptop that opens as you scroll, with real React content. | [laptop-scroll.tsx](effects/laptop-scroll.tsx) |
| `light-rays` | Light Rays | Rays of light that sway from above, in CSS. | [light-rays.tsx](effects/light-rays.tsx) |
| `line-shadow-text` | Line Shadow Text | Text with an animated striped shadow. | [line-shadow-text.tsx](effects/line-shadow-text.tsx) |
| `link-preview` | Link Preview | Link with a card preview: image, title and description. | [link-preview.tsx](effects/link-preview.tsx) |
| `liquid-glass` | Liquid Glass Mode | Turns the app into iOS and macOS style liquid glass: real refraction on bars, menus and controls, calm content surfaces, wallpapers that follow the theme color, presets, glass controls, floating bars and solid fallbacks. | [liquid-glass.css](tokens/liquid-glass.css), [liquid-glass.ts](lib/liquid-glass.ts), [use-liquid-glass.ts](hooks/use-liquid-glass.ts), [liquid-glass-panel.tsx](components/liquid-glass-panel.tsx), [liquid-glass-lens.tsx](components/liquid-glass-lens.tsx) |
| `liquid-reveal` | Liquid Reveal | Glass drop that swells, turns into a tile and reveals a logo. | [liquid-reveal.tsx](effects/liquid-reveal.tsx) |
| `loader-frame` | Loader Frame | Frame for drawing your own loader: size, label, short delay and reduced motion. | [loader-frame.tsx](loaders/loader-frame.tsx) |
| `magic-card` | Magic Card | Border that lights up near the cursor. | [magic-card.tsx](effects/magic-card.tsx) |
| `magnetic` | Magnetic | Element attracted to the cursor. | [magnetic.tsx](effects/magnetic.tsx) |
| `marquee` | Marquee | Continuous horizontal or vertical scrolling. | [marquee.tsx](effects/marquee.tsx) |
| `marquee-3d` | Marquee 3D | Columns of cards tilted in 3D that scroll in opposite directions. | [marquee-3d.tsx](effects/marquee-3d.tsx) |
| `mask-reveal` | Mask Reveal | Content uncovered by a growing circle or box. | [mask-reveal.tsx](effects/mask-reveal.tsx) |
| `masked-text` | Masked Text | Image, gradient or video inside the letters. | [masked-text.tsx](effects/masked-text.tsx) |
| `media-placeholder` | Media Placeholder | Landscape generated from a seed, in place of real photos. | [media-placeholder.tsx](blocks/media-placeholder.tsx) |
| `media-text` | Media Text | Video or any background visible inside the letters. | [media-text.tsx](effects/media-text.tsx) |
| `mesh-gradient` | Mesh Gradient | Animated mesh gradient in CSS. | [mesh-gradient.tsx](effects/mesh-gradient.tsx) |
| `message-content` | Message Content | Formatted reply text: headings, lists, copyable code and quotes. | [message-content.tsx](blocks/message-content.tsx) |
| `meteors` | Meteors | Meteors crossing the background. | [meteors.tsx](effects/meteors.tsx) |
| `model-picker` | Model Picker | Model picker with intelligence, speed and context. | [model-picker.tsx](blocks/model-picker.tsx) |
| `morphing-popover` | Morphing Popover | Popover that grows out of the button and takes its shape, with managed focus. | [morphing-popover.tsx](effects/morphing-popover.tsx) |
| `morphing-text` | Morphing Text | Words that morph into each other. | [morphing-text.tsx](effects/morphing-text.tsx) |
| `motion-blur` | Motion Blur | Horizontal blur proportional to velocity. | [motion-blur.tsx](effects/motion-blur.tsx) |
| `notifications-panel` | Notifications Panel | Notification center in a popover with tabs and mark as read. | [notifications-panel.tsx](blocks/notifications-panel.tsx), [notifications-panel-skeleton.tsx](blocks/notifications-panel-skeleton.tsx) |
| `number-ticker` | Number Ticker | Number with digits that roll like an odometer, in any format. | [number-ticker.tsx](effects/number-ticker.tsx) |
| `order-summary` | Order Summary | Order summary with discount, shipping, tax and a collapsible mobile version. | [order-summary.tsx](blocks/order-summary.tsx) |
| `outline-text` | Outline Text | Outline text that fills in under the cursor. | [outline-text.tsx](effects/outline-text.tsx) |
| `page-transition` | Page Transition | Page transition with React View Transition. | [page-transition.tsx](effects/page-transition.tsx) |
| `parallax` | Parallax | Parallax for blocks and images. | [parallax.tsx](effects/parallax.tsx) |
| `parallax-columns` | Parallax Columns | Columns that scroll at different speeds and directions. | [parallax-columns.tsx](effects/parallax-columns.tsx) |
| `parcel-loader` | Parcel Loader | Shops and orders: a parcel is filled, folded, taped, labelled and sent off. | [parcel-loader.tsx](loaders/parcel-loader.tsx) |
| `particle-text` | Particle Text | Text made of particles that flee from the cursor. | [particle-text.tsx](effects/particle-text.tsx) |
| `particles` | Particles | Canvas particles attracted to the cursor. | [particles.tsx](effects/particles.tsx) |
| `pattern` | Pattern | Dots, grid, lines, crosses and retro grid. | [pattern.tsx](effects/pattern.tsx) |
| `peel-sticker` | Peel Sticker | Sticker with a corner that peels off. | [peel-sticker.tsx](effects/peel-sticker.tsx) |
| `physics-letters` | Physics Letters | Letters that fall and can be dragged around with gravity. | [physics-letters.tsx](effects/physics-letters.tsx) |
| `pixel-card` | Pixel Card | Card that fills with pixels from the center on hover. | [pixel-card.tsx](effects/pixel-card.tsx) |
| `pixel-text` | Pixel Text | Pixel or LED text on canvas. | [pixel-text.tsx](effects/pixel-text.tsx) |
| `pixelate-image` | Pixelate Image | Image that resolves from large pixels to sharp. | [pixelate-image.tsx](effects/pixelate-image.tsx) |
| `product-art` | Product Art | Placeholder product image with gradient and icon, tinted by the selected color. | [product-art.tsx](blocks/product-art.tsx) |
| `product-card` | Product Card | Product card with colors, badges, wishlist, quick view and add to cart. | [product-card.tsx](blocks/product-card.tsx) |
| `product-mock` | Product Mock | Fake product screen: dashboard, table or editor. | [product-mock.tsx](blocks/product-mock.tsx) |
| `progressive-blur` | Progressive Blur | Blur that gradually increases toward the edge. | [progressive-blur.tsx](effects/progressive-blur.tsx) |
| `reasoning-panel` | Reasoning Panel | Collapsible reasoning with time and steps that appear while it thinks. | [reasoning-panel.tsx](blocks/reasoning-panel.tsx) |
| `reveal` | Reveal | Scroll entrances, single or staggered. | [reveal.tsx](effects/reveal.tsx) |
| `ripple` | Ripple | Pulsing concentric circles. | [ripple.tsx](effects/ripple.tsx) |
| `roll-text` | Roll Text | Letters that roll on hover. | [roll-text.tsx](effects/roll-text.tsx) |
| `rotating-words` | Rotating Words | Word that rotates with animated width. | [rotating-words.tsx](effects/rotating-words.tsx) |
| `route-loader` | Route Loader | Delivery and travel: a route is drawn stop by stop up to the destination pin. | [route-loader.tsx](loaders/route-loader.tsx) |
| `saas-demo-data` | SaaS Demo Data | Workspaces, plans, usage, webhooks, events, activity, flags, integrations and status. | [saas-demo-data.ts](blocks/saas-demo-data.ts) |
| `scramble-text` | Scramble Text | Text that scrambles and reassembles. | [scramble-text.tsx](effects/scramble-text.tsx) |
| `scroll-color-text` | Scroll Color Text | Words that light up as you scroll. | [scroll-color-text.tsx](effects/scroll-color-text.tsx) |
| `scroll-expand` | Scroll Expand | Block that grows to full width. | [scroll-expand.tsx](effects/scroll-expand.tsx) |
| `scroll-line` | Scroll Line | SVG line that draws itself with the scroll. | [scroll-line.tsx](effects/scroll-line.tsx) |
| `scroll-progress` | Scroll Progress | Reading progress bar for the page or a container. | [scroll-progress.tsx](effects/scroll-progress.tsx) |
| `scroll-story` | Scroll Story | Text that scrolls next to a sticky image that changes. | [scroll-story.tsx](effects/scroll-story.tsx) |
| `scroll-tilt` | Scroll Tilt | Tilted element that straightens on scroll. | [scroll-tilt.tsx](effects/scroll-tilt.tsx) |
| `section-heading` | Section Heading | Eyebrow, title and description shared by all blocks, plus the container. | [section-heading.tsx](blocks/section-heading.tsx) |
| `settings-layout` | Settings Layout | Settings layout with navigation, sections and save bar. | [settings-layout.tsx](blocks/settings-layout.tsx) |
| `shader-background` | Shader Background | WebGL background with Paper Shaders in 14 styles, paused offscreen. | [shader-background.tsx](effects/shader-background.tsx) |
| `shimmer-text` | Shimmer Text | Shine that sweeps across text, for loading states. | [shimmer-text.tsx](effects/shimmer-text.tsx) |
| `shine-card` | Shine Card | Glare that sweeps across the card. | [shine-card.tsx](effects/shine-card.tsx) |
| `size-guide` | Size Guide | Size picker and size guide in cm or inches. | [size-guide.tsx](blocks/size-guide.tsx) |
| `slide-to-confirm` | Slide To Confirm | Slide to confirm with a spring, also from the keyboard. | [slide-to-confirm.tsx](effects/slide-to-confirm.tsx) |
| `smooth-scroll` | Smooth Scroll | Smooth scrolling with Lenis, turned off with reduced motion. | [smooth-scroll.tsx](effects/smooth-scroll.tsx) |
| `social-avatar` | Social Avatar | Avatar with story ring and name with a verified check. | [social-avatar.tsx](blocks/social-avatar.tsx) |
| `social-demo-data` | Social Demo Data | Users, posts, comments, stories, gallery, podcasts and captions. | [social-demo-data.ts](blocks/social-demo-data.ts) |
| `sources-list` | Sources List | Cards for the sources cited in the reply. | [sources-list.tsx](blocks/sources-list.tsx) |
| `sparkles-text` | Sparkles Text | Text with twinkling sparkles around it. | [sparkles-text.tsx](effects/sparkles-text.tsx) |
| `special-buttons` | Special Buttons | Five call to action buttons: shimmer, rainbow, moving border, pulse and gradient border. | [special-buttons.tsx](effects/special-buttons.tsx) |
| `split-flap` | Split Flap | Split-flap board that flips until it shows the text. | [split-flap.tsx](effects/split-flap.tsx) |
| `split-text` | Split Text | Text split into words or letters that enter one by one. | [split-text.tsx](effects/split-text.tsx) |
| `spotlight` | Spotlight | Beam of light that enters from one side of the hero. | [spotlight.tsx](effects/spotlight.tsx) |
| `spotlight-card` | Spotlight Card | Card with a light that follows the cursor. | [spotlight-card.tsx](effects/spotlight-card.tsx) |
| `starfield` | Starfield | Twinkling starry sky with shooting stars. | [starfield.tsx](effects/starfield.tsx) |
| `stateful-button` | Stateful Button | Button that goes from loading to success or error and back. | [stateful-button.tsx](effects/stateful-button.tsx) |
| `sticky-stack` | Sticky Stack | Cards that stack up as you scroll. | [sticky-stack.tsx](effects/sticky-stack.tsx) |
| `subscription-selector` | Subscription Selector | One-time purchase or subscription with discount and frequency. | [subscription-selector.tsx](blocks/subscription-selector.tsx) |
| `swipe-deck` | Swipe Deck | Stack of cards to swipe with gesture physics. | [swipe-deck.tsx](effects/swipe-deck.tsx) |
| `swipe-row` | Swipe Row | Row that reveals actions when swiped, with a button for keyboard and screen readers. | [swipe-row.tsx](effects/swipe-row.tsx) |
| `template-link` | Template Link | Shared base for templates: base path, internal links and navigation without reloads. | [template-link.tsx](templates/template-link.tsx) |
| `testimonial-card` | Testimonial Card | Testimonial card with stars, quote and author, plus sample data. | [testimonial-card.tsx](blocks/testimonial-card.tsx) |
| `text-3d` | Text 3D | Extruded text that tilts with the cursor. | [text-3d.tsx](effects/text-3d.tsx) |
| `text-on-path` | Text On Path | Text that runs along an SVG curve, looping or on scroll. | [text-on-path.tsx](effects/text-on-path.tsx) |
| `theme-customizer` | Theme Customizer | Panel to pick primary color, grays, corners and font, with live preview and CSS export. | [theme-customizer.tsx](components/theme-customizer.tsx) |
| `theme-script` | Theme Script | Applies the saved theme before the page first paints, with no color flash. | [theme-script.tsx](components/theme-script.tsx) |
| `theme-transition` | Theme Transition | Theme switch with a circle that opens from the button, using View Transitions. | [theme-transition.tsx](effects/theme-transition.tsx) |
| `tilt-card` | Tilt Card | Card that tilts in 3D with a glare, also with the gyroscope. | [tilt-card.tsx](effects/tilt-card.tsx) |
| `tool-call-card` | Tool Call Card | Tool called by the AI with status, input and result. | [tool-call-card.tsx](blocks/tool-call-card.tsx) |
| `typewriter` | Typewriter | Typewriter text that cycles through several words. | [typewriter.tsx](effects/typewriter.tsx) |
| `vanish-input` | Vanish Input | Field with rotating suggestions and text that vanishes into particles on submit. | [vanish-input.tsx](effects/vanish-input.tsx) |
| `variable-weight-text` | Variable Weight Text | Font weight that increases near the cursor. | [variable-weight-text.tsx](effects/variable-weight-text.tsx) |
| `velocity-marquee` | Velocity Marquee | Marquee that speeds up and changes direction with the scroll velocity. | [velocity-marquee.tsx](effects/velocity-marquee.tsx) |
| `velocity-skew` | Velocity Skew | Skew that follows the scroll velocity. | [velocity-skew.tsx](effects/velocity-skew.tsx) |
| `video-preview-card` | Video Preview Card | Video that plays on hover. | [video-preview-card.tsx](effects/video-preview-card.tsx) |
| `vortex` | Vortex | Particles that spin in a vortex and leave a trail. | [vortex.tsx](effects/vortex.tsx) |
| `warp-tunnel` | Warp Tunnel | Tunnel of perspective grids that move toward the viewer. | [warp-tunnel.tsx](effects/warp-tunnel.tsx) |
| `wavy-lines` | Wavy Lines | Wavy, blurred lines that flow on canvas. | [wavy-lines.tsx](effects/wavy-lines.tsx) |
| `wavy-text` | Wavy Text | Letters that rise in a wave under the cursor. | [wavy-text.tsx](effects/wavy-text.tsx) |
| `wishlist-button` | Wishlist Button | Wishlist heart with a particle burst. | [wishlist-button.tsx](blocks/wishlist-button.tsx) |
| `wobble-card` | Wobble Card | Elastic card that follows the pointer. | [wobble-card.tsx](effects/wobble-card.tsx) |
| `writing-loader` | Writing Loader | AI and writing: scattered fragments find their line and become a paragraph. | [writing-loader.tsx](loaders/writing-loader.tsx) |

### Hooks (5)

| Name | Title | Description | Files |
| --- | --- | --- | --- |
| `use-canvas-loop` | Use Canvas Loop | Hook for animated canvases: sizing with density up to 2, paused offscreen and in hidden tabs, a single frame with reduced motion. | [use-canvas-loop.ts](hooks/use-canvas-loop.ts) |
| `use-glass-filter` | Use Glass Filter | Hook for refraction support, reduced transparency, dark theme, element size and glass map. | [use-glass-filter.ts](hooks/use-glass-filter.ts) |
| `use-mobile` | Use Mobile | Hook that tells whether the screen is narrower than 768 px. | [use-mobile.ts](hooks/use-mobile.ts) |
| `use-pointer-vars` | Use Pointer Vars | Writes the pointer position to CSS variables. | [use-pointer-vars.ts](hooks/use-pointer-vars.ts) |
| `use-text-stream` | Use Text Stream | Hook that reveals text word by word, with stop and respect for reduced motion. | [use-text-stream.ts](hooks/use-text-stream.ts) |

### Libraries (2)

| Name | Title | Description | Files |
| --- | --- | --- | --- |
| `glass-optics` | Glass Optics | Glass model: refractive index, thickness, bevel and dispersion, with refraction maps for every size and presets. | [glass-optics.ts](lib/glass-optics.ts) |
| `palette` | Palette | Generates 12-step scales in OKLCH, checks contrast and builds the CSS for a theme. | [palette.ts](lib/palette.ts) |

### Base style (1)

| Name | Title | Description | Files |
| --- | --- | --- | --- |
| `base` | Fenix UI base | Fenix UI tokens for color, typography, spacing, radius, shadows, materials and springs. | [index.css](tokens/index.css), [color.css](tokens/color.css), [typography.css](tokens/typography.css), [space.css](tokens/space.css), [elevation.css](tokens/elevation.css), [material.css](tokens/material.css), [motion.css](tokens/motion.css), [effects.css](tokens/effects.css), [loaders.css](tokens/loaders.css), [utils.ts](lib/utils.ts), [motion.ts](lib/motion.ts), [refraction.ts](lib/refraction.ts), [lens-filter.tsx](components/lens-filter.tsx), [motion-provider.tsx](components/motion-provider.tsx), [theme-toggle.tsx](components/theme-toggle.tsx) |
