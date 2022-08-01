## 13/5/22-20/5/22:
I started the week with a meeting with my stakeholder, after some discussion I had a pretty good Idea of the project([Brief](https://github.com/netnz2019/HarryPDT2022/wiki/Harry-DT-Project)). My projects Data comes from [Booking.com](https://booking.com) and [Vrbo](https://vrbo.com), this data is collected through their websites using some basic web scraping techniques. I decided it would be a good idea to tackle the downloads part of the project first as if ran into a serious issue while trying to get this to work I wasn't to far into the project. It took a bit of trial and error to get it to work.

### First Iteration:
The first version of this code was probably the most efficient. It used the Requests library send a request for the downland and it would download straight away. However, I soon ran into issues of being unauthorized to download. To solve this I tried sending cookies with my request in the hope [Booking.com](https://booking.com) would let me download the file without needing to login. This strategy worked but after a few days the cookies would expire and need to be recollected.


### Code:
[Dowload](https://github.com/netnz2019/HarryPDT2022/blob/main/Booking%20Download%20py/main.py)

[Login Details and Xpaths](https://github.com/netnz2019/HarryPDT2022/blob/main/Booking%20Download%20py/settings.py)

### Second Iteration:
After the first attempt I tried a different approach. This time I used a web driver, put simply this is a special web browser where the computer controls everything. To  do this I used the selenium Library in combination with a chrome web driver. Using the xpath of the login elements the computer logs into [Booking.com](https://booking.com) collects the cookies and saves them. Requests then takes these cookies and askes  [Booking.com](https://booking.com) for the download in exchange for the cookies. This is easier to understand in the flow chart below 

![](https://github.com/netnz2019/HarryPDT2022/blob/main/wiki%20files/Dowload%20Chart.png)
This setup isn't as efficient and takes 10-15 seconds(Depending on WIFI speeds) to do the downloads if the Saved cookies are expired, however if the cookies are still valid this only takes a few seconds.  

![](https://github.com/netnz2019/HarryPDT2022/blob/main/wiki%20files/Commits13-20.png)




### Next week:
Ill research ways to run a python script from a java GUI and make a Simple GUI to test this.

***


## 21/5/22-27/5/22

I tried a few different methods of running the Python files from a java Gui but I found this limited how much I could interact with the python files and what arguments could be given. Instead, I move to a python based Gui known as [PyQt5](https://pypi.org/project/PyQt5/). There is a drag and drop designer available and so I used this to create a very simple GUI with a button and 2 calendars. The purpose of this is to test how to run the download script and pass in arguments. This was successful and the simple GUI can be seen below:

![](https://github.com/netnz2019/HarryPDT2022/blob/main/wiki%20files/VerySimpleGUI.png)

After testing that was all working I started on the Code to get the downloads from Vrbo, this was essentially the same as what was used for the booking.com downland file. Using the same structure which had proved to work for booking.com I made some tweaks and added in the new Xpaths of the different login inputs. Once the login code was working I search through the site's cookies looking for the one responsible for identifying a trusted device. After finding that I implemented that into the code and it was all working flawlessly(well for now). Now I had the 2 scripts used to download the bookings from both Booking.com and Vrbo.

![](https://github.com/netnz2019/HarryPDT2022/blob/main/wiki%20files/Commits21-27.png)
![](https://github.com/netnz2019/HarryPDT2022/blob/main/wiki%20files/Project1.png)


### Next Week:
I plan on getting the formatting of the two data sets working. The plan is to use a macro to save having to handwrite all the steps to format the XLS files.


***


## 3/6/22-10/06/22

This week I worked on a few things mainly just fixing bugs in the download script and mucking around with the formatting code. The first bug I fixed was the 500 error bug, I'm not exactly sure what was causing it but I think it may have had something to do with invalid date inputs. I accidentally fixed this issue while trying to make the code more efficient. Previously the program would go to multiple different pages to get the download link now however it logs in and requests the download straight away, sending the necessary dates in the download URL. This not only shortened the time taken for the downloads to run by 10 seconds but also solved the 500 error. I also encountered another error, in the early development of the code I would always run it in a headed mode where the browser would open up on your screen and the computer would do the actions, when I went to run the code in Headless mode(the browser runs in the background) the files would not download, it would do everything else but when it got to downloading it nothing would show up. I searched around on Stack exchange and it appeared to be a common issue. It was caused by the chrome browser blocking downloads while in Automated Headless mode as it is a security risk. However this can be avoided by disabling some of the browsers features and firewalls as well as specifying exactly where you want the file to download. I also played around with formatting the XLS into a universal format. I have now decided to use XLSX rather than XLS as its a bit outdated. I think the easiest and most efficient way to format it is to use two macros which format the files into a universal format then merge them together and sort by date.


### Stakeholder **Improvement**:

After chatting with my stake holder and showing her my progress so far she informed me of a few changes. One of these is the range of dates the file has, originally the plan was to take the bookings from the current date to a year into the future. However the stakeholder intends to use the spreadsheet to assist with her Biannual GST so instead the spreadsheet dates will range between the due dates of her GST. This is a fairly simple change. I have also changed my output file type to XLSX as per the Stockholders request as XLS is now severely outdated and does not match the other excel file formats the Stake Holder uses

![](https://github.com/netnz2019/HarryPDT2022/blob/main/wiki%20files/Project2.png)
![](https://github.com/netnz2019/HarryPDT2022/blob/main/wiki%20files/commits1.png)


***
## 11/17/22-17/6/22

This week I focused on the organizing how and where the files download in preparation for writing the formatting code. This involved telling google chrome where I want the default download location to be. However the current code would download it under the same name each time and if their was an older version of the file in the folder it would cause an error. To fix this I used a Try: statement to try and delete any files under that name. It would then be replaced with the up to date file. I also worked on the stakeholder feedback from last week and changed the output to XLSX by converting the XLS using the [Pandas](https://www.bing.com/ck/a?!&&p=411962961da477872a1825fc7e33143f2ffd4e9b11763f658374ad31c578ab2cJmltdHM9MTY1NTk0MTI4MyZpZ3VpZD0yNTBkNTI4NS01NjZmLTQxM2YtYjg1Ny0zNmRhZjQ0YTBkMzcmaW5zaWQ9NTE3MQ&ptn=3&fclid=d2d541e0-f284-11ec-8155-4ac9f3fb1405&u=a1aHR0cHM6Ly9weXBpLm9yZy9wcm9qZWN0L3BhbmRhcy8&ntb=1) library. Not only was this change in format beneficial for the stake holder but it will also make it easier to write the code to format the code as I can use the [Openpyxl](https://www.bing.com/ck/a?!&&p=960333ed422ea9f04362c501114cdbd0acfe2dedbe6126e0bd0bf93643932e2bJmltdHM9MTY1NTk0MTQwNSZpZ3VpZD1lNWY3MTI1MC1iMTE1LTQ3MjgtYjE4MS1kZjBjNTA0OTRiNDQmaW5zaWQ9NTE2NA&ptn=3&fclid=1b9cf7fc-f285-11ec-9d4a-094aac1c749a&u=a1aHR0cHM6Ly9weXBpLm9yZy9wcm9qZWN0L29wZW5weXhsLw&ntb=1) library which I am already somewhat familiar with. I also tested the code in to see how it handles multiple scenarios. To avoid and error if it cant find a file I always used a try and except statement, from my testing this appears to stop any errors even if all the files are deleted. The code for Downloading the Vrbo and Booking.com files is now pretty final and so I also worked on removing methods I no longer use and print statements I used for testing. Next I need to add some comments to make it easier for other or my future self to understand what's going on.

![](https://github.com/netnz2019/HarryPDT2022/blob/main/wiki%20files/Project3.png)
![](https://github.com/netnz2019/HarryPDT2022/blob/main/wiki%20files/commits11-17.png)



***

## 18/06/22-24/06/22

With all the files downloading correctly and to the right place it was time to write the code to format them and then merge them together. To do this I used the [Openpyxl](https://www.bing.com/ck/a?!&&p=960333ed422ea9f04362c501114cdbd0acfe2dedbe6126e0bd0bf93643932e2bJmltdHM9MTY1NTk0MTQwNSZpZ3VpZD1lNWY3MTI1MC1iMTE1LTQ3MjgtYjE4MS1kZjBjNTA0OTRiNDQmaW5zaWQ9NTE2NA&ptn=3&fclid=1b9cf7fc-f285-11ec-9d4a-094aac1c749a&u=a1aHR0cHM6Ly9weXBpLm9yZy9wcm9qZWN0L29wZW5weXhsLw&ntb=1) library which allows you to easily interact with excel files. I formatted like in the diagram below:
![](https://github.com/netnz2019/HarryPDT2022/blob/main/wiki%20files/excell.png)
This was rather simple however file coming from booking.com did not have the total nights stay however this was a pretty easy fix by inserting a column and setting it to the value of date of departure minus the date or arrival. And running this in a for loop for each cell. The downloaded data from Vrbo does not have the price data, after a bit of looking around on their website I found the only possible way would be to use web scrapping and manually grab the price. I talked to my stake holder about the problem and they think they can compromise and do without the price or add it in manually if needed. If I have time I may revisit this problem and create a webscraping bot to get the price. It was relatively simple to get both files to look the same however I found the Vrbo downloads would sometimes double up on bookings. To fix this I wrote some code to loop through every row and compare it to the next row, If their was a double up one of the rows would be removed. Next week Ill work on the code to merge the two files and then finish up some of the other code

![](https://github.com/netnz2019/HarryPDT2022/blob/main/wiki%20files/project4.png)
![](https://github.com/netnz2019/HarryPDT2022/blob/main/wiki%20files/commits3.png)


***



## 25/06/22-02/07/22:

This week I wrote the code to merge the two Excel files together. With all the files now correctly formatted this was rather easy. The approach I took was to start by adding the two sheets together then sorting them by date of check in. Using [Openpyxl](https://www.bing.com/ck/a?!&&p=960333ed422ea9f04362c501114cdbd0acfe2dedbe6126e0bd0bf93643932e2bJmltdHM9MTY1NTk0MTQwNSZpZ3VpZD1lNWY3MTI1MC1iMTE1LTQ3MjgtYjE4MS1kZjBjNTA0OTRiNDQmaW5zaWQ9NTE2NA&ptn=3&fclid=1b9cf7fc-f285-11ec-9d4a-094aac1c749a&u=a1aHR0cHM6Ly9weXBpLm9yZy9wcm9qZWN0L29wZW5weXhsLw&ntb=1) made this pretty simple as the library already contained all the functionality to complete the task. I also began experimenting with different Gui options and chose to use pyqt5, I chose pyqt5 as its easy to use while still maintaining functionality. I then began planning the GUI which I will soon present to my stake holder so any changes can be made.

![](https://github.com/netnz2019/HarryPDT2022/blob/main/wiki%20files/project5.png)
![](https://github.com/netnz2019/HarryPDT2022/blob/main/wiki%20files/commits25-2.png)


***
03/07/22-10/07/22:
I designed my GUI using a pretty cool piece of software I found called [Balsamiq](https://balsamiq.com/). I found this to be ideal for quickly mocking up a gui as its lack of design options actually stops you getting to carried away with small details, while still maintaining a professional look. I then presented my GUI to the stake holder .

## Stake Holder Feedback:
Overall the stakeholder was pretty happy with the overall design, however their were a few functions they wished me to add. My design allowed the user to search a guest name and it would pull up all their important details, this would save time as it would allow the user to quickly find a name, without having to search through hundred of rows. How ever the stake holder request they be able to add details to a specific guest by search. These include, phone number, country of residence, room they booked, the price, and any other general notes. This would add a layer of complexity as the Excel file is completely overwritten each time, but ill sort that out next week. The stake holder also had a few other minor tweaks such as, a display of the number of bookings currently stored, and a table showing the guests coming to stay tonight and their corresponding details. Overall the stakeholder was happy with the design.

![](https://github.com/netnz2019/HarryPDT2022/blob/main/wiki%20files/Booking_management.png) 
![](https://github.com/netnz2019/HarryPDT2022/blob/main/wiki%20files/Guest%20Info.png)
![](https://github.com/netnz2019/HarryPDT2022/blob/main/wiki%20files/project5.png)
![](https://github.com/netnz2019/HarryPDT2022/blob/main/wiki%20files/commit7.png)



***

## Holidays:

Over the holidays I spent most of the time first turning my mock up into a GUI using PyQt5. I then linked the front end to the back end, one issue o had was the GUI timing out when a function would run such as the download. To fix this I used something called multi pathing which basically allows you to run multiple commands at once, this prevent the GUI from "Not Responding". I then tackled the issues of saving data from certain columns to another spreadsheet and then reuploading to the spreadsheet once it has been updated. This was a bit of a challenge as the order of rows in the spreadsheet changes each time it is updated. To fix this I also save the name with the corresponding data, this meant I could reupload the data to specific names. This prevent the data from becoming jumbled up. To be honest this could of been a lot cleaner, by instead saving the entire spreadsheet before it was updated then reuploading the necessary data, or maybe even using a dictionary to assigning names to values. However using the power of for loops I managed to get it working. As I didn't have access to WIFI this was just one big commit. 

![](https://github.com/netnz2019/HarryPDT2022/blob/main/wiki%20files/project6.png)
![](https://github.com/netnz2019/HarryPDT2022/blob/main/wiki%20files/commit8.png)


***

## 25/07/22- 31/07/22:

This week I finished up some of the code to link the GUI to the Excel spreadsheet. I also did some boundary testing specifically on the country, phone number, room name and price inputs using the code below:

    `if int(price) > 10000:
         self.lineEdit.setPlaceholderText("To Rich")
         self.lineEdit.setText("")`

    `if len(phone) > 15 or len(phone) < 4:
         self.lineEdit.setPlaceholderText("Invalid Number")
         self.lineEdit.setText("")`

    `if len(room) > 8:
         self.lineEdit_2.setPlaceholderText("To Long")
         self.lineEdit_2.setText("")`

    `if len(country) > 56:
         self.lineEdit.setPlaceholderText("To Long")
         self.lineEdit.setText("")
     elif len(country) < 3:
         self.lineEdit.setPlaceholderText("To Short")
         self.lineEdit.setText("")`

I also then went through and commented my code, in hindsight it would have been easier to comment as I went as even I sometimes had no idea what the code was doing, which meant commenting did take quite a while. But adding the comments allows the program to be more sustainable so in the future if i come back to fix a bug ill know exactly what's going on.



![](https://github.com/netnz2019/HarryPDT2022/blob/main/wiki%20files/project7.png)
![](https://github.com/netnz2019/HarryPDT2022/blob/main/wiki%20files/commit9.png)










