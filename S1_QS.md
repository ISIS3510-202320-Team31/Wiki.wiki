## Quality Scenarios
|Scenario name|1. Lack on internet when loging|
|--|--|
|Quality attributes|No conectivity where the user is|
|App status and context|App is waiting for conectivity to send the login and validate if the user exist in the DB|
|Changes in the context|User goes to a zone without any wifi network and looses connection|
|System reaction|The app notifies the user that wifi is needed, and each second it check if there is a connection|

|Scenario name|2. Internet goes off after loging|
|--|--|
|Quality attributes|The connection suddenly drops to zero|
|App status and context|App register in a log the last time it has connection to the server|
|Changes in the context|User accidentaly turn off wifi while looking for events|
|System reaction|The app notifies the user that wifi is off, and the app show a message that says the last time the app was updated with information provided by the server|