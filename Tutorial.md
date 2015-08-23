This tutorial explains how to get started with [uoacalendar-js](https://github.com/UoA-CompSci/uoacalendar-js).

## 1) Download and install Node.js

https://nodejs.org/download/

## 2) Download and install GitHub Desktop

https://desktop.github.com/

## 3) Add git.exe to your PATH

git.exe is located on the following path: C:\Users\{user name}\AppData\Local\GitHub\PortableGit_{random chars}\bin This path differs based on your user name and the name of the PortableGit folder.

1. Search for environment variables using the system search
2. Click _Edit the system environment variables_
3. Under _System Varaibles_, double click _Path_.
4. Append the git.exe path to _Variable value_. Make sure to add a semi colon before the git.exe path.

You may need to restart your computer before completing the next steps.

## 4) Fork and clone uoacalendar-examples

We are now going to fork the uoacalendar-examples project so that you can make changes to it and commit them back to your own project if you wish.

1. Navigate to the following GitHub project: github.com/jdddog/uoacalendar-examples
2. Click Fork (top right corner of the screen)
3. Click Clone in Desktop
4. Choose a folder to clone the project and click OK. You should now see uoacalendar-examples in the list of projects to the left.

To find the project in explorer, right click the uoacalendar-examples project in GitHub Desktop and choose Open in Explorer.

## 5) Download dependencies and start the webserver

Open the command line at the uoacalendar-examples folder. To do this navigate to the folder containing uoacalendar-examples, hold shift, right click the uoacalendar-examples folder and select _open command window here_.

Run the following command:

```bash
npm start
```

This command downloads the dependencies for the uoacalendar-examples and starts a webserver. If it succeeds, the following will be displayed:

```bash
Starting up http-server, serving ./ on port: 8000
Hit CTRL-C to stop the server
```

## 6) Getting your own API token (not working, skip this step)

This isn't working, so skip this step for now. You will need to do this to edit your own calendar.

Before getting started you should obtain an API token, which can be retrieved using your UPI credentials.

To do this, first [download curl](http://curl.haxx.se/latest.cgi?curl=win64-nossl) and open a command window in the same directory as curl.exe. Run the following from a command line window, substituing your UoA username and password. This returns your API token.

```bash
$ curl -X POST -d "username=$USERNAME&password=$PASSWORD" http://sitcalprd01.its.auckland.ac.nz:8000/api-token-auth
{"token":"<YOUR_API_TOKEN>"}
```

Copy JUST the value of the token returned by the server. Make sure you keep this token safe as it is used by the server to determine the user that sends the requests as means of authentication.

## 7) Running your first example program

In this first example we will run the calendar user interface. You will use this when programming the API examples to check that your API calls are working.

```javascript
            uoaCalendar('#calendar', {
                events: {
                    uoaCalendarId: '1',
                    uoaCalendarApiToken: 'eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJvcmlnX2lhdCI6MTQyMjQ5ODk0OSwiZXhwIjoxNDIyNDk5MjQ5LCJ1c2VyX2lkIjoyLCJ1c2VybmFtZSI6ImRldmVsb3BlciIsImVtYWlsIjoidGVzdEBhdWNrbGFuZC5hYy5ueiJ9.7jLkEBovT2HvT2noL4xdIhddaY8wpZpEVYEDHnnNm1Y',
                    uoaCalendarHost: 'sitcalprd01.its.auckland.ac.nz',
                    uoaCalendarPort: '345'
                },
```

You can substitute the API token your received in step 6 into the uoaCalendarApiToken value on line 28 of calendar-ui-example.html

To change the calendar that is visualised, change the uoaCalendarId variable value. It is set to 1 in this example.

Open a browser and navigate to the following page:

```
http://localhost:8000/calendar-ui-example.html
```

The page should look like this:

![](https://github.com/jdddog/uoacalendar-examples/blob/master/tutorial/calendar-ui.PNG)

## 8) The API

We will now use the uoacalendar-js API to create a calendar, create an event and search for existing events. Boilerplate code has already been setup for you.

The html file for these examples is: tutorial.html (you shouldn't need to change this). The js file you will edit whilst writing these examples is: js/tutorial.js

To run these examples, navigate to: http://localhost:8000/tutorial.html as shown below.

Each button calls a function in js/tutorial.js:

* Create calendar calls createCalendarClick()
* Add event calls addEventClick()
* Find event calls findEventClick()

You will add code to these functions whilst completing the following examples.

### 8.1) Create a calendar

The first step is to create a calendar.

```javascript
var client = new UoACalendarClient({ apiToken: "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJvcmlnX2lhdCI6MTQyMjQ5ODk0OSwiZXhwIjoxNDIyNDk5MjQ5LCJ1c2VyX2lkIjoyLCJ1c2VybmFtZSI6ImRldmVsb3BlciIsImVtYWlsIjoidGVzdEBhdWNrbGFuZC5hYy5ueiJ9.7jLkEBovT2HvT2noL4xdIhddaY8wpZpEVYEDHnnNm1Y"});
var calendarID;
```

This code snippet creates a UoACalendarClient object, which is used to create calendars, events and search for already existing events. The variable calendarID is used to store the id of the calendar we create (next). You can substitute the API token your received in step 6 into the apiToken value above.

```javascript
function createCalendarClick()
{
    client.addCalendar("My Calendar",
	
        /**
        * onSuccess callback
        * @param res: response
        * @param data: deserialized new calendar data e.g. { name: "My Calendar", id: 1 }
        */
        function(res, data) {
            console.log(res);
            console.log(data);
            calendarID = data.id; //Sign new calendar id to global
            alert('Succeeded. Calendar id: ' + data.id);
        },
		
        /**
        * onError callback
        * @param res: response
        */
		 
        function(res, data) {
            alert('Failed to create calendar');
        }
    );
}
```
Fill in the createCalendarClick function, using the addCalendar method of the UoACalendarClient object as shown below. The data object in the onSuccess callback contains the id of the new calendar (data.id) which you should store in calendarID for later use.

> Note: All functions take `onSuccess` and `onError` callbacks as optional parameters, so you don't need to provide them if not needed.

### 8.2) Create an event

Next, fill in the addEventClick function, which calls the addEvent method of the UoACalendarClient object to create an event.

```javascript
function addEventClick()
{
	client.addEvent(calendarID, { title: "hello", start: new Date()}, 
		
		/**
		 * onSuccess callback
		 * @param res: response
		 * @param data: deserialized new event data e.g. { name: "Star Wars Release Date", id: 1 }
		 */
		function(res, data) {
			console.log(res);
			console.log(data);
			alert('Succeeded. Event id: ' + data.id);
		},
		
		/**
		 * onError callback
		 * @param res: response
		 */
		function(res, data) {
			alert('Failed to add event');
		}
	);
}
```

You need to supply the calendarID you received previously, json data for the event (only title and start are compulsory) and the callbacks to process the results. If you want to see the events on the calendar visualisation from step 7, then set the calendarID to 1 (the default for the example in step 7), or set the uoaCalendarId variable value to the calendar you are adding events too (see step 7).

> There are a number of options for setting event data, examples include: {allDay: false, description: "My event description", end: new Date(), location: "work", reminder: "do this", start: new Date(), status: "In progress", summary: "hello", title: "hello", todo: false, url: "www.google.com"}

### 8.3) Find an event

Next, fill in the findEventClick function, which calls the findEvents function of UoACalendarClient object. This function returns an array of events that have been added to the calendar.

```javascript
function findEventClick()
{
	client.findEvents(calendarID, new Date(1977, 5, 25), new Date(),
		
		/**
		 * onSuccess callback
		 * @param res: response
		 * @param data: deserialized event array e.g. [{name: "Star Wars Release Date", id: 1},
		 * {name: "Lunch", id: 2}]
		 */
		function(res, data) {
			console.log(res);
			console.log(data);
			alert('I found these events: ' + data.toString());
		},
		// onError callback
		function(res, data) {
			alert('Failed to find events');
		}
	);
}
```

The function finds events for a particular calender, specified by calendarID and a date range. Add callback methods to process the results.