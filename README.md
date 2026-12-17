# OpenPlan TPMAs

[![Project Status: WIP – Initial development is in progress, but there has not yet been a stable, usable release suitable for the public.](https://www.repostatus.org/badges/latest/wip.svg)](https://www.repostatus.org/#wip)

>[!NOTE]
>This repository is in development.

A centralised, authoritative source of files and documentation relating to Types of Potentially Mitigatable Activity (TPMAs).

Developed originally for the [the OpenPlan hospital demand model](https://connect.strategyunitwm.nhs.uk/nhp/project_information/) as part of the New Hospital Programme (NHP).

## Files

* `reference/tpma-lookup.csv` is the core lookup file for TPMAs, which includes unique codes, names, categories and the model-version numbers of introduction and deprecation (if relevant).

## For developers

### Reading data

Tools and products that use TPMAs, should fetch data from this repository where possible, rather than storing their own local copy.

For example, there's code in [the tpma-explorer repository](https://github.com/The-Strategy-Unit/tpma-explorer/blob/main/R/utils_tpmas.R) that reads the [raw TPMA-lookup CSV file](https://raw.githubusercontent.com/The-Strategy-Unit/TPMAs/refs/heads/main/reference/tpma-lookup.csv) directly from this this repo using `readr::read_csv()`.

### Communication

Changes to TPMAs should be communicated to relevant parties.
For example, users of the OpenPlan hospital demand model should be notified via [the model updates section](https://connect.strategyunitwm.nhs.uk/nhp/project_information/project_plan_and_summary/model_updates.html) of the documentation website.
