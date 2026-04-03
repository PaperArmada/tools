# Tools Agent Instructions

You are building a single-file HTML tool. Follow these conventions for consistency across the collection.

## Structure

Each tool is a **self-contained `.html` file** in the repo root. No build step, no framework dependencies.

## HTML/CSS conventions

- Vanilla HTML5 with `<meta name="viewport" content="width=device-width, initial-scale=1">` for mobile
- Inline `<style>` block
- `box-sizing: border-box` on all elements
- Centered layout with `max-width` (typically 800px-1000px)
- `font-family: system-ui, -apple-system, sans-serif`
- Inputs and textareas: minimum `font-size: 16px` (prevents iOS zoom)
- Prefer clean, minimal design. Light backgrounds, clear labels, visible focus states.
- 2-space indentation

## JavaScript conventions

- Inline `<script>` block, no modules
- Vanilla JS only, no frameworks (no React, Vue, etc.)
- External libraries via CDN (jsdelivr, cdnjs, unpkg) when genuinely needed (e.g., Tesseract.js for OCR, PDF.js for PDFs)
- Real-time processing preferred: update output as the user types/changes input, don't require a submit button unless the operation is expensive
- Use `addEventListener` over inline handlers

## File naming

- Lowercase kebab-case: `csv-to-json.html`, `color-picker.html`
- Name should describe what the tool does

## Testing

- Each tool should work by opening the `.html` file directly in a browser (file:// protocol) as well as served over HTTP
- Test with at least one realistic input before committing
