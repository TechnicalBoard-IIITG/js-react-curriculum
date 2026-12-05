# Curriculum PDF Build System

A small Python-based publishing pipeline for turning Markdown lesson files into consistently designed PDFs. It was built for a beginner JavaScript + React curriculum, with separate student handouts and instructor answer keys.

The idea is simple: **write the material in Markdown, run the build, and let the scripts handle layout, checks, PDFs, and ZIP packages.** You do not need to manually format each PDF.

All twelve student sheets and their instructor keys are available in `dist/`. Start with the [curriculum index](dist/student/00-curriculum-index.pdf). Download the [student package](dist/student-materials.zip) or the [instructor package](dist/instructor-materials.zip).

## What it produces

Running the full build creates a `dist/` directory similar to this:

```text
dist/
├── student/
│   ├── 00-curriculum-index.pdf
│   ├── 01-js-core.pdf
│   └── 02-arrays-objects.pdf
├── instructor/
│   ├── answer-key-01-js-core.pdf
│   ├── answer-key-02-arrays-objects.pdf
│   └── reference-implementations/
├── student-materials.zip
└── instructor-materials.zip
```

The student ZIP contains the index and twelve handouts. The instructor ZIP contains the twelve answer keys, generated reference implementations, and this README. Share the student ZIP with learners and reserve the instructor ZIP for staff.

## Running the reference implementations

- For a standalone `.mjs` exercise or demo, use `node filename.mjs`. The answer key includes the companion test code when the exported module contains only reusable functions.
- For a browser-only folder with an `index.html`, use an HTTP server from that folder. Sheet 04 folders also include a local `mock-server.mjs` for network exercises.
- For a Vite project, run `npm install` and `npm run dev` from the folder with `package.json`. Run `npm run build` followed by `npm run preview` for a local production check. For a Testing Library reference with a `test` script, run `npm install` and `npm test`.

## Requirements

- Python 3.10 or newer
- Python packages: `reportlab`, `pygments`, `pdfplumber`, and `playwright`
- Node.js 24 and npm for validation of the full set
- `esbuild`, React 19.2.5, React DOM 19.2.5, React Router 7.18.7, Vitest, jsdom, and Testing Library for the examples
- Git for the local repository exercises in Sheet 12
- Fonts used by the PDF theme (Liberation Sans/Serif and DejaVu Sans Mono/Sans)

Install the Python packages:

```bash
python -m pip install reportlab pygments pdfplumber playwright
python -m playwright install chromium
npm install --no-save esbuild react@19.2.5 react-dom@19.2.5 react-router@7.18.7 vitest@5.1.2 jsdom@31.0.1 @testing-library/react@16.3.3 @testing-library/dom@10.4.1 @testing-library/user-event@14.6.1
```

Check that Python and Node are available:

```bash
python --version
node --version
npm --version
```

### Build environment

- Set `CURRICULUM_FONT_ROOT` to a folder containing the `liberation` and `dejavu` font directories. The Linux default is `/usr/share/fonts/truetype`.
- Put `esbuild` on `PATH` or set `CURRICULUM_ESBUILD` to the executable. A local npm installation on x64 Windows provides `node_modules/@esbuild/win32-x64/esbuild.exe`.
- Set `NODE_PATH` to the absolute path to the npm `node_modules` directory so esbuild can resolve dependencies from temporary sample folders.
- Playwright uses its Chromium build by default. Set `CURRICULUM_BROWSER_CHANNEL=msedge` to use an installed Microsoft Edge browser in headless mode.

## Quick start

Open a terminal in the project root—the directory containing `build.py` and `build_all.py`.

### Build one Markdown file or lesson folder

```bash
python build.py content/student/01-js-core out.pdf
```

This reads all `.md` files in the supplied folder, sorts them by filename, combines them, and writes the result to `out.pdf`. You can also pass a single `.md` file as the source:

```bash
python build.py content/_sample/00-front.md out.pdf
```

The output directory is created automatically if it does not exist.

### Build the full set

```bash
python build_all.py
```

