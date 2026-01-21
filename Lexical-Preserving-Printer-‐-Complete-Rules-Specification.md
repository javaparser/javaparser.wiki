# Executive Summary

This document provides an exhaustive breakdown of the 58 decision rules implemented in Difference.apply(), the core engine responsible for synchronizing an original token/AST stream with a computed diff while preserving formatting, comments, and structural correctness.

The rules are organized into four categories:

Removed (22 rules): Handle deletion of AST nodes and tokens, with extensive logic for safely removing associated comments, managing indentation, collapsing redundant whitespace, and addressing known edge cases caused by AST–token asymmetries.

Kept (21 rules): Ensure correct alignment between original elements and diff elements when content is preserved, accounting for variations in whitespace, comments, generic types, fully qualified names, arrays, and platform-dependent newlines.

Added (13 rules): Govern insertion of new elements, dynamically computing indentation and newline behavior based on context (previous tokens, braces, comments, and unindent directives) to maintain readable and structurally correct code.

Leftover (7 rules): Resolve remaining diff or original elements after main processing, preserving harmless whitespace/comments while failing fast on unexpected structural desynchronization.

Overall, Difference.apply() operates as a stateful reconciliation engine between AST-level intent and token-level reality. Its complexity stems from:

* Asymmetric representations (AST nodes vs. tokens)

* Context-sensitive indentation management

* Comment preservation and association

* Robust handling of edge cases documented in production issues

The result is a highly defensive, precision-driven system designed to apply code transformations without degrading formatting or semantic structure, even in the presence of ambiguous or imperfect diffs.

---

## REMOVED Rules

Rules governing the removal of AST nodes and tokens.

### R1: Remove Associated Comment with Node
When a child node is removed and a comment associated with that node is encountered in the original text, the comment is also removed to maintain coherence. The comment must explicitly reference the removed node via `getCommentedNode()`.

### R2: Preserve Orphan Comments
When a child node is removed but an orphan comment (or a comment associated with a different node) is encountered, the comment is preserved as it does not belong to the removal context.

### R3: Handle Parent Indentation on First Element Removal
When removing the first element of a node, the indentation may be stored in the parent or grandparent node (e.g., annotations on methods). This rule searches and captures that indentation for potential later removal to avoid leaving orphan spaces.

### R4: Enforce Indentation After Partial Removal
When a partial line removal occurs (not a complete line and not in a replacement context), indentation must be re-established for following elements to maintain consistent alignment with the rest of the code.

### R5: Clean Double Whitespace After Removal
After removing an element, if two consecutive spaces become adjacent and no further modifications are planned (last modification or followed by a kept element), one space is removed to avoid unexpected double spacing.

### R6: Remove Following Comment
When a node is removed and it is immediately followed by a comment in the original list, that comment is also removed as it is considered part of the removed node's context (typically an end-of-line comment).

### R7: Remove Indentation for Complete Line
When a complete line is removed (all elements of the line are part of the removal group), the preceding indentation must also be removed to avoid leaving empty spaces at the beginning of the following line.

### R8: Remove Parent Indentation for First Non-Inline Element
Special case where the first element of a node is removed and that element is not on the same line as other elements (non-inline). The indentation stored in the parent node must be removed to avoid incorrect offset after removal.

### R9: Standard Child Node Removal
Standard removal of a child node that requires no special indentation or comment handling. The element is simply removed from the list and indices are updated.

### R10: Remove Comment Found Instead of Expected Child
When a comment is encountered in place of the expected child node for removal, the comment is removed. If conditions permit (complete line), indentation is also removed to maintain visual coherence.

### R11: Remove Matching Token
Standard token removal when the token to be removed corresponds to the original token type. Used for keywords, operators, and punctuation.

### R12: Remove End-of-Line Token
Special handling for end-of-line (EOL) tokens whose type may vary by operating system (\\n, \\r\\n, \\r). Matching is done by category rather than exact type to ensure cross-platform compatibility.

### R13: Remove Whitespace (Not EOL)
Removal of horizontal whitespace (spaces or tabs) that are not line endings.

### R14: Remove Space for Indent/Unindent Directive
When an indentation directive (CsmIndent) or de-indentation directive (CsmUnindent) from the syntax model must be removed, the corresponding spaces or tabs in the original text are removed to reflect the indentation level change.

### R15: Skip Original Whitespace During Removal
When whitespace is to be removed but a space or comment is found in the original, that original element is skipped to continue synchronization. If a newline was to be removed, it is also skipped in the differences.

