# Contributing to Futureverse

Thank you for considering contributing to the [Futureverse](https://www.futureverse.org/) ecosystem
of R packages ([`future`](https://future.futureverse.org),
[`future.apply`](https://future.apply.futureverse.org),
[`furrr`](https://furrr.futureverse.org), [`doFuture`](https://dofuture.futureverse.org),
[`parallelly`](https://parallelly.futureverse.org), [`globals`](https://globals.futureverse.org),
and others under the [futureverse](https://github.com/futureverse) GitHub organization).

This file describes org-wide conventions. Individual repositories may add their own
`CONTRIBUTING.md` with package-specific detail (e.g. testing instructions); where one exists,
follow it in addition to this document.

## Branching model

Most Futureverse repositories use the
[Git Flow](https://nvie.com/posts/a-successful-git-branching-model/) branching model (the
[`git flow`](https://github.com/petervanderdoes/gitflow-avh) extension is useful for this):

* `develop` contains the latest contributions and other code that will appear in the next release.
* `master`/`main` contains the code of the latest release — exactly what is currently on CRAN.

Unless a repository's own `CONTRIBUTING.md` says otherwise, target **`develop`** with your pull
request, not `master`/`main`.

## How to contribute

1. Check existing [issues](https://github.com/futureverse) in the relevant repository before
   opening a new one, to avoid duplicates.
2. For non-trivial changes, open an issue first to discuss the approach before investing time in
   a pull request.
3. Fork the repository and create a branch off `develop`.
4. Make your changes, following the existing code style in the package.
5. Add or update tests and documentation (roxygen2 comments, `NEWS.md`) as appropriate.
6. Open a pull request against `develop`. Your PR should pass `R CMD check --as-cran`, which is
   also verified by GitHub Actions.

## Code of Conduct

By participating in this project, you agree to abide by the
[Futureverse Code of Conduct](https://www.futureverse.org/code-of-conduct.html).

## Questions

If you're unsure where to start, open an issue in the specific package repository you're
interested in, or see the [futureverse.org](https://www.futureverse.org/) site for an overview
of the ecosystem.
