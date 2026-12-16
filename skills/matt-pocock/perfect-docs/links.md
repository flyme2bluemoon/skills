# Links

The sections are cross-linked rigorously, and every link is checked.

## Cross-link rules

- **Learn and Guides to Reference**: every inline-code mention of a public export links to its entry. Every mention, not only the first.
- **Guides to Learn**: every concept a Guide relies on links to its home in Learn.
- **Reference to Learn**: every entry links to at least one Learn heading.

The cross-links check fails the build on an unlinked export mention in Learn or a Guide, and on an entry with no link to Learn.

## The link check

Every internal link resolves to a page that exists, and every anchor to a heading that exists. A broken link or anchor fails the build.

## Published URLs and redirects

The redirects check compares every published page URL and every heading anchor against the candidate build. Do not introduce a new permanent file in the repo for a URL list.

Build the baseline from what already exists:

- Reuse an existing authoritative inventory if the project already maintains one covering both page URLs and heading anchors.
- Otherwise, derive a temporary comparison in CI from the previously published docs or build and the candidate build.
- Show URL and heading-anchor changes in review or CI output so renames stay visible.
- For an existing publication, fail closed if the baseline is missing or cannot be built.
- For a first publication with no prior published site, handle the empty baseline explicitly so later builds never pass with a missing baseline.

Every previously published page URL or heading anchor missing from the candidate build fails the build unless covered:

- Redirect a moved page to its new home. Redirect a deleted page with no replacement to its nearest surviving parent page.
- Preserve an old heading anchor as an alias on the replacement heading, or on the nearest surviving parent heading if the section was deleted. A server cannot redirect a fragment.

Redirects and aliases stay for good. A link in an old tweet or answer keeps working.
