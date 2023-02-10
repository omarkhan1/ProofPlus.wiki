# Front end

Go to /frontend/quran.ai/ in the github repo and double-click quran.kotlinproj to open the Kotlin project. On the right-bottom of the screen the user can hit a mic icon to recite and it appears in real time on the app UI. Then the user can click "done" button at the right-bottom of the screen to search for matches. The user can receive multiple matches and they can click on one to navigate to a surah view and continue reading from there. 

# Back end

The user may clone the github repo to local to run the app through their chosen server.

Open up a new bash terminal through the current directory (cd quran.ai/backend)

A python virtual environment is necessary for package usage (python3 -m venv env)

The user should activate your python virtual environment by themselves (source env/bin/activate)

Install the necessary dependencies with "pip install -r requirements.txt"

The user can use the sentiment analysis model (python3 sentimentanalysis/svc.py) to verify that the sentimentanalysis folder has the file model.sav in it

Run the server with command "python3 app.py"

# Third-Party Dependencies

Quran API  https://alquran.cloud/api

Google text-to-speech API https://cloud.google.com/speech-to-text?utm_source=google&utm_medium=cpc&utm_campaign=na-US-all-en-dr-bkws-all-all-trial-p-dr-1605212&utm_content=text-ad-none-any-DEV_c-CRE_553504919033-ADGP_Desk%20%7C%20BKWS%20-%20PHR%20%7C%20Txt%20~%20AI%20%26%20ML%20~%20Speech-to-Text_Speech%20to%20Text_General-KWID_43700066945310939-kwd-307155559603&utm_term=KW_google%20speech-ST_google%20speech&gclid=EAIaIQobChMIiM-ci9SL_QIVbvbjBx0xWgL9EAAYASAAEgIrc_D_BwE&gclsrc=aw.ds

Go(version 1.18)  https://go.dev/dl/

federated learning references and data source https://ai.googleblog.com/2017/04/federated-learning-collaborative.html

# Novel Functionality

federate learning: 
Definition: A machine learning process which enables mobile phones to collaboratively learn a shared prediction model while keeping all the training data on device. 
Process: Our app first downloads the current model and feeds it with our mobile device data, such as the user's favorite chapter, and update the model with this data. 





