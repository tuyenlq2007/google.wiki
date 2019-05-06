Add fallback intent

`'use strict';`
`const { `
  `SimpleResponse,`
  `MediaObject,`
  `Suggestions,`
  `Image,`
  `actionsOnGoogle} = require('actions-on-google');`

`// Import the Dialogflow module from the Actions on Google client library.`
`const {dialogflow} = require('actions-on-google');`

`// Import the firebase-functions package for deployment.`
`const functions = require('firebase-functions');`

`// Instantiate the Dialogflow client.`
`const app = dialogflow({debug: true});`

`const WELCOME_INTENT = 'Default Welcome Intent';`
`const FALLBACK_INTENT = 'Default Fallback Intent';`
`const I_LIVE_IN_LONDON = 'I live in London - fallback';`
`// you can add a fallback function instead of a function for individual intents`
`app.fallback((conv) => {`
 `// intent contains the name of the intent`
 `// you defined in the Intents area of Dialogflow`
 `const intent = conv.intent;`
 `switch (intent) {`
   `case WELCOME_INTENT:`
     `conv.ask('Welcome!');`
     `break;`
   `case FALLBACK_INTENT:`
     `conv.ask(`Sorry, Can you repeat?`);`
     `break;`
   `case I_LIVE_IN_LONDON:`
     `conv.ask(`Can you speak I'm twenty three`);`
     `break;`
 `}`
`});`


`// Set the DialogflowApp object to handle the HTTPS POST request.`
`exports.dialogflowFirebaseFulfillment = functions.https.onRequest(app);`