## UI/UX Flow Map

![image](https://user-images.githubusercontent.com/73867753/226400356-ee182aa1-8209-4fe0-972a-ec49aee2da2c.png)

Figma Prototype: https://www.figma.com/file/pNVDkRF3nW8ijwaXnkjfih/Prototyping-in-Figma?node-id=0-1

## UI/UX Design:

### Audio Recording 

![image](https://user-images.githubusercontent.com/73867753/226403582-eb29d9e3-1bbc-4c35-9abf-d4420070063f.png)

The record screen includes the app name, logo, and a clear mic button.

To record, the user simply [hits the mic button](https://github.com/omarkhan1/ProofPlus/blob/main/QuranAI/app/src/main/java/edu/umich/anauman/quranai/MainActivity.kt#L138). Then the phone will [request permission](https://github.com/omarkhan1/ProofPlus/blob/main/QuranAI/app/src/main/java/edu/umich/anauman/quranai/MainActivity.kt#L76) to record from the user, and [start recording.](https://github.com/omarkhan1/ProofPlus/blob/main/QuranAI/app/src/main/java/edu/umich/anauman/quranai/MainActivity.kt#L337)

Once the user starts recording, a red dot shows up on the screen next to a timer that [shows the elapsed time,](https://github.com/omarkhan1/ProofPlus/blob/main/QuranAI/app/src/main/java/edu/umich/anauman/quranai/MainActivity.kt#L393) along with a red square to stop the recording. After they hit the button, it gets grayed out and only the stop button is able to be clicked. In our usability tests, we found that users had issues with figuring out whether or not to hold the button and how to even start recording. To make the recording process as easy as possible, we removed the other content on the page and put a single button for the mic. Removing the clutter of text and buttons on the screen should resolve the issues our users were having.

After the recording is finished, a screen pops up that notifies the user that the audio is being processed. There are also recommended verses that show up on the screen while the user waits for the processing.

[Code](https://github.com/omarkhan1/ProofPlus/blob/f5cd60b7bd9e085d7f71ba82a8fe0ebba6217273/QuranAI/app/src/main/java/edu/umich/anauman/quranai/MainActivity.kt#L138)

### Search Results 

![image](https://user-images.githubusercontent.com/73867753/226404305-2db47c04-a4b3-43c9-9286-c2a699644ffa.png)

After the audio is done being processed, the screen will [show the top matches to the audio recording in a popup,](https://github.com/omarkhan1/ProofPlus/blob/main/frontend2/app/src/main/java/edu/umich/anauman/quranai/MainActivity.kt#L88) with the maximum number being three. Each item is displayed with both chapter and verse number, and [a snippet for its beginning.](https://github.com/omarkhan1/ProofPlus/blob/main/QuranAI/app/src/main/java/edu/umich/anauman/quranai/MainActivity.kt#L174-L223) If they selected the wrong verse, they have the option to go back to the list and select another verse. Once the verse has been confirmed, they are [brought to the last screen](https://github.com/omarkhan1/ProofPlus/blob/de68ecdce77d102e885b9733572f64f9d12ef592/frontend2/app/src/main/java/edu/umich/anauman/quranai/MainActivity.kt#L99) to read the corresponding section of Quran.

[Code](https://github.com/omarkhan1/ProofPlus/blob/23f356b28f457ca53d9e14e6befbb460c868755f/QuranAI/app/src/main/java/edu/umich/anauman/quranai/MainActivity.kt#L155)

### Query information 

![image](https://user-images.githubusercontent.com/73867753/226404564-2bad76a8-70f1-487e-826f-7d40c471208c.png)

The display screen shows the verse that was confirmed by the user on the last screen, [utilizing exiting Quran API.](https://github.com/omarkhan1/ProofPlus/blob/de68ecdce77d102e885b9733572f64f9d12ef592/frontend2/app/src/main/java/edu/umich/anauman/quranai/SendAudio.kt#L47) The user has options to read, listen, or make a note about the verse, [as features granted by the web browser.](https://github.com/omarkhan1/ProofPlus/blob/main/QuranAI/app/src/main/java/edu/umich/anauman/quranai/ReaderViewActivity.kt#L44-L55) All these options are clear to the user by the placement of the large text displaying the verse and the buttons giving the option to listen or make a note.

[Code](https://github.com/omarkhan1/ProofPlus/blob/23f356b28f457ca53d9e14e6befbb460c868755f/QuranAI/app/src/main/java/edu/umich/anauman/quranai/ReaderViewActivity.kt#L17)

### Weekly Newsletter Sign up 

![image](https://user-images.githubusercontent.com/73867753/226404834-c92a74dd-d932-47b3-b15a-2956eb06ae0c.png)

After a user completes their first search query, the platform will display a page that asks the user [if they would like to sign up](https://github.com/omarkhan1/ProofPlus/blob/main/QuranAI/app/src/main/java/edu/umich/anauman/quranai/MainActivity.kt#L105) to join the weekly newsletter. The user has options to opt in (yes!) or opt out (no) of the program. These options are clearly marked for the user and the language makes the intent for each option clear. We put the yes button before the no button for simplicity and intuitive design. 

[Code](https://github.com/omarkhan1/ProofPlus/blob/23f356b28f457ca53d9e14e6befbb460c868755f/QuranAI/app/src/main/java/edu/umich/anauman/quranai/MainActivity.kt#L105)



