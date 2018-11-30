Manual for the CASAA Application for Coding Treatment Interactions (CACTI): A free, open-source program for rating client and provider speech.
Version 0.60.1.  This manual is currently under revision (30 Nov 2017).  Do not reference or redistribute without permission.


Jon M. Houck, Kevin A. Hallgren, Lisa H. Glynn, and Theresa B. Moyers
Center on Alcoholism, Substance Abuse, and Addictions
University of New Mexico
casaa.unm.edu

Overview
The CASAA Application for Coding Treatment Interactions (CACTI) was developed as an instrument to facilitate accurate, sequential parsing and coding of human verbal interactions.  CACTI has a simple interface for users to partition verbal interactions into discrete utterances that may then be coded by individual raters.  Coding data for each utterance, including the beginning and ending times, byte numbers, and rater codes, are stored sequentially in a tab-delimited text file that may then be processed for data analyses in statistical packages like GSEQ, SPSS, R, and SAS.
CACTI provides clear advantages over other coding software.  First, CACTI allows a user to code complex verbal behavior without the need for the speech to be transcribed manually, which can save money and time.  Second, CACTI saves all data digitally, which can be manipulated directly using other spreadsheet or statistical packages, thus reducing the cost and error associated with the manual data entry necessary for transcripts coded on paper.  Third, CACTI retains the temporal sequence of codes, thus allowing researchers to assess not only the frequency of behavior counts, but also the patterns of sequences in which the behavior occurs.  Fourth, CACTI 0.60.1 allows coders to evaluate sessions “on the fly”, without requiring an additional pre-parsing step. For systems with a limited number of codes, CACTI may successfuly be used “live” during sessions.
CACTI is free and open-source, per the terms of the GNU Public License: http://www.gnu.org/licenses/gpl-3.0.txt.  Anyone is free to download, modify, and redistribute the software and source code, which are currently available at https://github.com/jling-NM/CACTI/releases. Prior versions are currently available at https://code.google.com/p/ctcsu-player/.  Note that this software is unsupported by UNM CASAA.
CACTI was initially developed by Alex Manuel, a computer scientist at the University of New Mexico, and Carl Staaf, a consultant at Robot Super Brain, in conjunction with Drs. Theresa B. Moyers and Jon M. Houck of the UNM Center on Alcoholism, Substance Abuse, and Addictions with funding from NIDA R01DA021227.  Versions after 0.10 were developed by Josef Ling in conjunction with Jon Houck with funding from NIMHD R01MD009708.
Top 10 reasons to use the CACTI
    1. Reduces money and time spent on transcription of lengthy interactions
    2. Stores all data digitally, thus reducing error and time associated with manual data-entry
    3. Is open source software, and thus free to use, edit, or redistribute for anyone and no entity profits off of its use
    4. Store sequential information for each utterance, allowing for more sophisticated data analyses than simple frequency counts
    5. Is easy to use
    6. Saves paper necessary for printing lengthy transcribed conversations
    7. Is adaptable to be edited to work with most coding systems, including those that use behavior counts and global Likert-type ratings
    8. Is developed by social scientists, for social scientists
    9. Is Java-based, and thus should run nearly uniformly across operating systems
    10. Coding interactions does not require pre-parsing, and utterance-by-utterance inter-rater reliability can easily be computed using an alignment kappa available in freely-available software packages such as the General Sequential Querier (GSEQ).
Interface
Coding GUI using MISC 2.5 codes.

 
Global Ratings GUI


