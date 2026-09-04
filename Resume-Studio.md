# Resume Studio

Resume Studio turns structured profile data into editable, reviewable resume documents. It supports LaTeX and Typst engines, template selection, source inspection, PDF compilation, and an HTML fallback for environments without a compiler.

## Data flow

```text
ResumeContent + template selection
  -> renderer (LaTeX or Typst)
      -> source inspector
      -> compiler route when available
          -> PDF preview
      -> HTML fallback when compilation is unavailable
```

The renderer is deterministic. It escapes user-controlled text before inserting it into document source.

## Engines

### Typst

The Typst renderer is implemented in `src/lib/pdf/typstRenderer.ts`. It accepts the template ID first and structured resume content second:

```typescript
renderTypstResume(templateId, content, options?)
```

The active Typst source is synchronized from the current resume and template selection. When the Typst engine is selected, Source Inspector displays the generated `.typ` source rather than stale LaTeX content.

### LaTeX

The LaTeX route renders the selected template and sends the escaped `.tex` source to the compile endpoint. The Next.js configuration traces the templates into standalone output so production containers can compile the supported document set.

## Safe editing workflow

1. Select the document kind and template.
2. Edit structured fields rather than source text when possible.
3. Inspect the generated source before compiling.
4. Compile a preview and review the PDF or HTML fallback.
5. Save a document version after reviewing the output.
6. Tailor against a specific job only after confirming the job description and evidence.

## Template concerns

Templates can encode regional conventions and document styles. The renderer should keep content semantics separate from template layout. A template change must preserve:

- Escaping of candidate and job-controlled text.
- Stable heading and contact semantics for ATS extraction.
- Readable output when optional fields are missing.
- Deterministic output for the same content and template.
- A clear error when the selected compiler is unavailable.

## Compilation failures

A missing local `pdflatex` or `typst` binary should produce an actionable status, not a blank preview. Use the HTML fallback to continue editing, then install the required toolchain or use the container image for a full PDF smoke test.

When a compile fails:

1. Read the compiler error in the UI.
2. Inspect the generated source for the first reported line.
3. Check escaping and optional fields before changing the template.
4. Retry with the smallest reproducible document.
5. Do not treat a stale PDF as a successful compile.

## Privacy

Resume, CV, vault, and job text may contain personal information. A remote provider can receive the excerpts needed for a tailoring or generation request. Review provider retention and regional terms before enabling it. Local settings and document records are not encrypted at rest in the current product.