# Filter files to search

`filter_files()` keeps files matching `extension` and `path_pattern`,
and not exceeding `max_file_size`. Finally, the `exclude` functions are
applied to the remaining files, discarding common non-text or irrelevant
files by default. It is the second step of the
[`seek()`](https://smartiing.github.io/seekr/reference/seek.md)
pipeline, applied after
[`list_files()`](https://smartiing.github.io/seekr/reference/list_files.md)
and before
[`match_files()`](https://smartiing.github.io/seekr/reference/match_files.md).

Exclusion filters are applied in this order:

1.  `extension`: keeps only files whose extension is in the provided
    list.

2.  `path_pattern`: keeps files whose normalized path matches the
    pattern.

3.  `max_file_size`: excludes files larger than the given size.

4.  [`exclude_functions`](https://smartiing.github.io/seekr/reference/exclude_functions.md):
    applies each named function to the remaining files.

Files are only passed to each subsequent filter if they have not already
been excluded by a previous one.

Details about excluded files are stored on the result and can be
retrieved with
[`exclusions()`](https://smartiing.github.io/seekr/reference/exclusions.md).

## Usage

``` r
filter_files(
  path,
  ...,
  extension = NULL,
  path_pattern = NULL,
  max_file_size = Inf,
  exclude = seekr::exclude_functions,
  .progress = seekr_option("seekr.progress")
)
```

## Arguments

- path:

  A character vector of file paths to filter.

- ...:

  These dots are for future extensions and must be empty.

- extension:

  Optional character vector of file extensions to keep. Either:

  - `NULL` (default): no filtering by extension; all extensions are
    kept.

  - A character vector of extensions to keep (e.g.
    `c("R", ".Rmd", "qmd")`).

  Extensions are normalized before matching: leading dots are stripped,
  matching is case-insensitive, and duplicates are ignored. Only the
  last component of compound extensions is used (e.g. `"tar.gz"` uses
  `"gz"`), with a warning.

- path_pattern:

  Optional pattern applied to filter normalized file paths (see
  [`as_seekr_path()`](https://smartiing.github.io/seekr/reference/as_seekr_path.md)).
  Either:

  - `NULL` (default): no filtering by path.

  - A string, interpreted as a regular expression via
    [`stringr::regex()`](https://stringr.tidyverse.org/reference/modifiers.html).

  - A `stringr_pattern` object such as
    [`stringr::regex()`](https://stringr.tidyverse.org/reference/modifiers.html)
    or
    [`stringr::fixed()`](https://stringr.tidyverse.org/reference/modifiers.html).

- max_file_size:

  Maximum file size in bytes. Files larger than this value are excluded.
  Default is `Inf`, meaning no files are excluded by size. Zero and
  negative values are treated as `Inf`.

- exclude:

  Named list of functions used to exclude unwanted files during
  filtering. Either:

  - `NULL`, to disable additional exclude functions.

  - A named list of functions, each taking a character vector of
    normalized file paths and returning a logical vector of the same
    length, where `TRUE` means the file should be excluded.

  Defaults to
  [exclude_functions](https://smartiing.github.io/seekr/reference/exclude_functions.md),
  which excludes common non-text or irrelevant files.

- .progress:

  Whether to display progress messages. Default is `TRUE` in interactive
  sessions and `FALSE` otherwise (see
  [`rlang::is_interactive()`](https://rlang.r-lib.org/reference/is_interactive.html)).
  Can be set globally with `options(seekr.progress = FALSE)`.

## Value

A character vector of normalized absolute paths that passed all filters.
Paths use the same representation as
[`as_seekr_path()`](https://smartiing.github.io/seekr/reference/as_seekr_path.md).

An attribute `"exclusions"` is always attached to the result, containing
a data frame with one row per input file and one column per exclusion
function, detailing which files were excluded and why. Retrieve it with
[`exclusions()`](https://smartiing.github.io/seekr/reference/exclusions.md).

## See also

- [`list_files()`](https://smartiing.github.io/seekr/reference/list_files.md)
  to produce the input paths.

- [`match_files()`](https://smartiing.github.io/seekr/reference/match_files.md)
  to search the filtered files for a pattern.

- [`exclusions()`](https://smartiing.github.io/seekr/reference/exclusions.md)
  to inspect which files were removed and why.

- [`seek()`](https://smartiing.github.io/seekr/reference/seek.md) to run
  the full pipeline.

## Examples
