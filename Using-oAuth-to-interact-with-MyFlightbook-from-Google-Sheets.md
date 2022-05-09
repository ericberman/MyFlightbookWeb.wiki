This tutorial will show you how to link a simple Google Sheets/Google Script application to MyFlightBook.

This is not a tutorial on Google Sheets and what you can do with it - it just provides the basics building blocks that will allow you to connect your app to MFB, maintain the access token, and read/write information to MFB.

The tutorial is based on a simple application, centered around a single Google Sheets sheet. A few buttons on the sheet allow you to interact with MFB. There’s nothing preventing a developer from developing a full-fledged web app based on Google Scripts, with Google Sheets and MFB in the backend, but that’s beyond the scope of this document.

What you’ll need for this tutorial is an MFB account, of course, and a Google account. It can be a free gmail account or a Google Workspaces account, they both support Google Sheets and Google Script.

# Getting Started

To start, open the sample Google Sheet by clicking [this link](https://docs.google.com/spreadsheets/d/1Q40RLJY0rjc7vlRiNBh0EZuQlv1-5vo_tJe4SbeYyzg/edit?usp=sharing). It should open it for read only - in order to work with it, copy it to your Google account by selecting “Make a copy”:

<p align="center">
![image](https://user-images.githubusercontent.com/16455286/167468396-ebb6276a-cd93-422a-b92d-7a712a27e9fc.png)
</p>

Name it to your liking:

<p align="center">
![image](https://user-images.githubusercontent.com/16455286/167468659-4c189d61-71fd-4d6a-a718-ed9452486443.png)
</p>

And hit “Make a copy”.
Make sure the script copied over as well, by selecting Extensions -> Apps Script:

<p align="center">
![image](https://user-images.githubusercontent.com/16455286/167468825-6030a82b-7f12-44f2-9dbd-610a675e87a1.png)
</p>

The script will open in a new tab - that’s the heart of the integration, the code that makes it all happen.

# Setting Up the Scripts

The OAUTH2 process is described [here](https://github.com/ericberman/MyFlightbookWeb/wiki).

First, let’s create the callback URL. Go to your Google Script tab.

In the script window, hit the blue “Deploy” button on the top right and select “New Deployment”:

<p align="center">
![image](https://user-images.githubusercontent.com/16455286/167469349-e662469f-de5a-45fb-a186-f82a44edfb71.png)
</p>

The following window will open:

<p align="center">
![image](https://user-images.githubusercontent.com/16455286/167469519-1f79d666-587f-4390-ad07-d45da46619c6.png)
</p>

Select “Web app”. Name it anything you like, select “Execute as Me” and in the “Who has access” line select “Anyone”:

<p align="center">
![image](https://user-images.githubusercontent.com/16455286/167473838-25c7f0c2-5a6c-4aa9-9d8a-67565803fb76.png)
</p>

Click “Deploy”, give it any authorizations it’s asking for, and then copy the App URL it gives you using the “Copy” button:

<p align="center">
![image](https://user-images.githubusercontent.com/16455286/167474083-80a7113b-a347-4a80-91d5-c9f565306463.png)
</p>

Now go back to the sheet, and paste the URL into the “Callback URL” cell:

<p align="center">
![image](https://user-images.githubusercontent.com/16455286/167474161-65f407d9-98a3-4b32-8774-a199aebf53e0.png)
</p>

# Define your app in MFB
Go to the [developer page](https://myflightbook.com/logbook/public/Developer.aspx) in MyFlightbook to define your app. 

Choose a client ID and secret.  The ID must be unique amongst all MyFlightbook users, so it’s a good idea to include your name or the name of your app in the ID (the MFB page in the next step will tell you if you are reusing an ID that is not unique).  Do not use whitespace in your ID or secret. Enter your ID and secret in the green Client ID and Client Secret cells:

<p align="center">
![image](https://user-images.githubusercontent.com/16455286/167474854-4e398568-b518-45c6-83f9-8b2bb3da41c6.png)
</p>

You will need the callback URL that you copied above.  Make sure the parameters match the green cells in the sheet, and give your client a name to your liking:

Select the types of calls you want to enable. For this demo, select at least the “Add/Modify flights”, “Retrieve Flights” and “Retrieve aircraft” options. You can just select them all.

Click Add to add your client.

# Connect your app to MyFlightbook
Go back to the Google Sheet and put the client ID and secret you defined above into the corresponding cells:

<p align="center">
![image](https://user-images.githubusercontent.com/16455286/167475141-2ceb5181-98d8-4034-90fd-f5b0b4b86691.png)
</p>

Now it’s all set up for you to connect MFB and Google Sheets. 

From the [developer page](https://myflightbook.com/logbook/public/Developer.aspx), there is a link labeled “Try it!” next to the specific callback URL on the developer page above.  You can copy it, or you can click it directly:

<p align="center">
![image](https://user-images.githubusercontent.com/16455286/167475373-052d0d30-d144-45f5-8a34-93e304527f68.png)
</p>

When you follow the “Try it!” link, MyFlightbook will ask you to confirm the permissions:

<p align="center">
![image](https://user-images.githubusercontent.com/16455286/167475634-cea73303-c2be-41e3-9e6a-1dea8a8b7d3a.png)
</p>

Click Yes. It should show you the following prompt:

<p align="center">
![image](https://user-images.githubusercontent.com/16455286/167475670-b6263b91-c625-41e9-bc63-2dd095e36b24.png)
</p>

For more advanced applications - for example, if you want to generate a link for different users to authenticate, you can also pass on some state, which will flow through from MFB to the callback function. Just add state=XXX to the link and then parse it in the doGet function in Google Scripts.

Go back to the spreadsheet - make sure the blue cells are populated with the access token and refresh token:

<p align="center">
![image](https://user-images.githubusercontent.com/16455286/167475705-4a49afad-05ef-4f4a-ad45-743e3424d939.png)
</p>

You are now ready to go!

The “Refresh Token” button will refresh the tokens if more than two weeks passed since the last refresh. If you just created the tokens, you don’t need to use this button, at least yet.

Trying it Out
Now you can try it - enter some information in the light green cells, and hit the button to upload:

<p align="center">
![image](https://user-images.githubusercontent.com/16455286/167475752-29c2c0e9-87e3-4e74-92ae-392523157c39.png)
</p>

Make sure the plane tail number is already defined in your logbook. The script will not create the plane for you, and will just return an error if you try to add a flight in an unknown plane.

Next, hit the “download flights” button in section 4 - you should see the blue table populate with the five most recent flights from your logbook.

