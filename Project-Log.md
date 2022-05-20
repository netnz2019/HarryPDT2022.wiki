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
This setup isn't as efficient and takes 10-15 seconds to do the downloads if the Saved cookies are expired, however if the cookies are still valid this only takes a few seconds.  

### Next week:
Ill research ways to run a python script from a java GUI and make a Simple GUI to test this.

***





