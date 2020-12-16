## 04/11
  + Storyboard
  + Persona, user story
  + Outline of the planned implementation

## 05/11-11/11
  + STUDY
    - how to develop program using Unity
  + Construct database
    - Image target (2/2)
    - 3D model (2)
  + Implement Main Interface
    - 2 Buttons; Learn, Game
  + Implement Learn scene
    - Detect image targets and show 3D model of molecule

## 11/11-17/11
  + Redesign Image target (marker)
    - Methan 
    - Cyclopropan
  + Implement Learn scene
    - Button 
      * ‘Go back’ Button
      * Size adjustment button
    - Show additional Information via AR technology
      * Text information which is linked with specific molecule 
      * Degree information- implement first and setactive(false)
  + Implement Game scene
    - Stage
      * Consider if we use AR camera+use marker(question mark)
      * Show question(3D model of molecule)
      * Multiple selection; to answer the question
    - Button
      * ‘Go back’ button; to go main interface
      * ‘Submit’ button; to check if the answer is right and go next question
    - Prepare Questions
      * 2 Questions(Cyclopropan, Methan) 
      * 4 Answers (Cyclopropan, Methan, Ethan, Propan
    - Result scene
      * Success; If the user solves all questions, show success-image
      * Fail; If the user fails, show fail-image, which question is failed

## 18/11-24/11(REDESIGN)
  + Prepare Demo
    - Consider how to show a demo
      * Live Demo
      * (Back up) Recorded film (together on Tue)
    - Presentation
  + Test on Device
    - Install and Test
  + Redesign Image target (marker)
    - Propan / Ethane (M)
    - Quiz (1) (M)
  + 3D model
    - Propan (angle, hydrogen sth..) (M)
  + Redesign, “Styleguide PDF” (C)
    - Main interface
      * Background: /Canvas/Background ✓
      * Title: /Canvas/Title ✓
      * Learn Button: /Canvas/MainMenu/LearnMenu ✓
      * Game Button: /Canvas/MainMenu/GameMenu ✓
        + This button needs to be designed as ‘Quiz’ ✓
    - Learn scene
      * Home button: /Canvas/Backbutton ✓
    - Quiz scene
      * Home button: /Canvas/Backbutton ✓
      * Quiz result (Quiz over)
      * Retry button: /Canvas/QuizOver/RetryButton  ✓
      * Result Text
        + Great: /Canvas/QuizOver/GreatImage ✕
        + Good: /Canvas/QuizOver/GoodImage ✕
        + Bad: /Canvas/QuizOver/BadImage ✕
      * Result Score
        + 0/3:/Canvas/QuizOver/BadScoreImage_0oo3  ✓
        + 1/3: /Canvas/QuizOver/BadScoreImage_1oo3 ✓
        + 2/3: /Canvas/QuizOver/GoodScoreImage ✓
        + 3/3: /Canvas/QuizOver/GreatScoreImage ✓
      * Question Text: /Canvas/Quiz/Question  ✓
      * Answer (which is going to attach /Quiz/Answer/Answer1~4 GameObject)
        + Assets/Resources folder: Answer_Methan  ✓
        + Assets/Resources folder: Answer_Ethan ✓
        + Assets/Resources folder: Answer_Propan ✓
        + Assets/Resources folder: Answer_Cyclopropan ✓
## 24/11(MEETING)
  + Prepare Demo
## 25/11(DEMO)
  + Demo
    - get some feedbacks
## 26/11-09/12(Usability Test)
  + Soon after the proof of concept you should do a short usability test with a person from another group
  + Questionnaire (What should/could be answered)
    - Before Use
      * How much do you know about Chemistry? / Do you have an interest in Chemistry?
      * Demographic information (gender, age 20-30)
    - During Use
      * Is the size(/color/shape/location) of molecules appropriate?
      * Is the size/location of buttons appropriate?
    - After Use
      * How satisfied are you with this app?
      * Do you like the interface? Is it easy to use? (not easy - quite easy - very easy)
      * What parts of the app do you like the most? Why?
        + quiz menu
        + learn menu 
        + markers
        + 3D molecules
        + Interface: Design and functionality(Button, backgrounds, colors…)
      * What parts of the app do you dislike the most? Why?
      * If you could change one thing about an app, what would it be? Why? 
      * Does it work as expected?
      * What other function would like to have or change? Is there any missing function?
      * How interactable is the prototype?
        + Is that enough for you? (yes/no)
        + (if no) What is your suggestion? What could you imagine to be a nice interaction? 
      * What information would you like to have regarding the markers and molecules?
      * Which device do you want to use for this app? e.g. tablet.. 
      * Why will you continue to use this app? What will stop you from using this app in the future?
  + Prepare Usability Test
    - PC, Phone (multiple participants can be tested at the same time)
    - prepare questionnaire and print it
    - prepare image target - 2set
  + How to Usability Test
    - Ask “Before Use”
    - Introduction about the APP
    - Let them use App with instruction from us, and ask “During Use”
      * Teach them about the structure, name of molecules at the learn scene
      * How to use markers to see what a whole structure of molecules looks like from all viewpoints by moving a marker
    - Ask “After Use”

## 10/12-22/12
  + Improve Image target
    - Add name
    - Add icon or symbol to get higher rate on vuforia database
  + Reinforce database (up to 10 models)
  + Learn scene
    - make it more elaborate based on feedback
  + Game scene
    - make it more elaborate based on feedback
    - put more information on the result

## 23/12
  + Code freeze