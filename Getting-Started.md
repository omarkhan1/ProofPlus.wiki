# Backend
## Dependencies
This project uses python version `3.9.16`. The necessary external packages and libraries for the backend are in the two `requirements.txt` files in the `email_feature` and `backend` folders. In order to install these packages using the command `pip install -r requirements.txt`, in the folder where you have the file `requirements.txt` downloaded. When you have all of these packages installed and you want to run either the main backend or the email_feature backend, simply run the line `python app.py` in the terminal while in the correct folder.

### External packages needed
This section replicates the contents in the two requirement files above, and is listed here for the users' convenience. All packages listed here can be downloaded via `pip`.

* `firebase_admin`
* `numpy`
* `ssl`
* `smtplib`
* `flask`
* `flask_restful`
* `tensorflow`
* `pydub`
* `gunicorn`

## Firebase Setup
For the email feature to work, you will need to set up a Firebase project. Simply head to the [firebase website](https://firebase.google.com/) and login with a Google account. Then head to the [console](https://console.firebase.google.com/u/0/). Click create project and enter a name for the project and check no for having Google analytics. Then when on your project homepage, click the build drop down menu on the left and then click realtime database. Once that page has opened, click create database. When the form opens up, choose whatever server location you want and then choose Start in test mode. Once the database has been created, head to the settings wheel in the top left corner. Then go to Service Accounts. Choose python as your language and click Generate New Private Key, and download that key to your `email_feature` folder. You must now the function `reset_verse_counts()` in `email_feature/sender.py`, which can be done by commenting out line 92 and running `python sender.py` in the terminal in your `email_feature` folder. Then uncomment line 92. Lastly change line 32 in `email_feature/sender.py` so that you use the correct `databaseURL, which will be hyperlinked in the middle of your screen your realtime database page. Your firebase database will now be fully setup.

## Email Setup
First login or create a gmail account that you want to send emails from. Then follow the tutorial found [here](https://www.youtube.com/watch?v=zxFXnLEmnb4). Then put the password you generate from the video and your email in a file `password.py` in `email_feature` and save them as `sender_in` and `password_in`.

## Heroku Setup
Login to heroku or create account. Go to your [dashbord](https://dashboard.heroku.com/apps). Then click new and create new app in the right hand corner. Add a name and choose a location for your server. Once this has been created, click on the app in the dashboard and go to the settings page. Scroll down to the buildpack section and add python. Then add the subdir buildpack by following the directions [here](https://github.com/timanovsky/subdir-heroku-buildpack). Make one app for the general backend that builds in the `backend` folder. Make another app for the email backend that builds in the `email_feature` folder. Make sure that you change the api calls in the frontend to call the new urls generated from your apps.


# Frontend
This project use Android API version 33 and Kotlin compiler with target being JVM version 8.

The dependencies and compilation can be automatically handled by Android Studio. It is only necessary to open the [`QuranAI`](https://github.com/omarkhan1/ProofPlus/tree/main/QuranAI) folder in Android Studio, and the rest will automatically be configured by the IDE.