### R16: Remove Literal
Removal of a literal (string, number, etc.) encountered in the original list, regardless of what was marked for removal in the differences.

### R17: Remove Primitive Type
Removal of a Java primitive type (int, boolean, char, etc.) when the corresponding primitive type is found in the original list. Throws an exception if types don't match to detect inconsistencies.

### R18: Skip Whitespace Not Found
When whitespace or an indentation directive is to be removed but is not found in the original list (may have been already absent), the removal is simply ignored and processing continues without error.

### R19: Skip Unexpected Original Whitespace
When unexpected whitespace is encountered in the original list during a removal, it is skipped to continue synchronization with the differences list. Handles variable spacing in source code.

### R20: Remove Child for Type Change (Issue #3721)
Fallback case to handle type changes in variable declarations (VariableDeclarator). When no other rule applies but a child node must be removed, the removal is performed generically to cover special cases identified in issue #3721.

### R21: Remove Child When Token Expected (Issue #4747)
Handles the special case where changing an annotation name transforms a child node (AST representation of the name) into a token (textual representation). This asymmetry between parsing and generation requires a special rule to remove the original child node when a replacement token is expected.

### POST-REMOVED: Clean Leftover Spaces
After processing all elements of a removal group forming a complete line that is not replaced, this rule cleans residual indentation spaces that might remain. Prevents empty lines with spaces at the beginning in the generated code.

---

## KEPT Rules

Rules governing the preservation and synchronization of unchanged elements.

### K1: Preserve Comments in Original
When a comment is encountered in the original list during a keep operation, it is automatically preserved and processing moves to the next element. Comments are always kept unless explicitly marked for removal.

### K2: Skip Comment in Differences
When a comment appears in the differences list to be kept, it has already been handled elsewhere in the lexical preservation system. Processing skips to the next element without additional action.

### K3: Keep Both When Child Nodes Match
Standard keep case where an identical child node is present in both the differences list and the original list. Both lists are synchronized and advance simultaneously.

### K4: Skip Whitespace Before Kept Child
When a child node must be kept but whitespace or a comment appears before it in the original list, that space is skipped to continue searching for the corresponding node. Handles spacing variations.

### K5: Skip Generic Type Tokens
For types with generic arguments (List&lt;String&gt;), the AST node represents the complete structure while the original list contains individual tokens (&lt;, String, &gt;). This rule calculates and skips all constituent tokens of generic arguments to synchronize the two representations.

### K6: Skip Fully Qualified Name Tokens
For fully qualified names (java.lang.Object), the AST node contains the complete name while the original list contains a token sequence (java, ., lang, ., Object). This rule calculates and skips all these tokens to maintain synchronization.

### K7: Skip Array Type Tokens
For array types (String[]), the AST node represents the complete type with its dimension level while the original list contains the bracket tokens ([, ]). This rule calculates and skips array declaration tokens based on dimension level.

### K8: Keep Simple Identifier
Preservation of a simple identifier that is neither a generic type, qualified name, nor array. The identifier is kept as-is and both lists progress simultaneously.

### K9: Keep Primitive Type
Preservation of a Java primitive type (int, boolean, char, etc.). The primitive type in the differences corresponds directly to its representation in the original list.

### K10: Keep Unexpected Token
Fallback case for unexpected tokens in the original list (e.g., superfluous semicolon). The token is kept in the final text but has no explicit correspondence in the differences, so synchronization continues.

### K11: Keep Matching Tokens
Standard token preservation when the token type matches exactly between the differences list and the original list. Used for keywords, operators, and punctuation.

### K12: Keep Newline Tokens
Preservation of line breaks. Even if the exact token type may vary by operating system (\\n, \\r\\n, \\r), matching is done by category to ensure line structure preservation.

### K13: Skip Space Before Expected Newline
When a newline must be kept but a space or tab appears in the original list, that space is skipped as it will either be replaced by the newline or become unnecessary. Handles spacing variations before line breaks.

### K14: Skip Whitespace in Differences
Whitespace and comments in the differences list are skipped during the keep operation as they are specially handled by the lexical preservation system to maintain original formatting.

### K15: Skip Whitespace in Original
Whitespace and comments in the original list are skipped during the keep operation to avoid desynchronization due to spacing variations. Original formatting will be preserved by other mechanisms.

