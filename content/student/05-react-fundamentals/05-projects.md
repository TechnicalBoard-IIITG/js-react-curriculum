# 14. Mini Projects

## Mini project path

Start with projects 1 to 3. Use the setup from Section 3 and create a separate workspace for each app. Keep fixture variations alongside the default fixture, then run each acceptance case before moving on.

:::: project 1. Profile Card Generator | Difficulty: Beginner | Core

##### Objective

Build reusable profile cards from data.

##### Problem statement

A student club needs cards for its mentors and guests.

##### Required features

Render a name, role, optional bio, and initials avatar from supplied profile records.

##### Technical constraints

Use one ProfileCard component with props, an h2 for each name, and data in its own module. Use CSS classes and local data.

##### Expected behavior

Two example profiles show different names. Blank roles display Guest. Empty bios disappear. Initials are derived from the display name.

##### Suggested milestones

Write the profile fixtures, render one card, add defaults, then render a second card.

##### Edge cases

Try a one-word name, whitespace-only role, and missing bio. Use Member if the name is blank.

##### Acceptance criteria

Ava Shah and Ken display AS and K. The Guest fallback appears for whitespace role and there is no empty bio paragraph.

##### Stretch goals

Add compact and regular CSS variants with a size prop.

##### Concepts practiced

Props, string cleanup, composition and optional markup.
::::

:::: project 2. Product Catalogue | Difficulty: Beginner to intermediate | Core

##### Objective

Render grouped list content with stable identity.

##### Problem statement

A campus shop needs a device-friendly catalogue of in-stock products.

##### Required features

Show only stocked items, format USD prices to two decimals, and display a count and an empty-state message.

##### Technical constraints

Store integer cents and unique product IDs in fixtures. Use a ProductCard and a Catalogue component. Use CSS for layout.

##### Expected behavior

A free item shows $0.00, an inactive item is absent, and the empty view shows No products available.

##### Suggested milestones

Build the card, filter the data, render with keys, and add the empty view before styling.

##### Edge cases

Try zero price, repeated names, and an empty filtered array.

##### Acceptance criteria

Notebook for $3.50 and Sticker for $0.00 appear in original order. A Sold out item is absent. An empty fixture shows the message.

##### Stretch goals

Add a prop for a named category and preserve the stable IDs.

##### Concepts practiced

filter, map, keys, formatting and conditional rendering.
::::

:::: project 3. FAQ Accordion | Difficulty: Intermediate | Core

##### Objective

Use semantic HTML disclosure inside reusable React views.

##### Problem statement

A club website needs an FAQ that works with a keyboard.

##### Required features

Show a heading, an accordion with a summary and answer for every question, and an empty message.

##### Technical constraints

Use native details and summary. Do not use React state or manually set aria-expanded. Use a stable data ID.

##### Expected behavior

Each item starts closed, then opens and closes from its summary. Multiple items can be open.

##### Suggested milestones

Write question fixtures, render one disclosure, map all entries, and verify keyboard behavior.

##### Edge cases

Try two similar questions and an empty question list. Keep answers reachable after toggling.

##### Acceptance criteria

Press Enter on the first summary. Its answer becomes visible. Press Enter again and it becomes hidden. The empty view says No questions yet.

##### Stretch goals

Give the section named topic groups and style summary focus clearly.

##### Concepts practiced

Semantic HTML, children, keyed mapping and browser-owned state.
::::

:::: project 4. Team Directory | Difficulty: Intermediate to advanced | Extension

##### Objective

Compose department groups and member cards from one roster.

##### Problem statement

An event organiser needs to scan several teams and see unavailable contact details clearly.

##### Required features

Show team names and member names with a contact link when present. Show a team-level empty case.

##### Technical constraints

Use a team list and local roster. Separate team selection from presentation and key members by ID.

##### Expected behavior

Design and Engineering display separately. A listed team with no people displays No members.

##### Suggested milestones

Separate fixtures, write a member card, render one group, add the remaining groups, and test an empty team.

##### Edge cases

Try repeated display names across teams, an unassigned member, and a missing display email.

##### Acceptance criteria

A member with a contact has a mail link. The member with no contact shows Contact unavailable. Support shows No members.

##### Stretch goals

Add a named section for unassigned entries with a defined sorting rule.

##### Concepts practiced

Data grouping, modules, composition, fallbacks and links.
::::

:::: project 5. Dashboard Layout with Reusable Components | Difficulty: Advanced | Extension

##### Objective

Build a reusable page shell and small section components.

##### Problem statement

A study group needs a status page for a week of activities.

##### Required features

Show a heading, navigation to two page sections, metric cards, and a recent-activity list with an empty case.

##### Technical constraints

Use header, nav, main and footer landmarks, a Panel children slot, and CSS grid with a narrow-screen layout.

##### Expected behavior

Zero tasks displays as 0. Link targets are unique. Long activity titles wrap.

##### Suggested milestones

Draw the page hierarchy, implement the shell, add section panels, map fixtures, and inspect narrow widths.

##### Edge cases

Try an empty activity array, zero metrics, and a viewport no wider than 360 px.

##### Acceptance criteria

Both navigation links match existing headings. The zero metric stays visible and the empty activities view says No activity yet.

##### Stretch goals

Add a named alert section and test its placement with a long title.

##### Concepts practiced

Composition, props, keyed lists, logical layout and conditional rendering.
::::
