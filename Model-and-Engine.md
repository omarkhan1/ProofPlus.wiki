# Storymap

<img width="1151" alt="storymapofQuranAI" src="https://user-images.githubusercontent.com/73847157/218205718-f5408ee3-5a64-41ab-836c-1c09a6888b2c.png">

# Components
Front end of the app has the following components:
* Audio recorder (Calling Android API)
* User Interface, with three different pages:
  * Voice recording
  * Verse selection
  * Quran reader

The back end has the following components:
* Database of Quranic verses
* Soft clustering ML model

User mainly interact with the front end. The voice recorded by the recorder module is being sent to the back end to do soft classification. The three most probable category codes are then used to look up to get the verse text, which are sent to front end for rendering. After user made a selection, the frontend then sent another request to get the entire verse to display.

# Block Diagram
The block diagram is based on the above description of components.

![](https://github.com/omarkhan1/ProofPlus/blob/main/flowchart.png)

## Front end components
There are three pages, each feature a component. The signal sent from the back end always triggers a switch to the next page, while user can always manually switch back to recorder page.

### Front Page
There are two components in the front page. There is an audio recorder to record audio of Quran recitation, which is fed to the backend for audio matching and further processes. In addition, there will also be recommendations below it based on the most recited verse in the area.

#### Specifications for Audio Recorder
* In skeletal version, it is simply implemented with Android APIs and system recorder.
* When upgrading to MVP, there should be noise removal to some extent to simplify future steps.

#### Recommendation
The recommended verses are pushed by the back end. When users click on them, the app will directly jump to Quran reader page to view the entire chapter.

### Selection and Quran reader
* Skeletal: the display should be right-to-left, but the logic outside text display (i.e. button placement) must still be left-to-right.
* Diacritics, not commonly used in most modern Arabic texts, must be correctly displayed in MVP.

Main difficulties of both pages are display of Classical Arabic script. I am not sure if existing Android widgets and OpenType fonts may be used to give a satisfyingly enough typography, and if not, the implementation of TeX Quran package (https://ctan.org/pkg/quran) may be used as a reference.

## Back end components
### Voice comparison model
This model is trained from existing Quran recordings, and used to compare the recorded verse against them to get its possible locations in Quran. To accomodate the variable lengths of recording, an RNN model should be used. Results of this RNN model is confirmed by our self-implemented Python application, which directly compares recorded audio with downloaded complete Quran recitation. 

* Skeletal: The model is trained with a specific voice. Support for verses from Chapter 1 and 80-114 should be prioritized, as they are the shortest. After training, the raw output array of model is desired, to give the probability distribution of all verses.
* MVP: The model is fine-tuned with data from more recordings and more chapters.

### Quran Database
The database stores the text of all Quranic verses, with each one given a unique ID. It should be completed in Skeletal product.

### Recommendation model
The model collects the verses recorded by all users, and judge their popularity. Then, the system will recommend some verses for users to select, based on relative popularity and the progress of Islamic calendar, on which Quran reciting is based.