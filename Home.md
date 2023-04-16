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

![outbreakers xyz_](https://user-images.githubusercontent.com/14353336/232340426-b49cea30-37cc-4cb1-a1e6-9d890a5ace2f.png)

## Options Considered 

Potentially free hosting solutions for non-profits: https://www.codeinwp.com/blog/free-nonprofit-website-hosting/

Another potential form solution would be to use [Google Forms](https://docs.google.com/forms/u/0/?tgif=d) with a [Form Builder](https://workspace.google.com/marketplace/app/form_builder_for_sheets/463417060578) addon. Google Docs can be used to automatically pull text from food menus through [OCR](https://support.google.com/drive/answer/176692?hl=en&co=GENIE.Platform%3DDesktop).

* Google Sheets is a free service managed by Google and accessible with a standard Google account.
* Form Builder is a Google Sheets [addon](https://developers.google.com/apps-script/overview).
  * Addons can be free or paid, but can also be built with standard JavaScript and would likely be easier to maintain than a full website application.

### Pros

* Portability/Compatibility - Google Forms exports data to Google Sheets, and Sheets is used widely because of its parity with Excel. This makes it is easy to export/import data to/from Sheets and interact with data using standard macros.
* Usability - Google is well known for making accessible services tailored to many demographics and provides their own onboarding documentation.
* Security - Google is well known for making secure applications and Google Forms is even HIPPA compliant.
* Availability/Reliability/Performance/Scalability - Google is known for making highly available and scalable services with minimal downtime and high data consistency.
* Cost - Google Forms is free up to 15GB. Results data can be downloaded and used with Excel or other local services if 15GB is exceeded. (The assumption is that government agencies have access to Excel.)

### Cons

* Using a standard service like Google Forms removes 95% of the complications in building, deploying, and maintaining a custom web app. It does however run the risk of [vendor lock-in](https://www.cloudflare.com/learning/cloud/what-is-vendor-lock-in/) if Google were to ever change the terms of their services.
* If an off the shelf form builder addon is not available for free, a custom form builder addon would need to be added and maintained. Maintenance needs depends on how often Google changes their Forms application.