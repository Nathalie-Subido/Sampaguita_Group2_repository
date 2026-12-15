**Project Proposal First Draft Template** 

**COMPUTER SCIENCE 2 \- Yearlong Programming Project** 

Grade and Section:            8 \- Sampaguita

Group Number:                 Group 2

Date of Submission:         12/14/26

Project Team Members:   Xyrene Adrian P. Galvan, Nathalie Kate B. Subido, Brentt Ethann R. Yap

**I. Project Title** 

Overclocked Odds:  Exploit, Breach, & Memory

**II. Brief Project Description** 

Overclocked Odds: Exploit, Breach, & Memory is a skill-based arcade and memory practice game intended for students and players who want to rely on skill rather than luck or money. You play as a teen who gets pulled inside a rigged arcade game, and to get out, you must use skill and real-life logic to bend the rules, manage suspicion risks, and complete memory challenges to break out of the system. Alongside gameplay, the program saves round outcomes, exploit usage, suspicion levels, and memory scores so players can view summaries, track their progress over time, and see what to improve to beat the game.

**III. Problem Statement** 

Many luck-based and pay-to-win games feel unfair because having an actual chance in the game depends heavily on chance or spending money instead of real skill and commitment. Lots of students also spend their time playing games instead of studying, leading them to have a hard time remembering sequences, finding patterns, and finding small details, and for students like us, who are tired of luck-heavy and pay-to-win games and just want to practice memory, pattern recognition, and decision making without the pressure of academic  stress, we just want to play a game that fits want we want. Well, our game finds a way to bypass these fixed setbacks\! Overclocked Odds integrates classic gambling games with memory challenges and skill based rounds where players bend the frustrating rules and manage their suspicion risks. As players play, the game saves their round results, exploit use, suspicion levels, and memory scores, then shows clear summaries of the result of a game (general improvements or suggestions to make and the skills used) and helps them make smarter risks and choices and see how their memory improves over time. Additionally, this also helps us track data that can help us see what people have to improve on like memorization, pattern recognition skills, and logical thinking. 

**IV. Project Objectives** 

At the end of the project, the application should be able to: 

\- Manage Records with Full CRUD & Storage: Create, view, update, search, filter, sort, and delete match and memory records using persistent storage (such as JSON) with basic input validation.

\- Generate Statistics & Progress Insights: Calculate summary statistics (such as win rates, exploit counts, average suspicion levels, memory scores, comparison between performances) and display trends so players can see what to improve to beat the game.

\- Apply Core CS2 Concepts: Structure program features using functions with arguments, loops/iterative control structures, Python lists, and suitable Python libraries and also helps with data management, processing, and statistics. 

 \- Run Skill-Based Exploit & Memory Challenges: Let players play rigged card, roulette, and dice rounds using exploits while managing suspicion risk, along with sequence, information, and pattern memory challenges where logic and pattern recognition gives you an advantage.

**V. Proposed Application Features** 

| Proposed Features | Description | Expected Output |
| :---- | :---- | :---- |
| Create Record | Adds a new round or memory challenge log (game mode, win or loss, score, exploits used, suspicion level, and memory accuracy) after validating proper data inputs (types, formats and allowed ranges) | A note saying the entry was saved, along with its ID and Main details (Mode, Outcome, and Key session). |
| Read/Display Records | Shows saved match results and memory logs (including total record counts) in a list or table so players can check past results and games. | A readable list or table of saved runs, or a message if there are no records saved yet.  |
| Update Record | Lets users edit details on present entries such as their names, notes, numbers or some data and checks if the new inputs are valid | A message confirming the change and showing the update entry, or an error if the prompt is invalid. |
| Delete Record | Deletes a selected entry from the list after asking the user to confirm |  A confirmation message that the record was removed and how many records are left.  |
| Search Record | Looks up saved entries by keyword, session ID, game modes like Uno, Mini-Roulette, Dice Battles, or memory drills, and through results | Matching entries shown on screen, or a note if nothing matches. |
| Sort/Filter Records | Filters entries by mode, win/loss, outcome, or memory drill type, and sorts them by characteristics such as date, score,suspicion level, or combos. | A filtered, sorted list of records, in the order chosen.  |
| Generate Statistics | Calculates basic results from saved runs, like win rates, exploits used, average suspicion level, longest combos, and memory scores and puts them into a summary, | A clear summary of stats based on the stored session records.  |
| Generate Reports | Creates a readable progress summary comparing mini games and memory drills and pointing out ways to fix and beat the game. Specifically, it allows for identifying the strongest and weakest modes, suspicion vs modes patterns, and the next steps | A progress breakdown showing strong modes, risk habits, and what to work on next.  |
| Save and Load Data | Saves session records to a JSON File when saving or quitting, and loads saved records when the program starts or refreshes. | Saves session records to a JSON File when saving or quitting, and loads saved records when the program starts or refreshes and displays a message when saving or loading.  |
| Other Features | It includes rigged Uno, Mini-Roulette, and Dice Battles against a Robot opponent, it also includes exploit moves such as recoloring or adjusting cards/rules, X-RAY peek or nudge on roulette, flipping/swapping/copying/freezing dice/or Super Swipe). It also includes suspicion risk and mainframe overload mechanics which is associated with beating the game and it also includes memory drills such as Sequence Recall, Information Recall, Pattern Recognition, and Memory Training Mode. | Round results, updates to health/damage/suspicion/combo multipliers, and memory drill scores saved for tracking.  |

