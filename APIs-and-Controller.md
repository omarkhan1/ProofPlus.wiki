# APIs and Controllers Documentation: 

To ensure seamless communication between the front-end and the engine, our application will make use of a RESTful API design. The following section describes the various APIs that will be utilized in our application:

Quran API: This API provides access to a large database of information related to the Quran, including verse translations, audio recitations, and related metadata. The API supports various query parameters that allow users to retrieve information on specific verses, including the verse text, chapter, and translation information.

Endpoint to Email Newsletter: This makes an API call to a backend server that adds emails passed into the endpoint to a database in which all entries are sent a newsletter weekly via a python script. https://github.com/omarkhan1/ProofPlus/blob/6710f16362d9f29b206be1ec19b65c26b2e2ecfa/frontend3/app/src/main/java/edu/umich/anauman/quranai/MainActivity.kt#L103-L132

Endpoint to Most Common Verses. This makes an API call to a server that keeps track of the most common verses in a given week. When a user clicks on a given verse after searching, it will pass that verse to the endpoint where a database is able to document which verses have been searched the most often that week. That information will then be presented in the weekly newsletter. 


In addition to the above APIs, our application will also make use of a custom-built controller that will manage the communication between the front-end and the engine. This controller will handle the following tasks:

Data retrieval and display: The controller will receive the relevant information from the Quran API and will then display it on the front-end for the user.

By utilizing these APIs and the custom-built controller, our application will ensure seamless communication between the front-end and the engine, providing users with an intuitive and seamless experience when capturing and processing Quranic audio recitations.




### List of APIs detailed 

Quran API  https://alquran.cloud/api

Endpoint to Email Newsletter: https://email-client.herokuapp.com/email

Endpoint to Most Common Verses:  https://email-client.herokuapp.com/verse

Go(version 1.18)  https://go.dev/dl/

federated learning references and data source https://ai.googleblog.com/2017/04/federated-learning-collaborative.html
