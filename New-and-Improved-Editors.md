**_Many of the Base Game Editors have changed and many new ones have been added. Here you will find a Guide to each one._**
***
## Chart Editor
The ChartingState has been almost completely changed so that it can handle all the new features that Magic has.
![Chart Editor](https://github.com/Yirius125/FNF-Magic-Master-Engine-MAIN/blob/main/docs/img/MagicChart.PNG)
First we will talk about the Sections that the Right Menu has:
### [Song]
* Play Song: You can Play the Song by Pressing this Button.
* SONG: The Name of the Song.
* CATEGORY: The Song Category.
* DIFFICULTY: The Difficulty of the Song.
* **Save Song**: The Song will be automatically saved in the Folder designated by its Name, Category and Difficulty.
* **Save Song As**: The song will be saved to the location of your choice.
* **Import Chart**: You can Import a Chart from a File.
* **Import Events**: You can import Events from a File.
* Load Song: You will load the Song according to Name, Category and Difficulty.
***
* Player: The Row that the Player will play in the Story Mode.
***
* Stage: The Stage to be used in the Song.
* Style: The Style to be used in the Song. This will not affect the Notes.
* Scroll Speed: The Speed of Notes.
* BPM: Beats per Second.
* Song Has Voices?: Check if Song Has Voices.
***
**Characters**
You can now Modify Characters from the Chart Editor.
* Focus Current Character: The camera will focus on the Current Character.
* Character List: Here will appear the List of the Characters of the Chart.
* _Create Character_: You can add a New Character to the Stage.
* _Delete Character_: You will delete the Current Character.
* Character Name: Current Character Name.
* Aspect: Character Appearance.
* onRight?: Check if the Character is looking to the Right
* _X, Y_: Character Position in X and Y
* Size: The Character Scale.
* Layout: The Current Layer of the Character.
### [Section / Strum]
**Current Strum**
The Options of the Row You Are In
* Send to Back: Move the Strum to the left.
* Send to Front: Move the Strum to the right.
* **Strum Keys**: The Number of Keys in the Row.
* Note Style: The Style of the Notes.
* **Character List**: The list of the Characters of the song.
* **Add Char**: Add the Chosen Character to sing this row.
* **Del Char**: Remove the Chosen Character from singing this row.
***
**General Section**
* BPM: Beats Per Second.
* Change BPM: Check if this Section will change the BPM.
* Section Length (In Steps): Number of Steps in this Section.
* **Strum to Focus**: The row on which the camera will focus.
* **Character to Focus**: The Character on which the Camera will focus.
* Clear Events: It will delete all events in this section.
* Clear Section: Will delete all Section Notes.
* Copy Section: Copy all Section Notes.
* Paste Section: It will paste all the Notes in the Section.
* Set Last Section: It will place the Distance from the Current Section to the Last Copied Section in the designated Cells.
* Paste Last Section: It will paste the Section Notes from the Section that is so many sections away from the Current Section according to the Right Cell.
* Mirror Section: Section Notes will be reversed.
* Synchronize Notes: Notes from all rows will be synchronized.
***
**Current Strum Section**
* Change Alt: Characters in this row will use their alternate animations in this section.
* **Strum Keys**: Number of Keys in this Section.
* **Change Keys**: The Row will change the Number of Keys in this Section.
* Clear Strum Section: Will delete the Row Notes in this Section.
* Paste Last Strum: It will paste the Notes of the Section that is at a distance from the Current Section according to the First Cell Right of the Row according to the Second Cell Right.
* Swap Strum: The Notes of the current Row will switch Rows with those of the Row marked by the Right Cell.
* Mirror Strum: Row Notes in the Current Section will be Inverted.
* **Change Characters to Sing**: Will change the Characters that will sing this Row in this Section.
* **Character List**: The list of the Characters of the song.
* **Add Char**: Add the Chosen Character to sing this row.
* **Del Char**: Remove the Chosen Character from singing this row.
### [Note / Event]
**Note**
Selected Note Options
* StrumTime: The Current Note StrumTime.
* Note Length: The Current Note Length [This will determine if it is a Sustained Note].
* **Note Hits**: The Current Note Hits [This will determine if the Note is MultiTap].
* **Is (Not) Slide**: This will determine if the Notes are Slides.
* **Note Presset**: The Current Note Presset.
* **Event List**: List of Events Available for this Note (You can add the Selected Event with the Right Button).
* **Current Event**: The List of Events that have the Note (You can Remove the Selected Event with the Right Button).
* **Condition**: The Condition that will cause the Event to Execute. [OnHit, OnMiss, OnCreate]
* _**Special Cells**_: Special Cells Will Appear Depending on the Event.
***
**Event**
Selected Event Options
* StrumTime: The Current Event StrumTime.
* **Event List**: List of Events Available for this Event (You can add the Selected Event with the Right Button).
* **Current Event**: The List of Events that have the Event (You can Remove the Selected Event with the Right Button).
* **(Local/Global) Event**: It will determine whether the Event will be Used in this Chart or in All.
* **Event (Active/Broke)**: It will determine if the Event is Active or not in this Chart.
* _**Special Cells**_: Special Cells Will Appear Depending on the Event
### > Buttons per Row <
* Voices: Activate or Deactivate the Voices of this Row.
* Playable: Will determine if this Row is Playable from Duel Mode.
* HitSounds: Activate or Deactivate the HitSounds of the Row.
### > New Buttons <
* Add Strum Button: Add a New Row to the Chart.
* Del Strum Button: Remove the current row from the chart.
* Information Button: It will display a small wiki about the Editor from the Engine itself.
### !! Shortcuts !!
* Wheel Scroll: Move the Section One Step.
* Wheel Scroll + Shift: Move the Section Half Step.
* Wheel Scroll + Control: Change the Note Size.
* Left Click on Selected Row: Place a Note.
* Right Click on a Row: Select That Row.
* E: Increase the Selected Note Length.
* Q: Decrease the Selected Note Length.
* E + Shift: Increase the Selected Note Hits.
* E + Shift: Decrease the Selected Note Hits.
* Left Arrow: Go to the Previous Section.
* Right Arrow: Go to the Next Section.
* Left Arrow + Shift: Go to the Previous Strum.
* Right Arrow + Shift: Go to the Next Strum.
* R: Go to the Top of the Section.
* R + Shift: Go to the Beginning of the Song.
* R + Control: Reset the Note Size.
## Character Editor
![Character Editor](https://github.com/Yirius125/FNF-Magic-Master-Engine-MAIN/blob/main/docs/img/MagicChars.PNG)
## Stage Editor
![Stage Editor](https://github.com/Yirius125/FNF-Magic-Master-Engine-MAIN/blob/main/docs/img/MagicStage.PNG)
## XML Editor
![XML Editor](https://github.com/Yirius125/FNF-Magic-Master-Engine-MAIN/blob/main/docs/img/MagicXML.PNG)