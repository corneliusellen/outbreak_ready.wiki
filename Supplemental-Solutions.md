# Automated Menu Parsing

Use case: automatically parse restaurant menus
Context: When a person is sickened by a food-borne illness, they are interviewed by a health department representative about their recent food intake. If the sickened person has eaten food from a restaurant recently, the menus from those restaurants are pulled and parsed into a list of meals and ingredients. The interviewer asks the sickened person exactly which foods they've eaten and checks off the meals. Generating this list of meals from each restaurant is time-intensive and would benefit from automation.

1. Upload an image of a food menu to Google Drive.
2. Right click the menu image.
3. Select “Open with” > “Google Docs”. A Google Doc will be created with the menu image at the top and the menu items parsed.

![Convert picture to text](https://user-images.githubusercontent.com/14353336/232338736-de87429c-4440-4618-9bf9-356937d861fc.png)
![Textual menu](https://user-images.githubusercontent.com/14353336/232338770-bb4adf41-3baf-43e7-a3ea-04a00edf1a91.png)

See this support conversation for more details: https://support.google.com/drive/answer/176692?hl=en&co=GENIE.Platform%3DDesktop

TODO: Find a way to map Google Doc text to Google Sheet to generate a list of items parsable by Google Forms. In this way, each menu can be automatically translated into a a multiple-checkbox Google Form question, example:
```
Restaurant Menu Form
[] Menu item 1: ingredients
[] Menu item 2: ingredients
[] Menu item 3: ingredients
```

# Templated Form Building

Generate a Google Form from a Google Sheet. This would be more scalable and easily maintainable than a web app.
https://support.google.com/docs/answer/6281888?hl=en&co=GENIE.Platform%3DDesktop#zippy=%2Ccreate-a-form-in-google-sheets

Questionnaires are tag-based. There is a general set of questions and a specific set of questions that are built into a single questionnaire depending on where the outbreak originated. The list of questions for each origination are located in the supporting materials.

A questionnaire is composed of: General Questions + Questions related to the origination of the outbreak (prison, childcare, restaurant, etc)