### K16: Keep Separator After Token (Issue #2351)
Handles the special case where a separator (like a semicolon) appears in the original list while another token must be kept. The separator is preserved in the final text and synchronization continues. This case was identified in issue #2351.

### K17: Skip Differences When Child Found Instead of Token
When a token must be kept but a child node is found in the original list, this asymmetry is resolved by skipping the token in the differences and keeping the child node which represents a richer AST structure.

### K18: Skip Whitespace to Keep
Whitespace marked as kept in the differences is simply skipped as formatting and spaces are managed globally by the lexical preservation system rather than element by element.

### K19: Skip Indent Directive
Indentation directives (CsmIndent) in the differences list are skipped during the keep phase as indentation is calculated and applied contextually by addition and removal rules.

### K20: Skip Unindent Directive
De-indentation directives (CsmUnindent) in the differences list are skipped during the keep phase as the indentation level is managed globally by context rather than locally.

### K21: Unsupported Keep Case
When no previous rule applies, an exception is thrown to signal an unexpected situation requiring the addition of a new rule. This safety mechanism allows detection of uncovered cases during development.

---

## ADDED Rules

Rules governing the insertion of new AST nodes and tokens.

### A1: Add Indentation Directive
When an indentation directive must be added, the current indentation level is increased by adding spaces to the contextual indentation list. A flag records that this indentation was added to avoid double indentation in subsequent rules.

### A2: Add De-indentation Directive
When a de-indentation directive must be added, the current indentation level is decreased by removing spaces from the contextual indentation list. The added indentation flag is reset to reflect the level reduction.

### A3: Add Element After Newline with Indentation
When an element must be added after a line break, the appropriate indentation is first calculated based on context and preceding elements, then inserted before the added element. This ensures the new element aligns correctly with surrounding code.

### A4: Add Element After Opening Brace
When adding an element immediately after an opening brace in a non-replacement context, a new line is created, superfluous spaces in "{ }" are removed, and appropriate indentation is calculated and applied. If no indentation was previously added, an additional indentation block is forced.

### A5: Insert After Comment
When a comment appears at the insertion position and its position in the source code is before the element to be added (according to ranges), the comment and the following line break are skipped to insert the element after the comment, with appropriate indentation adjustment.

### A6: Insert After Comment and Newline
When an element must be added at a position where there is a line break preceded by a comment (end-of-line comment), the line break is skipped to insert the element after with adjusted indentation, preserving the comment-newline-new code structure.

### A7: Insert After Newline Before Child
When adding a child node at a position where there is a line break, and in the absence of special conditions (not after another line break, not at the beginning, not after a space), the line break is skipped to insert the element after with adjusted indentation. Avoids creating empty lines between statements.

### A8: Insert at Current Position in Special Cases
In special cases where a child node must be added after a line break preceded by another line break, at the very beginning of text, or after a space, the element is inserted directly at the current position without skipping the line break. Preserves intentional empty lines and initial structure.

### A9: Standard Element Insertion
Standard insertion case where the element is simply added at the current position in the elements list without special indentation or line break handling. Used for simple insertions in the middle of a line.

### A10: Adjust Indentation After Added Newline
After adding a line break that is not followed by another line break, a closing brace, or a de-indentation directive, the indentation of the following line is adjusted to match the current indentation level. Ensures consistent code alignment.

### A11: Adjust Indentation Before De-indentation
When a line break is added and is immediately followed by a de-indentation directive, the indentation of the following line is adjusted taking into account the upcoming indentation level reduction. Properly handles block closures.

### A12: No Indentation for Empty Line
When a line break is added and is followed by another line break (creating an empty line), no indentation adjustment is performed as empty lines don't need indentation. Preserves intentional empty lines for readability.

### A13: No Indentation Adjustment Before Closing Brace
When a line break is added before a closing brace that is not preceded by a de-indentation directive, no indentation adjustment is performed as indentation before the closing brace is already handled by block closure logic.

---

## LEFTOVER Rules

Rules handling remaining elements after main processing completes.

### L1: Skip Leftover Kept Elements
When all original elements have been processed but an element marked as kept remains in the differences list, that element is simply skipped as it no longer has correspondence in the original list. This can happen during complex removals.

### L2: Process Leftover Indent Directive
When all original elements have been processed but an indentation directive remains in the differences, the context indentation level is increased for subsequent additions. Handles indentation of elements added at end of structure.