**VI. Data Requirements** 

| Data Field | Data Type | Description | Sample Value |
| :---- | :---- | :---- | :---- |
| record\_id | string | Unique ID for each saved match or memory session | SES-001 |
| date | string | Date the session happened  | 2026-11-29 |
| mode | string | Minigame or memory drill played (Uno, Mini-Roulette, Dice Battles, Sequence Recall, Information Recall, Pattern Recognition, Memory Training)  | Dice Battles |
| outcome | string | Session result (e.g., "Win", "Loss", or "Completed")  | Win |
| damage | integer | Score earned or firewall/mainframe damage dealt that is more than or equal to 0  | 24 |
| exploit\_used | integer | How many exploits/cheats were used during the run that is more than or equal to 0  | 3 |
| suspicion\_level | integer | Ending or average suspicion level during the session that is more than or equal to 0\.  | 35 |
| combo\_streak | integer | Highest combo or loop streak reached that is more than or equal to 0\.  | 2 |
| memory\_score | float | Accuracy or score from memory challenges which ranges 0.0 to 10.0. | 85.0 |
| notes | string | Short note on how the run went or what to fix or a reflection on the overall experience. | Used Flip and Super Swipe Cleanly |

Source of Data: Gameplay logs are generated when a player completes a minigame round such as Uno, Mini-Roulette, or Dice battles, it can also be generated during a memory challenge just like a sequence recall, information recall, pattern recognition, and memory training, along with notes or quick tips typed by players and fake or practice entries we make while testing the game so we have data to test the features before players play it, like by using JSON records.

Proposed Data Storage Format: In order to store a list of session records, we can use a JSON file that is also loaded at a program startup and saved when saving or quitting, with safe handling if the file is missing or empty.

Data Privacy Considerations: No real \-world personal information such as real names, addresses, contact details, or passwords are required. Session IDs use anonymous codes and records are stored locally in JSON files without transfer.

**VII. Integration of Programming Concepts**

| Programming Concept | Proposed Application |
| :---- | :---- |
| **Functions and Arguments** | To break the program into smaller, reusable blocks of code. We will pass game details or arguments into functions to handle tasks, record management, and so the statistic have consistent display. For example passing “Dice Battles”, “Win”, 24 damage, and 35 suspicion into a create\_record() function to save a new log, or passing a player’s answers into check\_memory() to calculate a 85.0 memory score. |
| **Iterative Control Structures** | We will use while loops to keep the main menu open until the player exists, keep turns going against the robot in Uno, Mini-Roulette, and Dice Battles, and ask again if a user types a wrong input. We will then use for loops to go through saved logs when printing tables, searching up or filtering entries, or adding up total exploit\_used counts and win rates. |
| **Array / Python Lists** | Use a main Python list (session\_records) to store all saved game and memory logs while the program is running so we can easily add, edit, sort by combo\_streak, or delete them. We will also use lists to hold a players’s Uno cards, Dice Battles rolls, available exploits (like X-RAY peek, Super Swipe, or dice freeze), and number/pattern lists for Sequence Recall and Pattern Recognition. |
| **Programming Libraries** | We will use built in Python tools to run the game: JSON to save and load session logs; random to shuffle Uno cards, spin Mini-Roulette, roll dice, and generate random patterns; datetime to automatically record the date; and time to run timers during Memory Training Mode and Information Recall. |
| **Conditional Statements** | We’ll use if-elif-else statements to let players pick menu options, check if typed inputs are valid, and decide if an outcome is “Win”, “Loss”, or “Completed”. Conditionals will also check if suspicion\_level gets too high (causing a mainframe overload), trigger exploit effects like recoloring cards or nudge on roulette, and filter records by mode during searches. |
| **File Handling / JSON** | We will save the list of session records (including record\_id, damage, suspicion\_level, and notes like “Used Flip and Super Swipe cleanly”) into a .json file when the user saves or quits, and load it back when the game starts. We will also include safe error checks (try-except) so the game does not crash if the JSON file is missing or empty on the first run. |

