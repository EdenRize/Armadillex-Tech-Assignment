# Feature Design – URL-Navigatable Drawer

## Goal

Make the ticket details drawer URL-navigatable to enable:
- **Shareable URLs** - Users can share links to specific tickets
- **Browser back/forward navigation** - Browser buttons work as expected
- **Deep linking** - Visiting a URL directly opens the correct ticket and tab

---

## Current State

- Clicking a ticket row opens a drawer showing ticket details
- `selectedTicketId` lives in the Pinia store ([src/stores/ticket/index.js](src/stores/ticket/index.js))
- Drawer state is local component state only
- No URL integration - cannot bookmark or share tickets

**Key files:**
- [src/components/ticket/details/TicketDrawer.vue](src/components/ticket/details/TicketDrawer.vue) - Main drawer component
- [src/components/ticket/details/TicketDetailsTabs.vue](src/components/ticket/details/TicketDetailsTabs.vue) - Tab switching
- [src/composables/ticket/useTicketQuery.js](src/composables/ticket/useTicketQuery.js) - Fetches ticket data
- [src/stores/ticket/index.js](src/stores/ticket/index.js) - Currently stores `selectedTicketId`

---

## Proposed Approach

### URL Structure
Use query parameters to represent drawer state:
```
/tickets?id=123&tab=information
/tickets?id=456&tab=details
/tickets (no drawer open)
```

### Architecture Changes

1. **Remove `selectedTicketId` from Pinia store**
   - URL becomes the single source of truth for drawer state
   - Aligns with REVIEW.md #2 recommendation to move UI state to parent component

2. **Parent component ([TicketIndex.vue](src/pages/TicketIndex.vue)) manages drawer state**
   - Read `id` and `tab` from `route.query`
   - Pass as props to TicketDrawer
   - Update URL when opening/closing drawer or switching tabs

3. **Components emit events instead of calling store**
   - TicketDrawer emits `close` and `tab-change` events
   - TicketTable emits `row-click` event
   - Parent handles these by updating the URL via Vue Router

4. **Create composable for fetching single ticket**
   - Use Vue Query for caching and loading states
   - Enabled only when `ticketId` exists in URL

---

## Trade-offs

### ✅ Query Parameters (Chosen Approach)

**Pros:**
- Simple to implement
- Non-destructive to existing route structure
- Easy to combine with other query params (filters)
- Natural fit for "overlay" UI pattern
- Easy to remove state (just remove query param)

**Cons:**
- URL slightly longer than path params
- Query params can feel less "RESTful" for resource access

### ❌ Alternative: Path Parameters (`/tickets/:id/:tab`)

**Why not chosen:**
- Requires new route definition
- Makes drawer feel like separate page instead of overlay
- Harder to preserve filter state when navigating
- Closing drawer requires navigating to different route


### ❌ Alternative: Keep in Store + Manual URL Sync

**Why not chosen:**
- Duplicates state (store + URL)
- Requires manual sync logic (watchers) which is error-prone
- URL is not single source of truth

---

## Benefits

1. **Shareable Links** - Users can copy URL and share specific ticket
2. **Bookmarkable** - Users can bookmark tickets for later
3. **Browser Navigation** - Back/forward buttons work intuitively
4. **Deep Linking** - Direct URL access works (e.g., from email notifications)
5. **Cleaner State Management** - URL is single source of truth, no store needed
6. **Better UX** - URL reflects what user sees on screen
7. **Aligned with Part 1 Recommendations** - Moves UI state out of global store (REVIEW.md #2)
