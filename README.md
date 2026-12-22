# GLP-1 and Cancer Evidence Map

**[Standalone project](https://github.com/Arnold119-0/glp1-cancer-evidence-map)** · [Open the Shiny dashboard](https://alex-lee.shinyapps.io/shiny-app/) · [Final report (PDF)](glp1-cancer-evidence-map/final-project-writeup.pdf) · [Presentation (PDF)](glp1-cancer-evidence-map/presentation/presentation-slides.pdf) · [Course copy](glp1-cancer-evidence-map)

Which cancer types appear most often in research on GLP-1 receptor agonists, and how has the focus changed over time? Our team retrieved **2,420 PubMed records** and built an interactive map of **530 publications across 303 journals**. Of those publications, 294 appeared in 2024 or later.

**Try it.** Select *Pancreatic cancer* under *Cancer type*. The project dataset contains 110 matching papers. Explore the yearly counts in *Trends*, then open *Data* to read the titles. Use the sidebar to download filtered records. Papers can mention multiple cancer types. The counts measure research activity and cannot establish whether treatment changes cancer risk.

**My contribution.** I built the filters, searchable article table, download feature and first-author affiliation map. I prototyped the app with simulated data, connected it to the final dataset and helped write the verification section of the report.

[Shiny source](glp1-cancer-evidence-map/shiny-app/app.R) · [PubMed pipeline](glp1-cancer-evidence-map/pubmed-pipeline-v2) · [Run locally](glp1-cancer-evidence-map/README.md#run-locally) · [Team repository](https://github.com/yzhou111/glp1-cancer-evidence-map)

*Final project by Old BAAAY — Alex Lee, Yiyi Zhou, Allison Peng, Beatrice Okrah and Ruhe (Arnold) Li.*

## BSPH 140.777 · Statistical Programming Paradigms and Workflows

Ruhe Li · Johns Hopkins Bloomberg School of Public Health · 2026

### Lab reports

| Lab | Question explored | Report |
| --- | --- | --- |
| [01 · Shell and Quarto](labs/lab-01) | How can a shell script count lines across files, and which results appear in a rendered report? | [PDF](labs/lab-01/lab-01.pdf) |
| [02 · Git](labs/lab-02) | How do branches, commits and remotes track changes across collaborators? | [PDF](labs/lab-02/lab-02.pdf) |
| [03 · Functional programming](labs/lab-03) | How can `purrr` summarize repeated measurements and CSS selectors isolate records in HTML? | [PDF](labs/lab-03/Lab3.pdf) |
| [04 · SQL](labs/lab-04) | How does counting screening visits change the result compared with counting distinct participants? | [PDF](labs/lab-04/lab-04-report.pdf) |
| [05 · Classification](labs/lab-05) | How well does logistic regression distinguish Gentoo penguins? Compare accuracy with the [ROC curve](labs/lab-05/figures/lab-05-q4d-roc.png). | [PDF](labs/lab-05/lab-05-report.pdf) |
| [06 · Regression and Shiny](labs/lab-06) | Which polynomial degree minimizes validation error? Explore penguin measurements in a [Shiny dashboard](labs/lab-06/penguins-dashboard-shiny.qmd). | [PDF](labs/lab-06/lab-06-report.pdf) |
| [07 · Parallel computing](labs/lab-07) | How can sequential and parallel simulations produce identical results? | [PDF](labs/lab-07/lab-07-report.pdf) |

Open each lab from its own directory so that its relative paths resolve. The Lab 01 transcript uses an example path. The original PDFs for Labs 03 and 04 retain the template heading. Their Quarto sources have the correct lab titles.
