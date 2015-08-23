This tutorial explains how to get started with [uoacalendar-js](https://github.com/UoA-CompSci/uoacalendar-js).

## 1) Download and install Node.js

https://nodejs.org/download/

## 2) Download and install GitHub Desktop

https://desktop.github.com/

## 3) Add git.exe to your PATH

git.exe is located on the following path: _C:\Users\<user name>\AppData\Local\GitHub\PortableGit/_<random chars>\bin_ This path differs based on your user name and the name of the PortableGit folder.

1. Search for environment variables using the system search
2. Click _Edit the system environment variables_
3. Under _System Varaibles_, double click _Path_.
4. Append the git.exe path to _Variable value_. Make sure to add a semi colon before the git.exe path.

You may need to restart your computer before completing the next steps.

## 4) Fork and clone uoacalendar-examples

## 5) Download dependencies and start the webserver

## 6) Running your first example

## 7) The API

### 7.1) Create a calendar

### 7.2) Create an event

### 7.3) Find an event

## 8) Using your own API token

Download curl...

Before getting started you should obtain an API token, which can be retrieved using your UPI credentials:

```
$ curl -X POST -d "username=$USERNAME&password=$PASSWORD" http://sitcalprd01.its.auckland.ac.nz:8000/api-token-auth
{"token":"<YOUR_API_TOKEN>"}
```

Copy JUST the value of the token returned by the server. Make sure you keep this token safe as it is used by the server to determine the user that sends the requests as means of authentication.