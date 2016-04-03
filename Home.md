# Welcome to the googlefit2fitbit wiki!

## TODO:
* Look into Heroku Scheduler
* Generalise so that it can work locally, on Heroku, or any other environment without modification
* Convert timezones correctly (at the moment this is just a hardcoded location) - look into whether Google API records this.
* Map many types of Google Fit activities into analogous FitBit activies (also weight, food, etc.). More or less make mapping as close to 1:1 as possible.
* Write Google API wrapper to make access simpler and more self-documenting
* Rejig Google API or FitBit API (or both) for access token retrieval. Probably better to have both store access token and refresh token in config vars (e.g. Heroku) to better separate service from setup. Possibly provide scripts to authorise and retrieve initial access/refresh tokens on local machine (w/ web browser).