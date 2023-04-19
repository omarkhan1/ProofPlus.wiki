# APIs and Controllers Documentation:

To ensure seamless communication between the front-end and the engine, our application will make use of a RESTful API design. The following section describes the various APIs that will be utilized in our application:

## Quran API
This API provides access to a large database of information related to the Quran, including verse translations, audio recitations, and related metadata. The API supports various query parameters that allow users to retrieve information on specific verses, including the verse text, chapter, and translation information. This API is used to provide the Arabic text for each verse that the model returns and to get the verse number between 0 and 6236 when given a chapter and verse number.
https://github.com/omarkhan1/ProofPlus/blob/8eb32a0d15225c6e634f02a2188960c60f966d87/QuranAI/app/src/main/java/edu/umich/anauman/quranai/MainActivity.kt#L279-#L283

## Add Email (`GET` at https://email-client.herokuapp.com/email)
Takes as input json of the form ```{"email": email_id}```, where `email_id` is a string storing the email that one wants to add to the database for storing emails for sending weekly emails about the most popular verses of the week. The API should return `null` when called correctly.
https://github.com/omarkhan1/ProofPlus/blob/8eb32a0d15225c6e634f02a2188960c60f966d87/QuranAI/app/src/main/java/edu/umich/anauman/quranai/MainActivity.kt#L105-#L134

## Increase Verse Count (`POST` at https://email-client.herokuapp.com/verse)
Takes as input json of the form ```{"verse": verse_id}```, where `verse_id` is an int storing the verse number (between 0 and 6236) that the user has clicked on. This then increments the count for that verse in the database for storing verse counts so that it can be seen at the end of the week which verses have been the post popular. The API should return `null` when called correctly.
https://github.com/omarkhan1/ProofPlus/blob/8eb32a0d15225c6e634f02a2188960c60f966d87/QuranAI/app/src/main/java/edu/umich/anauman/quranai/MainActivity.kt#L283-#L295

## Predict Verse (`POST` at https://proof-plus.herokuapp.com/predict)
Takes as input a an mp3 file of a user's recitation. The machine learning model is then run on the file to predict what verse it is, and the model returns the three most probable verses with their associated probabilities. An example of a successful output is
```
{
	"location_1": {
		"chapter": 85,
		"prob": "0.31621125",
		"verse": 22
	},
	"location_2": {
		"chapter": 81,
		"prob": "0.071159154",
		"verse": 5
	},
	"location_3": {
		"chapter": 89,
		"prob": "0.055273023",
		"verse": 23
	}
}
```
If there is no file sent or the file is not an mp3 or the model is too unsure of what verse it is, the API will return probabilities of all 0 denoting the error, so the user will receive
```
{
	"location_1": {
		"chapter": 0,
		"prob": "0",
		"verse": 0
	},
	"location_2": {
		"chapter": 0,
		"prob": "0",
		"verse": 0
	},
	"location_3": {
		"chapter": 0,
		"prob": "0",
		"verse": 0
	}
}
```
https://github.com/omarkhan1/ProofPlus/blob/8eb32a0d15225c6e634f02a2188960c60f966d87/QuranAI/app/src/main/java/edu/umich/anauman/quranai/SendAudio.kt#L20-#L48

## Controller
In addition to the above APIs, our application will also make use of a custom-built controller that will manage the communication between the front-end and the engine. This controller will handle the following tasks:

### Data Retrieval and Display
The controller will receive the relevant information from the Quran API and will then display it on the front-end for the user.

## List of APIs detailed 
* Quran API: https://alquran.cloud/api
* Add Email: https://email-client.herokuapp.com/email
* Increase Verse Count: https://email-client.herokuapp.com/verse

By utilizing these APIs and the custom-built controller, our application will ensure seamless communication between the front-end and the engine, providing users with an intuitive and seamless experience when capturing and processing Quranic audio recitations.
