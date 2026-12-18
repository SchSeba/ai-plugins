# Draft Review Comments

Use this format in local and PR reviews, including private reports and comments-only output.

1. Start with a heading containing the review engine's severity and a short, actionable title. Name the category on its own line, such as bug, security, performance, test, or documentation.
2. Give the file path and smallest relevant line range. Use the reviewed version's line numbers and label the base side for deleted lines. Quote a small, verbatim `diff` excerpt from the actual reviewed hunk, including enough context to locate the change.
3. Describe a concrete trigger or example, what happens and what should happen, and the consequence. Tie the explanation to evidence from the reviewed revision.
4. Add a visible **How to fix** heading and explain the change to make in prose. Include a small proposed `diff` against the reviewed code when the correction can be expressed locally.

## Example

### [HIGH] Preserve a zero row limit

**Category**: bug

**File**: `export.py`, line 18

```diff
@@ -17,2 +17,2 @@
 def select_rows(rows, limit):
-    return rows[:limit]
+    return rows[:limit or len(rows)]
```

With `rows=["a", "b"]` and `limit=0`, the fallback uses `len(rows)` and exports both rows. A caller asking for zero rows receives the full export.

#### How to fix

Slice with `limit` directly so zero returns an empty list and `None` still returns all rows.

```diff
-    return rows[:limit or len(rows)]
+    return rows[:limit]
```
