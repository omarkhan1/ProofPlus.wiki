# APIs and Controllers Documentation: 

To ensure seamless communication between the front-end and the engine, our application will make use of a RESTful API design. The following section describes the various APIs that will be utilized in our application:

Google Speech-To-Text API: This API will be used to convert the recorded audio into real-time Arabic text. The API accepts audio data in various formats, including FLAC, Linear16, and MULAW, among others. The API will then return the transcript of the audio in Arabic text format.

Quran API: This API provides access to a large database of information related to the Quran, including verse translations, audio recitations, and related metadata. The API supports various query parameters that allow users to retrieve information on specific verses, including the verse text, chapter, and translation information.

In addition to the above APIs, our application will also make use of a custom-built controller that will manage the communication between the front-end and the engine. This controller will handle the following tasks:

Audio recording: The controller will be responsible for starting and stopping audio recording, as well as for uploading the recorded audio to the Google Speech-To-Text API for processing.

Processing audio data: The controller will receive the processed audio data from the Google Speech-To-Text API, and it will then pass this data to the Quran API for further processing.

Data retrieval and display: The controller will receive the relevant information from the Quran API and will then display it on the front-end for the user.

By utilizing these APIs and the custom-built controller, our application will ensure seamless communication between the front-end and the engine, providing users with an intuitive and seamless experience when capturing and processing Quranic audio recitations.




### List of APIs detailed 

Quran API  https://alquran.cloud/api

Go(version 1.18)  https://go.dev/dl/

Google text-to-speech API https://cloud.google.com/speech-to-text?utm_source=google&utm_medium=cpc&utm_campaign=na-US-all-en-dr-bkws-all-all-trial-p-dr-1605212&utm_content=text-ad-none-any-DEV_c-CRE_553504919033-ADGP_Desk%20%7C%20BKWS%20-%20PHR%20%7C%20Txt%20~%20AI%20%26%20ML%20~%20Speech-to-Text_Speech%20to%20Text_General-KWID_43700066945310939-kwd-307155559603&utm_term=KW_google%20speech-ST_google%20speech&gclid=EAIaIQobChMIiM-ci9SL_QIVbvbjBx0xWgL9EAAYASAAEgIrc_D_BwE&gclsrc=aw.ds

federated learning references and data source https://ai.googleblog.com/2017/04/federated-learning-collaborative.html
