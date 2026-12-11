# Contributing

Changes to the book text go through pull requests. The `main` branch is protected, so please don't push straight to it.

## Workflow

1. **Branch**: make a new branch from `main`, named for the change, for example `git checkout -b add-page-05` or `edit-hazel-page`.
2. **Edit**: change the files in `book/`. Keep the same layout on each page: the printed lines under `## Text`, and the matching sounded-out lines (chunks split with hyphens) under `## Sounded out`. Copy the text exactly as it appears in the book. If a sounded-out line isn't available, write `TODO` and don't guess the chunks.
3. **Open a pull request**: push your branch and open a pull request against `main`. Say which page you changed and why.
4. **Review**: someone checks the pull request against the book, including spelling, punctuation, and chunk breaks. Make any requested fixes on the same branch.
5. **Merge**: once the pull request is approved, it's merged into `main`.
