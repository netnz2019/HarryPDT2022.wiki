# Brief

Managing bookings from multiple different sources for several different rooms can be tedious. My Stakeholder(mum) has asked me to develop an intuitive system which collects this booking information, combines the sources together into one Excel sheet and format it accordingly. All this controlled from an easy to use GUI.

## Data

### Inputs

The data for the project is downloaded from multiple different sources([Booking.com](https://www.booking.com/), [Vrbo](https://vrbo.com)) in the XLS format. This is done using a combination of the selenium and requests libraries  as neither of the sites have a public API. The Data is then formatted using a prebuilt XLS macro which runs on command. This changes the format of all the sources into one universal format. The data is then combined and sorted by date. The range of data can be changed using a calendar in the GUI. Data can also be manually input using the the GUI.

### Outputs
The main output of the program will be a an XLS spreadsheet with all the Bookings from the different sources in Chronological order. As well as this individual bookings can be searched and the necessary information displayed in the GUI.

### Data Storage
The data will all be stored in XLSX format.

## "Nice to have"
If I have time the Stakeholder would also like:
* Automatically create a new Spreadsheet every fortnight with the next 2 weeks of Booking information for the Cleaners
* The Ability to search for a guest in the GUI and receive a useful information(dates, number of nights, which room, cost)
* Add notes to specific bookings which can also be read in the GUI 
* Add up the total revenue for each month
* Be able to Manually add horse Riding bookings



