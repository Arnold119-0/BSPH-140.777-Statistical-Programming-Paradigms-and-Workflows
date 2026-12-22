# GLP-1 Receptor Agonists and Cancer: A PubMed Evidence Map

## Team name

Old BAAAY

## Team members

- Alex Lee
- Yiyi Zhou
- Allison Peng
- Beatrice Okrah
- Ruhe (Arnold) Li

## Explore the evidence map

The [Shiny dashboard](https://alex-lee.shinyapps.io/shiny-app/) filters PubMed records by cancer site, year and journal. Select a record to find the underlying paper. The counts describe research activity and cannot determine whether GLP-1 receptor agonists change cancer risk.

## Run locally

Start R in this project directory. Install the packages once, then launch the dashboard with the bundled publication data.

```r
install.packages(c("shiny", "bslib", "dplyr", "tidyr", "stringr", "plotly", "DT",
                   "htmlwidgets", "jsonlite", "stringi", "tibble"))
shiny::runApp("shiny-app")
```

The [data pipeline](pubmed-pipeline-v2/README.md) describes the PubMed query and processing steps. See the [group report](final-project-writeup.qmd) for methods, individual contributions and limitations.
