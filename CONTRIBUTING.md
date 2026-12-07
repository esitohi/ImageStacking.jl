# Contributing to ImageStacking.jl

Thanks for taking interest in this package!

## License

By contributing commits to this repository, you agree for your changes to be released under the GNU General Public License, version 3 or later.
Do not include code that originates from software with a license incompatible with this license, or code that is not known to have been published under a particular license.
For guidelines on the compatibility of different license with the GPL, read the [FSF's documentation on the subject](https://www.gnu.org/licenses/license-list.en.html).

## Scope

ImageStacking.jl is a library intended specifically for quickly stacking images that have already been calibrated and registered.
It does _not_ add any features intended for other steps of astronomical image preprocessing.
This includes, but is not limited to:
  * Image calibration
  * Plate solving
  * Image registration: determining transforms to apply to images or applying them
  * Drizzling
  * Analysis of frames
  * Management of image sequences
  * Any post-processing operations applied to a stacked image
  * Any graphical features

There may be a package under the esitohi project, or somewhere else in the Julia ecosystem, that covers these tasks.
Please consider contributing to one of those packages instead.

## Commit messages

This repo now uses [Conventional Commits][conventional-commits] in an effort to make changes easier to parse.

Commit messages may be of any of the following types:
  * `ci` for changes to continuous integration files
  * `deps` for changes to dependencies
  * `docs` for documentation changes
  * `fix` for bug fixes
  * `feat` for added features
  * `perf` for performance enhancements
  * `refactor` for refactoring and other code changes that neither fix a bug nor add a feature
  * `style` for changes to code formatting
  * `test` for changes to tests

A scope is optional, but may be included for greater precision.

Any breaking changes should add `!` before the colon.
After the colon and one space, include a brief commit message.
Here's an example of a commit message that follows this format:
```
docs(deps): raised compat bound for Documenter.jl dependency
```

[conventional-commits]: https://www.conventionalcommits.org/en/v1.0.0/
