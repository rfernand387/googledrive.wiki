Welcome to the googledrive wiki!

This wiki describes how to access (read/write/update) files on a google drive 
from python (either command line or jupyter notebook).  

There are two steps:

1.  Making sure you set up and publish a Google Drive API on google.
2.  Configuring your python environment and using python code to perform access.

# Google Drive API Set Up and Publication

1. Sign in to a google account.
2. Go to the Google API console https://console.cloud.google.com/cloud-resource-manager
3. Select _+CreateProject_ 
4. On the _New Project_ screen enter a _Projectname_ and select _Create_.  You will see a notification that the project was created on the console.
5. Go to the Google Developers console https://console.developers.google.com/ . If it does not show your project select it from the drop down list beside _Google API_
6. On the _APIs & Services Page_  select _Credentials_.  The _Create Credentials_ screen will appear.  
7. On the _Create Credentials_  page select _Create Credentials_ and , from the drop down menu that appears, select _OAuth Client ID_.  The  _Create OAuth Client ID_ page  will appear.
8. On the _Create OAuth Client ID_ page select _Configure Consent Screen_.  The _OAuth Consent Screen_ page will appear.
9. On the _OAuth Consent Screen_ page select the option _External_ and select _Create_.  The _Edit App Registration_ page will appear.
10. On the _Edit App Registration_ page enter a name for the application.  This can be the same as your python code project name or anything really.  Then enter a _user support Gmail_ and scroll down and again enter it in _Developer Contact Information_.  Press _SAVE AND CONTINUE_.  A second _Edit App Registration_ page will appear.
11. On the second  _Edit App Registration_ page, scroll down and press _SAVE AND CONTINUE_. A third _Edit App Registration_ page will appear.
12. On the third  _Edit App Registration_ page, scroll down and press _SAVE AND CONTINUE_. 
An second _OAuth Consent Screen_ page will appear.
13. On the second  _OAuth Consent Screen_ page scroll down and press _BACK TO DASHBOARD.  A third _OAuth Consent Screen_ page will appear.
14. On the third _OAuth Consent Screen_ page select _PUBLISH APP_.  A _Push to production_ popup will appear.
15. On the _Push to production_ popup select _Confirm_.  The _OAuth Consent Screen_ page will update.  
16. Navigate to _console.developers.google.com.  An _APIs & Services_ page will appear.  THIS IS NOT THE SAME AS THE PAGES ON https://console.cloud.google.com/cloud-resource-manager.
17.  On the _APIs & Services_ page select _+Enable APIs and Services_.  A _API Library_ page will appear.
18.  On the _API Library_ page scroll down and select _Google Drive API_.  A _Google Drive API_ page will appear.
19. On the _Google Drive API_ page select _ENABLE_.  A _Credentials_ page will appear.
20. On the _Credentials_ page select under _Which API are you Using_ the _Google Drive API_ , under _Which API are you calling from_ the _Web browser (Javascript)_ and under _What data are you accessing_ select _User Data_.  The press _What credentials do is need_.  Menu boxes for entering credentials will appear on the page lower down.
21. In the _Authorized Java Script box origins_ enter _http://localhost:8080_ .  In the _Authorized redirect URLs_ box enter _http://localhost:8080é_.  Click _Create OAuth Client ID_.
22.  On the same _Credentials_ page download the credentials and click _Save_. The first _Credentials_ page will appear with the new _Web Client 1_ credentials indicated under _OAuth2.0 Client IDs_.  Click the DOWN ARROW on the left of this box.  The _client secret_ file will download.  
23.  Find the _client secret_ file in your downloads , copy it to your python working directory and rename it client_secrets.json.

THIS COMPLETES THE PROCESS OF SETTING UP A Google Drive API for GETTING CREDENTIALS NEEDED FOR pydrive.  REFER TO THE pydrive API now to use this functionality.



# Python Code for Google Drive Access