### L3: Process Leftover De-indent Directive
When all original elements have been processed but a de-indentation directive remains in the differences, the context indentation level is decreased. Handles block closures at end of structure.

### L4: Add Leftover Elements
When all original elements have been processed but an element remains to be added in the differences, that element is inserted at the end of the list. Allows adding new code at the end of an existing structure.

### L5: Skip Leftover Removed Elements
When all original elements have been processed but an element marked for removal remains in the differences, that element is skipped as there is nothing left to remove. Normal situation at end of processing.

### L6: Preserve Leftover Whitespace and Comments
When all differences have been applied but whitespace or comments remain in the original list, these elements are kept as-is. Preserves formatting and comments at end of structure that have no correspondence in the differences.

### L7: Detect Unsynchronized Elements
When all differences have been applied but a significant element (not space, not comment) remains in the original list without being processed, an exception is thrown. This situation indicates critical desynchronization between calculated differences and the original list, requiring investigation.

# Simplified mental model

Below is a simplified mental model of the algorithm—designed to be remembered, explained, and reasoned about without keeping all 58 rules in your head.

A Simplified Mental Model of Difference.apply()

## 1. What the Algorithm Really Does

At its core, Difference.apply() is a two-stream reconciliation engine:

Stream A: the original lexical stream (tokens + comments + whitespace)

Stream B: the diff stream (Added / Removed / Kept elements, mostly AST-driven)

The algorithm walks both streams left to right, trying to keep them aligned while applying structural changes without breaking formatting.

Think of it as a zipper that tries to keep two slightly mismatched sides closing smoothly.

## 2. The Three Fundamental Questions (in order)

For each diff element, the algorithm always answers these questions:

What kind of change is this?
→ Removed, Kept, or Added

What am I currently facing in the original stream?
→ AST child, token, whitespace, comment, newline

Do these two things represent the same logical code entity?
→ If yes: consume both
→ If no: skip, adapt, or clean up until they align

Everything else is detail.

## 3. Core Strategy per Change Type
🟥 REMOVED — “Erase, but don’t leave scars”

Mental rule:

When removing something, also remove what visually belongs to it.

Key ideas:

Remove associated comments

Remove indentation if a whole line disappears

Collapse double whitespace

Ignore harmless whitespace mismatches

Fall back to “remove anyway” for known AST/token asymmetries

Intuition:
Removing code must not leave:

dangling comments

empty indented lines

broken alignment

🟩 KEPT — “Preserve meaning, tolerate noise”

Mental rule:

If it’s semantically the same, keep it—even if it’s lexically messy.

Key ideas:

Skip whitespace and comments freely

Treat AST nodes as richer than tokens

Accept that:

List<String> ≠ < String >

java.lang.Object ≠ java . lang . Object

Newlines are matched by category, not exact token

Intuition:
Formatting differences are not semantic differences.

🟦 ADDED — “Insert as if a human wrote it”

Mental rule:

New code must look like it belongs.

Key ideas:

Indentation is contextual, not absolute

Newline handling depends on:

braces

comments

upcoming unindents

Avoid:

empty lines by accident

misaligned blocks

Trust block structure more than raw tokens

Intuition:
Additions should feel hand-written, not mechanically pasted.

## 4. Indentation: The Hidden State Machine

Indentation is not applied immediately.
It is accumulated as state and resolved:

On newline insertion

On block open {

On block close }

On full-line removal

Indentation is a side effect of structure, not a first-class element.

## 5. Skipping Is Not a Bug — It’s the Feature

A large part of the algorithm is strategic skipping:

Skip original whitespace → keep alignment

Skip diff whitespace → preserve formatting

Skip separators → tolerate redundancy

Skip tokens when AST node covers more ground

Mental shift:

Skipping means “this difference is irrelevant at this level”, not “this is ignored”.

## 6. Leftovers = Safety Net

When one stream ends before the other:

Whitespace & comments → harmless → keep

Structural elements → dangerous → crash fast

This ensures:

No silent corruption

Bugs surface early during development

## 7. One-Sentence Summary

Difference.apply() walks two imperfect representations of code in lockstep, applying structural intent from the AST while preserving the original text’s formatting, using aggressive skipping, contextual indentation, and defensive fallbacks to ensure the result still looks like human-written code.

## 8. If You Remember Only 5 Rules

Always reconcile diff against original, never blindly apply.

AST structure beats token precision.

Whitespace is flexible; structure is not.

Indentation is contextual and delayed.

Unexpected structural leftovers are fatal.

