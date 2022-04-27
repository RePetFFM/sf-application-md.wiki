# Overview

### Features
- Generates web landing page content based on JSON files.
- Generates PDF document with the same JSON data as the web page. The layout is configured by JSON file, for each PDF pages.

## Data flow
![](https://github.com/RePetFFM/sf-application-md/blob/f5f5bd54c2faad5b0e766b1dc665c7bcc050af30/documents/diagramms/app-overview.png)

## JSON files

### Intro
The intro.json file contains all the information to generate the intro section.

Filelocation: ./src/app/data/intro.json

### Profile
The profile.json file contains all the information to generate an curriculum vitae content.

Filelocation: ./src/app/data/profile.json

### PDF document page description
The pages.json file define the pages. For each pages, a page layout file must be assigned.

Filelocation: ./src/app/htdocs/pdf_layout/bewerbung/pages.json

### PDF page layout description
The layout description json files defines the content of each pages. It contains layout information, defines the data provider and configuration attributes.

Example layouts:
- ./src/app/htdocs/pdf_layout/bewerbung/layout_einleitung.json
- ./src/app/htdocs/pdf_layout/bewerbung/layout_profil.json