This runs the source/code validator first. If validation passes, it rebuilds the output folders, generates the index and available student PDFs, generates available instructor answer keys, extracts instructor code marked for export, and creates the two ZIP packages.

To skip the code validator:

```bash
python build_all.py --no-check
```

Use that only when you deliberately want to bypass validation. It does not fix or validate bad examples for you.

### Run the checks separately

Validate source content and JavaScript examples:

```bash
python validation/check_code.py
```

Check selected PDFs for common layout issues:

```bash
python validation/check_pdfs.py dist/student/*.pdf dist/instructor/*.pdf
```

In PowerShell, if wildcard expansion causes trouble, pass explicit file paths or run the command from a shell that expands the pattern as expected.

## What each script does

### Build entry points

| File | What it does | When to use it |
|---|---|---|
| `build.py` | Builds a PDF from one Markdown file or a folder of Markdown files. | When working on one lesson and you want a quick preview. |
| `build_all.py` | Runs validation, builds the curriculum index and available student/instructor PDFs, exports reference code, and packages the outputs into ZIP files. | For a complete release build. |

### PDF engine (`engine/`)

| File | Responsibility |
|---|---|
| `engine/parser.py` | Reads Markdown source and turns supported Markdown/custom syntax into structured content blocks. It also handles front matter and combines files in filename order. |
| `engine/builder.py` | Coordinates PDF creation: parses source, creates page content, builds the table of contents, and writes the final PDF through ReportLab. |
| `engine/flowables.py` | Implements custom PDF elements and layout for content such as code, callouts, project blocks, and diagrams. |
| `engine/theme.py` | Central design system: fonts, colors, typography, spacing, track accents, code colors, and callout styles. |
| `engine/__init__.py` | Marks `engine` as a Python package. |

### Validation and helper scripts (`validation/`)

| File | Responsibility |
|---|---|
| `validation/check_code.py` | Checks supported JavaScript/JSX syntax, executes JavaScript blocks marked `run`, compares their output with the following `output` block, validates JSON blocks, checks code-line lengths and font glyph coverage, and enforces required sections/project fields for student sheets. |
| `validation/check_pdfs.py` | Inspects generated PDFs for empty/nearly empty pages, text outside expected margins, very small text, and missing/broken glyphs. |
| `validation/emit_reference.py` | Extracts code blocks marked `emit` with a `file="..."` attribute into real files. It removes code after the `// --- self-test ---` marker. The full build uses it to create instructor reference implementations. |
| `validation/fill_outputs.py` | For a JavaScript block marked `run` whose following `output` block contains `TBD`, runs the code with Node and replaces `TBD` with the actual standard output. Review the changed output before publishing. |

## Where the content lives

```text
content/
├── index/
│   └── 00-index/
├── student/
│   ├── 01-js-core/
│   └── 02-arrays-objects/
├── instructor/
│   ├── 01-js-core/
│   └── 02-arrays-objects/
└── _sample/
```

- `content/student/` contains student-facing lesson sources.
- `content/instructor/` contains matching answer keys and instructor material.
- `content/index/` contains the curriculum index source.
- `content/_sample/` is a sample/template source; it is not automatically treated as a normal student sheet by the full build.

When a lesson is stored in a folder, its `.md` files are concatenated in **alphabetical filename order**. Prefix files with numbers (`00-`, `01-`, `02-`) to control the reading order. Keep student assignments and solutions in their respective folders.

`STATUS.md` is the progress checklist for the curriculum. Update it as sheets and answer keys are completed.

## Writing lesson Markdown

The parser supports a practical Markdown subset plus a few curriculum-specific conventions. Examples:

### Headings, lists, tables, and code

```markdown
# Lesson title

## Learning objectives

By the end, you should be able to explain the concept and use it in a small program.

- First objective
- Second objective

| Method | Purpose |
| --- | --- |
| `map()` | Transform each item |
| `filter()` | Keep matching items |

```js file="example.js" run
console.log("Hello, world!");
```

```output
Hello, world!
```
```

The `run` flag tells the validator to execute the JavaScript in Node. If an `output` block follows, its text is compared against the actual standard output. Keep examples deterministic so the expected output stays stable.

