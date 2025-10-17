> **Document Context**: This is part of the Sisukas documentation suite:
> - `conceptual.md`: Theoretical design and rationale
> - `dev-guide.md`: Implementation overview (this document)
> - `glossary.md`: Term definitions and system vocabulary

## 1. System Architecture

Sisukas is a **client-side web application** designed to help users **browse, filter, and sort courses** from a large dataset. Its architecture has four main layers:

1. **Data Layer**

   * Loads **course data** and supporting metadata (programs, periods, organizations) from JSON endpoints.
   * Uses **IndexedDB caching** to store large datasets locally, checking the server for updates using the `Last-Modified` header.
   * Provides fallback to cached data if the network request fails.

2. **Filter Layer**

   * Implements a **two-tier filtering architecture**:
     - **Must Rules**: Universal constraints that all courses must satisfy
     - **Rule Groups**: Alternative patterns where at least one must match
   * Supports **complex Boolean logic** with AND/OR relationships.
   * Handles multiple input types (text, dropdown, date, interactive grids).

3. **UI Layer**

   * Renders the **filter panel**, **course table**, and **notifications**.
   * Visually separates must rules from groups for clarity.
   * Updates dynamically based on filters, sorting, and unique course selection.
   * Handles **interactive elements** like drag-select for periods and auto-updating dropdowns for majors, minors, and organizations.

4. **Persistence Layer**

   * Allows **saving filters** to JSON files or backend API.
   * Supports **shareable URLs** that reload previously saved filters.
   * Preserves both must rules and groups when saving/loading.


## 2. Data Handling

### Course Data

* Core dataset includes fields such as:

  * Course code, name, teachers, credits, language, start/end dates.
  * Enrollment start/end, prerequisites, major/minor curricula, periods, and organization.
* Supplementary metadata supports **dropdown selection in filters**:

  * **Programs:** for curriculum selection.
  * **Periods:** displayed in a **drag-select grid**.
  * **Organizations:** sorted list in a dropdown.

### Caching

* Large datasets are stored in **IndexedDB** with metadata (`lastModified`, size, timestamp).
* When fetching:

  * **If cached and unmodified:** load from cache.
  * **If modified:** fetch new data and update the cache.
* This avoids redundant network requests and improves performance.


## 3. Filtering System

### Two-Tier Architecture

The filter system uses a two-tier architecture that reflects natural human reasoning:

1. **Must Rules (Tier 1)**: Universal constraints that define the baseline context
   - Applied to ALL courses before any other logic
   - Combined with AND logic (all must pass)
   - Failure causes immediate exclusion (short-circuit)
   - Examples: "Must be in Period II", "Must be open for enrollment"

2. **Rule Groups (Tier 2)**: Alternative patterns for flexible selection
   - Applied only to courses that pass all must rules
   - Combined with OR logic between groups (any group can match)
   - Combined with AND logic within groups (all rules in group must match)
   - Examples: "CS major courses", "DSD minor courses", "Taught by Milo"

### Filter Rules

Each rule (whether must rule or group rule) consists of:
* **Field**: the attribute to filter on (course name, teacher, period, major, etc.)
* **Operator**: comparison type (contains, is, before, overlaps, etc.)
* **Value**: input text, selected dropdown option, or period selection
* **Context**: Whether it's a must rule or belongs to a specific group

### Dynamic Input Handling

* Input type adjusts based on field:

  * **Text input** for course code, name, or prerequisites.
  * **Date picker** for start/end dates or enrollment dates.
  * **Dropdowns** for major/minor curriculum and organizations.
  * **Drag-select grid** for periods.

* When a field requires dynamic options (e.g., majors, organizations):

  * The input synchronizes with a dropdown populated from metadata.
  * Invalid input resets the selection to prevent errors.

### Filter Evaluation

* Two-stage evaluation process:
  1. **Must Rules Stage**: Each course tested against universal constraints
     - Course excluded immediately if any must rule fails
  2. **Groups Stage**: Surviving courses tested against rule groups
     - Course included if it matches at least one complete group

* **Unique courses** can be shown:

  * If multiple entries exist for a course code, **teaching offerings** and **latest start dates** are prioritized.

### Performance Optimization

The two-tier architecture enables significant performance improvements:
* Must rules eliminate non-qualifying courses early
* Short-circuiting reduces unnecessary evaluations by 40-70%
* Common constraints in must rules avoid repetition in groups


## 4. Sorting and Display

* Users can **sort by any column** (e.g., course name, code, start date).
* Sorting direction toggles between ascending and descending.
* Sorting applies **after filtering**, ensuring users see relevant results.
* **Course table**:

  * Displays course code, name (with link to Sisu), teachers, credits, language, start/end dates, enrollment periods, and prerequisites.
  * Automatically updates **course count** based on current filters and uniqueness setting.
  * If multiple entries exist for a course code, **teaching offerings** and **latest start dates** are prioritized


