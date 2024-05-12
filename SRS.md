# Software Requirements Specification

for

##   CineTicket Mobile Application

 Prepared by<br>
.....................................................<br>

  Yeash Zuddan Ali - 2111881642<br>

  Jim Howlader - 2111536642<br>

  Arafatul Hasan Sadoy - 2111337642<br>

  Sadman Basit - 2011559642<br> 

  MD Nabil Hasan - 2012370642<br>
.....................................................<br>

North South University<br>

Software Engineering (CSE - 327)<br>

7 April 2024

#  Chapter 1

#  Introduction:

In today's fast-paced entertainment world, the call for hassle-free ticketing options is louder than ever. With cinemas offering more immersive experiences, the importance of smooth ticket management systems cannot be overstated. That is where CineTicket steps in – a mobile app designed to transform how movie lovers handle their tickets online.

###   1.1 Purpose:
CineTicket is a mobile application designed to revolutionize the ticketing experience for movie lovers. In an era of rapid technological advancements and increasing digitalization, the need for a seamless and efficient ticket management system has become more pronounced than ever before. CineTicket is here to make your movie experience hassle-free. We've made a solution that puts flexibility in your hands, allowing you to effortlessly manage your movie tickets right from your mobile phone.

###  1.2 Intended Audience:

* Developers
* Designers
* Project Testers
* Marketing Department 
* Stakeholder


### 1.3 Intended Use:

1.3.1 Developers:

Developers involved in the project can utilize this SRS to gain a comprehensive understanding of the project's goals, functionalities, and areas of emphasis. It will guide developers in identifying which aspects require more attention, potential areas for enhancement, and the possibility of integrating new features or functionalities in future updates.

1.3.2 Project Testers:

Project testers will leverage this SRS as a reference for testing the software according to predefined requirements. By referring to the SRS, testers will enhance the organization of testing efforts, aiding them in pinpointing specific functionalities to test and identifying potential errors or bugs.

1.3.3 Marketing Department:

The marketing department will utilize this SRS to comprehend the platform's features and capabilities. This understanding will enable them to create effective promotional strategies, highlighting the benefits of the "CineTicket" to clients and users.


### 1.4 Product Scope:

CineTicket represents a groundbreaking mobile app that seeks to revolutionize how users engage with movie ticketing. With a focus on delivering a smooth and convenient platform, it enables movie enthusiasts to effortlessly handle their ticketing requirements using their smartphones. Here's what CineTicket has in store for you:

* Users can buy tickets from our mobile application.
* Users can pre-book upcoming movie tickets from our mobile application.
* Users will get digital movie tickets.
* Users can select their seat plan from the mobile application.
* Users can refund their tickets. (with condition)
* Users will get notifications for upcoming movies.
* Users can show their interest in their specific genre of movies.
* Users can review any movies that are showing on the screen.
* Users are provided with multiple payment choices.(bKash, Nagad, Debit Card, Credit Card)
* Users will get 24/7 customer support.
### The objective of our mobile application is to:
* Give users simplify their ticket purchasing directly from their smartphone.
* Give users a flexible ticket management system.

### Goals:

* Our goal is to make movie tickets easier to access.
* Provide the best movie experience to our users.
* Movie lovers can watch their demanding movies on the big screen.


### 1.5 Risk Definition:

* For unstable network connection product pictures or details can be shown a bit late.
* Too many server requests are not controllable for the server.
* Too many users at the same time can cause server traffic.

# Chapter 2
# Overall Description
We are developing a mobile-based application, “CineTicket” to help moviegoers to access their movie tickets digitally. our goal is to make buying movie tickets a breeze. We want to connect movie lovers with ticket sellers, giving them plenty of choices for buying, swapping, and organizing tickets. Our app will have a user-friendly design, making it easy for users to browse different movie genres, pick their seats, and securely pay for their tickets. 


## 2.1	User Classes and Characteristics

CineTicket categorised to two primary user classes:

* CineTicket Staff: Authorized person with varying access levels to manage movies, showtimes, tickets, customers, reports, and user accounts.
* Customers: Moviegoers who can browse movies, view showtimes, select seats, purchase tickets, and manage their bookings.

## 2.2	User Needs

### CineTicket Staff:
* Efficient movie and showtime management.
* Secure online ticket booking and sales.
* Real-time seat availability information.
* Comprehensive reporting and analytics for informed decision-making.
* User management for assigning appropriate access levels.

### Customers:
* Convenient and user-friendly interface for movie browsing and ticket selection.
* Secure online ticket purchases with various payment options.
* Ability to view and manage bookings easily.

## 2.3	Operating Environment

CineTicket will be a mobile-based application accessible through a standard on any device with an internet connection. It should be compatible with mobile device platforms (Android, iOS).

* Platform: Android, iOS
* Programming Language: Dart
* Framework: Flutter
* Database: Firebase

## 2.4	Constraints

* Development time and budget limitations.
* We have to develop the application in Dart language.
* Security measures to ensure data integrity and customer privacy.
* System performance and scalability to handle peak loads during popular movie releases.

## 2.5	Assumptions

* Users can read and write in English.
* Users are familiar with the product order confirmation process.
* Users have devices that support internet service.
* Users have basic mobile literacy and internet browsing skills.
* CineTicket staff will receive adequate training on using the CineTicket application effectively.

# Chapter 3 
# Requirements