### Code block attributes and flags

Fenced code blocks can include attributes such as `file="example.js"` and flags such as:

- `run` — execute supported JavaScript in Node and compare its output with the following `output` block.
- `emit` — export the code to a real file when processing instructor material; requires a `file="..."` attribute.
- `nocheck` — skip the applicable code-validation steps for that block. Use sparingly and deliberately.
- `bad`, `good`, and `throws` — presentation/validation flags used by the curriculum engine for examples with different intent. Check existing source examples before using them.

The validator uses esbuild to check JavaScript and JSX, Node for `run` blocks, headless Chromium for `html page` blocks, and Vitest with jsdom for `vitest` blocks. React page examples use `page react` and a bundle containing `src/main.jsx`. Instructor bundles can supply their own npm scripts and dependencies in `package.json`. The emitter skips blocks marked `noemit`.

### Output blocks

Place an `output` block directly after a JavaScript block marked `run`:

````markdown
```js run
console.log(2 + 2);
```

```output
4
```
````

### Callouts

Use the supported callout types to draw attention to explanations:

````markdown
::: tip
A useful practical tip goes here.
:::

::: warning
A common pitfall goes here.
:::
````

Supported types include `tip`, `warning`, `concept`, `note`, `mistake`, `try`, and `hint`.

### Project blocks

Student project blocks use the `:::: project` container and include the project title, difficulty, and track/category. The validator expects each student sheet to contain five projects with the required fields: objective, problem statement, required features, technical constraints, expected behavior, suggested milestones, edge cases, acceptance criteria, stretch goals, and concepts practiced.

Follow the structure used in the existing student sheets so new content passes the validator and matches the curriculum's design.

### Diagrams, tables, and page breaks

The engine supports custom `diagram` fences for `flow`, `tree`, and `sequence` diagrams. Tables can use a width hint immediately before them, such as `[[widths 1 2 3]]`, to control relative column widths. Insert `---pagebreak---` when a deliberate page break is needed.

Because this is a custom parser—not a full Markdown implementation—check existing examples for the exact syntax before relying on an advanced Markdown feature. Unsupported syntax may render incorrectly or be treated as plain text.

## A typical editing workflow

1. Edit the relevant `.md` file under `content/`.
2. If you added executable JavaScript, run `python validation/check_code.py` and fix any errors.
3. Build just that lesson with `python build.py <source-folder> preview.pdf`.
4. Open the PDF and visually check page breaks, code wrapping, tables, and diagrams.
5. Run `python validation/check_pdfs.py <generated-pdf>`.
6. Once the content is ready, run `python build_all.py` to regenerate the release PDFs and ZIP packages.
7. Inspect the final PDFs and verify that the student and instructor packages contain only the intended files.

## Known limitations and gotchas

- The parser supports a defined Markdown subset and custom syntax; it is not a universal Markdown-to-PDF converter.
- Automated browser checks cover Chromium. They compare scripted outputs and interactions using local fixtures and the Sheet 04 mock server.
- Sheet 08 uses React Router 7.18.7 in declarative mode. The browser harness tests deep-link reloads with an HTML fallback. A deployed site needs its own routing configuration.
- Sheet 11 runs Vitest and React Testing Library in jsdom. Playwright runs the keyboard checks in Chromium.
- esbuild drives the browser validation harness. The Vite reference projects were also compiled for production, with representative production smoke checks for asset subpaths, routes, and fixture requests.
- Sheet 12 Git commands ran in temporary local repositories. The sample GitHub Pages workflow was checked as YAML. Hosted deployment and screen-reader audits are separate learner checks.
- Study times are planning estimates. Mock API responses model selected cases for repeatable practice.
- The PDF checker is a useful automated sanity check, not a substitute for opening the PDFs and reviewing them visually.
- Output from some runtime errors can differ between Node versions, so avoid depending on exact engine-specific error text.

## In short

Write content in `content/`, use the project's supported Markdown conventions, run the validators, preview the PDF, and use `build_all.py` when you're ready to package a release. The scripts take care of repetitive publishing work; you still review the content and final layout before sharing it.
