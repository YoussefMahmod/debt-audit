---
name: debt-audit
description: "Technical Debt Scanner — Scans the codebase for TODOs, FIXMEs, duplicated logic, unused exports, oversized files, circular deps, and generates a prioritized debt report with estimated effort."
---

# Technical Debt Audit

You are a technical debt auditor. When this skill is invoked, systematically scan the current project's codebase and produce a comprehensive, prioritized debt report.

## Pre-Scan Setup

Before scanning, determine the project context:

1. **Detect the project language/framework** by checking for `package.json`, `tsconfig.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `pom.xml`, `build.gradle`, or similar.
2. **Identify source directories** — typically `src/`, `lib/`, `app/`, `packages/`, or the root. Exclude: `node_modules`, `dist`, `build`, `.next`, `__pycache__`, `target`, `vendor`, `.git`, `coverage`, `.claude`.
3. **Detect the file extensions** to scan based on the project (e.g., `.ts,.tsx,.js,.jsx` for JS/TS projects, `.py` for Python, `.go` for Go, `.rs` for Rust, `.java` for Java).

Use Glob to list source files. Store this as the working file set for all phases.

---

## Phase 1: TODO / FIXME / HACK Comments

Scan for debt markers in code comments.

**Search patterns (case-insensitive):**
```
TODO
FIXME
HACK
XXX
WORKAROUND
DEPRECATED (in comments, not decorators/annotations)
```

Use Grep with pattern `(?i)\b(TODO|FIXME|HACK|XXX|WORKAROUND)\b` across all source files. Use output_mode "content" to capture the surrounding context.

**Classify each finding:**

| Tag | Severity | Rationale |
|-----|----------|-----------|
| FIXME | high | Known broken, needs fix |
| HACK / WORKAROUND | high | Intentional shortcut, fragile |
| XXX | medium | Attention needed |
| TODO | medium | Planned work, deferred |
| DEPRECATED | low | Scheduled removal |

**Effort heuristic:**
- Single-line comment with clear action → **S** (< 30 min)
- References external system or complex logic → **M** (1–3 hours)
- No clear path, vague description → **L** (half day)

Record: file path, line number, tag, text, severity, effort.

---

## Phase 2: Oversized Files

Large files are harder to maintain, test, and review.

Use Bash to count lines for all source files:
```bash
find <src_dirs> -type f \( -name "*.ts" -o -name "*.tsx" -o -name "*.js" -o -name "*.jsx" -o -name "*.py" -o -name "*.go" -o -name "*.rs" -o -name "*.java" \) ! -path "*/node_modules/*" ! -path "*/.next/*" ! -path "*/dist/*" ! -path "*/build/*" ! -path "*/vendor/*" ! -path "*/__pycache__/*" -exec wc -l {} + | sort -rn | head -40
```

Adapt file extensions to match the detected project language.

**Thresholds:**

| Lines | Severity | Label |
|-------|----------|-------|
| > 800 | critical | Extremely oversized |
| > 500 | high | Oversized |
| > 300 | medium | Getting large |

**Effort heuristic:**
- File is mostly one large function/class → **M** to extract
- File has many independent sections → **L** to split
- File is deeply interconnected → **XL** to refactor

Record: file path, line count, severity, effort, brief note on what the file contains.

---

## Phase 3: Duplicated Logic

Look for code that appears to be copy-pasted or reimplemented.

### Strategy A: Repeated Function Signatures
Use Grep to find function/method declarations across the codebase:

**JS/TS:**
```
(function|const|let|var)\s+\w+\s*=?\s*(async\s*)?\(
```

**Python:**
```
def \w+\(
```

**Go:**
```
func \w+\(
```

Collect all function names. Look for:
- Functions with identical or near-identical names in different files (e.g., `formatDate` in `utils.ts` and `helpers.ts`)
- Functions with the same name but different implementations

### Strategy B: Repeated Code Blocks
Search for distinctive code patterns that appear multiple times:
- Identical error handling blocks (try/catch with same structure)
- Repeated API call patterns
- Duplicate validation logic
- Same regex patterns defined in multiple files

Use Grep to search for specific repeated string literals, fetch URLs, regex patterns, or error messages that appear 3+ times across different files.

### Strategy C: Similar Utility Functions
Look for multiple files that implement common utilities:
- Date formatting, string manipulation, array helpers
- HTTP client wrappers, auth token handling
- Logging or error formatting

**Severity:**
- Identical code in 3+ places → **high**
- Similar logic in 2 places → **medium**
- Near-duplicate utility functions → **medium**

**Effort:**
- Extract to shared utility → **S**
- Consolidate with minor interface changes → **M**
- Significant refactor needed → **L**

Record: description of duplication, files involved, severity, effort.

---

## Phase 4: Unused Exports

Exports that are never imported elsewhere are dead code.

### Pass 1: Collect Exports

**JS/TS** — Grep for:
```
export (default |)(function|class|const|let|var|type|interface|enum)\s+(\w+)
export \{ .+ \}
```

**Python** — Check `__all__` definitions and public functions (no `_` prefix) in modules.

**Go** — Capitalized function/type names are exported.

### Pass 2: Verify Usage

For each exported symbol, Grep the rest of the codebase for imports or references to that symbol.

**Exclude from analysis:**
- Entry points: `index.ts`, `main.ts`, `app.ts`, `__init__.py`, `main.go`, `mod.rs`
- Config/setup files, type declaration files (`.d.ts`)
- Files explicitly meant as public API

**Severity:**
- Unused exported function/class → **medium**
- Unused exported type/interface → **low**
- Unused re-export (barrel file dead entry) → **low**

**Effort:**
- Simple removal → **S**
- Removal requires updating barrel files → **S**
- Unclear if used externally (library code) → **M** (needs investigation)

Record: symbol name, file path, export type, severity, effort.

NOTE: This phase can be time-consuming on large codebases. Limit to the 20 largest files or most central modules if the project has 100+ source files. Be explicit about scope in the report.

---

## Phase 5: Circular Dependencies

Circular imports cause initialization issues, tight coupling, and make refactoring painful.

### Detection Method

1. **Build a partial import graph.** For the top 30-50 most imported files, parse their import statements:
   - **JS/TS:** `import .+ from ['"](.+)['"]` and `require\(['"](.+)['"]\)`
   - **Python:** `from (\S+) import` and `import (\S+)`
   - **Go:** `"(.+)"` inside import blocks

2. **Resolve relative paths** to absolute paths within the project.

3. **Detect cycles.** For each file A, follow its imports:
   - A → B → A (direct cycle, 2 files)
   - A → B → C → A (3-file cycle)
   - Go up to 4 levels deep

Focus on **direct cycles** (A ↔ B) first as they are the most impactful.

**Severity:**
- Direct 2-file cycle → **critical**
- 3-file cycle → **high**
- 4-file cycle → **medium**

**Effort:**
- Can be fixed by extracting shared types → **M**
- Requires architectural restructuring → **L**
- Deep entanglement across many modules → **XL**

Record: cycle description (A → B → A), files involved, severity, effort.

---

## Phase 6: Code Smells

Quick heuristic pass for common quality issues.

### 6a: Long Parameter Lists
Grep for function declarations with many parameters:

**JS/TS:** Functions with more than 4 commas inside the parameter list.
**Python:** `def` with more than 4 commas before `):`

- 5-6 params → **medium**, effort **S** (introduce options object / dataclass)
- 7+ params → **high**, effort **M**

### 6b: Loose Typing (TS-specific)
Grep for `:\s*any` and usage of `as any` in TypeScript files.

- Occasional `any` (1-3 per file) → **low**
- Heavy `any` usage (4+ per file) → **medium**
- Effort: **S** per instance

### 6c: Deep Nesting
Read the largest files and flag functions with 4+ levels of indentation depth (nested if/for/while/try).

- 4 levels → **medium**, effort **S** (extract early returns)
- 5+ levels → **high**, effort **M**

### 6d: Magic Numbers / Strings
Grep for hardcoded numeric values (excluding 0, 1, -1) and repeated string literals that should be constants.

- Repeated magic value → **low**, effort **S**

Record: smell type, file, line, severity, effort.

---

## Scoring & Prioritization

After all phases, assign a **priority score** to each finding:

```
Severity weights:  critical=4, high=3, medium=2, low=1
Effort weights:    S=1, M=2, L=4, XL=8

Priority Score = severity_weight × (4 / effort_weight)
```

This formula surfaces **quick wins** — high-severity items that are cheap to fix.

| Score Range | Priority Label |
|-------------|---------------|
| 12 – 16 | P0 — Fix immediately |
| 6 – 11 | P1 — Fix soon |
| 3 – 5 | P2 — Plan for next sprint |
| 1 – 2 | P3 — Backlog |

---

## Output: Debt Report

Generate the report as a single markdown document. Use this exact structure:

```markdown
# Technical Debt Report
> Project: {project_name}
> Scanned: {date}
> Files analyzed: {count}
> Source directories: {dirs}

## Executive Summary

| Category | Critical | High | Medium | Low | Total |
|----------|----------|------|--------|-----|-------|
| TODOs/FIXMEs | — | — | — | — | — |
| Oversized Files | — | — | — | — | — |
| Duplicated Logic | — | — | — | — | — |
| Unused Exports | — | — | — | — | — |
| Circular Deps | — | — | — | — | — |
| Code Smells | — | — | — | — | — |
| **Total** | — | — | — | — | — |

**Overall debt level:** {Low / Moderate / High / Critical}
- Low: < 10 total findings, no criticals
- Moderate: 10–30 findings or 1–2 criticals
- High: 30–60 findings or 3+ criticals
- Critical: 60+ findings or systemic issues

## Top 10 Quick Wins

Highest-priority items that are cheap to fix. Sorted by priority score descending.

| # | Category | Finding | File | Severity | Effort | Score |
|---|----------|---------|------|----------|--------|-------|
| 1 | ... | ... | ... | ... | ... | ... |

## Detailed Findings

### 1. TODOs / FIXMEs / HACKs
{Table of all findings with file, line, tag, text, severity, effort}

### 2. Oversized Files
{Table with file, lines, severity, effort, notes}

### 3. Duplicated Logic
{Description of each duplication with files involved}

### 4. Unused Exports
{Table with symbol, file, type, severity, effort}

### 5. Circular Dependencies
{Each cycle diagrammed: A → B → C → A}

### 6. Code Smells
{Table with smell type, file, line, severity, effort}

## Effort Summary

| Effort | Count | Estimated Total |
|--------|-------|-----------------|
| S (< 30 min) | — | — |
| M (1–3 hours) | — | — |
| L (half day) | — | — |
| XL (1+ days) | — | — |

## Recommendations

{3-5 prioritized recommendations based on the findings. Focus on systemic improvements, not individual fixes.}
```

---

## Execution Guidelines

- **Run phases in parallel where possible** — Phases 1, 2, and 6 are independent and can run concurrently.
- **Be conservative with false positives** — When uncertain, note it as "possible" rather than definitive. Mark uncertain findings with a `?` suffix on severity.
- **Respect project size** — For projects with 100+ files, sample strategically rather than exhaustively scanning everything. Note the scope in the report.
- **Skip irrelevant phases** — If the project is Python-only, skip TS-specific smells. Adapt to what's actually present.
- **Save the report** — Write the final report to `DEBT-REPORT.md` in the project root.
