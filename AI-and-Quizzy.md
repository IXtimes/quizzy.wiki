The core of Quizzy and why it was created was for its AI-enhanced features to provide missing elements to questions if you don't have them, provide insightful explanations from a different point of view, and write new questions to prepare for a more unknown exam environment. That being said, due to the design of Quizzy and putting the power into the user's hands, there is a bit of setup to use these features within Quizzy.

## Getting started with OpenAI

To use the AI-enhanced features of Quizzy, you will need to get an API key from OpenAI's Developer Panel, which you can access here: https://platform.openai.com/usage (use this link to also track your metrics on usage!). Creating an account is free and only requires a valid email and phone number. If you use a phone number not associated with an active account you will be given free credits to test the API so that can allow you to also demo Quizzy's features for free!

You can create an API Key using the API Key option on the side panel:

![image](https://github.com/IXtimes/quizzy/assets/76580170/d2d8e1ae-08c7-4865-8686-5930b871701b)

It is important to note that you should have Quizzy open when you make an API key since it will be the only time you can copy the key in its entirety (this is for privacy reasons). Once you generate a key you can paste it into the "OpenAI API Key" field of settings when you toggle to show your API key:

![image](https://github.com/IXtimes/quizzy/assets/76580170/6602d108-bf76-4565-9284-1f864c6ceb55)

Most of the remaining settings will relate to the AI-enhanced features, but those will be covered in their section on the main menu. The only remaining important detail is to make sure that you **DISABLE OFFLINE MODE** since it will likely be defaulted to on if you did the quick start tutorial! If you set up your API key properly, you should not get a prompt asking to enter offline mode when you create or enter a preexisting quiz.

## AI and the Quiz Builder

Now that you have provided a valid API key, you are now able to use Quizzy's namesake AI-enhanced features. There are several of these features built into the quiz builder that we will cover.

### Auto Generated Explanations

When you create questions in Quizzy in online mode, you will now no longer need to provide explanations for questions as they will instead be provided for you. You will notice this when you go back to edit questions as the explanation fields will no longer have: "No Explanation was Generated :(" (in fact you might get the following error requesting for the explanation to be generated since it is missing!)

![image](https://github.com/IXtimes/quizzy/assets/76580170/ca6a8aae-2c49-4034-8d18-a066a9ead02a)

For the above error, since you are in online mode and this explanation was missing, you will need to auto generate the explanation first before you can edit it. Otherwise, you will likely see the following:

![image](https://github.com/IXtimes/quizzy/assets/76580170/eeaf34d6-d6df-4d80-a6be-7b2f384b398f)

In addition, if you edit a question's correct answers or the question itself (something you will likely do when it comes to the AI-generated questions) you have the option to refresh the explanation generated, and that will prompt a new explanation when you submit the question back to the deck. Of course, with the power being placed in the user's hands, you are still free to edit this explanation and submit the question to the deck without it being overwritten. More on editing the explanation is outlined in the Quiz Builder section.

### Answers Need Not Apply

When in online mode, you no longer have to provide correct answer(s) and/or incorrect answer(s) to a question that you create. While very convenient when writing questions off of material where such information isn't provided, please note that the responses tend to be **inaccurate**! These generated responses should serve more as a launching point for you to provide more accurate responses to the question. 

Generation for a correct answer will occur if no correct answers are provided, meaning just providing 1 correct answer will disable this feature upon submitting a question. Generation for an incorrect answer will occur if no incorrect answers are provided, meaning just providing 1 incorrect answer will disable this feature. When generating answers, only 1 correct answer will be generated and 3-4 incorrect answers will be provided.

## AI-Generated Questions

When creating a practice quiz, now that you are in online mode, you will be able to specify what percentage of the quiz will be "generated." Please note that this is not on top of the number of questions that you specify, rather that percent of questions will instead be AI-generated rather than selected from the deck. When selecting one of these options (or if you are loading lots of questions with embeds), you will likely be brought to this screen first before the Quiz View:

![image](https://github.com/IXtimes/quizzy/assets/76580170/83e0b7cd-2b06-4312-8e2c-680fbcf9aa74)

In addition, it might take a while for the quiz to generate since questions are generated in batches of 5 questions to balance efficiency with costs and accuracy. Please note that it will not take longer than a minute or two.

Once you have entered the quiz view for your quiz, AI-generated questions will have their icon to denote them:

![image](https://github.com/IXtimes/quizzy/assets/76580170/d65a81de-df79-4013-b31d-68e07242f701)

This can let you know ahead of time to anticipate that this question is unique for your practice. In addition, this allows you to go back to the question later in the Quiz Builder as like the flag option, recent AI-generated questions will also be marked for your convenience:

![image](https://github.com/IXtimes/quizzy/assets/76580170/b4a1daa1-b2bf-4b85-bda1-7a1e3f00bc8a)

Do keep in mind that this indicator will go away if you save and load the deck or generate a new quiz, so make sure to edit the question if there were aspects to its generation that you did not like. In addition, ALL AI-generated questions are forced to be multiple choice questions when generated so if you wish to change this behavior make sure you do so on the question:

![image](https://github.com/IXtimes/quizzy/assets/76580170/eb9adbf7-03c5-4302-bcfb-489a75736390)

### Explanations Not Included?

In rare cases the explanations may not be generated for some AI-Generated questions (often because the questions generated are incoherent). You will know that a batch failed to generate explanations with the following warning message:

![image](https://github.com/IXtimes/quizzy/assets/76580170/5bd3a851-022c-4c24-b32c-c2b2f02e12ab)

Remember that batches are done in sets of 5, so this likely means that a set of 5 questions is missing explanations. You won't see this impact until you submit your quiz but its important for you to review your answers when you are finished so that you can flag these questions to generate their explanations later.

