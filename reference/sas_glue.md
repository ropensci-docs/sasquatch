# Interpolate strings with SQL escaping

A SAS analog to
[`glue::glue_sql()`](https://glue.tidyverse.org/reference/glue_sql.html).
Expressions in braces are evaluated as R code and written into the
string as SAS literals, so quotes, dates, and missing values don't need
to be handled by hand.

## Usage

``` r
sas_glue(..., .envir = parent.frame(), .open = "{", .close = "}", .trim = TRUE)
```

## Arguments

- ...:

  strings; SAS code templates. Multiple strings are concatenated. Named
  arguments are available as temporary variables within the template.

- .envir:

  environment; Where to evaluate expressions.

- .open, .close:

  string; Delimiters surrounding expressions. Double the delimiters
  (e.g. `x{{3}}`) to write them literally.

- .trim:

  logical; Whether to trim the template with
  [`glue::trim()`](https://glue.tidyverse.org/reference/trim.html).

## Value

`glue`; SAS code.

## Details

As in
[`glue::glue_sql()`](https://glue.tidyverse.org/reference/glue_sql.html),
if you place a \* at the end of a glue expression the values will be
collapsed with commas, or if there are no values, produce NULL. This is
useful for (e.g.) the [SAS IN
Operator](https://documentation.sas.com/doc/en/lrcon/9.4/p00iah2thp63bmn1lt20esag14lh.htm#p0xgxvo2we2mqrn1kteecpv1opx0).

Character results are automatically quoted. If the glue expression is
not a valid SAS name surrounded by backticks
'`', it is inserted as is. Otherwise, it is inserted as a SAS name literal (`'invalid
name'n`), which require `options
validvarname=any;`or`validmemname=extend;\`

Wrap a value in [`I()`](https://rdrr.io/r/base/AsIs.html) to insert it
as is, without quoting. Only do this with trusted input.

## See also

Other code execution functions:
[`sas_run_file()`](https://docs.ropensci.org/sasquatch/reference/sas_run_file.md),
[`sas_run_selected()`](https://docs.ropensci.org/sasquatch/reference/sas_run_selected.md),
[`sas_run_string()`](https://docs.ropensci.org/sasquatch/reference/sas_run_string.md)

## Examples

``` r
make <- "Audi"
vars <- c("msrp", "horsepower")
data <- "sashelp.cars"

sas_glue("
  PROC MEANS DATA = {`data`};
    WHERE make = {make};
    VAR {`vars`*};
  RUN;
")
#> PROC MEANS DATA = sashelp.cars;
#>   WHERE make = 'Audi';
#>   VAR msrp horsepower;
#> RUN;

sas_glue("WHERE cylinders IN ({cyl*});", cyl = c(4, 6))
#> WHERE cylinders IN (4, 6);
```
