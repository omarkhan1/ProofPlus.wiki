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

Nylas API https://info.nylas.com/email.html?utm_source=google&utm_medium=paidsearch&utm_campaign=112022-email-p1-search&utm_source=google&utm_medium=cpc&utm_campaign=18856280792&utm_content=144385141418&utm_term=email%20api&gclid=CjwKCAiA85efBhBbEiwAD7oLQIchbUz7HRGXJghXstSG5oCHFibS_INgbT7vNv-8Hgg31dAAy3ZF3xoCF5wQAvD_BwE

Go(version 1.18)  https://go.dev/dl/

Spotify https://open.spotify.com/artist/18uksVK8OCPulqApVcmVRr

federated learning references and data source https://ai.googleblog.com/2017/04/federated-learning-collaborative.html

# Novel Functionality

self-implemented audio comparison system:
Enabled by Python, we implement audio comparison system to compare human-recorded audio and downloaded Quran recitation. This is helpful to us to locate the chapter and verse number. 

federate learning: 
Definition: A machine learning process which enables mobile phones to collaboratively learn a shared prediction model while keeping all the training data on device. 
Process: Our app first downloads the current model and feeds it with our mobile device data, such as the user's favorite chapter, and update the model with this data. 





