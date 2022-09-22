## Boundary testing:
My program requires a few different inputs, most of these are inputted from external websites. However their are also a few inputted by the user, to insure these inputs were valid I completed boundary testing. This boardy testing is evident in [MainWindow.py](https://github.com/netnz2019/HarryPDT2022/blob/main/Booking%20Download%20py/MainWindow.py) between lines 455-490. Here's a snippet of the code showing the 
boundary tests of a country input:
![](https://github.com/netnz2019/HarryPDT2022/blob/main/wiki%20files/Screenshot%202022-09-22%20224033.png)
Basically it takes the country input and checks if its bellow 56 character(longest country name) and no less than 3, shortest  country name. If it does not meet these requirements the placeholder text in the input box will be changed accordingly.


