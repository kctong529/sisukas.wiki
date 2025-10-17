> **Document Context**: This is part of the Sisukas documentation suite:
> - `conceptual.md`: Theoretical design and rationale
> - `dev-guide.md`: Implementation overview
> - `glossary.md`: Term definitions and system vocabulary (this document)

## Core Entities

### Course Model

**Course Offering** - A single instance of a course scheduled at a specific time with specific instructors. Multiple offerings may share the same course code but differ in schedule, teachers, or other attributes

**Course Code** - Non-unique identifier (e.g., "CS-A1110") representing a curriculum-level course. Multiple offerings share the same code

**Course Unit ID** - Unique identifier for each offering in SISU

**Attributes**:

  - **Name** – Human-readable course title
  - **Teachers** – List of instructors for this offering
  - **Credits** – ECTS value (e.g. 5, 10)
  - **Language** – Primary language of instruction (English, Finnish, Swedish)
  - **Organization** – Department or administrative unit responsible for the course
  - **Level** – Difficulty tier (Basic, Intermediate, Advanced, Other)
  - **Prerequisites** – Required prior knowledge or courses

### Temporal Model

**Course Schedule** – Defines start and end dates of instruction

  - **Start Date** – First day the course is taught
  - **End Date** – Last day of instruction

**Enrollment Window** – Defines when students can register for the offering

  - **Opens** – First day registration is allowed
  - **Closes** – Last day registration is allowed

**Academic Period** – Standardized time segments of the academic year

  - **Periods I–V** – Main teaching periods (Sep–Jun)
  - **Summer** – Optional period (Jun–Aug)
  - **Identifier** – Unique string (e.g., "Period II 2024-25") used in filters

**Temporal Relationships** – How offerings relate to periods: *In* (fully within), *Equal* (matches period boundary), *Overlaps* (partially overlaps)

### Curriculum Model

**Curriculum** - Structured study program defining a course set
  - **Type**: major (typically 180 ECTS) or minor (20-25 ECTS)
  - **Name** - Full program name (e.g., "Computer Science")
  - **Examples**: "CS major", "DSD minor", "Math minor"
  - **Course Set** - Collection of course codes included in the curriculum

**Course Membership** - Many-to-many relationship: courses can belong to multiple curricula, and curricula can include multiple courses


## Filter System

### Two-Tier Architecture

**Filter Query** - Two-tier logical specification determining which offerings appear:
  - **Must Rules** - Universal constraints that all courses must satisfy
  - **Rule Groups** - Alternative patterns, where at least one must match

**Must Rule** – A filter rule that applies universally to all courses before group evaluation
  - Combined with AND logic (all must pass)
  - Failure causes immediate exclusion
  - Establishes the baseline filtering context
  - Examples: "Period overlaps Period II 2024-25", "Enrollment is open today"

**Rule Group** – A collection of rules representing one acceptable pattern
  - Rules within group combined with AND logic
  - Groups combined with OR logic (any group can match)
  - Evaluated only for courses that pass all must rules
  - Examples: "CS major courses", "DSD minor courses", "Taught by Milo"

### Filter Components

**Filter Rule** – Individual condition in a filter query. Components:
  - **Field** – Attribute being tested
  - **Relation** – Type of comparison (e.g., contains, before, in)
  - **Value** – Comparison target (string, date, numeric, period)
  - **Context** – Whether it's a must rule or belongs to a group

**Fields by Type**:
  - **Text** – Code, Name, Teacher, Organization
  - **Categorical** – Language, Level, Major, Minor
  - **Temporal** – Start Date, End Date, Enrollment, Period
  - **Numeric** – Credits

**Relations by Field Type**:
  - Text: *contains, is*
  - Date: *before, after, on*
  - Categorical: *is*
  - Numeric: *equals*
  - Period: *in, equal, overlaps*
  - Curriculum: *belongs to*

### Evaluation Process

**Filter Evaluation** - Two-stage process:
1. Must rules applied (all must pass)
2. Groups evaluated (at least one must match completely)

```
Stage 1: Must Rules Evaluation
├── Apply all must rules with AND logic
├── Short-circuit on first failure
└── Output: Courses passing all universal constraints

Stage 2: Group Matching
├── Apply groups with OR logic (between groups)
├── Apply rules with AND logic (within groups)
├── Short-circuit on first matching group
└── Output: Courses matching at least one pattern
```

**Short-Circuit Evaluation** – Optimization that stops evaluation once outcome is determined:
  - Must rules: stops on first failure (AND logic)
  - Groups: stops on first match (OR logic)
  - Within group: stops on first failure (AND logic)

**Unique Mode** – Optional setting showing only one offering per course code, preferring teaching offerings and later start dates


## User Interface

### Filter Panel Structure

**Must Rules Section** – Container for universal constraints
  - Visually distinct from groups
  - Labeled "Required Rules" or "Must Match"
  - Shows AND relationship between rules

**Groups Section** – Container for alternative patterns
  - Each group in separate visual container
  - Shows OR relationship between groups
  - Shows AND relationship within groups

**Rule Controls** – Components within a filter rule row:
  - Field dropdown
  - Relation dropdown
  - Value input
  - Delete button
  - Context indicator (must rule vs. group rule)

### Interactive Elements

**Period Grid** – Modal interface allowing visual selection of periods by year and period column
  - **Period Box** – Individual selectable cell representing one period
  - **Interaction** – Drag to select contiguous periods
  - **Output** – Selected period identifiers populate the filter value field

**Course Table** – Displays all filtered offerings in a sortable, column-based table

**Course Count** – Shows total number of offerings currently displayed


## Logical Relationships

**AND Logic** – Conjunctive relationship requiring all conditions to be true
  - Applied within must rules (all must pass)
  - Applied within groups (all rules must match)

**OR Logic** – Disjunctive relationship requiring at least one condition to be true
  - Applied between groups (any group can match)

**Evaluation Formula** – Complete logical structure:
```
Course matches IF: 
  (MustRule1 AND MustRule2 AND ... AND MustRuleN) 
  AND 
  (Group1 OR Group2 OR ... OR GroupK)

Where each Group is:
  (Rule1 AND Rule2 AND ... AND RuleM)
```
