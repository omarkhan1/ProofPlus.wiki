# Storymap

<img width="1080" alt="1a" src="https://user-images.githubusercontent.com/73847157/218907996-776deb66-d08c-4e92-af8a-90c65070ab3a.png">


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

## Block Diagram
The block diagram is based on the above description of components.

![](https://github.com/omarkhan1/ProofPlus/blob/main/flowchart.png)

## Frontend
There are three pages, each feature a component. The signal sent from the back end always triggers a switch to the next page, while user can always manually switch back to recorder page.

### Front Page
There are two components in the front page. There is an audio recorder to record audio of Quran recitation, whose recorded content is [fed to the backend for audio matching and further processes.](https://github.com/omarkhan1/ProofPlus/blob/de68ecdce77d102e885b9733572f64f9d12ef592/frontend2/app/src/main/java/edu/umich/anauman/quranai/SendAudio.kt#L17-L42) In addition, there will also be recommendations below it based on the most recited verse in the area.

#### Specifications for Audio Recorder
* In skeletal version, it is simply implemented with Android APIs and system recorder.
* When upgrading to MVP, there should be noise removal to some extent to simplify future steps.

#### Recommendation
The recommended verses are pushed by the back end. When users click on them, the app will directly jump to Quran reader page to view the entire chapter.

### Selection and Quran reader
* Skeletal: the display should be right-to-left, but the logic outside text display (i.e. button placement) must still be left-to-right.
* Diacritics, not commonly used in most modern Arabic texts, must be correctly displayed in MVP.

Main difficulties of both pages are display of Classical Arabic script. Fortunately, existing web browsers can already solve the challenge, so it is used in our product.

When user clicks on a verse, [a message is sent to the backend](https://github.com/omarkhan1/ProofPlus/blob/main/QuranAI/app/src/main/java/edu/umich/anauman/quranai/MainActivity.kt#L283) to generate the popularity data of each verse.

## Backend
### Voice comparison model
This model is trained from existing Quran recordings, and used to compare the recorded verse against them to get its possible locations in Quran. An RNN model is used to accommodate the varying lengths of recording. The source of training data we use is located [here.](https://everyayah.com/recitations_ayat.html)

* Skeletal: The model is [trained with a subset of the above data.](https://github.com/ethanconcannon/ProofPlus/blob/main/data_train/model_train.py#L45) When using the model, the [MP3 data from the front end is received](https://github.com/omarkhan1/ProofPlus/blob/main/backend/app.py#L15) and the wave, [decompressed and unified in sample rate and the number of channel,](https://github.com/omarkhan1/ProofPlus/blob/main/backend/predictor.py#L18) is fed into the model. The raw output array is interpreted as probability for a recording to match to each of 6236 verses, and [The max three are selected.](https://github.com/omarkhan1/ProofPlus/blob/main/backend/predictor.py#L74-L88)
* MVP: The model is fine-tuned with data from more recordings and more chapters.


![Structure of neural network used](https://user-images.githubusercontent.com/34878339/232897288-d3dabfca-988d-4739-8e0a-59a09af93372.png)

### Quran Verse Offset Data
The backend contains an array that stores the count of verses from the beginning of Quran to the start of each chapter. This offset array is used to convert category index as model output, which is one integer, into appropriate chapter and verse numbers.

### Recommendation model
When user clicks on a verse, [a message is received](https://github.com/omarkhan1/ProofPlus/blob/main/email_feature/app.py#L29) to increase the popularity count of the verse.

The click numbers for each verse, as well as the emails of people who enroll in weekly newsfeed, is stored in the database. On each weekend, the backend [retrieves the necessary information from it](https://github.com/omarkhan1/ProofPlus/blob/main/email_feature/sender.py#L55) and [send emails to users who have registered,](https://github.com/omarkhan1/ProofPlus/blob/main/email_feature/sender.py#L71)