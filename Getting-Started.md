**Front end**

Go to /frontend/quran.ai/ in the github repo and double-click quran.kotlinproj to open the Kotlin project. On the right-bottom of the screen the user can hit a mic icon to recite and it appears in real time on the app UI. Then the user can click "done" button at the right-bottom of the screen to search for matches. The user can receive multiple matches and they can click on one to navigate to a surah view and continue reading from there. 


**Bach end**

Clone the github repo to the machine that you wish to run the server on.

Open up a new bash terminal with backend as the current directory (cd quran.ai/backend)

Initialize a python virtual environment (python3 -m venv env)

Activate your python virtual enviroment (source env/bin/activate)

Install the necessary dependencies (pip install -r requirements.txt)

Create the sentiment analysis model (python3 sentimentanalysis/svc.py)

Note: Make sure the machine has at least 200 MB of space for the sentiment analysis model.

Verify that the sentimentanalysis folder has the file model.sav in it.

Run the server (python3 app.py)


**Third-Party Dependencies**

Quran API

Go(version 1.18)


**Novel Functionality**





