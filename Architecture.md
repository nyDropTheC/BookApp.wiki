# Architecture overview

The app is built leveraging React Native's capabilities for rendering, using [React Navigation](https://reactnavigation.org/) for switching between screens.

Access to various APIs throughout the app is provided via React contexts, each initialized in their own file in [the /contexts/ folder](https://github.com/nyDropTheC/BookApp/tree/main/src/contexts).

Custom contexts are used for:
- general API accesses
- accessing the current logged-in user
- passing the functions necessary for creating, editing and removing database entries to child screens, as React Navigation does not play nice with non-serializable values

The contexts are populated with values [in the first useEffect hook the app fires](https://github.com/nyDropTheC/BookApp/blob/main/App.js#L61-L80), which is necessary due to getConfig being async (for whatever reason, top-level await refused to play nice with Expo).
While I understand some of these APIs should not be passed around like that, the API access seems to work as intended in testing.

# Pagewise views

## Cover page

The [cover page](https://github.com/nyDropTheC/BookApp/blob/main/src/pages/coverpage.js) serves to allow the app to load up its APIs before reading any user input. In addition, if the value necessitating user configuration prior to app access is set, the cover page will output the config page.

## Config

Although the [configuration dialog](https://github.com/nyDropTheC/BookApp/blob/main/src/pages/userconfig.js) is not really a page, I believe it deserves its own spot on the overview.  
Upon applying a change in settings, the app will write the changes to AsyncStorage, then proceed to reload itself using Expo's update library. This feature does not work in the development build due to Expo limitations.

## Auth

The [auth page](https://github.com/nyDropTheC/BookApp/blob/main/src/pages/auth.js) leverages Firebase's authentication API to provide the user with a means of logging into an account and creating a new account with the application.  
Upon a successful sign in/sign up, the user will be redirected to the app's dashboard page.  
An unsuccessful authentication process will be reported to the user.

## Dashboard/Entry list

The main page of the app is the [dashboard page](https://github.com/nyDropTheC/BookApp/blob/main/src/pages/booklist.js), in which the user can see the books they have stored, view their details, perform quick actions upon stored books and add new ones, either using the web search or the custom addition form.

The book data is stored as SQLite database entries, leveraging the device's SQLite API.

Upon clicking and holding on a displayed entry, the app will navigate to the book's own child page.  
In addition, quick actions such as marking an entry as read or removing an entry from the database can be done by swiping the entry left or right. Entries can be filtered using the search bar on the top.

## Book summary

The [book summary page](https://github.com/nyDropTheC/BookApp/blob/main/src/pages/book.js) contains an OpenAI chat completion API-generated summary of the book, as well as an option to edit the book's data or to remove the book from the database. Upon editing the book's data or removing the book entirely, the app will navigate back to the dashboard, as I do not know the behavior the app would perform otherwise.

## Suggestions

The [suggestions page](https://github.com/nyDropTheC/BookApp/blob/main/src/pages/suggestions.js) contains OpenAI chat completion API-generated suggestions based on the book the suggestions page has been accessed from.

Suggestions can be added to the database via swiping on them.

In addition, the page will report errors if the API does not respond with valid JSON.

# API details

The app leverages the following online APIs:
- Firebase for authentication and backend validation
- OpenLibrary's search API for looking up books
- OpenAI's chat completion API for summarizing and suggesting books

The following on-device APIs are leveraged:
- Async Storage for storing configuration data
- SQLite for storing book data
- Expo's Updates API to reboot the application if needed

## OpenAI

The [OpenAI chat completion API](https://github.com/nyDropTheC/BookApp/blob/main/src/api/openai.js)'s role was the most important in the project, giving it its point. ChatGPT can efficiently generate book summaries and suggest books, even outputting them in correct JSON.

Currently I have not implemented a backend server compatibility feature, and thus the API accessor has to use an on-device API key.

Prompt injection may be a potential problem, as well as titles potentially quantified as "inappropriate" by OpenAI's large language model. However, that problem is on the user - nobody is forcing you to use prompt-injecting or potentially inappropriate titles or authors.