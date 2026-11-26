# ATLAS — Development audit

## 1. Initial prompt and first version

I initially asked ChatGPT/Codex to help me understand APIs by building an interface where a user could search for a TV show and retrieve its episodes and main information through TVmaze. I later requested a more complete application with discovery by genre and premiere year, personal favourites and time-based recommendations. This account reports the requests in my own words rather than presenting reconstructed text as verbatim prompts.

## 2. Testing and issues found

While reviewing the interface, I found that it included educational API sections and instructions that did not belong in the experience of someone looking for a show.

During premiere-year browsing, only part of the catalogue appeared initially. More shows became available after manually loading the full catalogue. After automatic loading was introduced, I noticed another problem: titles changed position as new data arrived, making browsing distracting.

Publication checks also found missing supporting folders in the first repository download and a missing test workflow in the second.

## 3. Requests for corrections

I asked for the API Lab and educational sections to be removed from the product interface, for the name to be ATLAS, and for the welcome area to use changing show covers.

For browsing, I requested automatic catalogue loading and continued scrolling without a manual “Load more” or “Download entire catalogue” step. When titles began moving, I asked to keep existing titles in place, append newly downloaded matches at the end and show a downloading indicator while more results arrived.

I also corrected the repository uploads following the missing-file checks.

## 4. Fixes and final result

- **Interface:** the application now centres on discovering shows, with ATLAS branding, a poster-based welcome area and user-facing navigation. My screenshots show the revised appearance.
- **Catalogue loading:** successive pages are retrieved automatically, and more cards appear as users scroll. A first visit still depends on how much data has downloaded.
- **Stable browsing:** the implementation preserves the active list and appends new matching records instead of continually rebuilding its order. This was confirmed in the source; a still screenshot does not prove stability throughout a download.
- **Upload completeness:** the third supplied download contained all 26 original package files, including the supporting folders and workflow.

My later screenshots also show filtering and a recommendation of two 30-minute episodes within a 60-minute budget. They demonstrate those visible results, while full interactive regression testing and the workflow's execution result were not established by the file checks.