Basics
Installing the Software
Proper use of the software requires that machines are updated with the most current version of Java, which can be downloaded for free at http://www.java.com.  The latest software release and source code may be downloaded at https://github.com/jling-NM/CACTI/releases . CACTI is available as a cross-platform Java .jar file, a Mac OSX-compatible .dmg file, and as a Windows-compatible .exe file.
To open the software, double click on the CACTI file.  
General Format of the Software
Two basic coding procedures are available: behavior coding and global coding.  Global scoring may be done irrespective of whether a file has been coded.  The sequence in which global scoring is performed can thus be determined by the research protocol for the given study.  
Behavior coding: During the behavior coding process, a single categorical language code is assigned to each utterance.  Each utterance is assigned a code.
The codes used during the behavior coding process will depend on the coding system employed for a given research study.  For example, using a coding system may dictate that the utterances “[1] You must miss having your children at home.  [2] When was the last time you saw them?” would be coded as a [1] therapist complex reflection, neutral and a [2] therapist closed question.  
Global ratings: Global ratings are meant to capture the gestalt of an entire session or recording, using multiple ratings provided on Likert-type scales.  They may be adjusted throughout the listening period of a recording or may be assigned at the end.
Playing an audio file without coding: The CACTI software may be used to play an audio file without coding or parsing (akin to a simple media player).  To play an audio file without the intention of coding, select File > Load audio file… and select the audio file you wish to play.
File formats for behavior coding: Waveform Audio Format (WAV or WAVE) and MPEG-4 Part 14 audio-only (.M4A or MP4) files have been tested using and are found to work for all aspects of the software.  WAV format is advantageous because it contains a constant number of bytes per second, which tracks both the time stamp and the byte number for parsing and behavior coding.  M4A does not necessarily have a constant number of bytes per second, and parsing and behavior code decisions may be less precise when using M4A files.  However, any inconsistencies would be very small, on the order of tenth of a second or less.
Customizing CACTI for your coding system
Before behavior coding, a user will need to customize CACTI to read the coding system they’re using for their study.  CACTI allows users to customize behavior codes and global ratings.  
The GUI can be changed by editing the userConfiguration.xml file included with the software.  This file should be edited in a text editor such as Windows Notepad, GNU Emacs, or another simple text-editing program, NOT with a word processor such as Word or WordPad.  The userConfiguration.xml file is loaded automatically when CACTI starts, and therefore CACTI must be restarted for any changes in userConfiguration.xml to take effect.  If CACTI cannot automatically locate the userConfiguration.xml file, the .xml can be loaded manually using the CACTI File menu (File  Load User Config).  Before making changes to this file, we recommend saving an unchanged copy of this file that the user may revert to in case of any unidentifiable errors.
A list of keywords that allow users to modify CACTI via userConfiguration.xml is included below.
XML keyword
Description
Arguments
<code>
Declares a behavior code 
name: Character identifier appearing on interface and .casaa file
value: Numeric identifier appearing in .casaa file
<button>
Places a declared behavior code on the interface as a button
code: name of code to appear (must match a name in <code>)
key: shortcut key, e.g., “s”, “ctrl s”, “ctrl shift s”
<group>
Groups multiple behavior codes under one button
label: Label appearing on interface for group of buttons
<codeControls>
Declares that codes are to be placed on the interface
panel: Specifies which side of screen code will appear on, “left” or “right”
label: Specifies the label to appear on the interface for the set of behavior codes
<global>
Declares a global rating 
name: Character identifier appearing in .casaa file
label: Label appearing on interface
value: Numeric identifier appearing in .casaa file
defaultRating: Value on Likert scale that appears by default when a new file is coded
minRating: Minimum value on likert scale
maxRating: Maximum value on likert scale
<slider>
Places a declared global rating on the interface as a slider
slider: Name of global that is to appear (must match a name value in <global> code)
<globalControls>
Declares that global ratings are to be placed on the interface 
panel: Specifies which side of screen global rating will appear on, “left” or “right”
label: Specifies the label to appear on the interface for the set of global controls
<row>
Begins a new row when placing buttons
none
<spacer/>
Placeholder to leave empty space on the behavior coding or global ratings interface
none


General structure of userConfiguration.xml
The userConfiguration.xml file is organized as an XML file with all customizable components placed within XML tags.  The XML file must begin with <userConfiguration> and end with </userConfiguration>.  Comments may be made using standard HTML commenting syntax: <!-- Example of a comment-->.
Customizing behavior codes and subcodes
Behavioral codes must first be initially declared, after which the Graphical User Interface (GUI) must be setup to have the codes displayed as buttons.
Behavioral codes are declared within the <codes> </codes> XML tag.  Each code is declared with the following elements:
    • name: a unique string code name 
    • value: a unique integer value associated with that code

Example:
    <codes>
        <code name="CQ0" value="11"/>
        <code name="OQ0" value="14"/>
        <code name="SR-" value="18"/>
        <code name="SR0" value="19"/>
        <code name="SR+" value="20"/>
    </codes>

The above syntax declares five codes that can subsequently be setup to be displayed on the GUI.

