# OpenPlan TPMAs

[![Project Status: WIP – Initial development is in progress, but there has not yet been a stable, usable release suitable for the public.](https://www.repostatus.org/badges/latest/wip.svg)](https://www.repostatus.org/#wip)

>[!NOTE]
>This repository is in development.

A centralised, authoritative source of files and documentation relating to Types of Potentially Mitigatable Activity (TPMAs).

Developed originally for the [the OpenPlan hospital demand model](https://connect.strategyunitwm.nhs.uk/nhp/project_information/) as part of the New Hospital Programme (NHP).

## Files

* `reference/tpma-lookup.csv` is the core lookup file for TPMAs, which includes unique codes, names, categories and the model-version numbers of introduction and deprecation (if relevant).

## For developers

Tools and products that use TPMAs should extract data from this repository where possible.

For example, you can directly download the [raw TPMA-lookup CSV file](https://raw.githubusercontent.com/The-Strategy-Unit/TPMAs/refs/heads/main/reference/tpma-lookup.csv) from this repo for further processing (e.g. with `read.csv()` in R).
