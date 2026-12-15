# MapStack — User Guide

MapStack is a free, collaborative **sitemap builder**. You build a visual page
tree, drag to nest and re-order pages, attach metadata and links, recommend
**resources and CTAs** per page, map out **user journeys** and the **off-site
channels** that funnel people into your site, leave feedback, and collaborate
live with your team.

This guide walks through everything the app does. If you just want to hand an
LLM the rules for generating import-ready files, jump to
[Building files with an LLM](LLM-IMPORT-GUIDE.md).

---

## Contents

1. [Signing in](#signing-in)
2. [The dashboard](#the-dashboard)
3. [The editor at a glance](#the-editor-at-a-glance)
4. [Building your sitemap](#building-your-sitemap)
5. [Page details, links & status](#page-details-links--status)
6. [Page Collections](#page-collections)
7. [Off-site entry points (channels)](#off-site-entry-points-channels)
8. [User journeys](#user-journeys)
9. [Comments & @-mentions](#comments--mentions)
10. [Live collaboration](#live-collaboration)
11. [Sharing & teams](#sharing--teams)
12. [Versions](#versions)
13. [Sitemap sync](#sitemap-sync)
14. [Import & export](#import--export)
15. [AI recommendations](#ai-recommendations)
16. [Keyboard shortcuts](#keyboard-shortcuts)
17. [Notes on availability](#notes-on-availability)

---

## Signing in

- **Sign up / sign in** from the landing card. New accounts currently need an
  approved email domain; sign-in is unaffected.
- **Forgot your password?** Use the link on the sign-in card. You'll get a reset
  email; following the link brings you back to a *set a new password* screen.

Your **display name** (set under the account menu → *My Profile*) is how
teammates see you on cursors, presence avatars, and comments.

---

## The dashboard

The dashboard lists your sitemaps and, when journeys are enabled for your
account, your journey maps — on two tabs, **Sitemaps** and **Journey maps**,
each showing its count. The dashboard remembers which tab you were on.

- **+** — opens a menu to create a **Sitemap** (an empty project that drops you
  into the editor) or a **Journey Map**. A journey map asks for a name and the
  **source sitemap** whose pages it will step through; it is saved as a
  journey on that sitemap, so it shows up both here and in that sitemap's own
  journey list. You can also pick its stage model (Pathway, or JTBD
  Content Map where enabled).
- **Search** — the box in the header filters both tabs as you type (each
  tab's count shows how many match, so you can see hits on the other tab). A
  journey map also matches on its sitemap's name, persona, and stage model.
  Esc clears it.
- **Grid / list** — the two-icon toggle switches between cards and a compact
  table (name, sitemap, stage model, dates, your role). Your choice is
  remembered in this browser.
- **Sync log** (shown when sitemap sync is enabled for you) — every change
  the automatic sitemap sync made, newest first: what was added or removed,
  in which sitemap and section, by whom, and which removals were held back
  for review and why. A strip at the top totals the last 30 days.
- **Sorting** — both tabs open sorted by **last visited** (most recent first),
  falling back to creation date for anything you haven't opened yet. In list
  view, click a column header to sort by it; click again to flip the
  direction. "Last visited" is tracked per browser, so it won't carry across
  devices.
- **Open** — click any sitemap to open it, or any journey map to open it
  directly in Journey Canvas. The open sitemap lives in the URL (`#/p/<id>`,
  with `?journey=<id>` for a journey), so refresh, bookmark, and the browser
  back button all work.
- **Import** (upload icon) — build a brand-new sitemap from a CSV file. See
  [Import & export](#import--export).

---

## The editor at a glance

The editor is a canvas with your page tree laid out as an org chart: the root
and its top-level pages run **horizontally**, and deeper levels stack
**vertically** beneath their parent.

**Topbar (left → right):** brand · project name ▾ · version chip · live page
count.

**Left rail:** Pages (the tree as an outline, with search) · Journeys ·
Comments · Spotlights · Versions. Each opens a panel beside the canvas.

**Canvas toolbar (top right):** who's here · entry points · AI · import ·
download · Share. (Journeys, entry points and AI appear only if enabled for
your account.) A page's details panel and the AI panel open beside the
canvas, so the toolbar stays in view.

**Canvas controls (bottom-left):** zoom in/out/fit, then undo/redo and the
keyboard-shortcuts list below them.

**Panning & zoom:** two-finger scroll pans, pinch zooms. The **Fit** control
frames the whole map.

---

## Building your sitemap

### Add pages

Hover any node to reveal its **+** buttons:

- **+ before / + after** (left and right edges) — add a sibling on either side.
- **+ child** (bottom) — add a page nested underneath.

Every new node starts as an editable *Untitled* page — type its name and press
Enter.

### Pages from the content library

Instead of typing a page in by hand, you can pull a real page from Everpure's
content library, with its title, URL and extension path filled in. Search by
name or URL (for example *flashblade*, */solutions/ai* or *homepage*).

- **Add one** — **+ Page from library** in the canvas toolbar adds it under the
  page whose details are open (or as a top-level page). A page's details panel
  has the same button under *Child pages*, and a Page Collection has
  **+ From library** on its Pages tab.
- **Swap one in** — to turn a page you created by hand into a library page,
  open its details and click **Swap for a library page** under *Links*. The
  pick replaces the page's label, URL and extension path. It keeps its place
  in the tree, its child pages, comments, journey steps and everything else.
  **⌘Z** undoes the swap.

### Node types

A node is one of:

- **Page** — a real page in your site (has a path/URL, status, links).
- **Hierarchy label** — a grouping/section label, not a page. Use these to
  organize the tree without implying a URL.
- **Submap** or **Catalog** — a **Page Collection**: a single node standing
  in for a large group of real pages, kept collapsed on the canvas. See
  [Page Collections](#page-collections).

Set the type in the node's **details panel** (Info tab → *Node type*).

### Re-arrange the tree

- **Drag to nest** — drop a node *onto* another; a green ring shows it will
  become a child.
- **Drag to re-order** — drop a node *beside* a sibling; a blue insertion bar
  shows exactly where it will land.
- **Keyboard re-order** — select a node and press **Shift + Arrow** to move it
  among its siblings (←/→ across horizontal tiers, ↑/↓ within vertical stacks).
  Plain arrow keys are intentionally disabled.

### Spotlights

A spotlight lights up the pages you want to talk about and dims the rest of
the sitemap, which helps when you're walking a group through a big map. Unlike
a journey it has no order: it's just the pages that matter to this
conversation. A sitemap can hold as many spotlights as you like.

- **Make one:** open **Spotlights** in the left rail and click **+ New
  spotlight**. Name it, pick a colour, then click pages on the canvas to add
  them; click a lit page again to remove it. The panel lists the pages you've
  chosen. Click **Save spotlight**.
- **Present with one:** click a spotlight in the panel to turn it on (click it
  again to turn it off). It stays on when you close the panel, so you have the
  whole canvas; a pill at the bottom of the canvas names it, and its **✕**
  turns it off. A page inside a collapsed collection lights the collection
  card instead.
- **Change one:** the **⋮** menu on a spotlight has **Edit pages**,
  **Rename** and **Delete**.
- Turning a spotlight on only changes your own screen. Anyone on the sitemap
  can turn one on; editors can create, change and delete them. Spotlights
  belong to the version they were made on; they aren't copied by **+ New
  version** or **Save as**, and they don't show on preview links.

### Collapse, rename, delete

- **Collapse/expand** a branch with the chevron on a parent node (view-only —
  not saved).
- **Rename / Delete** from the pill on the node's top border, or the card's **⋮** menu
  (top-right) which opens the details panel.
- Deletes always use an in-app confirm dialog.

### Undo / redo

Every tree edit is undoable. Use the **undo/redo buttons** (bottom-left, below
the zoom controls) or **⌘Z / ⌘⇧Z** (Ctrl on Windows; Ctrl+Y also redoes).
Deleting a whole subtree and undoing restores the entire subtree. History is
in-memory only — reloading or switching projects clears it.

---

## Page details, links & status

Open a node's **details panel** (kebab **⋮**, or double-click behavior via the
Rename pill). It has two tabs, plus two more (feature-flagged — see
[Notes on availability](#notes-on-availability)) for pages:

### Info tab

- **Type** — Page or Hierarchy label.
- **Status** — see below.
- **Origin** / **Priority** (pages only, feature-flagged) — see
  [Page classification](#page-classification).
- **Label** — the node's title.
- **Extension path** — the URL slug for this page (e.g. `/pricing`). Pages only.
- **Notes** — free-form notes.
- **Links** (pages only) — a **live page URL**, a **Google Doc**, and a
  **Figma** file.
  - **Swap for a library page** replaces the label, URL and path with a page
    from the content library — see
    [Pages from the content library](#pages-from-the-content-library).
  - The Google Doc and Figma links each have an **⤢ expand** button that opens
    an in-panel **preview**: the panel widens and embeds a read-only view. Edit
    opens the source in a new tab. Both require link-sharing to be on for the
    source file to render.

### Status

Every page carries a status, shown as a colored dot on the node:

| Status | Meaning |
| --- | --- |
| **Complete** | Green — done. |
| **Draft** | Amber — in progress. |
| **Unassigned** | No dot — not yet triaged. |

### Page classification

Two independent planning facets for a real page, side by side under Status
(feature-flagged — see [Notes on availability](#notes-on-availability)). They
carry no behavior of their own; they're there so a sitemap can double as the
plan for building it.

| Origin | Meaning |
| --- | --- |
| **Net-new** | Doesn't exist yet — has to be created from scratch. |
| **Existing** | Already live and staying essentially as-is. |
| **Migrating** | Exists somewhere else (an old site, another section) and is being brought over or reworked. |

**Priority** is **High**, **Medium**, or **Low**, and shows as a small badge on
the top-right corner of the canvas node — so you can scan a whole sitemap for
what matters without opening anything.

Both default to **Not set**, and that's a real state, not a placeholder: it
means nobody has classified the page yet, which is deliberately distinguishable
from someone deciding it's *Existing* or *Low*. Nothing is auto-assigned.

Both travel with the sitemap CSV (`Origin` / `Priority` columns), so you can
classify hundreds of pages in a spreadsheet and import, rather than one node at
a time.

### Feedback tab

Per-page comments — see [Comments & @-mentions](#comments--mentions).

### Resources tab

Recommended content links for the page — video, white paper, ebook, solution
brief, reference architecture, blog, report, or a custom kind. Pick a **kind**,
add a **title** and **url**; **drag** (or select and press **Shift + ↑/↓**) to
re-order. At least 3 blank rows are always available to fill in.

### CTAs tab

The page's calls-to-action — a **label** and a **url** each. Same
add/reorder interaction as Resources. The **first** CTA is the page's
**primary** one; the rest are secondary — drag a CTA into the first slot to
make it primary.

Both tabs' lists travel with the sitemap CSV (see
[Import & export](#import--export)), and — one layer up — a journey can
re-rank a SUBSET of a page's resources/CTAs just for its own narrative; see
[User journeys](#user-journeys).

---

## Page Collections

For content-heavy sites — a docs library, a blog archive, hundreds of
location pages — showing every page as its own canvas node makes the map
unusable. A **Page Collection** groups them behind one node that stays
collapsed on the canvas, while every page inside it remains a full,
first-class page: its own status, comments, metadata, and journey
participation all keep working exactly as they do for any other page.

A collection comes in two flavors, set from its **Node type**:

### Submap

The default. Opening a Submap (click its chevron) enters a focused canvas
view of just its members — drag, rename, add children, and re-order exactly
as you would on the main canvas. A **breadcrumb** at the top of the editor
always shows your way back (Dashboard › Sitemap › each collection you've
entered); click any segment to jump there directly.

### Catalog

For a large collection — hundreds of pages — panning a submap stops being
practical. A **Catalog** skips the canvas view entirely: its chevron opens
straight to a flat, searchable **Pages** tab listing every member (title,
status, journey participation), with **Open** and **Remove** actions per row.

> **A big Catalog stays a Catalog.** While a Catalog has 30 pages or fewer
> it can convert back to a Page, a Hierarchy label or a Submap. Past 30 the
> change is permanent, since a submap of hundreds of pages isn't practical.
> MapStack asks you to confirm before making the switch.

Because a Catalog has no canvas to drag a new page onto, its Pages tab adds
two extra ways to grow it, alongside the usual **+ Add pages** (pick from
pages that already exist elsewhere in the sitemap):

- **+ New page** — adds a blank page as a direct member.
- **Import CSV** — drop a MapStack-format CSV to add many pages at once (see
  [Import & export](#import--export)); the file's own hierarchy is ignored —
  every row becomes a flat, direct member of this one collection.

A page inside a Catalog can't change its own node type (it has to stay an
ordinary page) — but every other field (status, notes, links, resources,
CTAs, comments) works normally. Open any member's own panel from the Pages
tab, and use the **← [Collection name]** link at the top of its panel to get
back.

### Converting a page

Open a page's details panel → **Info** tab → **Node type**, and choose
**Submap** or **Catalog**. Converting a page with existing children turns
them into the collection's members automatically — nothing moves. Converting
a Submap back to a Page or a Hierarchy label asks you to confirm if it still
has members, since they'll become ordinary siblings of the collection on the
canvas (a Catalog can only convert back while it has 30 pages or fewer —
see above).

### Landing page

A collection can optionally point at one specific member as its **Landing
page** — the one page that best represents the collection as a whole (e.g.
a section's own index page). Set it from the Info tab; the picker only
offers the collection's current members.

---

## Off-site entry points (channels)

Entry points model the **off-site channels** that funnel visitors into your
site — organic search, an LLM citation, paid media, a social post, an in-person
event, email, a referral, or a custom channel. They render in a **lane to the
left** of the sitemap.

- **Add one** — use the entry-points affordance on the canvas; hovering an
  existing entry point reveals a **+** to add another (same interaction as
  sitemap nodes). The canvas auto-fits so the new lane is in view.
- **Edit** — click the **⋮** on an entry point to open its popover: set the
  **label**, pick the **channel** (which sets its color and glyph), and tick one
  or **more landing pages** — the pages this channel's traffic arrives on. A
  dashed connector links the channel to each landing page (the card shows
  “→ First page +N”).
- **Re-order** — drag an entry point within the lane (a drop bar shows the
  position), or select it and press **Shift + ↑/↓**.
- **In a journey** — when a journey starts at a channel, the canvas hides that
  channel's usual landing lines and draws a single line (in the journey's color)
  from the channel to the journey's **next step**, so the path reads
  continuously even if that page isn't one of the channel's landing pages.
- **Close the popover** — click anywhere outside it, or press Esc.
- **Import / export** — entry points travel **with the sitemap CSV**: a sitemap
  export includes them, and importing that CSV recreates them (each channel's
  landing pages re-attach by path, then title). See
  [Import & export](#import--export).

---

## User journeys

A **journey** is an ordered path through your pages — the route you want a
visitor to take. Open **Journeys** in the left rail: a panel lists the
sitemap's journeys, and picking one shows its steps as a numbered list.

- **Create** — *+ New journey*. Give it a name (the pencil, or double-click
  the name, renames it) and a **color** (swatch → palette).
- **Add steps** — turn on **+ Add steps**, then click nodes on the canvas to
  append them as steps. The active journey highlights its member nodes (accent
  border + a numbered step badge) and dims the rest.
- **Re-order steps** — in the step list, **drag** a step (a line shows where
  it lands) or focus a step and press **Shift + ↑/↓**. Click a step to center
  that page on the canvas; **✕** removes it.
- **Start at a channel** — a journey may *optionally* begin at an off-site
  [entry point](#off-site-entry-points-channels) instead of a page. When it
  does, the channel shows as a dashed step 1.
- **Prioritize resources/CTAs for a step** — click a step's **⋮** to open
  a small popover over that page's [Resources/CTAs](#page-details-links--status)
  (feature-flagged). Check the ones that matter for THIS journey and drag
  (or **Shift + ↑/↓**) to rank them — this doesn't touch the page's own
  default order, just this journey's narrative. A dot on the **⋮** shows a
  step already has some prioritized.
- **Import / export** — journeys round-trip as CSV. See
  [Import & export](#import--export).
- **Saved versions** — a journey map can be saved and restored on its own,
  from the **Versions** button on the journey board. See
  [Journey map versions](#journey-map-versions).

### The journey board

Opening a journey shows it full-screen as a board, in three bars:

- **Top bar** — the breadcrumb (*Dashboard › Sitemap › journey name*; click
  *Sitemap* to go back to the canvas, or the pencil to rename the journey),
  then, on the right, who else is here and the **Pathway / Content Map /
  Activation Map** switch.
- **Filter row** — the Paths bar on an Activation Map, Persona / Entry source
  / Engagement / Industry on a Pathway (*Any* means no filter), or the
  committee picker on a Content Map.
- **Bottom bar** — **undo / redo** and **Versions** on the left, then the
  map's counts (or a Pathway's route). On the right: **Share** on an
  Activation Map, **Export CSV** on the other two, and **Regenerate** and
  **Enrich** on a Pathway.

Click a card to open its details on the right, with **Details** and
**Feedback** tabs (the Feedback tab shows how many comments it has).

### Activation Map cards

Each card on an Activation Map reads top to bottom:

- **Picture** — only when the card has one (a page's thumbnail, a channel's
  ad). A card without one is simply shorter.
- **Title and path** — the title wraps to two lines.
- **Primary and Secondary CTA** — chips marked **1** and **2**. When a CTA has
  its own arrow, the arrow starts at its chip. **N assets** under them opens
  the full list (see below).
- **Badges** — *New*, *Gated* and the like.
- **Arrives from** — the channels with an arrow straight to the card.
- **Footer** — what the card is (*Page*, *Proposed page*, *Blog*, *Report*,
  *Channel*…), tinted by kind, with the notes **ⓘ** (hover to read them) and
  the number of open comments.

Page cards are green, resource cards orange with a folded corner, and channel
cards neutral; proposed cards have a dashed outline. When a phase holds both,
its **pages stack on the left and its resources on the right**, so an arrow
from a page to a resource runs straight across. A new card goes to its own
side automatically, and a dragged card always lands among its own kind. A selected page card
stays green; other cards turn orange when selected.

Going back to the journey list (or closing the panel) clears the canvas
highlights; picking the journey again restores them.

**Moving and duplicating cards.** Drag a card to move it to another phase or
another spot in its column. Hold **Option** (⌥; **Ctrl** on Windows) while you
drag to drop a **copy** instead: the line turns green and reads **+ Copy**. The
copy keeps everything in the card's details: its picture, versions and their
pictures, notes, badges, assets with their Primary / Secondary CTA, and a
channel's ads. It starts with no arrows, comments or saved paths, so you can
link it to different cards. The original stays where it was. **⌘Z** undoes it.

### Paths on an Activation Map

The **Paths** bar along the top of an Activation Map shows only the routes you
pick, which helps a dense map read cleanly when you present it.

- **From** — pick one or more starting cards (usually channels in *Entry
  points*). The map shows everything reachable from them along the arrows.
- **Via** — narrow to paths whose first arrow is tagged **Retarget** or
  **Prospecting**.
- **Through** — a card's **⋮** menu has *Show paths through this card*:
  everything that leads into it and everything it leads to.
- **Hide others / Dim others** — take everything else off the board, or just
  fade it. **Clear all** shows the whole map again.

#### Saved paths

The filters above follow every arrow out of every card they reach, so a route
through a card several audiences share picks up the other audiences' arrows
too. A **saved path** follows only the arrows you choose:

1. Click **+ New path** in the Paths bar.
2. Click each arrow the path should follow — click again to take one out. The
   arrows you've picked stand out and the rest of the map dims; the bar counts
   arrows and cards as you go.
3. Give it a name (for example *Data Leader · ABM*), pick a colour, and click
   **Save path**.

Saved paths are listed first in the **From** menu. Choosing one shows exactly
those arrows and the cards they connect, including arrows that belong to a
page version or ad that isn't currently showing. The ✎ next to a path changes
its name, colour or arrows; the trash can deletes it. Everyone on the map sees
its saved paths; only editors can create or change them. ⌘Z undoes path
changes, deleting an arrow from the map also removes it from any path, and
**Save as** and saved map versions carry paths along.

The paths you've chosen are kept in the page's link, so copying the URL — or a
public preview link — shares the map already filtered.

### Pathways on an Activation Map

A **Pathway** is a journey as one ordered line of pages and channels. It's the
journey model that used to be called *Click Path*, and it sits beside the
Content Map and the Activation Map in the journey switch. An Activation Map is
the whole plan; a Pathway is one route through it. These tools let you compare
the two and move between them. Everyone can lay a Pathway over a map; saving
and making paths and Pathways is for editors.

#### Lay a Pathway over the map

1. In the Paths bar, open the **Pathway** control and pick one of the sitemap's
   Pathways.
2. The cards it passes through get numbered orange badges, in the Pathway's
   order (a card the Pathway returns to shows both numbers). The arrows that
   already join one step to the next stay lit, and everything else fades.
3. The control's menu says how many steps are on the map, and lists what's
   missing:
   - **No arrow** — two steps that are both on the map but have no arrow
     between them. Click one to select its card.
   - **Not on map** — a step with no matching card, including a detached card.
     A channel step whose card isn't linked to its entry point says so; link
     the card to the entry point and it will match.
   - **By name** — a channel step matched to a channel card by its name,
     because that card isn't linked to an entry point yet.

A step matches a card by what they share: a page step by its page, a channel
step by its entry point. When a page or channel sits on the map more than once,
the overlay prefers the card the previous step has an arrow to, then the first
card not already used. Laying a Pathway over a map changes nothing; ✕ removes
it. Picking a From filter or a saved path clears the overlay, and the other way
round.

#### Save it as a path

**Save as a path**, in the same menu, keeps the arrows that are lit as a
saved path on the map. It takes the Pathway's name and colour and opens the new
path straight away. Steps with no arrow between them have nothing to keep, and
the menu tells you how many were left out. In the **From** menu the saved path
reads *from* and the Pathway's name under its own. Saving the same Pathway twice
makes two paths. Editors can save; ⌘Z undoes it.

#### Make a Pathway from a saved path

A route icon on a saved path's row turns it into a Pathway. It needs the path to
be **one line**: every card has at most one arrow out and one in, one card
starts it, and nothing loops back or sits apart. If it isn't, MapStack says
where it splits or joins and makes nothing.

- Pages in the sitemap become page steps and channels linked to an entry
  point become channel steps, in order.
- Other cards can't go in a Pathway and are skipped: resource cards, pages
  that aren't in the sitemap yet, and channels with no entry point. A page that
  appears twice is kept once. The confirmation lists everything it will skip.
- Every step starts in the **Unstaged** column; move them into stages on the
  Pathway.
- The path then reads *from* the new Pathway, and its route icon goes away.

Making a Pathway can't be undone with ⌘Z. To take it back, delete the Pathway
from the Journeys list.

### Sub-journeys

A **sub-journey** opens one arrow of an Activation Map into the few steps that
move a buyer from one card to the next. Each step is a **signal** (what the
buyer did, or what we noticed), a **trigger** (the rule that fires on it) or an
**action** (what we do about it), and a step can sit on any channel, so one
sub-journey can run from a page view, to an email, to sales outreach. It is the
fourth journey model, beside Pathway, Content Map and Activation Map.

- **Make one.** Click an arrow on the map and, in its details, choose **Add a
  sub-journey**. MapStack names it after the two cards, attaches it to the arrow
  and opens it.
- **See it on the map.** Opening a sub-journey keeps you on the same canvas:
  every other card fades away, the arrow's two cards pull together and then
  move apart, and the steps appear between them. **Back to the map** runs it in
  reverse. If you open a sub-journey from a link or after a reload, it finds its
  map and does the same. A sub-journey that isn't on any arrow yet shows the same
  canvas with placeholder cards at each end.
- **Build it.** **Add a step** adds a signal, a trigger or an action at the
  end. Each card has its text, an optional channel and a note, and a **⋮** menu
  to move it, stack it or delete it. Click a card to open its **details panel**:
  what happens, type, channel, notes, a **picture** (upload, paste or drop an
  image; a picture shows at the top of the card) and the arrows into and out of
  it. Close the panel with **Esc**, the **✕**, or a click on the empty canvas.
  Rename the sub-journey in the bar at the top.
- **Move and stack.** Drag a step by the handle that appears on its top edge.
  Drop it in the gap between two columns to make a new column there, or on the
  box that appears above or below a card to **stack** it in that column. A
  stacked step forks off the step before it, so one signal can lead to two
  different triggers, or one trigger to two actions. It starts with an arrow
  coming in and none going out: where it goes next is yours to draw (see
  below). The arrows follow when you move or delete a step, so the flow stays
  joined. The **⋮** menu does the same
  without dragging: **Move left / right / up / down**, **Stack with previous /
  next**.
- **Draw the arrows.** The arrows between steps are yours to change. Drag from
  the dot on a step's right edge to another step, or to the To card, to add an
  arrow; the cards that can receive it light up. Click an arrow to select it and
  press **✕** (or **Delete**) to remove it. In a step's details, **Leads to**
  and **Comes from** list its arrows and add more. Arrows can fork, merge and
  loop back to an earlier step.
- **Move around.** Pinch or Ctrl/⌘-scroll to zoom the canvas, scroll with two
  fingers or drag the background to pan, and double-click the background to fit
  everything again. The buttons along the top and bottom stay the same size.
- **Find it on the map.** An arrow with a sub-journey carries a small
  waypoints icon. Its details show the sub-journey with **Open** and **Detach**.
- **Reuse it.** On another arrow, choose **Use an existing one** to attach the
  same sub-journey. When it is on several arrows, the bar lists them and shows
  the two cards of whichever one you pick. Reuse is within one sitemap.

Sub-journeys are listed on the Dashboard (marked *Sub-journey*) but not in the
journeys panel beside the sitemap. Deleting one only removes the link from its
arrows. **Save as** copies sub-journeys, their steps and the arrows between them, with the map arrows that use them (step pictures are not copied). They are
not in journey map versions or the public preview, and have no comments or
export yet. Editors make and change them; viewers can open them. They are
turned on per account (see *Notes on availability*).

### Card pictures on an Activation Map

**Page cards** and **resource cards** on an Activation Map can show a picture
at the top. Open the card, then use the icons in the **Thumbnail** section of
its drawer. There are three ways to add one:

- **Figma link** — paste a link to the file or frame. MapStack renders the
  frame for everyone on the map, including people who aren't signed in to
  Figma. A page card with no link of its own uses its sitemap page's Figma link.
- **Screenshot of its URL** — the camera button captures the card's live page.
  On a page card that's its sitemap page's URL; on a resource card it's the
  resource's own URL (a white paper's landing page, a blog post, and so on).
  The button only appears when the card has a URL.
- **Upload or paste** — drop an image on the thumbnail, click the upload icon,
  or paste a copied image (for example Figma's *Copy as PNG*). Only a small
  preview is stored.

A resource card's kind (*White paper*, *Reference architecture*, …) stays in
its footer. Figma pictures refresh
every few hours and URL screenshots weekly, whenever an editor opens the map;
an uploaded image is never replaced. Remove a picture with the image icon in
the same row. Channel cards show their ad creative instead.

### Assets on an Activation Map page card

A page card shows its **Primary CTA (1)** and **Secondary CTA (2)** under the
title. To see everything else on the page, click **N assets** just below them:
the card opens to list every asset, in order. Click **Show less** to go back
to just the CTAs. Each card remembers whether it's open, per
map, in your browser.

- **Reorder** — drag a row by its grip (a blue line shows where it will land),
  or click the grip and press **↑ / ↓**. Dragging a row moves only the asset;
  the card stays in its column. ⌘Z undoes a move.
- **The CTAs always lead** — the Primary comes first and the Secondary second,
  and they can't be dragged. Making another asset the Primary or Secondary in
  the card's details moves it into that spot; the rest keep the order you
  gave them.
- The card's details panel lists assets in the same order. On a public preview
  link the list opens but can't be reordered.
- **Linked resources are listed for you** — when the page has an arrow to a
  resource card (a white paper, a demo, a guide), that resource shows in the
  page's asset list with a link mark, and in the details panel tagged
  **Linked**. You don't have to add it by hand. Give it the **1** or **2** spot
  to make it the Primary or Secondary CTA; the page's arrow to it then starts
  at that chip. A linked asset stays while the arrow does, so delete the arrow
  to take it off the card. **+ Add asset** still adds anything else by hand.

### Which buyer questions a card answers

Each phase can list the questions a buyer is asking at that point (click the
column's heading to write them). A page or resource card's details panel shows
those questions under **Phase context**, each with a checkbox: tick the ones
this card answers. The heading counts how many you've ticked ("2 of 4").

- Rewording a question in the phase panel keeps it ticked on the cards that had
  it. Deleting a question drops it from them.
- Moving a card to another phase shows that phase's questions, unticked.
- **Save as**, Option-drag copies and saved journey versions keep the ticks;
  ⌘Z undoes a tick. On a public preview link the answered questions carry a
  check mark.

---

## Comments & @-mentions

MapStack has two kinds of comments, both sharing the same composer and thread
UI:

- **Page feedback** — the **Feedback tab** in a node's details panel. Each page
  node shows a badge with its count of **unresolved** comments.
- **Sitemap comments** — general comments on the whole map, via **Comments**
  in the left rail.

In either composer, type **@** to mention a teammate. Mentioned members get an
**email** with a deep link straight to the comment (the node's Feedback tab, or
the sitemap comments panel). You can **edit**, mark **complete/resolved**, or
**delete** your comments from the **⋮** on each one.

### Notification bell

The **bell** in the topbar (left of your name) badges the count of **unread**
@-mentions of you across *all* your sitemaps. Open it to see each mention
(author, snippet, project, time); clicking one marks it read and deep-links you
there. **Mark all read** clears the badge.

---

## Live collaboration

Everything syncs live:

- **Presence** — avatars of everyone currently viewing the map.
- **Cursors** — teammates' cursors move in real time, and show an activity label
  (e.g. while they drag a node).
- **Cursor chat** — press **/** while hovering the canvas to open a small
  bubble right where your cursor is, Figma-style; it follows your cursor
  while you type, and everyone else sees each keystroke live. Press
  **Enter** to clear the line and start a new one (the old line fades out)
  — it's a running thread anchored to one spot, not a single message.
  **Esc** closes it, and it also auto-closes after a few seconds of no
  typing. Nothing here is saved anywhere; use it for a quick "look here"
  instead of leaving a permanent comment.
- **Edits** — page changes, comments, journeys, and entry points all propagate
  instantly to everyone in the project.

---

## Sharing & teams

Open **Share** (top right of the canvas) to control access.

- **Add people** — type-ahead search by name or email. People you add join as
  **viewers** (they can read everything and comment); the owner can switch
  anyone to **Editor** from the role menu next to their name.
- **Share into a team** — the same search also matches your **teams** (tagged
  *Team*). Sharing a map into a team gives every team member access.
- **Make owner** — from the same role menu, the owner can hand ownership to
  another member (confirm step; the previous owner stays on as an editor).
  **Remove access** is there too.

**Teams** (account menu → *Teams*) are named workspaces. Create a team, invite
or remove members, transfer team ownership, or leave. Any map you own can be
shared into a team you belong to.

### Public preview links

Share a **read-only, no-account** view of your sitemap — handy for
stakeholders who don't (yet) have a MapStack account.

- Open **Share** → **Public preview link** → **Create link**, then copy the
  URL. Anyone with the link can view the page tree, node details, and
  existing feedback — no sign-in required.
- Previewers can't edit anything; every editing control is hidden.
- To leave feedback, a previewer is prompted to **create an account** first —
  existing comments are visible, but posting a new one needs sign-in.
- **Disable** pauses the link without losing it; **regenerate** issues a new
  URL and permanently retires the old one.
- Available to any project member, not just the owner.

---

## Versions

There are two kinds of saved version: versions of a **sitemap** (its page tree)
and versions of a single **journey map**. They're independent — saving or
restoring one never touches the other.

### Sitemap versions

A sitemap keeps up to **3 saved versions** (rolling — the oldest non-current one
is pruned when you add a fourth). The **version chip** in the topbar shows the
active one. Open the list from the **Versions** icon in the editor's left rail,
or from the project menu (name ▾):

- **+ New version** — snapshots the current tree into a new version.
- **Switch** — click a version to make it active. Switching is **global**:
  everyone follows the active version live.
- **Rename** (✎, project menu) — any member can rename any version.
- **Delete** (✕, project menu) — remove a non-current version.
- **Save as** (project menu) — duplicate the whole sitemap into a **new
  project** you own, with its journey maps, entry points, resources and CTAs.
  Comments and saved journey-map versions stay with the original.

> Journeys and entry points are tied to a specific version (page ids differ per
> version). Creating a new version does **not** copy journeys.

### Journey map versions

On any journey map (Pathway, Content Map or Activation Map), the
**Versions** button in the bottom bar, next to undo/redo, opens that map's
saved versions.

- **Save version** — saves the map as it stands under a name you choose
  (it defaults to "Version 1", "Version 2", …). Each version lists who saved it,
  when, and how many cards and arrows (or steps) it held. A map keeps up to
  **25** saved versions; delete one to save another.
- **Restore** — puts every card, arrow, picture and setting (stage model,
  persona fields, column order) back the way it was when that version was
  saved. Cards added since are removed, along with their comments. The map's
  name, comments on cards that survive, and the sitemap itself are left alone.
- **Restoring is reversible.** Before a restore, MapStack saves the board as it
  is now as an **Auto-saved** version ("Before restoring …") at the top of the
  list, so you can go back. The newest 5 auto-saved versions are kept; they
  don't count toward the 25.
- **Pages deleted since** — if a sitemap page a card pointed at has been
  deleted since the version was saved, the restored card comes back as a
  proposed card under its saved title. A Pathway step whose page is gone is
  left out.
- **Undo history** on the board starts fresh after a restore.
- **Rename** (pencil) and **delete** (trash can — click it, then **Delete**) work
  from the list.
- Everyone on the sitemap sees the list; only editors can save, restore,
  rename or delete.

---

## Sitemap sync

A sitemap's owner can point it at the live site's `sitemap.xml` (sitemap menu →
**Sitemap sync…**). From then on the sitemap keeps itself current:

- **Automatic updates.** When anyone with edit access opens the sitemap (and
  every ten minutes while it stays open), new live URLs are added as pages —
  inside the matching Catalog when there is one, otherwise at the top level —
  and pages whose URL has disappeared from the live site are removed **only
  when nothing would be lost**. A page with children, feedback, journey steps,
  a collection, or a Linked Section is never removed automatically.
- **Review what's left.** Anything held back shows in the bottom-left toast and
  the notification bell; click through to the **Check for updates** modal to
  add or delete those pages deliberately. The sitemap menu's **Check sitemap
  for updates** runs the same check on demand.
- **Sync log.** Every change, and every held-back removal with its reason, is
  recorded in the dashboard's **Sync log** tab, newest first, with a 30-day
  summary on top.

## Import & export

### Export (download menu, canvas toolbar)

- **CSV** — the full page tree, one row per node, **including each page's
  resources/CTAs** (feature-flagged), each **Page Collection** as a
  `Submap`/`Catalog`-typed row (its members collapse to nothing extra — they
  just round-trip as ordinary rows underneath it), and **any off-site entry
  points** (channels) as extra rows (see the
  [format spec](LLM-IMPORT-GUIDE.md#sitemap-csv)).
- **SVG** — a crisp, standalone vector render of the sitemap.
- **Journeys CSV** — one row per journey step (shown when journeys exist).

### Import

- **New sitemap** — the dashboard's upload icon: a sitemap CSV becomes a
  brand-new project (its page resources/CTAs and entry-point rows are
  recreated too).
- **New version of the open map** — the editor's import icon: a sitemap CSV is
  added as a **new version** and made active for everyone (again including any
  page resources/CTAs and entry points in the file).
- **Journeys** — the journeys panel's **Upload** button: a journeys CSV re-attaches
  its steps to the **current version's** pages (matched by path, then title).

The exact CSV shapes — and copy-paste prompts for generating them with an LLM —
are in the **[LLM Import Guide](LLM-IMPORT-GUIDE.md)**.

---

## AI recommendations

When enabled, a **sparkle icon** in the canvas toolbar opens the AI panel. It
uses **your own OpenRouter key** (added under *My profile*), so nothing is
billed to a shared account. Two actions:

- **Review this sitemap** — returns severity-tagged
  recommendations; click one to center the page it refers to.
- **Suggest a journey** — from an optional goal, proposes an ordered journey you
  can preview and create with one click.

---

## Keyboard shortcuts

| Action | Shortcut |
| --- | --- |
| Re-order selected node among siblings | **Shift + ← / → / ↑ / ↓** |
| Re-order selected entry point | **Shift + ↑ / ↓** |
| Re-order focused journey step | **Shift + ← / →** |
| Open cursor chat (while hovering the canvas) | **/** |
| Undo | **⌘Z** (Ctrl+Z on Windows) |
| Redo | **⌘⇧Z** (Ctrl+Shift+Z or Ctrl+Y) |
| Close a panel / popover | **Esc** |

---

## Notes on availability

Some features are gated per-account and only appear if enabled for you:

- **Journeys**, **entry points**, **AI recommendations**, **public preview
  links**, **page Resources/CTAs** (each of the two tabs its own flag), and
  **Page Collections** are feature-flagged.
- **Pages from the content library** (adding and swapping) come with the
  Journey Activation Map feature.
- **Pathways** (laying one over an Activation Map, saving it as a path, and
  making a Pathway from a saved path) is on for everyone.
- **Sub-journeys** are feature-flagged.
- **Import/export** is available to everyone.

If you expect a feature and don't see it, it may not be enabled for your
account yet.