**VIII. Application Wireframe**   
**Main Menu:** For the main menu, it will include options to play, manage records (Create, Display, Search, Filter/Sort, Update, Delete), view reports(such as Completion Percentage, Win Rate, Completed Games, Total Damage, Exploit Usages, Suspicion levels, Combo Streaks, Memory Performance, and a message if there are no saved records yet), save JSON data, and exit.

**Data Entry Interface:** For the Data Entry interface, it lets the users log into a new minigame or memory challenge into their records. For this, prompts are created for specific gameplays such as prompts for recording id, using exploits, and notes. This feature also checks if inputs match their expected types, formats, restrictions, and valid ranges before, if it is invalid, it will display a prompt and will ask for a correction or cancellation. Additionally, in order to double check, our program will offer saves or cancel choices and display a confirmation message showing the saved data.

**Display of Records & Data:** For this part, a table will be shown to the viewers in order to see saved sessions, additionally, it will also show how searching, filtering/sorting, updating, and deleting actions look like.

**Statistical Summaries and Reports:** A report will show gameplay results such as win rates, damages, exploits used, suspicion level, combo streaks, and memory accuracy.  
Showing Startup (load JSON data) \-\> main menu loop \-\> selected operations \-\> display results \-\> save updated JSON records on exit.

**IX. Expected Data Insights** 

