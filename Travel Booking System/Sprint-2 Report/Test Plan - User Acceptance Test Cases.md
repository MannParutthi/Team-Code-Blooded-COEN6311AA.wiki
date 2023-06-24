

| UAT ID# | User Story | Preconditions / Data | Steps To Execute | Expected Results | **Pass/Fail** | Retest Date | Defect / Comments |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TC01 | As a customer, I want to create a booking for the selected package, so that I can plan my travel arrangements independently. | * The user should be already registered
* The user should be registered as a Customer
 | 1. Launch the application and log in as a customer
2. Navigate to the "Create Booking" section.
3. Verify that the "Create Booking" form is displayed with the following fields:
	* Customer Id
	* Travel Package Id
	* Departure Date

 4. Enter valid data into the above fields: 5. Click on the "Create Booking" button | 1. Create Booking page opens successfully.
2. User is able to enter details in all the fields successfully.
3. Booking is created successfully.
4. Created Booking is added to the List of bookings.
 | Pass |   |   |
| TC02 | As a customer, I want to view my bookings and their details, so that I can keep track of my travel plans. | * The user should be already registered
* The user should be registered as a Customer
* The user should have made the booking successfully
 | 1. Launch the application and log in as a customer
2. Navigate to the "View Bookings" section.
3. Verify that the list of all created bookings is displayed
4. Verify that the displayed information matches the actual details
 | 1. The customer should be able to access the "View Bookings" section.
2. The customer should be able to view a list of bookings done.
3. The displayed information should match the actual details of the travel package.
 | Pass |  |  |
| TC03 | As an agent, I want to modify bookings upon customer requests like change in dates, add/remove activities, etc., so that I can accommodate their travel preferences | * The user should be already registered
* The user should be registered as an Agent
* The user should have made the booking successfully
 | 1. Launch the application and log in as an agent
2. Navigate to the "Update Bookings" section.
3. Enter valid data into the fields which you want to update: 
	* Customer Id
	* Travel Package Id
	* Departure Date
4. Click on the "Update Booking" button
 | 1. Update Booking page opens successfully.
2. User is able to update details in all the fields successfully.
3. Booking is created successfully.
4. Update Booking is added to the List of bookings.
 | Pass |  |  |
| TC04 | As an agent, I want to view reports on customer bookings and revenue, so that I can assess the performance of the business. | * The user should be already registered
* The user should be registered as an Agent
 | 1. Launch the application and log in as an agent
2. Navigate to the "Get Bookings Report" section
3. Verify the report which shows revenue by travel package
4. Verify that the displayed information matches the actual details
 | 1. The agent should be able to access the "Get Bookings Report" section.
2. The agent should be able to view a list of bookings done and number of bookings
3. The displayed information should match the actual details of the travel package and its bookings
 | Pass |  |  |
| TC05 | As an agent, I want to send notifications to customers regarding their bookings, so that they stay informed. | * The user should be already registered
* The user should be registered as an Agent
 | 1. Launch the application and log in as an agent
2. Navigate to the "Create Booking" section.
3. Create the booking successfully
4. Notification is automatically sent to the customer on booking
 | 1. User is able to receive Email notification after the booking is done successfully
 | Pass |  |  |
| TC06 | As an agent, I want to manage agent accounts (update profile), so that I can control access and permissions. | * The user should be already registered
* The user should be registered as an Agent
 | 1. Launch the application and log in as an agent
2. Navigate to the "Update Profile" section.
3. Enter valid data into the fields which you want to update: 
	* First Name
	* Last Name
	* Date of Birth
4. Click on the "Update Profile" button
 | 1. Update Profile page opens successfully.
2. User is able to update details in all the fields successfully.
3. Profile is updated successfully.
4. Updated Profile changes are visible.
 | Pass |  |  |

