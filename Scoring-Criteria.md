In addition to the following, every bot starts off with a random score between 0 and 1 every 12 hours.

Score    | Criteria                                                                               | Reasoning
-------- | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------
100      | The language the website is in is the same as what the bot page is in                  | Localisation, bot pages are the correct language
0.5      | The bot page contains any number of preview images                                     | Give a user a preview of what the bot can do
0.1      | There is a link to the bot's technical support server                                  | To allow users to find help
-0.5     | The first character of the description is a lowercase latin letter **/^[a-z]/**        | Filtering out badly written descriptions
-2       | Each occurance of a competitor, such as `discordbots.org`. Two occurances = -4 points  | Avoid linking to competitors
