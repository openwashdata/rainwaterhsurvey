# Rainwater Harvesting and Groundwater Recharge Household Survey - 2025

[![DOI](https://zenodo.org/badge/1212554622.svg)](https://doi.org/10.5281/zenodo.19610496)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19610496.svg)](https://zenodo.org/doi/10.5281/zenodo.19610496)
[![R-CMD-check](https://github.com/openwashdata/rainwaterhsurvey/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/openwashdata/rainwaterhsurvey/actions/workflows/R-CMD-check.yaml)

This dataset contains household-level survey data collected in 2025
under the BASEflow monitoring and data systems using the mWater digital
data collection platform. The survey was conducted across selected
communities to assess household water access conditions, perceptions of
groundwater systems, and adoption of rainwater harvesting (RWH)
practices.

The dataset captures both objective household characteristics (such as
location and primary water source) and subjective perceptions and
beliefs regarding groundwater recharge, water scarcity, and the
effectiveness of rainwater harvesting. It also includes behavioural
information on whether households practice rainwater harvesting and the
barriers preventing adoption.

The data is structured at the household level and is suitable for both
quantitative analysis and policy-relevant interpretation.

Key Themes

- Captured Household water sources and dependency patterns

- Seasonal water scarcity experiences

- Community perceptions of groundwater systems

- Misconceptions and knowledge gaps about groundwater recharge

- Adoption and non-adoption of rainwater harvesting practices

- Barriers to rainwater harvesting implementation

- Perceived solutions and support needs for groundwater recharge

**Potential Use Cases**

1.  Water Resource Planning and Policy

2.  Behaviour Change and Community Education

3.  NGO and Development Programming

4.  Climate Change Adaptation Research

5.  Integration with Hydrogeological Data Systems

## Installation

You can install the development version of rainwaterhsurvey from
[GitHub](https://github.com/) with:

``` r

# install.packages("devtools")
devtools::install_github("openwashdata/rainwaterhsurvey")
```

``` r

## Run the following code in console if you don't have the packages
## install.packages(c("dplyr", "knitr", "readr", "stringr", "gt", "kableExtra"))
library(dplyr)
library(knitr)
library(readr)
library(stringr)
library(gt)
library(kableExtra)
```

Alternatively, you can download the individual datasets as a CSV or XLSX
file from the table below.

1.  Click Download CSV. A window opens that displays the CSV in your
    browser.
2.  Right-click anywhere inside the window and select “Save Page As…”.
3.  Save the file in a folder of your choice.

| dataset | CSV | XLSX |
|:---|:---|:---|
| rainwaterhsurvey | [Download CSV](https://github.com/openwashdata/rainwaterhsurvey/raw/main/inst/extdata/rainwaterhsurvey.csv) | [Download XLSX](https://github.com/openwashdata/rainwaterhsurvey/raw/main/inst/extdata/rainwaterhsurvey.xlsx) |

## Data

The package provides access to household-level survey data collected in
2025 under the BASEflow monitoring and data systems using the mWater
digital data collection platform. The survey was conducted across
selected communities to assess household water access conditions,
perceptions of groundwater systems, and adoption of rainwater harvesting
(RWH) practices.

``` r

library(rainwaterhsurvey)
```

### metadata

The dataset `rainwaterhsurvey` has 479 observations and 18 variables

``` r

rainwaterhsurvey |> 
  head(3) |> 
  gt::gt() |>
  gt::as_raw_html()
```

| district | community | primary_water_source | water_scarcity | scarcity_months | perceived_water_source | belief_underground_rivers | belief_groundwater_exhausted | belief_groundwater_replenished | belief_recharge_detectable | rwh_practice | rwh_barrier | rwh_use | belief_rwh_recharge | belief_rwh_expensive | belief_rwh_unreliable | recharge_solutions | rwh_support_needed |
|:---|:---|:---|:---|:---|:---|:--:|:--:|:--:|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| Chikwawa | Wilson | borehole | Yes | October, November, December | Underground Storage | TRUE | FALSE | TRUE | Yes | No | Cannot afford storage materials | NA | TRUE | FALSE | FALSE | Planting more trees and practicing good farming technology. | Training and demonstrations, Community by-laws or encouragement, Subsidies or financial assistance |
| Chikwawa | Wilson | borehole | Yes | October, November | Underground Storage | TRUE | FALSE | TRUE | Yes | No | Lack of knowledge or training | NA | TRUE | TRUE | FALSE | By planting more trees and woodlots | Training and demonstrations, Community by-laws or encouragement |
| Chikwawa | Wilson | borehole | Yes | October, November, December | Underground Storage | TRUE | FALSE | TRUE | Yes | No | Lack of knowledge or training | NA | TRUE | TRUE | FALSE | By planting more trees and practicing good farming technology | Training and demonstrations, Community by-laws or encouragement, Subsidies or financial assistance |

For an overview of the variable names, see the following table.

| variable_name | variable_type | description |
|:--------------|:--------------|:------------|
| NA            | NA            | NA          |
| :————-        | :————-        | :———–       |

## Example

``` r

library(rainwaterhsurvey)

# 1. Knowledge–Practice Gap
# This single visualization shows whether Knowledge translates into action or
# There is a behavioural adoption gap

# Load required libraries
library(dplyr)
library(ggplot2)

# ---- Clean and standardize variables ----
data_clean <- rainwaterhsurvey %>%
  mutate(
    belief_groundwater_replenished = as.logical(belief_groundwater_replenished),
    rwh_practice_binary = ifelse(tolower(rwh_practice) == "yes", TRUE,
                                 ifelse(tolower(rwh_practice) == "no", FALSE, NA))
  )

# ---- Remove NA values separately for each indicator ----
belief_valid <- data_clean %>%
  filter(!is.na(belief_groundwater_replenished))

practice_valid <- data_clean %>%
  filter(!is.na(rwh_practice_binary))

# ---- Calculate percentages (excluding NAs) ----
belief_percent <- mean(belief_valid$belief_groundwater_replenished) * 100
practice_percent <- mean(practice_valid$rwh_practice_binary) * 100

summary_df <- data.frame(
  indicator = c("Belief groundwater replenishable",
                "Practices rainwater harvesting"),
  percentage = c(belief_percent, practice_percent)
)

# ---- Create side-by-side bar chart ----
ggplot(summary_df, aes(x = indicator, y = percentage)) +
  geom_bar(stat = "identity", width = 0.6) +
  geom_text(aes(label = paste0(round(percentage, 1), "%")),
            vjust = -0.5,
            size = 5) +
  ylim(0, 100) +
  labs(
    title = "Knowledge–Practice Gap",
    subtitle = "Belief in groundwater replenishment vs RWH adoption",
    x = "",
    y = "Percentage of Households"
  ) +
  theme_minimal(base_size = 14)
```

![](reference/figures/README-unnamed-chunk-7-1.png)

## License

Data are available as
[CC-BY](https://github.com/openwashdata/rainwaterhsurvey/blob/main/LICENSE.md).

## Citation

Published by openwashdata, <https://openwashdata.org>.

The schema.org metadata of the package, in machine readable form, are at
[metadata.jsonld](https://openwashdata.github.io/rainwaterhsurvey/metadata.jsonld).

Please cite this package using:

``` r

citation("rainwaterhsurvey")
#> To cite package 'rainwaterhsurvey' in publications use:
#> 
#>   Mhango E (2026). "rainwaterhsurvey: Rainwater Harvesting and
#>   Groundwater Recharge Survey, Malawi 2025."
#>   doi:10.5281/zenodo.19610496
#>   <https://doi.org/10.5281/zenodo.19610496>.
#>   <https://github.com/openwashdata/rainwaterhsurvey>.
#> 
#> A BibTeX entry for LaTeX users is
#> 
#>   @Misc{mhango:2026,
#>     title = {rainwaterhsurvey: Rainwater Harvesting and Groundwater Recharge Survey, Malawi 2025},
#>     author = {Emmanuel Mhango},
#>     year = {2026},
#>     doi = {10.5281/zenodo.19610496},
#>     url = {https://github.com/openwashdata/rainwaterhsurvey},
#>     abstract = {This dataset contains household-level survey data collected in 2025 under the BASEflow monitoring and data systems using the mWater digital data collection platform. The survey was conducted across selected communities to assess household water access conditions, perceptions of groundwater systems, and adoption of rainwater harvesting (RWH) practices.},
#>     keywords = {open data,washdata,rainwater harvesting,groundwater recharge,household survey,water scarcity,Malawi,baseflow,groundwater,opendatawash,rainwater-harvesting},
#>     version = {1.0.1},
#>   }
```
