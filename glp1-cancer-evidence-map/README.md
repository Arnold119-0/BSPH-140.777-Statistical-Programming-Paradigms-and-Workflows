# GLP-1 Receptor Agonists and Cancer

**[Explore the evidence map](https://alex-lee.shinyapps.io/shiny-app/)** · [Final report](final-project-writeup.pdf) · [Slides](presentation/presentation-slides.pdf) · [Source code](shiny-app/app.R)

The dashboard connects publication trends to the individual PubMed records behind them. Filter by year, cancer type, journal or publication type. Select a point on a chart to inspect the papers behind that count, or use the **Data** tab to search and export the filtered records as a TSV file.

## Reading the results

The team retrieved 2,420 PubMed records and retained 530 publications. Of those, 376 had at least one named cancer site and 154 remained unclassified. The same paper can contribute to several rows below.

| Most frequently mentioned cancer sites | Publications |
| --- | ---: |
| Pancreatic | 110 |
| Thyroid | 101 |
| Breast | 85 |
| Colorectal | 69 |
| Endometrial or uterine | 44 |

The map places papers by the first author's affiliation. A study may have taken place elsewhere. Publication counts describe the literature and do not measure study quality or treatment effects.

## Run locally

Start R in the `glp1-cancer-evidence-map` directory. Install the packages once, then launch the app with the included [article data](shiny-app/data/articles.csv).

```r
install.packages(c(
  "shiny", "bslib", "dplyr", "tidyr", "stringr", "plotly",
  "DT", "htmlwidgets", "jsonlite", "stringi", "tibble"
))

shiny::runApp("shiny-app")
```

The app runs from the bundled data without a PubMed API key. To repeat the search, see the [query](pubmed-pipeline-v2/config/query.txt) and [pipeline instructions](pubmed-pipeline-v2/README.md). A fresh search may return different records as PubMed changes.

## Project materials

| Material | Files |
| --- | --- |
| Methods, verification and team contributions | [Report (PDF)](final-project-writeup.pdf) · [Quarto source](final-project-writeup.qmd) |
| Final presentation | [Slides (PDF)](presentation/presentation-slides.pdf) · [PowerPoint](presentation/presentation-slides.pptx) |
| Initial design | [Proposal](proposal/project-proposal.pdf) · [Early prototype with sample data](mockups/evidence-atlas-preview.png) |
| Dashboard walkthrough | [Journals and authors guide](GLP-1-Journals-and-Authors-demo-guide.pdf) |

## Team and provenance

**Old BAAAY** · Alex Lee, Yiyi Zhou, Allison Peng, Beatrice Okrah and Ruhe (Arnold) Li

BSPH 140.777 · Johns Hopkins Bloomberg School of Public Health

This course portfolio uses the [team's final revision](https://github.com/yzhou111/glp1-cancer-evidence-map/tree/0d975e6bc3262cd39a2855a6de05a7b4e5fc0753). The report, slides and application code match that revision. This copy removes contact emails from the article metadata and includes the prototype and walkthrough. The [meeting notes](https://github.com/yzhou111/glp1-cancer-evidence-map/tree/0d975e6bc3262cd39a2855a6de05a7b4e5fc0753/meeting-notes) remain in the team repository.