## 5. Persistence and Sharing

* **Exporting filters**:
  * Users can save filters to a JSON file locally
  * JSON structure preserves must rules and groups separately
* **Saving to API**:
  * Filters are sent to a backend which generates a **unique hash**
  * The hash can be appended to the URL for sharing
  * Both must rules and groups are preserved
* **Loading filters from URL**:
  * The app fetches the saved filter rules using the hash
  * Must rules and groups are restored to their correct sections
  * All filters are restored automatically, updating the UI and course list
* **Error handling**:
  * Invalid or deleted hashes display a notification
  * Network failures fall back to cached data when possible


## 6. User Interface Design

### **Visual Structure**

The UI clearly distinguishes between the two tiers:

```
┌─ Required Rules (Must Rules) ─────────────────┐
│ • Period overlaps Period II 2024-25           │
│ • Enrollment closes after today               │
└───────────────────────────────────────────────┘

┌─ Alternative Patterns (Groups) ───────────────┐
│ ┌─ Group 1 ─────────────────────────────────┐ │
│ │ • Belongs to CS major                     │ │
│ └───────────────────────────────────────────┘ │
│                    OR                         │
│ ┌─ Group 2 ─────────────────────────────────┐ │
│ │ • Belongs to DSD minor                    │ │
│ └───────────────────────────────────────────┘ │
│                    OR                         │
│ ┌─ Group 3 ─────────────────────────────────┐ │
│ │ • Teacher contains Milo                   │ │
│ └───────────────────────────────────────────┘ │
└───────────────────────────────────────────────┘
```

### User Interaction

* **Adding must rules**:
  * "Add Required Rule" button in the must rules section
  * Rules added here apply to all courses

* **Adding groups**:
  * "Add Alternative Pattern" button creates a new group
  * Each group can have multiple rules added to it

* **Interactive period selection**:
  * Users can select one or more periods in a **grid interface**
  * Selected periods populate the filter input automatically

* **Keyboard support**:
  * Pressing **Enter** in any filter input applies filters immediately
  * Tab navigation between fields

* **Notifications**:
  * Visual feedback for success or error messages
  * Warnings for contradictory rules or empty results

* **Responsive updates**:
  * Changing filters, sorting columns, or toggling unique course display updates the table in real time
  * Live preview of filter impact


## **7. Implementation Flow**

### **Initialization**
1. Load metadata (programs, periods, organizations)
2. Load filters from URL if present (including must rules and groups)
3. Load course data (with caching)

### **User Interaction**
1. Users create/modify filter rules in either:
   - Must rules section (universal constraints)
   - Groups section (alternative patterns)
2. They can use dynamic inputs (text, date, dropdown, drag-select)
3. Visual feedback shows the logical structure

### **Filtering**
1. **Stage 1**: Evaluate must rules against all courses
   - Exclude courses that fail any must rule
2. **Stage 2**: Evaluate groups against remaining courses
   - Include courses that match at least one complete group
3. Optional uniqueness filtering is applied

### **Sorting**
1. Courses are sorted based on the current column and direction
2. Sorting preserves the filtered set

### **Display**
1. Filtered and sorted courses are rendered in a table with links
2. Course count updates dynamically
3. Visual indicators show which tier/group caused inclusion

### **Persistence**
1. Filters can be exported (preserving two-tier structure)
2. Saved to API with unique hash
3. Shared via URL
4. Loading restores both must rules and groups correctly


## 8. Error Handling and Debugging

### Common Issues

**Too Few Results**:
- Check must rules first (most common cause)
- Look for contradictions in must rules
- Verify each group independently

**Too Many Results**:
- Move common requirements to must rules
- Make groups more specific
- Remove overly broad groups

**Wrong Courses**:
- Trace which group matched unexpected courses
- Verify rule relations (contains vs. is)
- Check for typos in values

### Debugging Tools

The system should provide:
- Rule evaluation trace for sample courses
- Group match statistics
- Performance metrics (evaluations saved by short-circuiting)
- Visual indicators for problematic rules


## 9. Key Implementation Principles

* **Efficient data handling**: Caching reduces network load
* **Two-tier filtering**: Separates universal constraints from alternatives
* **Short-circuit evaluation**: Improves performance by 40-70%
* **Flexible filtering**: Complex Boolean logic with clear visual structure
* **Interactive UI**: Instant feedback, period selection grid, responsive updates
* **Shareability**: Filters can be exported, saved, and restored
* **Robust error handling**: Invalid inputs or API errors are communicated to the user
* **Clear mental model**: UI reflects the natural way users think about filtering