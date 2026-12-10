# F75_Project

DATA 550 Final Project analyzing F75 formula and patient outcomes.

## Research Question

How do children with malnutrition receiving the standard F75 formula and those receiving the modified F75 formula differ in patient outcomes (weight at stabilization and days to stabilization)?

## Team Members

* **Jasmine Robinson:** GitHub management, README, Makefile, pull requests, and final report.
* **Sharifa Fatao:** Patient demographics by age and sex, comparing control and treatment groups.
* **Odoba Okwuosa:** Baseline weight and stabilization weight, comparing control and treatment groups.
* **Jamila Taffe:** Days to stabilization, comparing control and treatment groups.

## Dataset

This project uses the F75 dataset to compare patient outcomes between children receiving standard and modified F75 formula.

Expected file location: `data/f75_interim.csv`

## Project Organization

* `data/`: Project dataset
* `code/`: Team members' R scripts
* `output/`: Generated figures, tables, and reports
* `README.md`: Project documentation
* `Makefile`: Commands to install packages and generate reports
* `config.yml`: Report configurations
* `report.Rmd`: Final report
* `renv.lock`: Required R packages and their versions
* `renv/`: Project package environment configuration

## Installation and Setup

Before running the project, ensure that R, RStudio, Pandoc, Git, and Make are installed.

1. Clone the GitHub repository:

       git clone https://github.com/jassyjazz369/F75_Project.git

2. Open the F75_Project folder in RStudio or navigate to the project directory:

       cd F75_Project

3. Restore the required R package environment by running the following command in the Terminal:

       make install

The installation command uses the renv lockfile to restore the package versions required for this project.

## How to Customize the Report

The report supports three configurations defined in the `config.yml` file:

1. All sexes
2. Males only
3. Females only

Users can select their preferred report configuration using the commands below. All commands should be run in the Terminal from the main project directory.

### All Patients

    make all

Output: `output/report_all.html`

### Male Patients

    make male

Output: `output/report_male.html`

### Female Patients

    make female

Output: `output/report_female.html`

### Configuration File

The `config.yml` file defines the available report configurations. The default configuration is set to all sexes.

The available values are `all`, `male`, and `female`. These values are passed to the report through the Makefile.

Users can select an existing configuration without directly modifying the `report.Rmd` file.

## How to Use an Updated Dataset

To customize the report using a different or updated version of the F75 dataset:

1. Create a backup of the original dataset.
2. Replace `data/f75_interim.csv` with the updated dataset.
3. Ensure the updated dataset contains the same column names and compatible data types as the original dataset.
4. Regenerate the tables and figures by running the following commands:

       Rscript code/sharifa_demographics.R
       Rscript code/odoba_weight.R
       Rscript code/Jamila-stabalization.R

5. Generate the desired report using one of the following commands:

       make all
       make male
       make female

6. Open the generated HTML report in the output folder and review the tables, figures, and written results to ensure they reflect the updated dataset.

## Report Reproducibility Testing

The testing process evaluates whether the report can compile when the number of observations in the dataset changes.

The following three testing scenarios are used:

* Original dataset
* Reduced dataset with approximately 20% of observations removed
* Expanded dataset with 20 additional test observations

For each scenario, the analysis scripts are run to regenerate the tables and figures. The report is then built using the all, male, and female configurations.

Each report should be reviewed to confirm that it compiles successfully, displays the required tables and figures, and reflects the selected configuration and dataset.

Additional observations are used strictly for software testing and do not represent new patient data.

The original dataset should be restored after testing, and the original report outputs should be regenerated.

## Cleaning Generated Reports

To remove previously generated HTML reports, run:

    make clean

New reports can then be generated using the desired Makefile command.

## Collaboration

Team members develop code in separate branches or forks.

Completed code is submitted through pull requests.

Jasmine reviews and merges approved contributions into the official main branch.

## Reproducibility

The project uses renv to maintain a consistent R package environment and Make to simplify report generation. These tools allow users to restore the required packages, customize report configurations, and reproduce the team's analysis.

## Report Reproducibility Testing

Report Reproducibility Testing

We tested the reproducibility of our report using three dataset sizes:

Original dataset: 513 observations

Reduced dataset: 410 observations

Expanded dataset: 533 observations

For each dataset, we generated reports using make all, make male, and make female. All nine reports compiled successfully.

The original dataset containing 513 observations was restored after testing, and the original report outputs were regenerated.
