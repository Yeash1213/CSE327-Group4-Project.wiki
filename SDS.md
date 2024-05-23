# Use Case Diagram
![Untitled Diagram drawio (2)](https://github.com/Yeash1213/CSE327-Group4-Project/assets/92265832/7c5ce48c-345b-47ef-8d8a-b80141dc2bf5)

# Class Diagram
![Untitled Diagram drawio (4)](https://github.com/Yeash1213/CSE327-Group4-Project/assets/92265834/8e56f7a1-ced8-401f-a4bf-9db0a0b59e09)


# Extended Use Case:
## Yeash Zuddan Ali’s (2111881642) Part :
### Use Case: Selecting Movie Seats.


Actor: Customer

***

Description : 
1. Viewing seating layout. 
2. Showing seat availability, preferences and seat information.
***

Exception :
1. Required page not found. 
2. Database Error. 
***

Pre Condition:
1. Users can read and write in English.
1. Users have devices that support internet service.
1. Users have internet connection.
1. Users should familiar with browsing and can interact with mobile application.
***

Post Condition:
 1. Successful: Seat selection complete. 
 2. Unsuccessful: Stay on the same page or show an error while completing the process.

### User Case: Prebook Tickets

Actor: Customer
***

Description: 
1. First see which movie will be coming next.
1. If the movie released within a week, then you can have option for pre book the tickets.

***

Exception :
1. Required page not found. 
2. Database Error. 
***

Pre Condition:
1. Users can read and write in English.
1. Users have devices that support internet service.
1. Users have internet connection.
1. Users should familiar with browsing and can interact with mobile application.
***
Post Condition:
 1. Successful: Pre Booking complete. 
 2. Unsuccessful: Stay on the same page or show an error while completing the process.

## Jim Howlader’s (2111536642) Part:
### Use Case Name: Purchase Movie Ticket Online. 
Actor: Customer
***

Description :
1. View all shows' names ( old, new, upcoming) 
2. Available Movies, Tickets.
3. View Date and Time.
***

Exception :
 1. Required page not found. 
 2. Database error.
***

Pre Condition:
1. Users can read and write in English.
2. Users have devices that support internet service.
3. Users have internet connection.
4. Users should be familiar with browsing and can interact with mobile applications.
***


Post Condition: 
1. Successful: Ticket purchasing complete. 
2. Unsuccessful: Stay on the same page.
### Use Case Name: Online Ticket Refund.
Actor: Customer.
***

Description :
  1. View refund policy. 
  2. Terms and Conditions for ticket refunds.
***

Exception : 
  1. Required page not found.
  2. Database error. 
***

Pre Condition: 
1. Users can read and write in English.
2. Users have devices that support internet service.
3. Users have an internet connection.
4. Users should be familiar with browsing and can interact with mobile applications.
***


Post Condition: All terms and conditions for ticket refunds are showing.

## Sadman Basit (2011559642) Part:
### Use Case Name: Setting Movie Genre Preferences. 
Actor: User 
***

Description: 
1. User wants to indicate their interest in movie genres for personalized recommendations.
1. User selects preferred genres from the provided list.
***

Exception: 
1. Technical issues preventing access to genre preferences settings.
1. App fails to save user's preferences due to server or connectivity issues.
***

Precondition:
1. Users can read and write in English.
1. Users have devices that support internet service.
1. Users have an internet connection.
1. Users should have familiar with browsing and can interact with mobile applications. 
***


Post Condition:
***

 Successful:
1. User selects preferred genres.
1. App confirms genre preferences.
1. User starts receiving personalized recommendations aligned with selected genres.
***

Unsuccessful:
1. User encounters technical issues accessing genre preferences settings.
1. App fails to save user's preferences due to server or connectivity issues.


### Use Case Name: Accessing Customer Support.
Actor: User 
***

Description: 
1. User expects 24/7 access to customer support through the app.
1. User navigates to customer support section for assistance.

Exception: 
1. App's customer support section is inaccessible.
1. User does not receive a timely response from customer support.
 
Precondition:
1. Users can read and write in English.
1. Users have devices that support internet service.
1. Users have an internet connection.
1. Users should familiar with browsing and can interact with mobile applications. 

Post Condition:
***

Successful:
1. User accesses customer support section.
1. Clear information on reaching customer support provided.
1. User receives timely response confirming receipt of inquiry and assistance.
***

Unsuccessful:
1. App's customer support section is inaccessible.
1. User does not receive timely response from customer support.

## Arafatul Hasan Sadoy (2111337642) Part:
### Use Case: Digital Ticket Access

***

Actor: Customer

***

Description :

1. After successfully purchasing a ticket or pre-booking, our application generates a digital ticket within the user’s account.
2. This digital ticket contains crucial information, including the movie title, showtime, cinema location, and seat numbers.

***

Exception :

1. Required page not found.
1. Database Error.
***

Pre Condition:

1. Users can read and write in English.
1. Users have devices that support internet service.
1. Users have internet connection.
1. Users should familiar with browsing and can interact with mobile application.
***

Post Condition:

***

Successful: Congratulations! Your ticket purchase is complete. Here are the details:

***


Unsuccessful: Stay on the same page or show an error while completing the process.

###  Use Case: Notification for Upcoming Movies

Actor: Customer

***

Description :

***

Our application proactively notifies users about upcoming movies based on their preferences and interests. Users have the flexibility to customize their notification settings, enabling or disabling alerts for various movie-related updates within the app.

***

Exception :
1. Required page not found.
1. Database Error.
***

Pre Condition:

1. Users can read and write in English.
1. Users have devices that support internet service.
1. Users have internet connection.
1. Users should familiar with browsing and can interact with mobile application.
***

Post Condition:
***


Successful:  Notification sent.
***

Unsuccessful: show an error while completing the process.
##  MD Nabil Hasan(2012370642) part:
### Use Case: Managing Wishlist
Actor: Customer
***

Description:
***

* Adding Movies to Wishlist
* Viewing and Managing Wishlist
* Receiving Notifications
***

Exception Handling:
***

* Required page not found
* Database Error
***

Pre-Condition:
* User is logged into the app
* User has added movies to their Wishlist
* User's device has an active internet connection
***

Post Condition:
* Successful: User can manage their Wishlist and receive notifications seamlessly
* Unsuccessful: App displays error messages but allows continued usage of other features
### Use Case: Providing Movie Ratings and Reviews
Actor: Customer
***

Description:
* User selects the option to rate and review a movie
* System displays a rating interface for the user to choose a star rating (1 to 5 stars)
* User submits the star rating and optionally writes a detailed review
* System updates the movie's average rating and adds the review to the list
***

Exception Handling:
1. Required page not found
1. Database Error
***

Pre-Condition:
1. User is logged in and viewing the movie details.
1. User's device has an active internet connection.
***

Post Condition:
* Successful: User's rating and review are added to the movie's details
* Unsuccessful: User receives an error message if the submission fails


# Sequence Diagram
### Diagram By Yeash Zuddan Ali

![SD(Yeash) drawio](https://github.com/Yeash1213/CSE327-Group4-Project/assets/92265832/03f95ca2-d29b-4302-8c06-6725a21a5b2b)


### Diagram by Sadman Basit

![Sequence-Diagram-1](https://github.com/Yeash1213/CSE327-Group4-Project/assets/92265832/4c41037a-34a1-4fcf-bc37-1f43bb95b1dc)

### Diagram By Jim Howlader

![Sequence Diagram(jim howlader) drawio](https://github.com/Yeash1213/CSE327-Group4-Project/assets/92265832/dff06d2d-5344-455c-b078-ea46f9736bb5)


### Diagram By Arafatul Hasan Sadoy
![Digital_Ticket drawio_1](https://github.com/Yeash1213/CSE327-Group4-Project/assets/92265832/45c8dc0d-3825-4690-ab03-7066cc8f8458)

### Diagram By MD Nabil Hasan
![nqkN55s](https://github.com/Yeash1213/CSE327-Group4-Project/assets/92265832/30564d4c-4925-4123-8527-8f486dcc53c8)

