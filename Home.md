# Welcome to the pyrequest wiki!

This repository is currently a work in progress, current functions are subject to change and new functions are in the works. So, bear with me here.
When using this module please refer to me as Annalise Jensen not Benjamin _(I transitioned after creating this github account and can't change the username.  :/ )_

## What is pyrequest?

Pyrequest is a simple python library utilizing selenium to access NASA's AppEARS website, to provide fuctions to be used in automation algortihms. These can be used to create multiple requests in a single session and browse a users requests. 

## What can pyrequest do?

The purpose of pyrequest is to handle the back-end communication with the AppEARS website creating more user-friendly tools and algorithms to help in automation. Pyrequest can open AppEARS, login with provided credentials, navigate to the explore and extract area tabs, create and submit appears requests, browse a users AppEARS requests, store names and locations of a users appears requests in a dictionary, and open the contents page for a request. 

For more advanced users a get_element_by_xpath function is provide to enable custom algorithms.

Currently in progress - downloading data from an AppEARS request.

## What is required to run pyrequest?

### Selenium
> install selenium onto your local machine, you can do this by typing `pip install selenium` into the command prompt
### chromedriver.exe
> download the repository and run chromedriver.exe
### Pyrequests
> install pyrequests onto your local machine, you can do this by typing `pip install git+https://github.com/https://github.com/Benjamin-E-Jensen/pyrequest.git` into the command prompt