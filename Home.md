# BCS31 Group 4 Finals Automata Project
This repository is for the online collaboration of Group 4 in BCS31, batch 2022 - 2023 from De La Salle University - Dasmariñas.
This project is for the completion of the academic requirements of S-CSPC327 Automata Theory and Formal Languages

Members:
* Estelle Marie Dasal
* Vea Annamika De Guzman
* Eisley Kirk Maglabe
* Renbert Rosas

GitHub Pages Link: [https://yahan-vdg.github.io/AutomataFinalsProject/#](https://yahan-vdg.github.io/AutomataFinalsProject/#)

## Project Specifications
The professor for this subject gave the group two (2) regular expressions. The instructions were to make a Deterministic Finite Automata (DFA), Pushdown Automata (PDA), and Context-Free Grammar (CFG) for these two regex.

### Regular Expressions
The first regular expression is:
`(bab + bbb) (a*b*) (a* + b*) (ba)* (aba) (bab + aba)* bb (a + b)* (bab + aba) (a + b)*`

The second regular expression is:
`(1 + 0)* 1* 0* (101 + 01 + 000) (1 + 0)* (101 + 00)* (111 + 00 + 101) (1 + 0)*`

### Program Requirements
The program requirements are as follows:
* The user will choose which regex to test a list of strings on.
* Accepts a list of strings from the user and determine whether they are valid or not.
* Through an animation, simulate the validation flow for strings listed whether valid or not on the DFA.
* Allow the user to see the CFG and PDA of the two (2) regex but it will not be animated.

### Language Chosen
The group decided to use Hypertext Markup Language (HTML), Cascading Style Sheets (CSS), and JavaScript (JS) for this project as the group has familiarity on using the aforementioned languages.

## Program Features
The program will allow users to test a list of strings for two given regular expressions. They can then choose to view a simulation animation of the validation of strings listed for the chosen regular expression.
They can also see the CFG and PDA of the regular expression they have chosen.

## How to Use
1. Select the regular expression you wish to test strings for or to see what is their CFG and PDA. Once you have selected a regular expression, the canvas will now show the DFA of the chosen regular expression.
2. (For CFG and PDA) Click on either button: "CFG" to see the CFG or "PDA" to see the PDA.
3. Click outside the pop up to close the pop up shown for the CFG or PDA. You may opt to switch to another regular expression to see their CFG or PDA.
2. (For DFA) Enter in the textarea box below the DFA shown, the list of strings you wish to validate. Press enter on your keyboard to separate the list items.
3. Click the button below the textarea box for the program to validate the strings you have entered.
4. The program will then output buttons labeled "Simulate" next to the strings you have entered in the textarea.
5. Click on the simulate button to view the animation of the string on the DFA.

## Contribution Credits
* DFA - Vea Annamika De Guzman
* JS code for DFA in the Canvas - Renbert Rosas
* CFG - Vea Annamika De Guzman
* PDA - Estelle Marie Dasal
* UI - Eisley Kirk Maglabe
* Regex Logic Code - Estelle Marie Dasal and Renbert Rosas