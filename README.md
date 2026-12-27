# kl_lib

Reusable code for generic applications (submodule of kl_main).

Code goes here when more than one application can use it. Code that is specific
to one application stays in the repo of that application.

## Layout

One directory per part. Each part is self-contained:

    <part>/
      README.md   what the part does and how to use it
      src/        source
      test/       tests
      doc/        documentation, where needed

Generated output goes into a `build/` directory, which git ignores.

## Rules

- A part does not depend on an application.
- A part has tests that run without an application.
- The styles are in `kl_code/styles/` of kl_main.

## Parts

None yet. Add one line per part here.
