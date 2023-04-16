# Questionnaire Builder Overview

## Project

This tool will be used by local and state health departments in the midwest states to assist foodborne investigators in building questionnaires specific to an outbreak.

### Stakeholders
Colorado School of Public Health / Colorado Integrated Food Safety Center of Excellence

[www.COFoodSafety.org](http://www.cofoodsafety.org/) 

Contacts: Amanda Tran and Alice White

### Goals

* A curated database of questions to use in different outbreak scenarios
* A user-friendly design that foodborne investigators can use to efficiently and rapidly build questionnaires specific to the outbreak
* A way to easily export the questionnaire to different applications (PDF, Word, REDCap)  

### Out of Scope

* Questionnaire results are eventually submitted to [CDPHE](https://cdphe.colorado.gov/report-a-disease). Automatically translating the results to the CDPHE interface is not in scope at this time.

## Solution

### Summary

[Prototype Workflow](https://www.figma.com/proto/qJRB9hSnlq69Gg5eIRCdqQ/CO_Public_Health?node-id=29-1483&scaling=scale-down&page-id=29%3A1465&starting-point-node-id=29%3A1483)

### History

Cornelius Codes LLC was contracted to build this application in 2020. The tool was originally hosted on Heroku, however Heroku has since retired their free hosting services. The tool is almost ready to be used widely by the Integrated Food Safety Centers of Excellence, but is missing a few components and polishing.

This project was continued at the Mile High Hackathon in 2023. During this effort, the project was redeployed to a new hosting service and made accessible for testing.

The currently outstanding feature requests include:
* Building out Menu OCR and Upload feature
* Creating admin and user levels of access

### Solution Overview

* Web application for building forms dynamically
* Built with React and Rails
* Deployed to Dokku: https://outbreakers.xyz/
  * See deployment instructions in the README <insert link>

## Options Considered 

Describe any alternatives that may have been considered in this design. (This section is optional.)

### Pros

Outline the pros of alternatives considered.

### Cons

Outline the cons of alternatives considered.
