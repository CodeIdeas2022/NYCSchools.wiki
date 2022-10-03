# NYC high schools browser

### Provides the following features

- Fetches NYC High schools directory dated 2017 from https://data.cityofnewyork.us/Education/2017-DOE-High-School-Directory/s3k6-pzi2 - through NYC OpenData services
- Fetches NYC High schools SAT scores dated 2012 from https://data.cityofnewyork.us/Education/2012-SAT-Results/f9bf-2cp4 through NYC OpenData services
- Lists the directory
- Allows sorting of schools based on various criteria like graduation rate, total students, SAT scores, SAT ranking etc
- Displays a school details screen which shows more information about the school including SAT raking in reading, writing and math.

### NOTES
- During sort, if a school has invalid data associated with the sort criteria, its always pushed to the bottom of the list. 
- Schools details screen will only display valid SAT data for the school. In case of invalid data, the data will be shown as "not available"

### Technologies used

iOS
XCode
Swift Language
Swift Combine. This is my first attempt at using Combine. Familiar with RxSwift.
UIKit
iOS Network API's to fetch data school directory and details

### Additional possibilities

Instead of displaying schools as a list, the schools can be put on a map since the directory has school location data(latitude and longitude)

## Screenshots

### Loading Screen
<kbd> <img src="https://drive.google.com/uc?export=view&id=11vSGF9CQMgXpBHmwdltNwIyY43JaHnjL" width="400"> </kbd>

### Schools Directory
<kbd> <img src="https://drive.google.com/uc?export=view&id=1jWFDhE5LFG870vQpnwPLiloDBqzousxH" width="400"> </kbd>

### Sort Options
<kbd> <img src="https://drive.google.com/uc?export=view&id=1f9Ihv9WbaRDXuLlxcsFeKS6NG5v8lru7" width="400"> </kbd>

### School Details screen(Scrollable)
<kbd> <img src="https://drive.google.com/uc?export=view&id=1rUFTBRjr72eClngi2MH7mHm5Iv2M2ulA" width="400"> </kbd>

### Search screen1. Can search based on all fields in the school. dbn, name, address, city, zip, overview etc
<kbd> <img src="https://drive.google.com/uc?export=view&id=10_bjBQ_fPOXA500Bgkd0LohU2blbELM6" width="400"> </kbd>

### Search screen with results
<kbd> <img src="https://drive.google.com/uc?export=view&id=1ALU3PnQBYDqnP7BMjv3o9TABrh3XIJEL" width="400"> </kbd>