## 3.1 Functional Requirements
### 1. Use Case: Purchasing Tickets
### User Story: As a movie enthusiast, I want to be able to buy tickets directly from the Cine Ticket mobile application, so I can easily secure my seats for the movie I want to watch.

### Confirmation:
1. Upon completing the ticket purchase, the user receives a confirmation email with details of their booking, including movie title, showtime, and seat selection.

1. The user's digital ticket is displayed on the app's interface, confirming their successful purchase and providing them with easy access to their ticket when needed.

### 2. Use Case: Refunding Tickets
### User Story: As a user of CineTicket, I want the option to refund my tickets under certain conditions, providing flexibility in case my plans change.
### Confirmation:


1. When initiating a ticket refund, the user needs to request the refund at least 12 hours before the movie starts.
1. Upon successful completion of the refund process, the user receives a notification confirming the cancellation of their ticket and the issuance of a refund, if applicable.

### 3. Use Case: Seat Selection
### User Story: As a moviegoer, I want the ability to select my preferred seats within the cinema auditorium when purchasing tickets through the CineTicket app.
### Confirmation:

1. The app displays an interactive seating map for the chosen movie screening, allowing users to select seats based on availability.
1. After selecting seats, the app will ask for confirmation of the chosen seats before moving on to the payment stage.


### 4. Use Case: Pre-booking Upcoming Movie Tickets
###  User Story: As a regular moviegoer, I want to pre-book tickets for future screenings through the CineTicket app to ensure I don't miss out on anticipated movies.
### Confirmation:

1. The app allows me to view a calendar of upcoming movie releases and their respective showtimes.   
1. After selecting a desired movie and showtime, I can proceed to pre-book tickets, with the option to choose specific seats if available.


### 5. Use Case: Digital Ticket Access

### User Story: As a user of CineTicket, I expect to receive digital tickets for my purchased movie tickets for easy access on my smartphone.

### Confirmation:

1. Upon completing a ticket purchase or pre-booking, the app provides a digital ticket within the user's account.
1. The digital ticket includes essential details such as movie title, showtime, cinema location and seat numbers.

### 6. Use Case: ​​Notification for Upcoming Movies
### User Story: As a movie enthusiast, I want to receive notifications from the CineTicket app about upcoming movie releases, special screenings, and promotions.
### Confirmation:
1. The app sends notifications to user's devices regarding upcoming movies based on their preferences and interests.
1. Users have the option to enable or disable notifications for different types of movie-related updates within the app settings.


### 7. Use Case: Genre Preferences
### User Story: As a user, I want to be able to indicate my interest in specific genres of movies within the CineTicket app, so I can receive personalized recommendations for films that align with my preferences.
### Confirmation:
1. After selecting their preferred genres from a list provided by the app, the user receives a confirmation message acknowledging their genre preferences.
1. The user starts receiving notifications and movie recommendations aligned with their selected genres, indicating that the app has effectively saved and applied their preferences.

### 8. Use Case: Customer Support
### User Story: As a user of CineTicket, I expect to have access to 24/7 customer support through the app in case I encounter any issues or have inquiries.

### Confirmation:
1. The user navigates to the app's customer support section and sees clear information about how to reach customer support representatives, including options for live chat, email, or phone support.
1. After reaching out to customer support through their preferred method, the user receives a timely response confirming receipt of their inquiry and providing assistance or resolution to their issue.
### 9.User Case: User Ratings and Reviews
### User Story: As a registered user of CineTicket, I want to be able to rate and review movies I have watched so that I can share my opinions with others and make informed decisions about future movie selections.
### Confirmation:
1. Users can rate movies on a scale of 1 to 5 stars based on their viewing experience.
1. Users have the option to write detailed reviews sharing their thoughts and experiences about the movie.
1. The app displays the average rating and total number of reviews for each movie prominently in the movie details section.


### 10.User Case: Wishlist
### User Story: As a registered user of CineTicket, I want to create and manage a wishlist of upcoming or desired movies so that I can keep track of them and receive notifications or updates when they become available for booking or screening.
### Confirmation:
1. Users can easily add movies to their wishlist from the movie details page or search results, using a simple and intuitive interface.
1. The wishlist functionality allows users to view their added movies, manage them by removing or marking as watched, and prioritize them based on their preferences.
1. Notifications are sent to users when movies in their wishlist become available for pre-booking or screening, ensuring timely updates and engagement with desired content.




## 3.2 Non Functional Requirements

### Performance Requirements:
***
 The system must not accumulate high numbers of users without any fault. Users must be able to signup as a new user to submit order and personalize his dashboard.

### Security Requirements:
***
 System will use secure database. System will use valid payment methods.

### Error Handling:
***
 OS must handle expected or non-expected errors in ways that prevent loss in information and long downtime period.

# Appendices
# Appendix A
## Glossary

### SRS:
***
 A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction.

### Terms of Service:
***
 The legal agreements outlining the terms, conditions, and policies governing the use of the "CineTicket" mobile ticket management system, including user rights and responsibilities.

### bKash:
***
 bKash (Bengali: বিকাশ) is a mobile financial service in Bangladesh operating under the authority of Bangladesh Bank as a subsidiary of BRAC Bank Limited. This mobile money system service company started as a joint venture between BRAC Bank Limited, and Money in Motion LLC. As a mobile financial service (MFS) provider in Bangladesh, bKash users can deposit money into their mobile accounts and then access a range of services.[Source: wikipedia]











