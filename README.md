

AI Extension steps:

01) Extract the zip (ai-extension)
02) Open chrome and go to chrome://extensions/ or edge and go to edge://extensions
03) Turn ON – Developer mode
04) Click Load unpacked button
05) Select the ai-extension folder (from step 1)
06) Confirm the extension (AI Code Generator) is loaded
07) Click on extension icon on the browser and click PIN
08) Click the chrome extension
09) Go to settings tab
10) Choose Groq, one of the model
11) Go to groq and get the API key and paste here
12) Go to Code Generator tab
13) Inspect one or more elements
14) Confirm feature file / code is generated


Do this first in ask mode and then prcoeed applying changes after my approval


1) Read the workspace and Understand How the implementation is done for chrome extension
2) Now i need to add playwright typescript and here are the recommendations
1) Go to Prompt.js and perform this >>Add specific prompt for playwright Typescript page
(take selenium java page as reference) and add it in the CODE_GENERATOR_TYPES
2)Go to chat.js use the reference in chat.js
3) Go to chat.js at getPromptKeys functions
4) Add additional conditional  logic for specific briwser engine(playwright)
and language (typescript)
5) Make sure sidepanel.html value for playwright and typescript matches the conditional logic