Once each code has been declared, the user must establish how the buttons for these codes are to be displayed on the GUI.  CACTI allows users to choose whether particular code buttons are to appear on the left or right panels, how these buttons are arranged in rows, and how multiple codes may be subsumed under one button (optional).  The behavioral coding GUI is setup for each panel (left or right) using the <codeControls> </codeControls> XML tag.  <codeControls> has the following elements: 
    • panel: must be “left” or “right” to indicate the setup for either panel
    • label: specifies a label to appear on the GUI for each panel

Buttons are arranged in rows within the <codeControls> tag by using the <rows> </rows> XML tag, which delineates each row of codes.  The <button/> XML tag is used between the <rows> </rows> tag to list each button that should appear in that row and specifies which code (declared above) the button corresponds to.  The <button/> tag has the following elements:
    • code: must be included for each button and corresponds with the code name declared above
    • key (optional): allows users to select keyboard shortcuts for that button.  Examples include “N”, “shift N”, and “shift ctrl N”.

Multiple codes may be subsumed under a single button by placing multiple <button/> tags within a <group> </group> tag.  For example, if a coding system specifies that certain behavior codes also must have a subcode for the valence or magnitude of that behavior code, it may be appropriate to place the subcodes within one common group.  
The <spacer/> tag will create blank space with an empty column in the current row.
Example:
<codeControls panel="left" label="Therapist">
        <row>
            <button code="CQ0" key="C"/>
            <button code="OQ0" key="O"/>
        </row>
        <row>
            <spacer/>  <!-- blank space on GUI -->
            <group label="SR">
                <button code="SR-" key="shift A"/>
                <button code="SR0" key="ctrl shift S"/>
                <button code="SR+" key="D"/>
            </group>
        </row>
</codeControls>

The above syntax specifies the setup for the left panel of the behavior coding GUI, which will be labeled as “Therapist”, presumably because it contains buttons for therapist behavior codes.  Buttons for the codes CQ0 and OQ0 will be displayed separately in the first row.  Buttons for SR-, SR0, and SR+ will be displayed under one button in the next row labeled SR, which upon clicking, will allow users to select the appropriate SR-, SR0, or SR+ code.  The buttons may also be activated by using the C, O, shift+A, ctrl+shift+S, or D keyboard shortcuts as specified.

Resulting code layout from above syntax
Customizing global ratings
Like behavior codes, global ratings must first be initially declared, then setup to be displayed on the global coding GUI.
Global ratings are declared within the <globals> </globals> XML tag.  Each global rating is declared with the following elements:
    • name: a unique string name for that global rating
    • label: a label to appear on the GUI for the global
    • value: a unique integer value corresponding with the global name
    • minRating (optional): The minimum rating displayed on the Likert-type scale.  The default is 1.
    • maxRating (optional): The maximum rating displayed on the Likert-type scale.  The default is 5.
    • defaultRating (optional): The default rating assigned to this code.  The default is 1.

Example:
<globals>
  <global name="ACC" label="Acceptance" value="0" defaultRating="3"/>
  <global name="EMP" label="Empathy" value="1" defaultRating="3"/>
  <global name="SEL" label="Self Exploration" value="6" defaultRating="1" minRating="1" maxRating="10"/>
</globals>

The above syntax declares three global rating variables, ACC, EMP, and SEL.  ACC and EMP use the default 1 to 5 Likert-type scale, and SEL uses a 1 to 10 Likert-type scale.
Once each global rating has been declared, the user must establish how the sliders for these global ratings are to be displayed on the GUI.  CACTI allows users to choose whether particular global ratings are to appear on the left or right panels and the order that they should appear in.
The <globalControls> </globalControls> tag allows users to place global ratings on the GUI.  Users must specify a left or right panel for placing global-rating scales.  Global-rating scales are placed using the <slider/> tag, specifying which global is to be placed using the global element, which must correspond with a global rating declared above.  The <spacer/> tag may be placed to add blank space, manifested as an empty row in the current panel.
Example:
    <globalControls panel="left">
        <slider global="ACC"/>
        <slider global="EMP"/>
        <spacer/>  <!-- blank space on GUI -->
        <slider global="SEL"/>
    </globalControls>

