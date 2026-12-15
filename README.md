# workbench-spec

Public specifications for a local-first knowledge workbench.

This repository is being published in stages. The current commit is a **skeleton**: the top-level design and sanitized rules will be added after review.

## Scope

- source intake, indexing and retrieval contracts;
- workbench shell and module adapter contracts;
- library-level data boundaries and versioning rules;
- public/private profile interfaces and templates.

Not included:

- private records, personal data or user profiles;
- source files, page images or excerpts;
- project-specific domains, vendor data or internal paths.

## Layout

```text
docs/                 top-level design (pending sanitized release)
specs/
  source/             source lifecycle and indexing specs
  workbench/          workbench shell and adapter specs
  library/            library-level rules
schemas/
  source/             generic source schemas
  workbench/          workbench/adapter schemas
templates/
  domain-profile/     profile template
  source-candidate/   source candidate template
  module-adapter/     module adapter template
changes/              public change requests
profiles/example/     example profile placeholder
```

Empty directories are tracked with `.gitkeep`.

## Status

- repository skeleton: ready;
- top-level design: later, after sanitization;
- source/workbench/library specs: later, in sanitized batches.

## Appearing in the first public commit

Only this README and the folder structure. This keeps the initial repository clean and makes the public presentation reviewable before any internal material is added.
