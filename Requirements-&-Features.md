## Project scope
This project will build useful 3D chemistry molecules in Augmented Reality(AR) for educational purposes. The main intention of the project is to allow users to understand and learn chemical molecule structure. Along with that, users are able to interact with 3D molecules and solve several tasks to help users understand it better.
 

## Requirement & Features
### 1. Software requirements
  * Unity3D: To implement main interface, buttons, scenes
  * Vuforia: To use image recognition
### 2. Database 
  * Image targets
    + Implement it using Adobe software (e.g. Photoshop)
    + Sum formula (e.g. C3H8) 
    + Valence structural formula
			
  * 3D model of molecules
    + Corresponds to image targets
    + Implement it using Adobe software (e.g. After Effect)
  * Scope
    + Molecules: Organic chemistry: C,N,H,S,O, halogens
    + “In addition to carbon, organic molecules often contain hydrogen, oxygen, nitrogen, sulfur and halogens as elements; the chemical structure and functional groups are the basis for the diversity of the individual molecules.” - wikipedia
### 3. Main Interface
  * Button 
    + ‘Learn’ button; to move the Learn scene where show how molecules looks like in AR
    + ‘Game’ button; to move the Game scene where the user solves a quiz-“What is the name of a 3D molecule?”
  * Learn scene
    + Image recognition
      - Detect image targets and show 3D model of molecule
      - Make chemical reaction with combining several input targets 
    + Button
      - ‘Go back’ button; to go main interface
      - Size adjustment button; to adjust size of 3D model of molecule
  * Game scene
    + Stage
      - Show question(3D model of molecule) 
      - Input text form or select button; to answer the question
      - Show how many chances user have (e.g. 3/3, 2/3, 1/3)
    + Result scene
      - Success; If the user finishes the game, show success-image
      - Fail; If the user fails the game, show fail-image, which question is failed, what is the correct answer and ‘Try-again’ button
    + Button
      - ‘Go back’ button; to go main interface
      - ‘Submit’ button; to check if the answer is right and go next question
      - ‘Try-again’ button; for the user who fails the game
    + Game rule
      - “What is the name of a 3d molecule?”
      - User can answer by typing/selecting chemical formula (e.g. C3H8)
      - User can answer by typing/selecting word (e.g. Propane)
      - There are 10 questions in total
      - If the user get the right answer, go to next question
      - If the user get the wrong answer, lose one chance
      - User is given 2 chances
      - If the user finishes the game successfully, show success-image (e.g. moving animation)
      - If the user fails, show fail-image (e.g. moving animation) and give ‘Try-again’ button, show what the correct answer is
    + Game rule for Demo
      - “What is the name of a 3d molecule?”
      - There is 1 question in total
      - If the user finishes the game, show success-image
      - If the user fails the game, show fail-image and show what the correct answer is 
