Welcome to the script.pensieve wiki!
Developer steps:
  1. install KODI
  2. Download script.pensieve from https://github.com/livcoco/script.pensieve
  2. KODI configuration
     - navigate to settings / system/ Addons.  Toggle 'Unknown Sources' to on
     - navigate back to the top (escape) works, then navigate to Add-ons / My add-ons
     - navigate up the directory structure to the top level and select 'Install from zip file'
  3. pip3 install oauth2
Basic steps:
  1. get evernote access working outside of KODI. https://github.com/evernote/evernote-sdk-python3

Planning:
  - We will work in the python3 version of KODI 18? which is not standard but is available for testing python3 work
  - We will also change the code to work for both python2 and 3 so we can also work in the standard KODI releases.
  - converting to python3.  using 2to3 pensieve.py
    - change imports from urlparse, urllib to urllib.parse, urllib.request, urllib.parse, urllib.error
    - change imports from httplib. to http.client.
    - eliminate prints
    - change line 1145 stack_names = stack.keys() to list(stack.keys())
    - line 641, except Errors.EDAMUserException, e: to ...Exception as e:

Design:
 - Store notes on evernote database.  Do we need to store notes locally as well?
 - For: we may want features which are specific to interactivity between the notes and the media
 - may export notes from our database to evernote database via a translator
    
