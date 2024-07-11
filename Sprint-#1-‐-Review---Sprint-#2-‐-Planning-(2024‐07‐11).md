
## Sprint # 1 Review

### Discussion of Backlog, work done/not done, and time spent

### Revisit Goal 

Get a basic map view up that displays markers for facilities (markers, zoom in/out, headers from auth page). Complete onboarding to materials: review figma, get answers to any questions.

### Demonstrations of sprint work  

From open PR: https://nr-epd-organics-info-168-frontend.apps.silver.devops.gov.bc.ca/map

- Demo'd breakpoints: XXL, XL, L, M, XS

Questions from Chris:
- Decision to show reset filters when only something to reset?
  - A: from Konane: that makes sense
- Find Me: do we want a marker to show location + accuracy, took an approach used elsewhere?
  - A: from Konane: this approach makes sense. Okay with accuracy circle, okay with marker
- Made find me a toggle, stays on?
  - A: Okay with toggle
  - Aman: tooltip? Dawn: agnostic
- How to handle that search drop down?
  - treat as an autocomplete helper
  - limit the number of results (top 5 across all categories for now)
  - wait for a few characters (2-3)
- Shared state across text search and map? (e.g. start searching on Map switch to search page)
  - A: makes sense to preserve this 
  - Dawn: maybe also have a reset page on the text search page

Some remaining bits to fix:
  - FIXES Find me on branch
  - FIXES Find me animation, zoom to location

- Future work:
  - styling for map controls
  - search
  - data layers 

Flow: these small fixes will be made in the PR, some async review and Konane will approve on the PR.

### Outline of key events and/or problems
- Work completed/not completed
- Review Bugs raised   
- Identify known and/or descoped issues (if any)

- Just that search component piece in review