The above syntax places three global ratings for ACC, EMP, and SEL in the left panel.
Coding an audio recording
Coding an audio file
To code an audio file, select New Coding Session from the Code Utterances menu, then select the audio (.WAV or .M4A) file you wish to code.  A new Name New CASAA File window will appear with a .casaa file name that is automatically created from the audio file name.  This name can be changed by the user to include, for example, the date coded and the initials of the coder.  The .casaa file is updated automatically each time a code is entered.
Press the Play/Pause button to begin audio playback.
Press any of the code buttons on the GUI to enter a code for the utterance that is currently playing.  Codes may be entered in the middle of an utterance while the audio from the utterance is currently being played, or at the end of an utterance once it has been fully heard.  
If multiple codes are entered within a single utterance, the last code entered will be kept, thus a code may be changed by pressing the new coding option as long as the playback remains in the same utterance.
The CACTI coding interface will display the timing information and code for the last coded utterance, as well as a timeline containing the most recent utterances.  for the utterances immediately before and after the current utterance.
A user may continue coding an unfinished .casaa file by selecting Resume Coding Session from the Code Utterances menu.
Coding Commands
    • Play/Pause: Plays or pauses the loaded audio.
    • Replay: Backs up the audio playback to the beginning of the current utterance without changing any coding information.
    • Uncode: Deletes the last code that was entered and continues playback.
    • Uncode/Rewind:  Deletes the last code that was entered and moves the audio playback to the beginning of that utterance.
    • Playback slider:  Can be dragged throughout the audio recording to change the playback position.  Moving the playback slider also moves the timeline.
    • Volume slider: Changes the volume of the audio playback on a scale of 1 (highest) to 0 (mute).
    • Playback speed slider: Changes the speed of the audio playback on a scale from normal (1.0) to double-speed (2.0). We recommend against exceeding a speed of 1.2 for sequential coding.  Increase speed above 1.0 at your own risk; it may be difficult to accurately gauge tone of voice that may differentiate between behaviors.  In addition, when coding globals it can be difficult to detect deliberate pauses or awkward silences.
    • Various Behavior Codes: Behavior codes and subcodes that may be entered for each utterance.  These may be changed by editing the userConfiguration.xml file, as described above.
Editing codes in the CACTI GUI
During coding, any code visible on the timeline can be changed.  To edit a particular code on the timeline, simply click on it with the mouse.  The arrow for that code will change from clear to solid.  Then click the button for the correct code.   The code will change to the new code, and the arrow for that code on the timeline will change from solid to clear.  Client codes can be changed to therapist codes, and vice versa.  Clicking a code on the timeline automatically pauses playback in CACTI; you do not need to press the Play/Pause button first.
Assigning global ratings
To assign global ratings for an audio file, select Score from the Global Ratings menu, then enter the file name of the .globals file to be created.  If an audio file has not yet been loaded, the Open Audio File will open so that you can select a file to play.
Press Play/Pause to begin the audio playback.  Global rating variables with Likert response options may be adjusted by selecting a radio button for each global rating.  Only integer values may be assigned for global ratings.  Global ratings are written to the .global file automatically and can be changed at any time during playback.  
Keyboard shortcuts
To simplify coding and reduce fatigue, keyboard shortcuts are available for many common functions.
Load audio file: Ctrl+F
Load CASAA file: Ctrl+C
Load user configuration file: Ctrl+U
Quit the CACTI program: Ctrl+Q
New coding session: Ctrl+S
Resume coding session: Ctrl+R
Score global ratings: Ctrl+G
The final three keyboard shortcuts can be changed by the user.  Settings for these user-selectable keyboard shortcuts may be accessed under Settings > Keyboard Shortcuts.  Keyboard shortcuts can use any letter (a-z) or digit (0-9) in combination with the shift key.  The default settings are:
Uncode:  Shift+U.
Replay:  Shift+Y
Uncode/Rewind:  Shift+I
File structures
An explanation of the file structures for .casaa and .globals files are provided below.  In addition, considerations that need to be accounted for during on-the-fly editing are also described.
Each of the file types can be opened, edited, and saved in Notepad or another simple text-editing program.  Files are tab-delimited and therefore may also be read by spreadsheet programs such as Excel for data analysis; however, we recommend using Notepad or another simple text-editing program when manually editing CACTI files in order to best preserve their readability by CACTI.
The beginning line for each file indicates the location and file name for the audio file associated with the utterances or codes entered.  The audio file location or name may be edited manually by changing this line:
Audio File:	C:\wave 1 sessions\Session12.wav
.casaa file structure
Coding data are stored in files with the extension “.casaa”.  Each utterance is recorded sequentially on a separate line in the .casaa file.  For each utterance, the software records the clock time of the utterance (i.e., button press) rounded to the nearest tenth of a second, a number corresponding to the language code for that utterance, and the letter abbreviation for the behavior code, each separated by tabs.
[time	numcode char code]
0:00:07.3	11	CQ0
0:00:15.8	44	FN
0:00:17.2	9	GI

