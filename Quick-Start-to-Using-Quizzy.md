# Getting Started!

## Main Menu

Upon opening Quizzy, you will be placed on the main menu of the application. This should look something like this:

![image](https://github.com/IXtimes/quizzy/assets/76580170/9588e342-6e9a-41b7-b539-ef5996ac0f66)

The **settings** section of the main menu will be covered in its own section, so for now we'll just ignore it for the sake of getting started with the base features of the application. The top section of the main menu is where you can start making a new quiz. The 2 fields here are important mainly for the AI-enhanced capabilities of this application, and in a way for categorizing this quiz from others made with the application.

To quickly summarize these fields so we can get into quiz creation, the **domain** is the subject domain for which the quiz is over. This should be relatively short and specific. More details on the domain will be covered in its section. Following that is the **context**, which is additional information that you provide so that results are more curated to your specific notes rather than general information.

While providing information in both of these fields greatly improves the accuracy of generated fields and questions, it is not largely required for making practice quizzes. When you are finished with these fields, you can click on the "Create new quiz" button to open the builder window of the application.

For this quick start, you will be prompted with the following information window regarding not providing an API key:

![image](https://github.com/IXtimes/quizzy/assets/76580170/e7ecedc7-18cd-4e0c-8db2-84e7552593c4)

For now, we can ignore this window. Keep in mind however that not providing a valid OpenAI API key will prevent you from opening quizzes in "online mode," meaning you cannot use any AI-enhanced features!

## Quiz Builder

Once you have entered the initial information for the quiz, you will open the "Quiz Builder" interface:

![image](https://github.com/IXtimes/quizzy/assets/76580170/9afb08b6-fa5e-4fe8-b898-c561d5b50965)

### Question Builder

There are a few elements here to discuss briefly, and they will be covered in more detail in their sections. The main area of focus is the question builder frame in the top right corner of the interface. Here is where you will create and add questions to your "deck." The question field is required for every question entered in the deck, which is simply the question you want to ask. This can be made on your own from your own notes or taken from a preexisting practice quiz, homework, or some other forum.

With the question entered, you can add the correct answer(s) to the question by pressing on the green plus (+) button and adding the correct answer text there. Vice, you can add the incorrect answer(s) to the question by pressing on the red plus (+) button and adding the incorrect answer text there. There is no limit to the length or number of answer choices that you can add to a question, however, it is important to note that being in offline mode, you MUST provide at least 1 correct answer and 1 incorrect answer for each question.

Once you are done creating your question, you can submit it to the deck by the "submit question" button at the bottom of this section.

### Deck List

Once you submit a question to your deck, it will appear on the left sidebar. From here, you can either edit the question by clicking on it or delete it by pressing the X button. Since we are in offline mode, you likely got the following prompt:

![image](https://github.com/IXtimes/quizzy/assets/76580170/94b87c76-8ec0-446f-b6a4-0673108c51f4)

By default in online mode, Quizzy would write an explanation for why the correct answer is correct for the current question with respect to the domain and context provided. However, since we are in offline mode, you will not be provided an explanation by default and should provide your own. This can only be done by editing a question, so lets click on the question that we just created.

![image](https://github.com/IXtimes/quizzy/assets/76580170/39141224-eff2-4a12-a7b2-2ad311667d38)

Questions can be edited and saved at any time in the question builder, and the explanation text (whether generated or written manually) can be edited once a question is submitted to the deck. Changes to a question's fields are ONLY saved once you submit it with the "submit question" button at the bottom. If you wish to not save your changes to the current question, you can simply open a new question from the deck list or save and load the deck without submitting the question.

Moving onto saving quiz decks, you can do so at the bottom of the deck list using the 3 buttons at the bottom. The "save deck" button will initially ask for a location to save the quiz when you are done, then thereafter will save new changes to the deck to that location. You can update this location using the "save deck as" button. If you are done editing the current quiz and wish to quit back to the main menu, you can do so with the "exit deck" button.

### Practice Test Builder

Once you have submitted **THREE** questions to the deck you can make a practice quiz using the bottom right section. This section includes some simple settings for configuring the practice test and some buttons to specify what proportion of the quiz should be AI-Generated. Since we are in offline mode, you will only be able to make "Rehersed" practice tests, those that have no AI-Generated questions.

The 3 sliders above these buttons configure some aspects as to which the quiz is generated. The first slider specifies how many questions should the quiz contain, ranging between a minimum of 3 questions and the total number of questions in the current deck. The next slider specifies how many questions should appear per page, ranging between a minimum of 1 question per page to a maximum of 50 (for performance reasons). Lastly you can specify the chance a question is an FRQ instead of a multiple choice question. Its important to emphasize that this is a **CHANCE** to be an FRQ, so its not an exact proportion.

Once you specify those settings you can last impose a time limit for the quiz to be taken in. By default this is 0, meaning there is no time limit for this practice quiz, but this number can be as large as you wish!

Once you have configured your settings for the practice test, you can generate it using the green "Rehersed" button at the bottom of the frame to open the quiz view.

## Quiz View

