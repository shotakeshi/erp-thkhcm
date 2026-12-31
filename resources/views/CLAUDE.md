# Blade and Frontend Rules

Loaded when working under `resources/views`. Project-wide rules stay in the root `CLAUDE.md`.

## Frontend Rules

- Use the existing Blade + Bootstrap + jQuery patterns. Bootstrap assets are loaded from `public/`; Tailwind packages are present, but current page patterns are Bootstrap. Do not introduce Tailwind UI patterns unless explicitly requested and compatible with the affected feature.
- Before UI changes, read `skills/UI.md` when available and inspect the closest existing pages. Treat current views as authoritative if the guide has stale examples; if it is missing, follow the affected views and loaded theme assets and report the limitation.
- Reuse `resources/views/components`, feature partials, existing CSS/JS utilities, translations, and theme assets before adding new ones. Keep the existing Bootstrap version, utility, and data-attribute conventions within a feature.
- Use `@push('css')` and `@push('scripts')` for page-specific assets. Escape Blade output with `{{ }}` by default; include CSRF tokens for state-changing forms and use `@method(...)` for non-POST verbs.
- Keep filters in query strings and retain them across pagination with `withQueryString()`.
- Keep new JavaScript feature-scoped. Form Requests, Controllers, and Services are the source of truth for validation and business rules. JavaScript handles temporary UI state; retain only minimal guards needed to prevent runtime errors or protect current UI state. Do not duplicate backend validation in JavaScript.
- Prefer accessible labels, semantic controls, keyboard-operable interactions, and clear validation/empty states.

## Blade

- Use 4 spaces for indentation, including `<script>` blocks inside Blade. No tabs, no trailing whitespace; `git diff --check` must be clean. Blade files end with exactly one newline.
- When a tag has 3 or more attributes, or the line exceeds about 120 characters, put each attribute on its own line with `>` or `/>` on its own line. Short tags with 1–2 short attributes stay on one line.
- Indent attributes 4 spaces from the opening tag. Do not align them to the tag name or indent them 8–12 spaces.
- Self-closing components use a space before `/>`, for example `<x-pagination :paginator="$items" />`.
- Attribute order: `id`/`name`/`type` → `class` → `data-*` → `aria-*`/`title` → everything else. Use `@class([...])` for conditional classes.
- Decorative icons always have `aria-hidden="true"`.
- View file order: `@push('title')` → `@extends` → blank line → `@section('content')` … `@endsection` → `@push('css')` → `@push('scripts')`. `@push('scripts')` goes last, with one block per stack per file.
- Separate sibling blocks (cards, rows, sections) with exactly one blank line. No blank line directly after an opening tag or before a closing tag.
- The `@php` block at the top of a view declares only variables that the view uses. Remove unused intermediate variables.
- Prefer the existing `x-form.*` components (`input`, `select`, `textarea`, `datepicker`, `label`, `error`, `delete-button`, `confirm-button`) and `x-form-actions` over raw form markup, including in filter forms. Use raw markup only when a component cannot express the need (for example per-`<option>` `data-*` attributes, or switches/checkboxes, since `x-form.checkbox` and `x-form.radio` are empty), and do not reimplement a component inline.
- `x-form.select` and `x-form.datepicker` default `id` to `name` and prefill from `old($name, ...)`. When two forms on one page share a field name (for example a filter and a create form), pass a prefixed `id` (`filter-*`) to the filter field so ids, `<label for>`, and jQuery selectors stay unique. `old()` is still keyed by `name`, so a failed POST on that page can prefill the GET filter field too.
- Do not nest wrappers that add nothing, such as a `row` > `col-12` around a single element.
- Pages with the same role (index, trash, show, form) across modules share the same structure, classes, and icons. When you change one, check its equivalents and sync them, or state why they differ.
- Do not add a CSS class without a definition. Check with `rg` in `public/css` and `public/js`. Do not add `id`s that exist only for theme demo code. Prefer existing utility classes over inline `style`.
- Pass server data to JavaScript with `<script type="application/json" data-...>@json(...)</script>`. Do not interpolate Blade values directly into JS strings.
- Inline page scripts use `$(function () { ... });`, 4-space indent, single quotes, and trailing commas in multi-line object and array literals.
- Do not initialize the same plugin twice or load the same JS file twice.
- Translations: add new keys to every locale in use (`en`, `ja`, `vi`). Before removing a key, search all usages with `rg`; if none remain, remove it from every locale.
- Blade verification: run `php artisan view:cache` to confirm the views compile, then `php artisan view:clear`.