Note that the software records two variables reflecting behavior codes, one a numeric code and one a string code.  When changing the .casaa files by manually editing a code that was entered, it is important to make sure that both the numeric and string identifiers are changed together (note that it is also possible and easier to change these within the GUI).  For example, if a user wishes to change utterance 2 to CQ0, they must change the string code from FN to CQ0, and change the numeric code from 44 to 11:
[time	numcode char code]
0:00:07.3	11	CQ0
0:00:15.8	44	CQ0
0:00:17.2	9	GI

.global file structure
Data from global ratings are stored in files with the .global extension.  Individual global rating names are indicated, followed by a tab and the Likert rating entered for that global rating. Any notes are listed under Notes at the end of the file:
ACC:	4
EMP:	4
SEL:	5
NOTES: Excellent example of empathy about five minutes in.
Data analysis
Readers interested in further details about sequential analysis may wish to consult Roger Bakeman and Vicenç Quera’s Sequential Analysis and Observational Methods for the Behavioral Sciences, published in 2011 by Cambridge University Press (ISBN: 978-0521171816). We have provided a basic routine to reformat sets of .casaa files to facilitate data analysis.  The most current version of this MATLAB script, GetCASAA, may be downloaded from https://code.google.com/p/ctcsu-player/downloads/list.  This routine will collect codes into an .SDS file suitable for lag-sequential analysis using the General Sequential Querier (GSEQ: http://www2.gsu.edu/~psyrab/gseq/index.html).  Sample GSEQ commands are available from the same location.  It will also produce a tab-delimited file with counts for each behavior code (coding variables in columns × recordings in rows), which can be imported into analysis programs including Excel, R, SAS, and SPSS.  This routine may also be compatible with the open source MATLAB alternative Octave (https://www.gnu.org/software/octave/), although this has not been tested.  
 
Known issues
While coding an .m4a file for inter-rater reliability, the times for each utterance don’t match between coders..
This behavior is by design.  Because CACTI 0.60.1 does not require pre-parsing, each rater’s codes are independent.  Inter-rater reliability can be computed using an alignment kappa in packages like the General Sequential Querier (GSEQ).
Of particular concern for researchers with large amounts of audio data, WAV files are considerably larger than M4A files.  However, given that hardware for storing large volumes of data are becoming cheaper, larger in capacity, and smaller in physical size, this issue may becoming less of a concern.  For example, in our lab, the WAV files we code are 10 times larger than M4A files of the same duration would be, and a typical 50-minute WAV recording may require 500 MB of disk space.  With files of this size, we are able to save 1000 50-minute recordings onto a single 500 GB external hard drive that can be purchased for well under $100.
This issue does not affect the assignment of global ratings to audio files; there is no difference between M4A or WAV formats for purposes of assigning global ratings. 
Fitting buttons on screen
There is no limit to the number of codes or global ratings that may be used with CACTI.  However, limited screen space may limit the number of codes or global ratings that can fit on the screen at once.  Therefore, smaller computer screens may be particularly affected by this limitation.  Typically, having too many behavior codes or global ratings will cause the CACTI GUI to be too tall to fit on the monitor.  For behavior codes, this may be overcome by increasing the number of buttons per row (i.e., sacrificing height for width), or by using the <group> tag to subsume multiple behavior codes under one button, thereby decreasing the amount of space they take up.  CACTI can easily accommodate 60 codes (for example, 30 therapist codes and 30 client codes) at common screen resolutions.  Spacing for global ratings may be adjusted by ensuring that both the left and right panels have global ratings assigned to them; however, multiple global ratings cannot be subsumed under one button like behavior codes can.  In coding systems with very large numbers of global ratings, CACTI may be unsuitable.  