| Expected Insights | Data Required | Proposed Analysis |
| :---- | :---- | :---- |
| **Strongest and Weakest game modes** | mode (Uno, Mini-Roulette, Dice Battles), outcome(“Win” or “Loss” | Count the total wins and total games played for each mode to calculate the win rate percentage, showing which rigged game the player beats easily and which one needs more practice.  |
| **Exploit Efficiency vs. Suspicion Risk**  | Exploit\_used, suspicion\_level, and outcome | Compare the average exploit\_used and ending suspicion\_level in “Win” rounds versus “Loss” rounds (like losing from a Mainframe Overload) to help players find the safest number of cheats to use without getting caught. |
| **Memory Improvement Over Time**  | date, mode (Sequence Recall, Information Recall, Pattern Recognition, Memory Training), and memory\_score | Group memory drill logs by mode and sort them by date to calculate the average memory\_score and check if accuracy is going up over time. |
| **Offensive Power & Combo Consistency**  | damage, combo\_streak, and mode | Find the average damage dealt to the Robot/mainframe and identify the highest combo\_strak reached across sessions to show how well the player chains smart moves together. |
| **Most Effective Strategies & Habits**  | notes, outcome, and exploit\_used | Review player notes alongside winning runs to spot which specific exploit combos work best and what mistakes to fix next. |

**X. Project Task Schedule** 

| Task / Activity | Assigned Member/s | Target Date | Expected Output |
| :---- | :---- | :---- | :---- |
| **Project Conceptualization** | **Brentt & Nathalie** | **12/05/26** | **Finalized Game Concept, Problem Statement, Objectives, gameplay and Features** |
| **Data Planning** | **All Members: Nathalie, Brentt, & Xyrene** | **12/08/26** | **Data Types, Sample Values, Data Storage, Data Outputs** |
| **Application Design** | **All Members: Nathalie, Brentt, & Xyrene** | **12/11/2026** | **Program, Flowchart, Wireframes, and Game Logic Design** |
| **Proposal Development** | **All Members: Nathalie, Brentt, & Xyrene** | **12/14/26** | **Finalized Project Milestone 1 proposal draft for submission** |
| **Repository Set up** | **Xyrene** | **12/14/2026** | **Initialized GitHub repository with folder structure and README** |
| **Program Development** | **All Members: Nathalie, Brentt, & Xyrene** | **3rd Quartet** | **Functional Python Game with JSON storage and Stats** |
| **Testing and Debugging** | **Brentt & Nathalie** | **3rd Quarter** | **Tested, Error-free program with validated inputs** |
| **Documentation** | **All Members: Nathalie, Brentt, & Xyrene** | **4th Quarter** | **Completed code documentation and Final Project Report** |
| **Final Presentation** | **All Members: Nathalie, Brentt & Xyrene** | **4th Quarter** | **Presentation and live game demonstration** |

**XI. Project Repository** 

GitHub Repository Name: Sampaguita\_Group2\_repository

GitHub Repository Link: https\://github.com/Nathalie-Subido/Sampaguita\_Group2\_repository.git

**XII. References and Resources** 

Game Design (References used to evaluate how our game will work):

•AdHoc Studio. (2025). Dispatch \[Video game\]. AdHoc Studio. [https\://adhocstudio.com/games/dispatch](https://adhocstudio.com/games/dispatch)  
	\- Relevance: Inspires the hacking minigames, point system, and how the round choices affect outcomes.

•Daniel Mullins Games. (2016). Pony Island \[Video game\]. Devolver Digital. [https\://store.steampowered.com/app/405640/Pony\_Island/](https://store.steampowered.com/app/405640/Pony_Island/)   
	\-Relevance: Inspires the idea of being trapped inside an arcade game.

•Nintendo. (2020). Dr Kawashima's Brain Training for Nintendo Switch \[Video game\]. Nintendo. [https\://www\.nintendo.com/ph/switch/as3m/index.html](https://www.nintendo.com/ph/switch/as3m/index.html)   
	\-Relevance: Inspires the sequence, pattern, and information recall drills along with the tracking of player accuracy.

For the general structure, flow, and the functions of the code, we have decided to use past study guides such as Study Guide 4, which we used for libraries for easier calculations, Study Guide 7 for validations, and Study Guide 1 for Functions and Arguments. Additionally, we have also used the file from our last year’s project which we used as code for basis on formatting and lists. Other references that we can use are the presentations and the previous activities that we did which encompasses the learning methods that we can use for our current project. 

StudyGuide2(IterativeStructures) [https\://mail.google.com/mail/u/0/\#inbox/FMfcgzQhWntKKMdQvfswjkqgnJMwJdGX?projector=1\&messagePartId=0.1](https://mail.google.com/mail/u/0/#inbox/FMfcgzQhWntKKMdQvfswjkqgnJMwJdGX?projector=1&messagePartId=0.1)

StudyGuide3(Arrays)

[https\://drive.google.com/file/d/1uJI-BPZTZf-qgLo-DwV5Zq5YGupV6e89/view](https://drive.google.com/file/d/1uJI-BPZTZf-qgLo-DwV5Zq5YGupV6e89/view)

Study Guide7(Input Validation)

https\://mail.google.com/mail/u/0/\#search/Validation/FMfcgzQhVrDrjgwqXMljpLDsNwNPSsnD?projector=1\&messagePartId=0.1

**XIII. Teacher's Comments and Recommendations** 

Project Status: 

\[ \] Approved 

\[ \] Approved with Minor Revisions 

\[ \] For Major Revision 

\[ \] For Resubmission 

Teacher's Signature:   
Date: 

*AI Assistance Disclaimer: This instructional material was developed with the assistance of artificial intelligence (AI) to refine and organize ideas and improve the clarity, structure, and presentation of the project guidelines and supporting materials*. 

*Prepared by:* 

**PABLO M. VILORIA, JR.** *Subject Teacher*   
*Peer Reviewed by:*   
*Approved by:* 

**GRACESON D. CUYASEN** *Special Science Teacher*   
**DEXTER JANE L. INDONG** *CID Chief* 