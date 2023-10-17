# Table of Contents
* [Technical Plan](#technical-plan)
* [Pennsieve Discover → Algolia script](#user-content-pennsieve-discover--algolia-script)
* [Other Resources](#other-resources)

# Technical Plan
## Overview

One source, powered by Algolia, to search all content for the SPARC Portal. Data will come from the Pennsieve Discover API, select Contentful entry types, and the scicrunch API.

This project was a SPARC Year 4 milestone.

### Objectives and Milestones

The objectives of the project and the metrics that will be used to measure success and serve as milestones to provide the leadership team with rough estimations.

[Objectives and Milestones](https://www.notion.so/2c0de8727cdd464486101f914558af75)

### Usage
Algolia index SPARC_pr is used for searching among datasets on the portal at sparc.science, while 
Algolia index SPARC_k-core-dev is used for searching among datasets on the portal at staging.sparc.science

The following api is utilized by the SPARC portal for search and faceting https://www.algolia.com/doc/api-reference/api-methods/ 

## Solution Design

### Pennsieve Discover

[JavaScript code](https://github.com/nih-sparc/algolia-search-discover) using the [Algolia JavaScript client](https://www.algolia.com/doc/api-client/getting-started/what-is-the-api-client/javascript/?client=javascript) to get data from the Discover API, and write it to Algolia. This will utilize the [replace all objects](https://www.algolia.com/doc/api-reference/api-methods/replace-all-objects/) function, and will run every hour via GitHub  Actions

### Contentful

Use [webhooks](https://www.contentful.com/developers/docs/tutorials/general/enhancing-search-experience-with-algolia/) in Contentful that will push data to Algolia when publishing and deleting entries.

[Webhooks are setup in Contentful](https://app.contentful.com/spaces/6bya4tyw8399/settings/webhooks)

#### Entry types

- News
- Event
- About page
- Projects
- Tools and Resources

### Algolia

Create indices for each type above

# Pennsieve Discover → Algolia script
## About

This script will populate the [Algolia](https://www.algolia.com/) index with datasets from the Pennsieve API. More info can be found in the repo's readme.

## Repository

[GitHub](https://github.com/nih-sparc/algolia-search-discover)

## Usage

- [GitHub Actions](https://docs.github.com/en/actions) will run a script to get all published datasets from Pennsieve Discover every hour
- The GitHub action is configured in the repo at `[/.github/workflows/algolia.yml](https://github.com/nih-sparc/algolia-search-discover/blob/main/.github/workflows/algolia.yml)`

# Other Resources

* [SPARC Search Monthly Check-In Notes Document](https://www.google.com/url?q=https://docs.google.com/document/d/1MNqjkhTeYgjfv_uwUtjb3wQymGrQ2vPgBWq0FmfMbSw/edit%23&sa=D&source=calendar&ust=1619877442995000&usg=AOvVaw1tsv1qAYQ7FcVVAesniLwe)

* [Design prototype](https://app.abstract.com/share/f0f2a0f7-9efb-4e1b-84c0-bb4344018f1f?collectionLayerId=a4a96699-7c26-47aa-897e-19f62f64f03f&mode=design)

* [Faceted Browse Design Elements - SHARED](https://docs.google.com/spreadsheets/d/1Zepru4d3Rh3PvTvWJh1QGdfa0aLGF3QpRW0fjX8r4eA/edit?ts=60708e68#gid=0)

* [Facets](https://docs.google.com/spreadsheets/d/1aoOPNcp4GwXHHjW6gPvLr3eHGhi7o4-VrAvsmJyP7pk/edit#gid=378182585)