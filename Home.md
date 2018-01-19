# MyFlightbook - Web

This project implements the MyFlightbook web server.  This is where all the heavy lifting occurs - the database interaction, the business logic, account management, and the web service.

## Setting up an instance of MyFlightbook
The [Readme](https://github.com/ericberman/MyFlightbookWeb/blob/master/README.md) file (in the codebase) has instructions for how to set up an instance of the MyFlightbook server.

## Interacting with MyFlightbook via oAuth 2.0
MyFlightbook supports oAuth 2.0.  If you have a website and wish to integrate with MyFlightbook, [let me know](https://myflightbook.com/logbook/Public/ContactMe.aspx?subj=oAuth%20Account%20Request) and I will create an oAuth account for you.  I will need from you a name for your app and a website that you will use.

The flow for oAuth is described below when MyFlightbook is the oAuth server.  You can see it in action (with MyFlightbook as the client) if you go to MyFlightbook's website and go to Profile->Preferences and authorize either a social network or cloud storage provider like Dropbox.
1. When your app is set up with oAuth, it is given an app ID and an app secret.
2. The user clicks on a link in your app to authorize the app to talk to MyFlightbook.  
3. The user is redirected – via web browser – to MyFlightbook; the URL includes both your app’s ID and a known redirect URL, as well as requested “scopes” (i.e., what permissions it wants, such as “View and update flights, View totals”, etc.)
4. MyFlightbook validates that the app ID is known AND that the redirect URL is a known location (to prevent spoofing)
5. MyFlightbook requires the user to sign in (or create an account), if they aren’t already, thus authenticating themselves.
6. MyFlightbook presents a page to the user asking if it’s OK to grant your app the requested scopes.
7. If the user says “yes”, then they are redirected back to the calling website, along with an authorization token in the URL.  This token is what says “[Username] has given permission for [App name] to access [User]'s account on MyFlightbook”, but it doesn’t quite yet let you make those calls.  After all, since it’s passed in the URL, it can be seen and thus isn't secret.  This token has a time limit on it.
8. The website now takes that authorization token and makes a server-to-server call to MyFlightbook, passing its App ID AND it’s App Secret AND the authorization token from step 7.  The App ID + secret prove to MyFlightbook that you really are the app you claim to be, and the authorization token proves that the user gave permission to your app.  MyFlightbook then returns an actual access token, which can be used to make calls to the web service.  This, obviously, needs to be safely and securely stored.
9. The access token may be time limited (depends on the oAuth server), in which case steps 1-8 need to be periodically repeated. 
10. You can now hit the functional endpoints on MyFlightbook, passing the access token from step 8.  Some can be GET, most would need to be POST; you’d JSON-encode the relevant parameters.  

