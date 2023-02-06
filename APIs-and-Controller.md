
## ### APIs and Controllers Documentation: 

To ensure seamless communication between the front-end and the engine, our application will make use of a RESTful API design. The following section describes the various APIs that will be utilized in our application:

Google Speech-To-Text API: This API will be used to convert the recorded audio into real-time Arabic text. The API accepts audio data in various formats, including FLAC, Linear16, and MULAW, among others. The API will then return the transcript of the audio in Arabic text format.

Quran API: This API provides access to a large database of information related to the Quran, including verse translations, audio recitations, and related metadata. The API supports various query parameters that allow users to retrieve information on specific verses, including the verse text, chapter, and translation information.

In addition to the above APIs, our application will also make use of a custom-built controller that will manage the communication between the front-end and the engine. This controller will handle the following tasks:

Audio recording: The controller will be responsible for starting and stopping audio recording, as well as for uploading the recorded audio to the Google Speech-To-Text API for processing.

Processing audio data: The controller will receive the processed audio data from the Google Speech-To-Text API, and it will then pass this data to the Quran API for further processing.

Data retrieval and display: The controller will receive the relevant information from the Quran API and will then display it on the front-end for the user.

By utilizing these APIs and the custom-built controller, our application will ensure seamless communication between the front-end and the engine, providing users with an intuitive and seamless experience when capturing and processing Quranic audio recitations.




# List of APIs detailed 

Quran API  https://alquran.cloud/api

Go(version 1.18)  https://go.dev/dl/

Database of Quranic verses  https://quranenc.com/en/home

Audio recorder (Calling Android API) https://developer.android.com/reference/android/media/MediaRecorder

federated learning references and data source https://ai.googleblog.com/2017/04/federated-learning-collaborative.html
