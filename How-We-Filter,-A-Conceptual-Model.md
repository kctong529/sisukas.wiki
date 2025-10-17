# How We Filter, A Conceptual Model (v1.0)

> **Document Context**: This is part of the Sisukas documentation suite:
> - `conceptual.md`: Theoretical design and rationale (this document)
> - `dev-guide.md`: Implementation overview
> - `glossary.md`: Term definitions and system vocabulary

## Overview

The filter system transforms natural requirements—"I want courses starting next period that are either part of my program or taught by my favorite professor"—into precise, evaluable logic.

The system recognizes that filtering requirements have two distinct characteristics:

1. **Baseline constraints** - Non-negotiable requirements that define boundaries
2. **Flexible alternatives** - Multiple acceptable patterns, any one of which satisfies the need

This dual nature reflects natural human reasoning: firm requirements ("must start next period and be open for registration") combined with flexible preferences ("my major courses, or my minor courses, or anything taught by Professor Milo").

## The Fundamental Problem

Consider expressing this requirement:

> "I want courses that start in Period II-meaning they overlap with Period II and are open for enrollment right now. From those, I'm interested in courses that count toward my CS major, or courses that belong to my DSD minor, or anything taught by Professor Milo."

This contains:
- Universal constraints (overlaps Period II, currently open for enrollment)
- Multiple alternative patterns (CS major, DSD minor, Milo's courses)
- Different comparison types (temporal overlap, set membership, text matching)

Traditional interfaces force users to either oversimplify, chain long filter sequences, or use complex query languages. The filter system provides structured flexibility that accommodates complexity while remaining comprehensible.

## Core Concepts

### Filter Query: The Complete Expression

The **filter query** answers: "Which courses should I see, and why?"

It serves as both **container** (holds all logical components in structured hierarchy) and **orchestrator** (defines how components interact during evaluation).

#### The Two-Tier Architecture

Some criteria are absolute (apply everywhere), others are conditional (apply in certain scenarios).

**Tier 1: Universal Constraints (Must Rules)**

Establish the filtering context-the universe within which selection occurs. These are pre-conditions that must be satisfied before any other logic is considered.

Benefits:
- Clarifies non-negotiable requirements
- Improves performance (eliminate non-qualifying courses immediately)
- Simplifies main selection logic (no need to repeat constraints in every alternative)
- Matches user mental models (baseline context vs. specific criteria)

**Tier 2: Alternative Groups (Flexible Selection)**

Describe different acceptable patterns. Among courses meeting universal constraints, which specific combinations qualify?

```
Universal Context (Must Rules)
  └─ defines the space in which →
      Alternative Patterns (Groups)
        └─ select specific courses
```

#### Example: Understanding the Two Tiers

Student's selection process:

*Establish context:*
- "Courses must overlap with Period II 2024-25"
- "Courses must be open for enrollment right now"

*Identify acceptable patterns:*
- "Courses that count toward my CS major"
- "Courses that belong to my DSD minor"
- "Anything taught by Professor Milo"

**With two-tier structure:**
```
Must satisfy: Overlaps Period II AND enrollment open now
Then match any of:
  - (Belongs to CS major)
  - (Belongs to DSD minor)
  - (Teacher contains Milo)
```

**Without separation (repetitive and error-prone):**
```
Match any of:
  - (Overlaps Period II AND Enrollment open AND Belongs to CS major)
  - (Overlaps Period II AND Enrollment open AND Belongs to DSD minor)
  - (Overlaps Period II AND Enrollment open AND Teacher contains Milo)
```

Notice how "Overlaps Period II AND Enrollment open" must be repeated three times, creating redundancy and opportunities for mistakes.

### Must Rules: Universal Requirements

**Must rules** define invariant properties of all visible courses-the filtered universe within which other selection logic operates.

#### Conceptual Role

Must rules answer: "What must be true about every course I see, regardless of any other factors?"

No alternatives, no exceptions, no conditional application. Failure means immediate exclusion.

#### Characteristics

- **Global Scope** - Applies to every course, no exceptions
- **Conjunctive** - Multiple must rules combined with AND (all must pass)
- **Immediate Exclusion** - Short-circuits on first failure
- **Independent** - Each evaluated independently

#### Examples

- **Language**: "All courses must be taught in English"
- **Program**: "All courses must belong to CS major" or "DSD major"
- **Curriculum**: "All courses must belong to CS minor"
- **Temporal**: "All courses must overlap with Period II 2024-25"
- **Enrollment**: "All courses must be open for enrollment right now"

#### Must Rules vs Regular Rules

**Must Rule: "Must overlap Period II 2024-25"**
- Applies to every course without exception
- Evaluated before any group logic
- Failure causes immediate exclusion

**Regular Rule in Group: "Period overlaps Period II 2024-25"**
- Applies only when evaluating that specific group
- Part of the AND logic within that group
- Failure means this group doesn't match (other groups might)

Same condition, different role in evaluation logic.

### Rule Groups: Alternative Patterns

**Rule groups** represent different acceptable scenarios. Each is a complete, self-contained pattern that, if fully satisfied, qualifies a course.

#### Conceptual Role

Rule groups answer: "What are the different ways a course can meet my needs?"

Filtering requirements often have multiple valid fulfillment paths:
- "Courses from my major program" OR
- "Courses from my minor program" OR  
- "Courses taught by my favorite professor"

#### Logical Relationships

**Between Groups (OR Logic)**
A course qualifies if it matches ANY ONE group completely. Disjunctive relationship creates expansive logic-each additional group broadens acceptable courses.

**Within Groups (AND Logic)**
ALL rules in the group must be satisfied for the group to match. Conjunctive relationship creates restrictive logic-each additional rule narrows what the group accepts.

#### Groups as Semantic Units

Well-formed groups represent coherent scenarios:

*"My major program courses"*
- Belongs to CS major

*"My minor program courses"*
- Belongs to DSD minor

*"Courses from trusted instructor"*
- Teacher contains "Milo"

*"Intensive project courses"*
- Credits equal 10 AND Name contains "Project" AND Level is Advanced

Poorly-formed groups are contradictory or semantically unrelated:
- Language is English AND Language is Finnish (impossible)
- Teacher contains "Milo" AND Credits equal 7 AND Code starts with "X" (arbitrary)

#### Group Independence

Each group evaluated independently-outcome of one doesn't affect others.

**What Independence Means:**

*Parallel Evaluation*

Because groups don't interact, they can conceptually be evaluated simultaneously. Group 1's evaluation doesn't need to wait for Group 2. In implementation, this could enable actual parallel processing across multiple threads or processors.

*Partial Success*

A course needs to match only ONE group to be included. If a course matches Group 1, it's included-even if it fails Groups 2, 3, and 4 spectacularly. Each group is a standalone qualification path.

*No Cascading Failures*

If Group 2 has a logical error or contradiction, Groups 1, 3, and 4 remain valid and functional. A problem in one group is contained and doesn't corrupt the entire query.

*Clear Debugging*

When investigating why a course appears or doesn't appear:
- Test each group independently
- Identify which group(s) matched (for included courses)
- Identify why all groups failed (for excluded courses)
- No need to understand interactions between groups

This isolation makes the system more robust and easier to reason about.

#### Example Query

```
Must Rules:
- Period overlaps "Period II 2024-25"
- Enrollment is open today

Group 1: Major courses
- Belongs to "CS major"

Group 2: Minor courses
- Belongs to "DSD minor"

Group 3: Favorite professor
- Teacher contains "Milo"
```

"Show me courses in Period II that are open for enrollment, and are either part of my CS major, or part of my DSD minor, or taught by Milo."

### Filter Rules: Atomic Conditions

**Filter rules** are fundamental building blocks. Each expresses a single, indivisible assertion about one course attribute.

#### Conceptual Role

A filter rule answers: "Does this specific attribute of this course have this specific property?"

Rules are atomic-cannot be meaningfully decomposed. Evaluates to true or false. No partial truth, no conditional application.

Why atomicity matters:
- **Composability** - Simple pieces combine without unexpected interactions
- **Understandability** - Each rule immediately comprehensible
- **Testability** - Can be tested in isolation
- **Reusability** - Same rule can appear in multiple contexts

#### Rule Structure

Three components define a testable condition:

**Field: The Attribute Under Examination**
What property to examine (Credits, Language, Teacher, Period, etc.)

**Relation: The Comparison Method**
How to compare (Is, Contains, Belongs To, Before, After, Overlaps, etc.)

**Value: The Comparison Target**
What to compare against (English, 5, Milo, "Period II 2024-25", etc.)

#### Rule Evaluation Examples

**Example 1: Text Matching**
```
Rule: "Teacher contains Milo"

Course A: teacher = "Milo Orlich"
  Process:
    1. Extract field: "Milo Orlich"
    2. Apply relation: "Milo Orlich".contains("Milo")
    3. Return: true

Course B: teacher = "Jane Anderson"
  Process:
    1. Extract field: "Jane Anderson"
    2. Apply relation: "Jane Anderson".contains("Milo")
    3. Return: false
```

**Example 2: Numeric Comparison**
```
Rule: "Credits equal 5"

Course A: credits = 5
  Process:
    1. Extract field: 5
    2. Apply relation: 5 == 5
    3. Return: true

Course B: credits = 10
  Process:
    1. Extract field: 10
    2. Apply relation: 10 == 5
    3. Return: false
```

**Example 3: Curriculum Membership**
```
Rule: "Belongs to CS major"

Course A: curricula = ["CS major", "Math minor"]
  Process:
    1. Extract field: ["CS major", "Math minor"]
    2. Apply relation: "CS major" in curricula
    3. Return: true

Course B: curricula = ["DSD major", "Math minor"]
  Process:
    1. Extract field: ["DSD major", "Math minor"]
    2. Apply relation: "CS major" in curricula
    3. Return: false
```

**Example 4: Temporal Overlap**
```
Rule: "Period overlaps Period II 2024-25"
(Period II dates: 2024-10-28 to 2024-12-13)

Course A: start = 2024-10-28, end = 2024-12-13
  Process:
    1. Extract field: start = 2024-10-28, end = 2024-12-13
    2. Apply relation: Check temporal intersection
       - Course start (10-28) <= Period end (12-13)? YES
       - Course end (12-13) >= Period start (10-28)? YES
       - Any overlap? YES
    3. Return: true

Course B: start = 2024-09-09, end = 2024-10-25
  Process:
    1. Extract field: start = 2024-09-09, end = 2024-10-25
    2. Apply relation: Check temporal intersection
       - Course start (09-09) <= Period end (12-13)? YES
       - Course end (10-25) >= Period start (10-28)? NO
       - Any overlap? NO
    3. Return: false
```

#### Field-Specific Considerations

Different field types have different evaluation characteristics that affect implementation:

**Text Fields** (Teacher, Name, Organization)
- **Case Sensitivity**: Typically case-insensitive ("Milo" matches "milo" and "MILO")
- **Whitespace Handling**: Leading/trailing spaces trimmed automatically
- **Partial Matching**: "Contains" relation enables substring search
- **Multi-Value Fields**: Teacher field might contain multiple instructors (e.g., "Milo Orlich, Jane Anderson")
- **Character Encoding**: Must handle international characters properly

**Numeric Fields** (Credits)
- **Type Coercion**: Is string "5" equal to number 5? (typically yes, after coercion)
- **Precision**: Floating point comparison needs epsilon tolerance
- **Special Values**: How to handle null, undefined, NaN?
- **Units**: Credits are typically integers (5, 10, 15)
- **Range Validity**: Negative credits should be invalid

**Date Fields** (Start Date, End Date, Enrollment Opens/Closes)
- **Format Variations**: ISO 8601 (2024-10-28) vs. other formats
- **Time Component**: Include time of day or just date?
- **Timezone Considerations**: All dates in same timezone? UTC?
- **Invalid Dates**: How to handle malformed date strings?
- **Date Arithmetic**: Calculating "after today" requires current date

**Categorical Fields** (Language, Level)
- **Enumerated Values**: Limited set of valid options
- **Case Sensitivity**: "English" vs. "english"
- **Deprecated Values**: How to handle old language codes?
- **Future Values**: What if new levels are added?
- **Validation**: Only allow values from predefined list

**Curriculum Fields** (Major, Minor)
- **Many-to-Many Relationships**: One course can belong to multiple curricula
- **Membership Test**: Set-based lookup for O(1) performance
- **Code vs. Name**: "CS major" (name) vs. "CS" (code)
- **Curriculum Hierarchy**: Does "CS major" include "CS minor" courses?
- **Cross-References**: Resolving curriculum codes to full definitions

**Period Fields** (Period)
- **Multiple Formats**: "Period II 2024-25" vs. just "Period II"
- **Containment Semantics**: Course fully within period ("Is In")
- **Overlap Semantics**: Course intersects with period ("Overlaps")
- **Alignment Semantics**: Course dates exactly match period ("Equals")
- **Multi-Period Courses**: Course spanning Period I and II
- **Invalid Identifiers**: Non-existent period like "Period VII"

These considerations affect implementation but don't change the conceptual role of rules as atomic conditions.

#### Rule Independence

Each rule evaluated independently. Outcome of one doesn't influence another.

This means:
- No side effects
- No hidden dependencies
- Predictable outcomes
- Order independent (though order affects performance via short-circuiting)

#### Rules Across Different Contexts

Same rule, different implications:

**As Must Rule:**
```
Must Rule: "Period overlaps Period II 2024-25"
```
Every visible course must overlap Period II. Others excluded before group logic.

**In Group:**
```
Group 1:
  - Period overlaps "Period II 2024-25"
  - Credits equal 5
```
Period II courses with 5 credits match this group. Period II courses with other credits don't match this group (but might match others).

## Evaluation Logic

### The Evaluation Process

Transforms a filter query and courses into matching courses through structured, layered process.

#### Stages

**Stage 1: Universal Screening (Must Rules)**
Test every course against universal constraints. Courses failing any must rule are excluded immediately (short-circuit).

*Output*: Subset satisfying all universal constraints.

**Stage 2: Group Matching (Alternative Patterns)**
Test each surviving course against rule groups. Within each group, all rules must pass (AND). If any group matches completely, include course (OR).

*Output*: Courses satisfying universal constraints AND matching at least one pattern.

**Stage 3: Result Collection**
Collect qualified courses, apply post-processing (unique mode, sorting), return results.

#### Detailed Evaluation Flow

Let's walk through complete evaluation with a concrete example.

**Filter Query:**
```
Must Rules:
  1. Period overlaps "Period II 2024-25"
  2. Enrollment is open today
  
Rule Groups:
  Group 1: Belongs to "CS major"
  Group 2: Belongs to "DSD minor"
  Group 3: Teacher contains "Milo"
```

**Course Database:**
```
Course A - "Introduction to Programming"
  Period: Period II 2024-25 (Oct 28 - Dec 13)
  Enrollment closes: 2024-10-15
  Curricula: [CS major, Math minor]
  Teacher: Anderson

Course B - "Data Structures"
  Period: Period I 2024-25 (Sep 9 - Oct 25)
  Enrollment closes: 2024-10-15
  Curricula: [CS major, DSD minor]
  Teacher: Milo

Course C - "Linear Algebra"
  Period: Period II 2024-25 (Oct 28 - Dec 13)
  Enrollment closes: 2024-10-15
  Curricula: [Math major]
  Teacher: Milo

Course D - "Algorithms"
  Period: Period II 2024-25 (Oct 28 - Dec 13)
  Enrollment closes: 2024-09-15 (past)
  Curricula: [CS major]
  Teacher: Smith

Course E - "Machine Learning"
  Period: Period II 2024-25 (Oct 28 - Dec 13)
  Enrollment closes: 2024-10-15
  Curricula: [DSD minor, Math minor]
  Teacher: Anderson
```

**Assume today is 2024-10-01**

**Course A Evaluation:**
```
Stage 1: Must Rules
  Must Rule 1: Period overlaps "Period II 2024-25"?
    - Course dates: Oct 28 - Dec 13
    - Period II dates: Oct 28 - Dec 13
    - Overlap check: YES (exact match)
    - Result: PASS ✓
  
  Must Rule 2: Enrollment is open today?
    - Enrollment closes: 2024-10-15
    - Today: 2024-10-01
    - Is 10-15 after 10-01? YES
    - Result: PASS ✓
  
  → All must rules passed, proceed to group evaluation

Stage 2: Group Matching
  Group 1: Belongs to "CS major"?
    - Course curricula: [CS major, Math minor]
    - Is "CS major" in list? YES
    - Result: GROUP MATCHES ✓
  
  → Short-circuit: Course matches Group 1, don't check Groups 2-3
  → INCLUDE COURSE

Final: INCLUDED (matched Group 1 - CS major course)
```

**Course B Evaluation:**
```
Stage 1: Must Rules
  Must Rule 1: Period overlaps "Period II 2024-25"?
    - Course dates: Sep 9 - Oct 25
    - Period II dates: Oct 28 - Dec 13
    - Overlap check:
      * Course start (Sep 9) <= Period end (Dec 13)? YES
      * Course end (Oct 25) >= Period start (Oct 28)? NO
      * Any overlap? NO
    - Result: FAIL ✗
  
  → Short-circuit: Failed must rule, stop immediately
  → EXCLUDE COURSE (don't check remaining must rules or any groups)

Final: EXCLUDED (not in Period II)
```

**Course C Evaluation:**
```
Stage 1: Must Rules
  Must Rule 1: Period overlaps "Period II 2024-25"?
    - Course dates: Oct 28 - Dec 13
    - Period II dates: Oct 28 - Dec 13
    - Overlap check: YES
    - Result: PASS ✓
  
  Must Rule 2: Enrollment is open today?
    - Enrollment closes: 2024-10-15
    - Today: 2024-10-01
    - Is 10-15 after 10-01? YES
    - Result: PASS ✓
  
  → All must rules passed, proceed to group evaluation

Stage 2: Group Matching
  Group 1: Belongs to "CS major"?
    - Course curricula: [Math major]
    - Is "CS major" in list? NO
    - Result: GROUP DOESN'T MATCH ✗
  
  Group 2: Belongs to "DSD minor"?
    - Course curricula: [Math major]
    - Is "DSD minor" in list? NO
    - Result: GROUP DOESN'T MATCH ✗
  
  Group 3: Teacher contains "Milo"?
    - Course teacher: "Milo"
    - Does "Milo" contain "Milo"? YES
    - Result: GROUP MATCHES ✓
  
  → INCLUDE COURSE

Final: INCLUDED (matched Group 3 - taught by Milo)
```

**Course D Evaluation:**
```
Stage 1: Must Rules
  Must Rule 1: Period overlaps "Period II 2024-25"?
    - Course dates: Oct 28 - Dec 13
    - Period II dates: Oct 28 - Dec 13
    - Overlap check: YES
    - Result: PASS ✓
  
  Must Rule 2: Enrollment is open today?
    - Enrollment closes: 2024-09-15
    - Today: 2024-10-01
    - Is 09-15 after 10-01? NO
    - Result: FAIL ✗
  
  → Short-circuit: Failed must rule, stop immediately
  → EXCLUDE COURSE (don't check groups)

Final: EXCLUDED (enrollment already closed)
```

**Course E Evaluation:**
```
Stage 1: Must Rules
  Must Rule 1: Period overlaps "Period II 2024-25"?
    - Course dates: Oct 28 - Dec 13
    - Period II dates: Oct 28 - Dec 13
    - Overlap check: YES
    - Result: PASS ✓
  
  Must Rule 2: Enrollment is open today?
    - Enrollment closes: 2024-10-15
    - Today: 2024-10-01
    - Is 10-15 after 10-01? YES
    - Result: PASS ✓
  
  → All must rules passed, proceed to group evaluation

Stage 2: Group Matching
  Group 1: Belongs to "CS major"?
    - Course curricula: [DSD minor, Math minor]
    - Is "CS major" in list? NO
    - Result: GROUP DOESN'T MATCH ✗
  
  Group 2: Belongs to "DSD minor"?
    - Course curricula: [DSD minor, Math minor]
    - Is "DSD minor" in list? YES
    - Result: GROUP MATCHES ✓
  
  → Short-circuit: Course matches Group 2, don't check Group 3
  → INCLUDE COURSE

Final: INCLUDED (matched Group 2 - DSD minor course)
```

**Final Results Summary:**
- **Course A** (Intro Programming): ✓ INCLUDED - CS major course in Period II
- **Course B** (Data Structures): ✗ EXCLUDED - Not in Period II (in Period I)
- **Course C** (Linear Algebra): ✓ INCLUDED - Taught by Milo
- **Course D** (Algorithms): ✗ EXCLUDED - Enrollment already closed
- **Course E** (Machine Learning): ✓ INCLUDED - DSD minor course

**Evaluation Statistics:**
- Total courses evaluated: 5
- Passed must rules: 3 (A, C, E)
- Failed must rules: 2 (B, D)
- Matched groups: 3 (A→Group1, C→Group3, E→Group2)
- Total rule evaluations: ~13 (with short-circuiting)
- Without short-circuiting would be: 25 (5 courses × 5 rules)
- Efficiency gain: ~48%

This example demonstrates:
- Must rules filtering before group logic
- Short-circuiting on must rule failures
- Short-circuiting on group matches
- Different courses matching different groups
- How the OR logic between groups works in practice

### Short-Circuit Evaluation

Evaluation stops when outcome is determined.

**Must Rules (AND)** - Single failure determines false outcome
**Groups (OR)** - Single success determines true outcome
**Rules in Group (AND)** - Single failure determines group doesn't match

#### Performance Impact Analysis

**Scenario 1: Typical Query**
```
Query structure:
- 2 must rules
- 3 groups with 1 rule each
- Total: 5 rules

Course distribution:
- 4000 total courses
- 30% fail first must rule (1200 courses)
- 10% fail second must rule (400 courses)
- 60% pass all must rules (2400 courses)
- Of those passing, 80% match first group (1920 courses)
```

**Without Short-Circuiting:**
```
Every course evaluates all 5 rules regardless of outcomes
Total evaluations: 4000 courses × 5 rules = 20,000 evaluations
```

**With Short-Circuiting:**
```
Stage 1 - Must Rules:
  1200 courses × 1 evaluation = 1,200 (fail first must rule, stop)
  400 courses × 2 evaluations = 800 (fail second must rule, stop)
  2400 courses × 2 evaluations = 4,800 (pass both must rules)
  Subtotal: 6,800 evaluations

Stage 2 - Groups (for 2400 courses that passed):
  1920 courses × 1 evaluation = 1,920 (match Group 1, stop)
  480 courses × 3 evaluations = 1,440 (check all 3 groups)
  Subtotal: 3,360 evaluations

Total: 6,800 + 3,360 = 10,160 evaluations
Reduction: 49% fewer evaluations
```

**Scenario 2: Highly Selective Query**
```
Query structure:
- 3 must rules
- 5 groups with 2 rules each
- Total: 13 rules

Course distribution:
- 4000 total courses
- 50% fail first must rule (2000 courses)
- 20% fail second must rule (800 courses)
- 15% fail third must rule (600 courses)
- 15% pass all must rules (600 courses)
- Of those passing, 20% match first group (120 courses)
```

**Without Short-Circuiting:**
```
Total evaluations: 4000 courses × 13 rules = 52,000 evaluations
```

**With Short-Circuiting:**
```
Stage 1 - Must Rules:
  2000 courses × 1 evaluation = 2,000
  800 courses × 2 evaluations = 1,600
  600 courses × 3 evaluations = 1,800
  600 courses × 3 evaluations = 1,800 (pass all)
  Subtotal: 7,200 evaluations

Stage 2 - Groups (for 600 courses that passed):
  120 courses × 2 evaluations = 240 (match Group 1)
  480 courses × 10 evaluations = 4,800 (check all 5 groups × 2 rules)
  Subtotal: 5,040 evaluations

Total: 7,200 + 5,040 = 12,240 evaluations
Reduction: 76% fewer evaluations
```

**Scenario 3: Very Permissive Query**
```
Query structure:
- 1 must rule
- 2 groups with 1 rule each
- Total: 3 rules

Course distribution:
- 4000 total courses
- 5% fail must rule (200 courses)
- 95% pass must rule (3800 courses)
- Of those passing, 90% match first group (3420 courses)
```

**Without Short-Circuiting:**
```
Total evaluations: 4000 courses × 3 rules = 12,000 evaluations
```

**With Short-Circuiting:**
```
Stage 1 - Must Rules:
  200 courses × 1 evaluation = 200 (fail, stop)
  3800 courses × 1 evaluation = 3,800 (pass)
  Subtotal: 4,000 evaluations

Stage 2 - Groups (for 3800 courses that passed):
  3420 courses × 1 evaluation = 3,420 (match Group 1, stop)
  380 courses × 2 evaluations = 760 (check both groups)
  Subtotal: 4,180 evaluations

Total: 4,000 + 4,180 = 8,180 evaluations
Reduction: 32% fewer evaluations
```

**Key Insights:**
- More selective must rules → greater savings (early elimination)
- More groups → greater potential for early matches
- Highly selective queries benefit most from short-circuiting
- Even permissive queries see 30%+ improvement
- Real-world gains typically 40-70% fewer evaluations

### Edge Cases

- **Empty Query** - No filtering, all courses included
- **Only Must Rules** - All courses passing must rules included
- **Only Groups** - Skip universal screening, evaluate groups on full database
- **Contradictory Must Rules** - Zero matches (impossible to satisfy)
- **Contradictory Rules in Group** - That group never matches
- **Redundant Groups** - Both valid but redundant (doesn't hurt correctness)
- **Invalid Rule Values** - Rule skipped, evaluation proceeds with remaining rules

### Evaluation Correctness

**Logical Formula:**
```
Course matches IF: (M1 AND M2 AND ... AND Mn) AND (G1 OR G2 OR ... OR Gk)
Where: Gj = (R1 AND R2 AND ... AND Rm)
```

**Properties:**
- **Soundness** - Every result satisfies the query
- **Completeness** - Every satisfying course appears
- **Idempotency** - Same query + same data = same results
- **Commutativity** - Order doesn't matter
- **Associativity** - Grouping doesn't matter

## Design Rationale

### Separation of Concerns

Each component has one well-defined role:

- **Filter Query** - Orchestrates structure
- **Must Rules** - Define baseline requirements
- **Rule Groups** - Define alternative patterns
- **Filter Rules** - Test atomic conditions

Benefits: reasoning clarity, testing simplicity, maintenance safety, code organization.

### Predictability

**No Hidden State** - Stateless evaluation, explicit dependencies
**Transparent Logic** - Visible structure, traceable evaluation
**Deterministic Outcomes** - Boolean algebra properties, reproducible results

### Expressiveness

**Natural Language Mapping** - Mirrors human reasoning patterns
**Avoiding Logical Complexity** - No deep nesting, no operator precedence confusion
**Incremental Refinement** - Easy to add constraints and alternatives

### User-Centered Design

**Mental Model Alignment** - Familiar concepts, visible logic, predictable behavior
**Error Prevention** - Forgiving input, obvious impossible states, safe experimentation
**Transparency** - Explainable outcomes, debugging support

### Performance Considerations

**Short-Circuit Opportunities** - Layered evaluation, early termination
**Simple Optimization** - Straightforward rules, cache-friendly structure
**Scalability** - Linear scaling, bounded complexity

### Extensibility

Clear extension points for:
- New rule types (exclusion, preference)
- New relations (range, fuzzy)
- New field types (computed, temporal calculations)
- Query composition (saved filters, templates)

### Evolution and Maintenance

**Backward Compatibility** - Stable core, graceful degradation
**Clear Boundaries** - Stable interfaces, implementation flexibility
**Documentation** - Shared vocabulary, consistent explanations, progressive learning
