Useful Links: 
* [Example of widgets drag n drop ranking from CodeDay Labs matching](https://github.com/codeday/labs-match-portal)
* [Angular drag and drop](https://material.angular.io/cdk/drag-drop/overview)
  * Look at Customizing the Drag Preview (movie posters show up on dragging)

Think about what are minimum requirements to be viable (MVP):
* Maybe recategorize movie recommendations as a stretch goal?
* Maybe start ranked choice voting as just preference first, and then add capability to mark if movie has been seen, and also if user would like to watch again later?

Ideas: 
* Lambda Functions for security/authorization using Tokens?
  * [API Gateway Lambda Authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-use-lambda-authorizer.html)
* Email notifications to host and/or attendees? 
  * Amazon Simple Email Service has free tier! [Amazon Simple Email Service](https://aws.amazon.com/ses/)
* Workflow
  * Can switch on tasks from week to week for fresh eyes

Next Steps:
* Add Menu to first draft of Wireframe on Miro - Kristin
* Get IMDb API call to work - Mike
* Work on Angular components to sort the movies - Kristin
* Add Cypress testing - Mike, Kristin
  * Ask Dan from Floop about their cypress testing
  * Use Docker image for testing? [Docker for Cypress](https://docs.cypress.io/examples/examples/docker#Images)
* Single Docker command to host Angular, Cypress, Lambda
* Scheduled weekly meeting for beginning of week
* Will start with Slack bot Stand-Ups 