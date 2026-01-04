# Code Review – Filtering Flow

## Scope
Focused on `src/stores/ticket/index.js` and related components, based on inline code comments.

---

## What works well
- **Computed properties for performance**: Auto-memoized computations (`filteredTickets`, `sortedTickets`, `directoryCounts`) only recalculate when dependencies change
- **Centralized constants**: `TICKET_STATUS`, `DIRECTORIES`, `DATE_RANGE_OPTIONS` prevent magic strings - used in most places needed
- **Data transformation functions**: Clean snake_case to camelCase conversion standardizes API responses
- **Pure helper functions**: `filterTickets()`, `sortItems()`, `getCombinedTicketStatus()` are framework-agnostic and can be tested independently
- **Smart defaults and state resets**: Pagination auto-resets when filters change, sort columns adapt to current view (dateSubmitted vs dateCreated)

---

## What could be improved

### 1. Components not reusable due to direct store coupling

**Referenced comments:**
- [TicketIndex.vue:18-20](src/pages/TicketIndex.vue#L18-L20) - "Maybe we can make the TicketFilter and TicketTable components more generic and reusable by passing props"

**Issue:** Components (`TicketFilter`, `TicketTable`) directly call `useTicketStore()` internally, making them tightly coupled to the ticket store and preventing reuse in other contexts (e.g., showing a specific user's tickets or filtering a different dataset).

**Suggestion:** Refactor components to accept data and callbacks via props instead of directly accessing the store. This allows the parent component to control the data source and makes components reusable across different contexts.

---

### 2. Global store vs parent component state architecture

**Referenced comment:**
- [stores/ticket/index.js:16-17](src/stores/ticket/index.js#L16-L17) - "Consider replacing the store with states inside the parent component (TicketIndex.vue) and passing as props to children for better component reusability. Components can call useTicketsQuery() directly for server data instead of accessing through store."

**Issue:** Related to #1. All UI state (`filterBy`, `tableState`, `selectedTicketId`) lives in global Pinia store. This creates tight coupling between components and the store, preventing component reuse in different contexts (e.g., user-specific tickets page).

**Two architectural approaches:**

**Option A: Keep global store (current)**
- Pros: State persists across navigation, simpler component code, no prop drilling
- Cons: Components not reusable, state lost on page refresh, harder to share filtered views via URL, mixes server state (Vue Query) with client state (Pinia)

**Option B: Move to parent component with props**
- Pros: Components fully reusable, enables URL-sync for persistence and sharing
- Cons: More boilerplate (props/emits), filtered tickets recalculate on navigation (unless URL-synced), parent component becomes larger

**Suggestion:** For reusability requirements mentioned in comments, Option B (parent + props + URL sync) is recommended. This enables reusing TicketFilter/TicketTable for user-specific tickets and provides better UX through shareable URLs.

---

### 3. Date filter bug

**Referenced comment:**
- [ticket.helper.js:52-53](src/services/helpers/ticket.helper.js#L52-L53) - "the condition is wrong, it should be: `!cutoffDate || new Date(ticket.dateCreated) >= cutoffDate`. The current implementation filters out tickets created after the cutoff date instead of before (good for future dates)."

**Issue:** Current `<=` operator shows tickets older than the cutoff date instead of newer ones. For past date ranges (e.g., "Last 7 days"), should use `>=` to show tickets created on or after the cutoff date.

---

### 4. Non-generic helper function with bugs

**Referenced comments:**
- [util.helper.js:36-37](src/services/helpers/util.helper.js#L36-L37) - "There is a bug. getDate only gets the day of month, not full date comparison. change to getTime() for full date comparison."
- [util.helper.js:27-29](src/services/helpers/util.helper.js#L27-L29) - "this makes the function un-generic, consider refactoring. Better approach: accept a 'type' parameter (e.g., 'date', 'string', 'number') to determine comparison logic"

**Issues:**
- Date sorting uses `.getDate()` which only returns day of month (1-31), not full date comparison
- Ticket-specific logic (`if (sortBy === 'productName')`) makes function not reusable for other entities

**Suggestion:**
1. Fix date bug: Use `.getTime()` instead of `.getDate()` for proper date comparison
2. Make function generic: Accept a `type` parameter (`'date'`, `'string'`, `'number'`) to determine comparison logic, eliminating hardcoded field names

**Example implementation:**
```javascript
export function sortItems(items, sortBy, descending, type = 'string') {
  const sorted = [...items].sort((a, b) => {
    const aVal = a[sortBy]
    const bVal = b[sortBy]

    switch(type) {
      case 'date':
        return (aVal ? new Date(aVal).getTime() : 0) -
               (bVal ? new Date(bVal).getTime() : 0)
      case 'string':
        return (aVal || '').localeCompare(bVal || '')
      case 'number':
        return (aVal || 0) - (bVal || 0)
      default:
        return aVal < bVal ? -1 : aVal > bVal ? 1 : 0
    }
  })
  return descending ? sorted.reverse() : sorted
}
```

---

### 5. Performance issue in directoryCounts calculation

**Referenced comment:**
- [stores/ticket/index.js:45-46](src/stores/ticket/index.js#L45-L46) - "Performance consideration: calls filterTickets() once per directory. For better performance at scale, consider a single-pass approach counting all directories in one loop."

**Issue:** The `directoryCounts` computed property calls `filterTickets()` once per directory, resulting in multiple passes through the entire tickets array. This becomes inefficient as the number of tickets or directories grows.

**Suggestion:** Use a single-pass approach that counts all directories in one loop through the tickets array.

**Example implementation:**
```javascript
const directoryCounts = computed(() => {
  const counts = {}
  TICKET_DIRECTORIES.forEach(dir => { counts[dir.id] = 0 })

  allTickets.value?.forEach(ticket => {
    const combinedStatus = getCombinedTicketStatus(ticket)
    if (isTicketDraft(combinedStatus)) counts[DIRECTORIES.drafts]++
    else if (isTicketUnderReview(ticket.ticketStatus)) counts[DIRECTORIES.inReview]++
    else if (combinedStatus === TICKET_STATUS.approved) counts[DIRECTORIES.approved]++
    else if (combinedStatus === TICKET_STATUS.denied) counts[DIRECTORIES.denied]++
  })

  return counts
})
```

---

### 6. Hardcoded values instead of constants

**Referenced comments:**
- [ticket.helper.js:15](src/services/helpers/ticket.helper.js#L15) - "use DIRECTORIES.inReview instead of hardcoded 'in-review'"
- [ticket.helper.js:28](src/services/helpers/ticket.helper.js#L28) - "use DIRECTORIES keys instead of hardcoded values"
- [stores/ticket/index.js:91](src/stores/ticket/index.js#L91) - "consider using the status constant for default value"
- [ticket.const.js:44](src/services/consts/ticket.const.js#L44) - "a lot of hardcoded values, consider putting them in a constant (productName, dateSubmitted, dateCreated)"

**Issue:** Magic strings like `'in-review'`, `'productName'` throughout code instead of constants.

**Suggestion:** Use existing `DIRECTORIES` constant, create `TICKET_FIELDS` constant for column names.

---

### 7. Lack of null/undefined safety

**Referenced comments:**
- [stores/ticket/index.js:19](src/stores/ticket/index.js#L19) - "Consider using optional chaining throughout computed properties (tickets.value?.tickets, allTickets.value?.length, etc.) to safely handle undefined/null values."
- [ticket.helper.js:10-11](src/services/helpers/ticket.helper.js#L10-L11) - "tickets might be undefined/null. add a default empty array to avoid runtime errors. also, it needs a type check to ensure it's an array."

**Issue:** Functions and computed properties don't safely handle undefined/null values, which can cause runtime errors. Additionally, the `filterTickets()` function doesn't validate that the `tickets` parameter is actually an array before spreading it.

**Suggestion:** Add optional chaining (`?.`) in computed properties and default parameters in helper functions (e.g., `tickets = []`). Also add type checking to ensure `tickets` is an array before attempting to spread or iterate over it.

---

### 8. Unnecessary local state copy

**Referenced comment:**
- [TicketFilter.vue:101-102](src/components/ticket/index/TicketFilter.vue#L101-L102) - "This copy is unnecessary, and creates 2 sources of truth. Instead we could use model-value with ticketStore.filterBy directly"

**Issue:** `filterByToEdit` duplicates store state, requires watcher to sync.

**Suggestion:** Use `:model-value="ticketStore.filterBy.search" @update:model-value="ticketStore.updateFilters({ search: $event })"` directly.

---

### 9. No component library/design system

**Referenced comment:**
- [TicketTable.vue:3-4](src/components/ticket/index/TicketTable.vue#L3-L4) - "It would be better to add a generic AppTable that uses q-table for readability and reuseability"

**Issue:** The code uses Quasar components (`q-table`, `q-btn`, `q-input`, etc.) directly throughout the application, repeatedly applying the same styles and props. This creates duplication and makes updates harder. Additionally, if we ever need to migrate away from Quasar to a different UI library, we'd have to update every component that uses Quasar directly.

**Suggestion:** Create a component library layer with generic wrapper components (`AppTable`, `AppBtn`, `AppInput`, etc.) that encapsulate common styles and props. This provides a single source of truth for component configuration, makes global changes easy to implement, and enables library migration by only updating the wrapper components instead of every file.

---

### 10. Duplicated logic

**Referenced comment:**
- [TicketFilter.vue:110-111](src/components/ticket/index/TicketFilter.vue#L110-L111) - "why not use ticketStore.activeDirectory? Also, we have const currentDirectoryLabel defined in TicketTable.vue also, seems repetitive"

**Suggestion:** Use existing `ticketStore.activeDirectory` instead of duplicating the logic. If needed across multiple components, create a shared computed property in the store (e.g., `currentDirectoryLabel`).

---

### 11. No i18n support

**Issue:** Hardcoded text like `"Company or product name..."`, `"Clear"`, `"Failed to load tickets"` prevents internationalization.

**Suggestion:** Add vue-i18n with translation keys: `$t('tickets.filter.searchPlaceholder')`, `$t('common.clear')`.

---

## Questions
- Why was the global store approach chosen over component-level state with props?
- What drove the decision to couple components tightly to the store rather than making them generic?
- What's the reasoning behind keeping filter state in memory vs persisting it in the URL?
