[Data Model](https://anantshukla.atlassian.net/l/cp/4f7fjdEP)
![attachments\DataModelDiagram.drawio.png](attachments\DataModelDiagram.drawio.png)  
The data model for a travel booking system typically includes the following entities and their relationships:

1. User:
* Attributes: User ID, Username, Password, Email, Name, Address, Phone Number
* Relationships: One-to-many with Booking (one user can make multiple bookings)

1. Travel Package:
* Attributes: Package ID, Name, Destination, Duration, Description, Price
* Relationships: One-to-many with Booking (one package can have multiple bookings)

1. Booking:
* Attributes: Booking ID, User ID, Package ID, Booking Date, Status,Payment ID
* Relationships: Many-to-one with User (many bookings can be associated with one user), Many-to-one with Travel Package (many bookings can be associated with one package)

1. Hotel:
* Attributes: Hotel ID, Name, Location, Rating, Price Range
* Relationships: One-to-many with Room (one hotel can have multiple rooms)

1. Room:
* Attributes: Room ID, Hotel ID, Room Number, Room Type, Capacity
* Relationships: Many-to-one with Hotel (many rooms can belong to one hotel), One-to-many with Booking (one room can be booked multiple times)

1. Flight:
* Attributes: Flight ID, Airline, Departure Airport, Arrival Airport, Departure Date and Time, Arrival Date and Time, Price
* Relationships: One-to-many with Booking (one flight can be booked multiple times)

This data model captures the essential entities and their relationships in a travel booking system. It allows for the management of users, travel packages, bookings, hotels, rooms, flights. Additional entities and attributes can be included based on specific requirements and functionalities of the system.

