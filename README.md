# SWE 439: Extract Method Refactoring and Software Quality Metrics

Team 1: Wajd Alghamdi, Dena Alharbi, Raneem Alshahrani, Aleen AlQarni

This repository contains the data, tools and evidence for our SWE 439 experiment. We studied how the Extract Method refactoring affects class level coupling (CBO), lack of cohesion (LCOM) and size (LOC) when it is applied to God Class and Code Clone smells in three open source Java projects.

| Project | Source | Commit |
|---|---|---|
| JHotDraw | https://github.com/sweat-tek/JHotDraw | 982f0cb240662dcf134caf76aeaadd7d54e9133d |
| JFreeChart | https://github.com/jfree/jfreechart | 98d9c90b6e0a1e553a506497daaf64a5704a4413 |
| jEdit | https://github.com/jEdit-editor/jEdit | fba3ca4a5e830ac58f1725835bbc08dffc6d28d8 |

## Repository structure

```
Phase 1/                      Part 1: setting up the experiment
  Baseline/                   Baseline CK measurements (before refactoring)
  PMD Results/                PMD GodClass reports (.html) and CPD clone reports (.txt)
  Part 1 Submission/          Excel files submitted for Part 1 (kept for reference)
Phase 2/                      Part 2: executing the six refactorings
  S1_DefaultDrawingView/      God Class, JHotDraw
  S2_DiamondFigure/           Code Clone, JHotDraw
  S3_XYPlot/                  God Class, JFreeChart
  S4_NumberAxis/              Code Clone, JFreeChart
  S5_jEdit/                   God Class, jEdit
  S6_ExtendedGridLayout/      Code Clone, jEdit
  Working Files/              Intermediate files from the refactoring work
Phase 3/                      Part 3: final analysis
  Team1-P2.xlsx               Final workbook: metrics before and after each
                              refactoring, differences, statistical analysis
Tools/                        CK 0.7.1 JAR used for every measurement
```

Each refactoring folder in Phase 2 can contain:

| Folder | Contents |
|---|---|
| Before Screenshots | The code before the refactoring |
| After Screenshots | The code after the refactoring and the extracted method(s) |
| Refactored Class | The refactored Java source file |
| CK After | CK output (class.csv and method.csv) measured after the refactoring |
| Validation | Build, test, CK and PMD evidence |

## Notes

* The files in `Phase 1/Part 1 Submission` are the Excel files from the Part 1 submission. `Team1-P2_Part1_template.xlsx` is the original Part 2 template from that stage. The final Part 2 and Part 3 data is in `Phase 3/Team1-P2.xlsx`.
* Every refactoring was applied separately to a clean copy of the baseline commit, so each one is compared with the original baseline.

## Tools and commands

* CK 0.7.1 (https://github.com/mauricioaniche/ck):
  `java -jar Tools/ck-0.7.1-SNAPSHOT-jar-with-dependencies.jar <project folder> false 0 false <output folder>`
* PMD 7.28.0 (https://pmd.github.io):
  `pmd check -d <source folder> -R category/java/design.xml/GodClass -f html -r godclass.html`
  `pmd cpd --minimum-tokens 75 --language java -d <source folder> > cpd.txt`
