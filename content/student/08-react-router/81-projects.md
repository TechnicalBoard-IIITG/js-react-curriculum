# 6. Mini Projects

## Mini project path

Start with the first three projects. Complete each acceptance check using local fixtures, then decide whether to attempt the two extensions.

:::: project 1. Campus Guide | Difficulty: Beginner | Core

##### Objective

Build a small site with stable route URLs.

##### Problem statement

A club needs a home page and a visit page.

##### Required features

Create two route views and persistent active navigation.

##### Technical constraints

Use BrowserRouter and NavLink with exact home active matching.

##### Expected behavior

Navigating to Visit shows the visit view and active marker.

##### Suggested milestones

Implement page headings, declare routes, build links, then verify navigation.

##### Edge cases

Reload Visit directly and check active state.

##### Acceptance criteria

Home displays Welcome. Visit displays Lab visits and stays visible after reload.

##### Stretch goals

Add a timetable page to the nav.

##### Concepts practiced

BrowserRouter, Routes, NavLink.
::::

:::: project 2. Course Detail Finder | Difficulty: Beginner to intermediate | Core

##### Objective

Link each course to a dynamic detail page.

##### Problem statement

A training centre wants shareable course URLs.

##### Required features

List two courses and render one course from its dynamic ID.

##### Technical constraints

Use local data, Link, and useParams. Include a missing-record message.

##### Expected behavior

A useful title follows a known ID and an unknown ID gives a recovery link.

##### Suggested milestones

Declare courses, generate links, implement the detail route, then test an unknown ID.

##### Edge cases

Check a bookmarked detail and a path containing a valid pattern but unknown ID.

##### Acceptance criteria

Selecting CSS shows CSS clinic. An unknown ID shows Course missing.

##### Stretch goals

Show related courses with their own links.

##### Concepts practiced

Dynamic segments, useParams and data lookup.
::::

:::: project 3. Nested Member Area | Difficulty: Intermediate | Core

##### Objective

Share one layout across nested content.

##### Problem statement

A member portal needs overview and contact tabs.

##### Required features

Add an index overview, a contact child page and persistent member navigation.

##### Technical constraints

Use relative child paths, Link and an Outlet. Use local content.

##### Expected behavior

The heading Member area remains while the subheading changes.

##### Suggested milestones

Write the parent layout, then add index and contact children and check reload.

##### Edge cases

Switch back to the index from the contact URL.

##### Acceptance criteria

Root shows Overview. Contact shows Member contact and the Member area heading remains.

##### Stretch goals

Add a nested attendance page.

##### Concepts practiced

Layouts, index routes and relative links.
::::

:::: project 4. Shareable Reading Shelf | Difficulty: Intermediate to advanced | Extension

##### Objective

Make a filter recoverable from the URL.

##### Problem statement

A reading club wants to share a prefiltered book list.

##### Required features

Add All, Web and Data filter controls and render the matching local titles.

##### Technical constraints

Use useSearchParams and accessible buttons. Base the result on URL values.

##### Expected behavior

Changing topics updates the query, and reload restores the filter.

##### Suggested milestones

Write fixture tags, derive the current topic, and test both navigation directions.

##### Edge cases

Try an unknown query and a category with a single result.

##### Acceptance criteria

Data shows Query lab as the only item. Reload still shows that title. All shows both titles.

##### Stretch goals

Allow a keyword and category to coexist in the query.

##### Concepts practiced

URLSearchParams, derived state and shareable filters.
::::

:::: project 5. Enrolment Navigation Flow | Difficulty: Advanced | Extension

##### Objective

Navigate after an action and recover from unknown locations.

##### Problem statement

A demonstration enrolment page needs a workshop selection and confirmation.

##### Required features

Provide an entry form, a confirmation page and a wildcard recovery link.

##### Technical constraints

Use useNavigate after a valid selection. Keep all data local and omit personal information from the URL.

##### Expected behavior

No selection shows an inline message. A valid option navigates to confirmation. Unknown routes point home.

##### Suggested milestones

Define routes, implement form submit, then try invalid selection and direct URLs.

##### Edge cases

Test unknown workshop IDs and missing paths.

##### Acceptance criteria

An empty submit says Select a workshop. Choosing UX then submitting says Enrolled in UX. Unknown paths display Not found.

##### Stretch goals

Add a second confirmation action using explicit links.

##### Concepts practiced

Programmatic navigation, params and recovery routes.
::::
