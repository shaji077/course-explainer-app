# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Course Explainer is a small server-rendered Flask app: a course list, course detail pages and a contact form.

## Commands

```bash
# Setup
python -m venv venv
venv\Scripts\activate            # Windows
source venv/bin/activate         # Unix/Mac
pip install -r requirements.txt

# Run the app at http://127.0.0.1:5000 (debug mode)
python src/app.py

# Run all tests
python -m unittest discover -s tests

# Run a single test
python -m unittest tests.test_app.AppTestCase.test_index
```

Run these from the repository root with the venv active. No linter or build step is configured.

## Architecture

- **Imports are relative to `src/`, which is not a package.** `app.py` uses `from views import ...` and `views.py` uses `from models import ...`. This works because `python src/app.py` puts `src/` on the path; `tests/test_app.py` adds it to `sys.path` itself.
- **Routes are registered in `src/app.py` with `add_url_rule()`**, not `@app.route()`. View functions in `src/views.py` stay undecorated. A new page needs a view, an `add_url_rule()` call with an explicit `endpoint` (templates use it in `url_for()`), and usually a nav link in `layout.html`.
- **There is no database.** Courses are `Course` objects in the `courses` list in `src/models.py`.
- **A course's ID is its 1-based position in that list.** `index.html` builds links from `loop.index`, and the `course` view looks up `int(course_id) - 1`. Append new courses to the end: inserting or reordering changes existing URLs.
- **The contact form is validated on the server** in `views.contact()`, which re-renders `contact.html` with an `errors` dict and the submitted values. Valid submissions are only printed to stdout, not stored or emailed.
- **All styles are in `src/static/css/styles.css`**, which defines design tokens as CSS variables in `:root`. Reuse them. The design system is documented in `.claude/skills/ui-designer/references/design-system.md`.

## Known Issues

Remove entries as they are fixed.

- `test_index` fails: it expects "Welcome to the Course Explainer", which the homepage no longer contains.
- `/course/<non-integer>` returns a 500, because the `course` view calls `int()` on an unvalidated string.
- `course.html` has its own `<!DOCTYPE>` and `<head>` before `{% extends %}`, so they are output in addition to the layout's.

## Development Workflow

### Unit tests

Add unit tests with every change, then run the suite and make sure it passes.

### Verify changes with Playwright (MANDATORY)

After implementing any new feature, you MUST:

1. Start the app if it is not already running.
2. Use the Playwright MCP tool to open `http://127.0.0.1:5000`.
3. Navigate to the new feature and interact with it to verify it works.
4. Save a screenshot in `test-output/` with a descriptive filename, e.g. `feature-name-verification-YYYY-MM-DD.png`.

### UI features

`/implement_ui_user_story` runs design, implementation and verification in sequence. Its last phase names a `feature-verifier` agent that does not exist; use `ui-testing-agent`.

## Rules

- The user is a beginner, so explain changes in simple words.
- Ask before adding new packages.
