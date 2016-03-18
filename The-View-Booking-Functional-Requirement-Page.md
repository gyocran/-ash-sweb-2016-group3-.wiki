This page displays the bookings made by a particular user. It has a viewMyBooking() function that that takes in the user id and uses it to query the database in order to get the bookings for that particular user. The booking class which contains the viewMyBooking function includes an adb class which consists of the following functions.

The connect() function that connects to the database. The fetch() function that fetches or gets the results of the database. The query() function that queries the database to get the results.The get_num_rows() function returns the number of rows in the dataset and the get_insert_id which returns the last auto generated id. 

The viewMyBooking($userID) function uses the query(), fetch() and connect() functions of the adb class.

To use this function, just pass a user id as a parameter of the viewMyBooking function and it would generate results for you.