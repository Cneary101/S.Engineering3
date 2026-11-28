# Newspaper Delivery System

A Python command-line application. It manages customers, publications, newsagents, delivery people, routes, orders and billing records. Data is saved in a SQLite database using SQLAlchemy

**Requirements**
- Python 3 or above
- SQLAlchemy and bcrypt to run the application
- pytest to run the tests
SQLite is included with Python. The database file is created locally during setup

**Setup**
Extract the ZIP and open a terminal in S.Engineering3-main, beside Src and Docs. Run the following commands from that folder

**macOS / Linux** -> python3 -m venv .venv  
source .venv/bin/activate

**Windows PowerShell** -> py -m venv .venv
.\.venv\Scripts\Activate.ps1

**Install packages** -> python -m pip install sqlalchemy bcrypt pytest

**Run the application** -> python Src/Terminal.py

Use one of the demo accounts created by seed.py:

**Username / Password / Role**
admin1     1234    admin    (Passwords are hidden while typing 
clerk01    5678    clerk    Enter the password and press Enter)
clerk02	   9012	   clerk

**Main menu**
**Option    Feature    Available actions**
1	      Customers	    Create, read, list, update and delete eligible records
2	      Publications	Create, read, list, update and delete eligible records. Reading a publication with five or fewer copies displays a low-stock warning
3	      Delivery Persons	  Create, read, list, update and delete delivery people, using the stored delivery areas
4	      Delivery Dockets	  Manage route records containing a date, driver and status
5	      Orders	    Create, read, list, update and delete orders with publication items. A new order can also generate a bill and display an invoice
6	      Billing	Read     bills, list all or by customer, mark paid, update and delete
7      	Newsagents	    Create, read, list, update and deactivate newsagent records
8	      Exit	    Close the application

