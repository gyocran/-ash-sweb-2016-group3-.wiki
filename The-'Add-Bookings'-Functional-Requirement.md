# The Add Booking Page

This page has text boxes that take in the details of a booing. The User enters a user id, the organizations name, the event name, the events description, the lab, the booking date and the booking time.

There is a constraint on the entry to prevent one lab from being booked multiple times on the same date and time. Hence, every booking is unique.

It has a date entry that can drop down into a calendar. The user then selects the preferred time. It also has some time slots that the user can select from. These time slots have an interval of one hour.

The classes used are the labs class and the bookings class. The form takes the names of the labs form the labs table and as such, there is a need for the labs class.

As at now, the bookings class just has one function and that is the add bookings function. The labs class also has one function which is the getAllLabs function

## Add Bookings Functional Requirement With AJAX

The addbooking page is basically a form in which the user enters the details of the booking he wants to make. After a successful add, the is an alert which displays the booking made. the user can then choose to addannother booking or leave the page to view other bookings made

### What the AJAX does
The aim of adding ajax to the addbooking page is to ensure that the page does not reload after the booking has been made.

In a sense,the addition is done in the background and this saves a lot of time and money because the page does not have to reload. 



