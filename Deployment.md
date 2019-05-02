## Deployment Guide

<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

	- [Deployment Guide](#deployment-guide)
		- [Introduction:](#introduction)
			- [Prerequisites:](#prerequisites)
			- [Getting an API Key](#getting-an-api-key)
			- [Deployment Step-by-step](#deployment-step-by-step)
		- [Bot settings](#bot-settings)
			- [List of all elements in settings.py:](#list-of-all-elements-in-settingspy)
			- [Dynamic keyboards:](#dynamic-keyboards)
			- [Survey specific functions:](#survey-specific-functions)
			- [Emojis in keyboards:](#emojis-in-keyboards)
			- [Languages:](#languages)

<!-- /TOC -->

### Introduction:
To host an instance of a diary-survey-bot yourself you need a device/server that is able to run python3, has access to internet and can run continuously for longer periods. Make sure that the device/server has access to Port 443.

#### Prerequisites:
- Python 3.6
- [python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot) (11.1.0) API   
`pip install python-telegram-bot`
- sqlite3

#### Getting an API Key
1. Make sure to have a [Telegram](https://telegram.org/) Account.
2. Start a conversation with the [@botfather](https://telegram.me/botfather) bot.
3. Use the command /newbot to create your bot.
4. The response will contain an API Token.
You can find the official guide [here](https://core.telegram.org/bots).

#### Deployment Step-by-step
1. Choose your platform.
2. Make sure all prerequisites are installed.
3. Download the most recent release of the project.
4. Put all you question_set_xx.json files into the survey/ folder.
5. Make sure to make the necessary adjustment for your project. (read more here)
6. Execute the diary-survey-bot.py script:  
`python diary-survey-bot.py [TOKEN]` (To clear the database use the flag -c)
7. If for any reason the application halts. Simply restart it, there should be
no data loss.

### Bot settings

Within the admin package you find a file settings.py.
This file is responsible for most of the settings you can take.
Custom keyboards are defined in survey/keyboard_presets.py

#### List of all elements in settings.py:
- **ADMINS:** A list with all admin chat_ids. Admin features are in development.
- **DEBUG:** Debug mode on/off (bool). For debugging purposes. If activated it
also stores the debug info to a log.txt file.
- **DELETE:** Activates (bool) the /delete_me command that allows the user to
withdraw himself from the study and deletes all his records, including csv and
database entries.
- **QUICK_TEST:** For testing purposes. If set to a different value than False
it reduces the time of the scheduling blocks to n seconds.
- **DEFAULT_LANGUAGE:** Default language if something goes wrong. It is
important that this language exists. Otherwise the program might crash.
- **DEFAULT_TIMEZONE:** Default timezone if something goes wrong. It is
important that this timezone is a timezone defined in
[pytz](https://pypi.python.org/pypi/pytz?).
Otherwise the program might crash.
- **SCHEDULE_INTERVALS:** A python dictionary that maps the Keywords from the
time value (question-blocks) to a interval format like this: 
KEYWORD: ["hh:mm","hh:mm"] with a minimum offset from 30min. 
Further more simple fixed schedules can be
defined as KEYWORD: "hh:mm".
- **INFO_TEXT:** A python dictionary that maps the info text for the /info to a
language abbreviation.
- **STOP_TEXT:** A python dictionary that maps the stop text for the /stop to a
language abbreviation.

#### Dynamic keyboards:

The survey/keyboard_presets.py file is meant to contain custom keyboards that
can be generated dynamically.

*Example: timezone keyboards*  
The user enters his current location (country) and this value is stored
to the DB. Afterwards the timezone keyboard gets generated from a dictionary
that maps every country and its (possibly multiple) timezones. When creating
dynamic keyboards register them in the CUSTOM\_KEYBOARD dictionary and I advice
you to use the prefix KB\_ for easier recognition.

#### Survey specific functions:
If your survey requires custom replies you can generate them via your
own python functions.
- **Step 1:** Gathering Data: Likely you want to make your questions
  depended on data from the users. Therefore every participant has
  their own dictionary of datastructures. Using the command field
  withing a question allows to create/delete a new datastructure.
  Use the format ["DATA", "DATA_NAME", "COMMAND"]. "DATA" is the key
  to recognize your intention. A unique "DATA_NAME" shall be chosen
  to identify the datastructure. "COMMAND" shall be replaced by either
  "ADD" or "CLR"(clear) to add the user response to the datastructure or
  delete the datastructure entirely.
- **Step 2:** Defining your own functions: Custom functions shall be
  defined within admin/survey_specific.py. Every functions needs to
  have a *unique* string as identifier to invoke them within the json
  file. An example of how a function shall be registered:
  ```
  # Register your own functions here!
  # Define them above.
  def survey_function(user, data, function):
      if function == "baseline":
          return baseline_(data, user)
      elif function == "another_function":
          return another_function_(data, user)
  ```
  It makes sense to pass the parameters data and user to access
  user specific data. The return value *needs* to be stringified
  (str()) since it is going to be part of a message.
- **Step 3:** Invoking a function within the json files:
   <<DATA|data_name|function_name>> Placing this within a question
   message will invoke your function and replace it with your return
   value from this specific function.



#### Emojis in keyboards:
Emojis can simply be added as Unicode symbols into your text.
[Link](http://unicode.org/emoji/charts/full-emoji-list.html).

#### Languages:
If you desire to add an additional language you need to follow those steps:
1. add an entry in the languages keyboard that you can find in the
 **keyboard_presets.py** file.
2. extend the set_language function in **participants.py** for your language.
3. add a member to the DataSet class (format: q_set_xx, xx: language abbreviation)
in the **data_set.py** file.
4. extend the DataSet Constructor for your language. (**data_set.py**)
5. extend the *return_question_set_by_language* function for your language 
(**data_set.py**)  
6. now you can write question_set_xx.json in the usual format and place them in
the *survey/* module