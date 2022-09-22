## Boundary testing:
My program requires a few different inputs, most of these are inputted from external websites. However their are also a few inputted by the user, to insure these inputs were valid I completed boundary testing. This boardy testing is evident in [MainWindow.py](https://github.com/netnz2019/HarryPDT2022/blob/main/Booking%20Download%20py/MainWindow.py) between lines 455-490. Here's a snippet of the code showing the 
boundary tests of a country input:
'''                    if country != "":
                        if len(country) > 56:
                            self.lineEdit.setPlaceholderText("To Long")
                            self.lineEdit.setText("")
                        elif len(country) < 3:
                            self.lineEdit.setPlaceholderText("To Short")
                            self.lineEdit.setText("")
                        else:
                            ws.cell(row=val.row, column=9).value = country'''