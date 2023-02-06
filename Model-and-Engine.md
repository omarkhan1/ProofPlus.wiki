Storymap copy
(TBD)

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

## Audio Recorder
It is implemented using Android APIs and system recorder. There should be noise removal to some extent to simplify future steps.