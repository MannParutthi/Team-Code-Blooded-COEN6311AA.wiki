

| UAT ID# | User Story | Preconditions / Data | Steps To Execute | Expected Results | **Pass/Fail** | Retest Date | Defect/Comments |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TC01 | As an agent, I want to create new travel packages, so that I can offer a variety of travel packages to my customers. | • The user should be already registered• The user should be registered as an Agent | 1. Launch the application and log in as an agent.
2. Navigate to the "Create Package" section.
3. Verify that the "Create Package" form is displayed with the following fields:
	* Destination City
	* Destination Country
	* Flights
	* No. of Days
	* No. of Nights
	* Price
	* Hotel Name
	* Activities

4. Enter valid data into the above fields:5. Click on the "Create Package" or "Save" button. | 1. Create Package page opens successfully.
2. User is able to enter details in all the fields successfully.
3. Package is created successfully.
4. Created Package is add to the List of package.
 | Pass |  |  |
| TC02 | As a customer, I want to see available travel packages, so that I can choose the one that suits my needs. | * The user should be already registered
* The system should have some packages available.
 | 1. Log in to the travel booking system as a customer.
2. Navigate to the "Browse Packages" section.
3. Verify that a list of available travel packages is displayed.
4. Verify that the displayed information matches the actual details
 | 1. The customer should be able to access the "Browse Packages" section.
2. The customer should be able to view a list of available travel packages.
3. The displayed information should match the actual details of the travel package.
 | Pass |  |  |
| TC03 | As a customer, I want to search for packages based on specific criteria like destination, so that I can find the most relevant options that are within my constraints. | * The customer is logged in to the travel booking system.
* There are existing travel packages available for searching.
 | 1. Log in to the travel booking system as a customer.
2. Navigate to the "Browse Packages" section.
3. Locate the search or filter options for travel packages.
4. Select the desired destination in the search field (e.g., "Montreal").
5. Click on the search button.
 | 1. The customer should be able to access the "Browse Packages" section.
2. The customer should be able to locate and use the search or filter options for travel packages.
3. The customer should be able to select a specific destination in the search field.
4. The system should update the displayed travel packages based on the specified destination.
5. Only travel packages matching the entered destination should be displayed.
 | Pass |  |  |
| TC04 | As a customer, I want the ability to select flights for my custom package, so that I can create my personalized travel itinerary. | * The customer is logged in to the travel booking system.
* There are available flights and custom package creation functionality.
 | 1. Log in to the travel booking system as a customer.
2. Navigate to the "Create Custom Package".
3. Select the Destination City.
4. Select the dropdown to add flights to the custom package.
5. Choose a desired flight by selecting it from the dropdown.
6. Save package.
 | 1. The customer should be able to access the "Create Custom Package".
2. The customer should be able to select the destination city.
3. A list of available flights should be displayed, including relevant details.
4. The system should accurately add the selected flight to the custom package.
5. The custom package should include the selected flight.
 | Pass |  |  |
| TC05 | As a customer, I want the ability to select hotels for my custom package, so that I can choose accommodations that suit my preferences. | * The customer is logged in to the travel booking system.
* There are available hotels and custom package creation functionality.
 | 1. Log in to the travel booking system as a customer.
2. Navigate to the "Create Custom Package".
3. Select the Destination City.
4. Select the dropdown to add hotels to the custom package.
5. Enter the number of days.
6. Click the ‘Add’ button.
7. Repeat steps 4-6 to add multiple hotels.
8. Save package.
 | 1. The customer should be able to access the "Create Custom Package".
2. The customer should be able to select the destination city.
3. A list of available hotels should be displayed, including relevant details.
4. The system should accurately add the selected hotel to the custom package.
5. The custom package should include the selected hotels.
 | Pass |  |  |
| TC06 | As a customer, I want to select activities for my custom package, so that I can customize my travel experiences. | * The customer is logged in to the travel booking system.
* There is available custom package creation functionality.
 | 1. Log in to the travel booking system as a customer.
2. Navigate to the "Create Custom Package”.
3. Enter all the relevant package details.
4. Select activities to be included.
5. Save package.
 | 1. The customer should be able to access the "Create Custom Package".
2. The customer should be able to select relevant options for all the fields.
3. The customer should be able to select activities and add it to the custom package.
4. The system should accurately add the selected activities to the custom package.
 | Pass |  |  |
| TC07 | As a customer, I want to view the total cost of my custom package in real-time, so that I can make informed decisions. | * The customer is logged in to the travel booking system.
* The customer has selected and added components (flights, hotels, activities) to the custom package.
 | 1. Log in to the travel booking system as a customer.
2. Navigate to the "Create Custom Package".
3. Add desired components (flights, hotels, activities) to the custom package.
 | 1. The customer should be able to add and remove components from the custom package.
2. The system should update the total cost of the custom package in real-time.
3. The updated total price should be accurately displayed on the screen.
4. Changes made to the custom package should trigger dynamic adjustments to the total price.
 | Pass |  |  |
| TC08 | As an agent, I want to store and manage custom packages created by customers, so that I can offer them as options to other customers. | * The agent is logged in to the travel booking system.
* There are custom packages created by customers.
 | 1. Log in to the travel booking system as an agent.
2. Navigate to the "Manage Custom Packages".
3. Select the package to be updated/edited from the dropdown.
4. Edit required fields to be updated.
5. Click ‘Save’ option.
 | 1. The agent should be able to access the "Manage Custom Package".
2. A list of package numbers should be displayed.
3. The agent should be able to select the package number.
4. On select, all the fields of the package should become editable.
5. The custom package should updated with the changes.
 | Pass |  |  |
| TC09 | As a user, I want to create a user account, so that I can easily access the travel booking system. | • The user should not be already registered• The user's email ID should be unique | 1. Navigate to the home page and select 'sign up'
2. Enter the details for first name, last name, Date of Birth, Email Id, Password
3. Select type as ‘Customer/Agent’
4. Hit the Sign-up button.
 | 1. Signup page openssuccessfully.
2. User is able to enterdetails in all the fieldssuccessfully.
3. User is successfullysigned up.
 | Pass |  |  |
| TC10 | As a user, I want to log in to my account, so that I can view personalized information, perform actions associated with my account and manage my bookings. | • The user has already registered• The user has not logged in.• The user inputs the correct credentials. | 1. Enter the email-id andpassword
2. Click on Login Button
 | 1. User can see the homepage of the website.
2. User is able to enter theemail id and passwordsuccessfully.
3. User is able to loginsuccessfully and userdashboard page opens.
 | Pass |  |  |
| TC11 | As an agent, I want to have an admin account with elevated privileges, so that I can manage packages, bookings, and customer accounts. | * The user have valid agent rights, assured through the correct login credentials
 | 1. Go to the login URL and enter valid credentials
 | 1. The user is able to login successfully as an Agent, and see the dashbaord with elevated privilages once logged in.
 | Pass |  |  |

