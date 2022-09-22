## Sustainability and future proofing:
Sustainability and future proofing is making sure that in the future the program is able to continue to work well in the future and changes are easily made, I made my program sustainability and future proof by:
* The program relies heavily on the use of cookies to bypass the two factor authentication if the required cookies changes in the future the whole program becomes unusable, to resolve this issue I did a few things. First I made sure to include the option for the program to grab new cookies if the old ones fail, this involves the user completing the two factor authentication then it grabs the new cookies. I also made sure that I used only the bare minimum cookies required to login in order to allow the user to easily manually grab cookies if required. 
* Because of the absence of a API I was forced to use selenium a library used to access the browser. This basically takes the id assigned to buttons an inputs and shows the program where to click or write. However in the event these are changed the program would fail to run as it wouldn't be able to find the button or input. To make these ids easy to reassign I put all these in a separate file(settings.py) this contains all the ids with their own variables. I also added a mode called "Headed debugging" this unhides the browser as the code runs allowing me or another programmer to come back in the future and see exactly what happing in the browser as the program runs.
* The format of the excel file is reformatted into a universal format, in the event that the input format is changed the output format would be incorrect. to make this easier to fix in the event of a change I made sure that the formatting was done separately for each spreadsheet in they own .py file. This makes it easier to look at what changes are being done to each file and it can be fixed by changing one or two lines.
* I commented all major parts and functions of the code, I tried to avoid going over board and commenting print statements and rather wrote a description of what each file does as well as commenting the purpose of functions. This makes it easier for me or another programmer to come back and fix bugs or improve the program.
My efforts in insuring the program was sustainable and future proof should help keep the program running and useful in the future.

## Functionality:
Functionality is the features or functions in the program which make it more intuitive. I increased the functionality of my program by:
* The purpose of the program is to produce an excel file containing all bookings, previously this was done manually so I automated it. By doing it manually you are free to make any changes to the file however my first versions would delete everything from the file and update it with the new bookings. This meant the user could not add or change any of the data. To solve this what I did was program it to scan the output file and look for any changes, then if a change was detected it would take the data from that row and save it to a separate spreadsheet. Once the output file has been updated with the new bookings the program scans through the names in the file looking for a match to one of the names in the row saved earlier. Then if there is a match, the data from that row in the output file will be updated to the data from the saved row. This allows the user to add data freely without it being deleted.
* Often the user needs to find the information of a guest promptly. In order to achieve this previously the user would have to search through the spreadsheet looking for the guest. However this was often difficult due to the large number of name not in alphabetical order to solve this I added search functionality allowing the user to search for a name within the gui, this would present relevant information such as price, check in date, check out date and so on... However I also realized that being able to search for a guest and then edit their information was also a key functionality and so I added a few inputs for that.
* In order to quickly see which guests were coming on the current day I added a section on the main screen which displays the information of the guests arriving on that day. This allows the user to quickly get the necessary information without having to open the spreadsheet.
* The ability to selectively get a range of dates from past or present  is a key feature, this comes in handy when needing to get information for tax or information for the cleaners. I added this functionality allowing you to select any range of dates and download the data to a separate excel file
I think my final program was very functional, meeting the expectations of the stakeholder and adding extra functionality to even further inhance the experience.

## Privacy:
Privacy is the act of keeping important information private. I made sure to make the program as private as possible by:

* The outputs coming from booking.com occasionally contain credit card information. This information in the wrong hands could lead to disaster to prevent this I completely remove that column of data. This prevents people such as cleaners or random people who may find a paper copy from potentially using their credit card.
* To login to these booking platforms a username and password is required, I don't know a lot about programming security features however I made sure to store these on their own file and keep this only on the computer and definitely not on GitHub.
I managed to make sure my program kept information private and stopping any potential privacy risks

## End-user considerations:
End-user considerations is about making sure you consider how to better the program in order to best suit it to the user. This can be achieved with consultation with the user and testing. I did this by:

* I made sure to have regular meetings with my stakeholder, most of these resulting in an improvement. This allowed me to best meet the requirements of the stake holder.
* I got a hold of what the stake holder wanted the output file to look like so I could replicate it.
* I included an option to download a custom list of dates which they say will come in handy when completing their tax
* I showed the user the GUI mock layout and allowed them to move the widgets around to their preference.
I think I did a good job making sure the end user was happy with the product making it more worth while.

## Tools Used
Throughout the project I relied on multiple different tools to complete it effectively, one of these being pyqt5. Pyqt5 is a library and GUI design studio which allows you to easily create GUIs. This saved a lot of time manually programming a GUI as all the widgets are drag and drop. It may not produce the most elegant or modern GUIS however the functionality and ease of use makes up for that. A drag and drop GUI allowed me to easily make changes as the stake holder came up with new ideas. To my knowledge I don't think their is any other ways to design GUIS in python with a drag and drop builder. Another useful tool I used was Balsamiq wireframes, a tool used to create quick gui mockups digitally. What I found most useful about Balsamiq is the simplicity, it stops you from spending to much time making sure every colour or font is right because you cant change it. When I went to present my mock up to the stake holder I simply put the laptop Infront of them and let them drag the widgets round to their liking, this would not have been as easy to do on paper and ultimately lead to a product the stakeholder was happier with. However without the use of GitHub I think my outcome may have been quite different. Their were multiple occasions where I mucked around with code until the program was broken, however thanks to GitHub I had the latest working on hand. What I liked the most about using GitHub is the ability to manage the entire project in just one application. The use of the Kanban board was helpful in seeing the progress I'm making. It also allowed me to manage my time well and made me plan for the future. I could also document my project on GitHub, it is this ability to do everything on one platform which made GitHub an important tool.








