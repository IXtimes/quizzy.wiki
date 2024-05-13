## Main Menu

Upon opening Quizzy, you will be placed on the main menu of the application. This should look something like this:

![image](https://github.com/IXtimes/quizzy/assets/76580170/9588e342-6e9a-41b7-b539-ef5996ac0f66)

The **settings** section of the main menu will be covered in its own section, so for now we'll just ignore it for the sake of getting started with the base features of the application. The top section of the main menu is where you can start making a new quiz. The 2 fields here are important mainly for the AI-enhanced capabilities of this application, and in a way for categorizing this quiz from others made with the application.

### Quiz Definition

To summarize these fields so we can get into quiz creation:
* Domain: The subject domain for which the quiz is over. This should be relatively short, noun-based description of what the subject domain of this quiz is about. This should be short, but also specific in its definition. For example, instead of specifying "Data Structures in Computer Programming," you should more specifically list out the subjects of the exam rather than the class as a whole. In this case, we should instead use a domain like "Binary Search Trees, Heaps, Sorting Algorithms, Union-Find Structures, ..." 
* Context: Additional information that you provide so that results are more curated to your specific notes rather than general information. This can be a loose dataset of information such as the plaintext of notes, textbook passages, lecture slides, or any other specific information that should be referenced for information instead of a general database.

While providing information in both of these fields greatly improves the accuracy of generated fields and questions, it is not largely required for making practice quizzes, especially if you are going to be working in offline mode. When you are finished with these fields, you can click on the "Create new quiz" button to open the builder window of the application.

### Settings

The bottom frame is used to define the settings for the AI-enhanced content. Obtaining and entering an OpenAI API Key will be covered in its own section but to explain the other 3 options:
* Model: The AI model to use when generating questions. For specificity (and for pricing), GPT-3.5 refers to the gpt-3.5-turbo model while GPT-4.0 refers to the gpt-4.0-model.
* Offline Mode: Whether to open Quizzy in offline mode, which essentially is just a toggle for disabling AI-enhanced features. If you do not provide a valid OpenAI API Key, this will default to Yes.
* Context Cutoff: The word cutoff for the context section of the Quiz Definition. This cutoff is selected as a random sequential subset of the context provided for a quiz whenever a prompt is needed. This option was added to reduce the cost of queries even further while still allowing for lengthy context fields.

For this quick start, you will be prompted with the following information window regarding not providing an API key:

![image](https://github.com/IXtimes/quizzy/assets/76580170/e7ecedc7-18cd-4e0c-8db2-84e7552593c4)

For now, we can ignore this window. Keep in mind however that not providing a valid OpenAI API key will prevent you from opening quizzes in "online mode," meaning you cannot use any AI-enhanced features!

## Quiz Builder

Once you have entered the initial information for the quiz, you will open the "Quiz Builder" interface:

![image](https://github.com/IXtimes/quizzy/assets/76580170/9afb08b6-fa5e-4fe8-b898-c561d5b50965)

### Question Builder

There are a few elements here to discuss briefly, and they will be covered in more detail in their sections. The main area of focus is the question builder frame in the top right corner of the interface. Here is where you will create and add questions to your "deck." The question field is required for every question entered in the deck, which is simply the question you want to ask. This can be made on your own from your own notes or taken from a preexisting practice quiz, homework, or some other forum. 

In addition, you will notice that there are options to force the question to be a multiple-choice (MC) question or a free-response question (FRQ). These toggles simply will overwrite the quiz generator settings for these options on this question, forcing it to always take one of these 2 formats. By default, the question will be set to take on either of these options, but that may not always apply to all question types.

With the question entered, you can add the correct answer(s) to the question by pressing on the green plus (+) button and adding the correct answer text there. Vice, you can add the incorrect answer(s) to the question by pressing on the red plus (+) button and adding the incorrect answer text there. There is no limit to the length or number of answer choices that you can add to a question, however, it is important to note that being in offline mode, you MUST provide at least 1 correct answer and 1 incorrect answer for each question.

Once you are done creating your question, you can submit it to the deck by the "submit question" button at the bottom of this section.

### Deck List

Once you submit a question to your deck, it will appear on the left sidebar. From here, you can either edit the question by clicking on it or delete it by pressing the X button. Since we are in offline mode, you likely got the following prompt:

![image](https://github.com/IXtimes/quizzy/assets/76580170/94b87c76-8ec0-446f-b6a4-0673108c51f4)

By default in online mode, Quizzy would write an explanation for why the correct answer is correct for the current question with respect to the domain and context provided. However, since we are in offline mode, you will not be provided an explanation by default and should provide your own. This can only be done by editing a question, so let us click on the question that we just created.

![image](https://github.com/IXtimes/quizzy/assets/76580170/39141224-eff2-4a12-a7b2-2ad311667d38)

Questions can be edited and saved at any time in the question builder, and the explanation text (whether generated or written manually) can be edited once a question is submitted to the deck. Changes to a question's fields are ONLY saved once you submit it with the "submit question" button at the bottom. If you wish to not save your changes to the current question, you can simply open a new question from the deck list or save and load the deck without submitting the question.

Moving onto saving quiz decks, you can do so at the bottom of the deck list using the 3 buttons at the bottom. The "save deck" button will initially ask for a location to save the quiz when you are done, then thereafter will save new changes to the deck to that location. You can update this location using the "save deck as" button. If you are done editing the current quiz and wish to quit back to the main menu, you can do so with the "exit deck" button.

### Practice Test Builder

Once you have submitted **THREE** questions to the deck you can make a practice quiz using the bottom right section. This section includes some simple settings for configuring the practice test and some buttons to specify what proportion of the quiz should be AI-generated. Since we are in offline mode, you will only be able to make "Rehearsed" practice tests, those that have no AI-Generated questions.

The 3 sliders above these buttons configure some aspects to which the quiz is generated. The first slider specifies how many questions should the quiz contain, ranging between a minimum of 3 questions and the total number of questions in the current deck. The next slider specifies how many questions should appear per page, ranging between a minimum of 1 question per page to a maximum of 50 (for performance reasons). Lastly, you can specify the chance a question is an FRQ instead of a multiple-choice question. It is important to emphasize that this is a **CHANCE** to be an FRQ, so it is not an exact proportion.

Once you specify those settings you can impose a time limit for the quiz to be taken in. By default this is 0, meaning there is no time limit for this practice quiz, but this number can be as large as you wish!

Once you have configured your settings for the practice test, you can generate it using the green "Rehersed" button at the bottom of the frame to open the quiz view.

## Quiz View

Once you create a practice quiz, you will be sent to the quiz view window. This section is designed to be like that of a typical online exam so most of your interactions should be self-explanatory. You should be in a view similar to this:

![image](https://github.com/IXtimes/quizzy/assets/76580170/fcd7e1ba-f737-45ad-a60d-cab6294cf520)

Here you will have all of the questions listed at the top in which you can jump to any question at any time. This frame will also keep track of your progress through the quiz by graying out already-answered questions. Questions can be multiple-choice or multi-select depending on the number of correct answers, and you can denote between each based on whether your selections show a checkmark (for multi-select) or not. Each question additionally has a flag toggle that will allow you to flag a question to view later in the quiz builder. It does not serve any marking functionality otherwise within the quiz view. If a quiz takes multiple pages you can pan between pages using the buttons at the bottom.

Once you are completed with your quiz, you can submit it for grading using the green "submit quiz" button at the bottom of the page. It may not be there if there are multiple pages, since it will be on the last page of the quiz. Once you press it and confirm, you will be taken to the first question of the quiz, with each question graded against the correct answer associated with the question:

![image](https://github.com/IXtimes/quizzy/assets/76580170/c8a3f2f4-2fc6-444c-9b5d-bae9ee6ac9ed)

At the top, you will see your overall grade for the quiz along with an associated letter grade. You will notice that the quiz navigator that lets you jump between questions will be color-coded based on what questions you got correct or incorrect. Each question will also render its explanation and the correct answer below it. You can return to the question builder using the associated button below your overall grade. This grade is not saved so if you want you can log it for your own records.

If you flag a question, it will appear back in the deck view with a flag icon on it for your reference:

![image](https://github.com/IXtimes/quizzy/assets/76580170/84a25d3e-70ee-421b-aefc-ebca7d59b64c)

## Loading a Deck

Once you have saved your question deck, you can reopen it from the main menu by selecting: "Import preexisting quiz" and selecting the associated .qizy file. This allows you to also configure the domain and context for a question if you wish to update it.

## Conclusion

With that, that is the main underlying functionality of Quizzy (minus the AI-enhanced features). Overall Quizzy works great as a more formal prep for college-based exams in tools like Blackboard or Canvas. It has additional features that allow for fairer free-response grading, code/image/LaTeX embedding, and of course AI-enhanced features that are covered in their own sections.