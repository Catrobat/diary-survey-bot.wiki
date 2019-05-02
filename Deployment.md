## Deployment Guide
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








