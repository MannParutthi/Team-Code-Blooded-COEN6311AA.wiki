### Introduction:

In Agile software development, it is essential to test the code implemented within a sprint during the same sprint. Therefore, for this project, the features developed for the sprint have undergone manual black box testing. It's important to note that testing was concluded on June 19th, and therefore, some of the results mentioned in this report might not fully reflect the final functionality of the project code. The project code is currently undergoing a design freeze on June 20th at 11:59 pm.

### Item PASS/FAIL Criteria:

The classes and the test cases have binary pass/fail criteria. For example, when testing page login, the test passes if the application navigates to the correct page and fails otherwise. 

### Testing:The objective of this test plan is to ensure the robustness and expected functionality of the system by covering all possible user actions for the use cases implemented during all the sprints.

This test plan outlines the test cases to be executed for each implemented use case. The test cases will cover various user actions and validate the system's reactions to ensure it meets user expectations. The tests will be executed in the specified test environment, and any deviations or defects encountered will be documented for resolution.

The test plan includes test case descriptions, expected results, the test environment specifications, and the overall test execution process. The deliverables of this test plan will include test results, defect reports (if any), and a test summary report.

Sprint 1 covers **Epic 1 : Package Management, Epic 4 : Custom Package Creation, Epic 6 : User Account Management.**



| **UAT ID#** | **User Story** | **Preconditions / Data** | **Steps To Execute** | **Expected Results** | **Pass/Fail** | **Retest Date** | **Defect/Comments** |
| TC01 | As an agent, I want to create new travel packages, so that I can offer a variety of travel packages to my customers. | * The user should be already registered
* The user should be registered as an Agent
 | Launch the application and log in as an agent.Navigate to the "Create Package" section.Verify that the "Create Package" form is displayed with the following fields:Destination CityDestination CountryFlightsNo. of DaysNo. of NightsPriceHotel NameActivities1. Enter valid data into the above fields:
1. Click on the "Create Package" or "Save" button.
 | Create Package page opens successfully.User is able to enter details in all the fields successfully.Package is created successfully.Created Package is add to the List of package. | Pass |  |  |
| TC02 | As a customer, I want to see available travel packages, so that I can choose the one that suits my needs. | The user should be already registeredThe system should have some packages available. | Log in to the travel booking system as a customer.Navigate to the "Browse Packages" section.Verify that a list of available travel packages is displayed.Verify that the displayed information matches the actual details | The customer should be able to access the "Browse Packages" section.The customer should be able to view a list of available travel packages.The displayed information should match the actual details of the travel package. | Pass |  |  |
| TC03 | As a customer, I want to search for packages based on specific criteria like destination, so that I can find the most relevant options that are within my constraints. | The customer is logged in to the travel booking system.There are existing travel packages available for searching. | Log in to the travel booking system as a customer.Navigate to the "Browse Packages" section.Locate the search or filter options for travel packages.Select the desired destination in the search field (e.g., "Montreal").Click on the search button. | The customer should be able to access the "Browse Packages" section.The customer should be able to locate and use the search or filter options for travel packages.The customer should be able to select a specific destination in the search field.The system should update the displayed travel packages based on the specified destination.Only travel packages matching the entered destination should be displayed. | Pass |  |  |
| TC04 | As a customer, I want the ability to select flights for my custom package, so that I can create my personalized travel itinerary. | The customer is logged in to the travel booking system.There are available flights and custom package creation functionality. | Log in to the travel booking system as a customer.Navigate to the "Create Custom Package".Select the Destination City.Select the dropdown to add flights to the custom package.Choose a desired flight by selecting it from the dropdown.Save package. | The customer should be able to access the "Create Custom Package".The customer should be able to select the destination city.A list of available flights should be displayed, including relevant details.The system should accurately add the selected flight to the custom package.The custom package should include the selected flight. | Pass |  |  |
| TC05 | As a customer, I want the ability to select hotels for my custom package, so that I can choose accommodations that suit my preferences. | The customer is logged in to the travel booking system.There are available hotels and custom package creation functionality. | Log in to the travel booking system as a customer.Navigate to the "Create Custom Package".Select the Destination City.Select the dropdown to add hotels to the custom package.Enter the number of days.Click the ‘Add’ button.Repeat steps 4-6 to add multiple hotels.Save package. | The customer should be able to access the "Create Custom Package".The customer should be able to select the destination city.A list of available hotels should be displayed, including relevant details.The system should accurately add the selected hotel to the custom package.The custom package should include the selected hotels. | Pass |  |  |
| TC06 | As a customer, I want to select activities for my custom package, so that I can customize my travel experiences. | The customer is logged in to the travel booking system.There is available custom package creation functionality. | Log in to the travel booking system as a customer.Navigate to the "Create Custom Package”.Enter all the relevant package details.Select activities to be included.Save package. | The customer should be able to access the "Create Custom Package".The customer should be able to select relevant options for all the fields.The customer should be able to select activities and add it to the custom package.The system should accurately add the selected activities to the custom package. | Pass |  |  |
| TC07 | As a customer, I want to view the total cost of my custom package in real-time, so that I can make informed decisions. | The customer is logged in to the travel booking system.The customer has selected and added components (flights, hotels, activities) to the custom package. | Log in to the travel booking system as a customer.Navigate to the "Create Custom Package".Add desired components (flights, hotels, activities) to the custom package. | The customer should be able to add and remove components from the custom package.The system should update the total cost of the custom package in real-time.The updated total price should be accurately displayed on the screen.Changes made to the custom package should trigger dynamic adjustments to the total price. | Pass |  |  |
| TC08 | As an agent, I want to store and manage custom packages created by customers, so that I can offer them as options to other customers. | The agent is logged in to the travel booking system.There are custom packages created by customers. | Log in to the travel booking system as an agent.Navigate to the "Manage Custom Packages".Select the package to be updated/edited from the dropdown.Edit required fields to be updated.Click ‘Save’ option. | The agent should be able to access the "Manage Custom Package".A list of package numbers should be displayed.The agent should be able to select the package number.On select, all the fields of the package should become editable.The custom package should updated with the changes. | Pass |  |  |
| TC09 | As a user, I want to create a user account, so that I can easily access the travel booking system. | * The user should not be already registered
* The user's email ID should be unique
 | Navigate to the home page and select 'sign up'Enter the details for first name, last name, Date of Birth, Email Id, PasswordSelect type as ‘Customer/Agent’Hit the Sign-up button. | Signup page openssuccessfully.User is able to enterdetails in all the fieldssuccessfully.User is successfullysigned up. | Pass |  |  |
| TC10 | As a user, I want to log in to my account, so that I can view personalized information, perform actions associated with my account and manage my bookings. | * The user has already registered
* The user has not logged in.
* The user inputs the correct credentials.
 | Enter the email-id andpasswordClick on Login Button | User can see the homepage of the website.User is able to enter theemail id and passwordsuccessfully.User is able to loginsuccessfully and userdashboard page opens. | Pass |  |  |
| TC11 | As an agent, I want to have an admin account with elevated privileges, so that I can manage packages, bookings, and customer accounts. | The user have valid agent rights, assured through the correct login credentials | Go to the login URL and enter valid credentials | The user is able to login successfully as an Agent, and see the dashbaord with elevated privilages once logged in. | Pass |  |  |

Sprint 2 covers **Epic 2 : Booking Management, Epic 3 : Agent Management.**



| **UAT ID#** | **User Story** | **Preconditions / Data** | **Steps To Execute** | **Expected Results** | **Pass/Fail** | **Retest Date** | **Defect / Comments** |
| TC01 | As a customer, I want to create a booking for the selected package, so that I can plan my travel arrangements independently. | The user should be already registeredThe user should be registered as a Customer | Launch the application and log in as a customerNavigate to the "Create Booking" section.Verify that the "Create Booking" form is displayed with the following fields:Customer IdTravel Package IdDeparture DateEnter valid data into the above fields:Click on the "Create Booking" button | Create Booking page opens successfully.User is able to enter details in all the fields successfully.Booking is created successfully.Created Booking is added to the List of bookings. | Pass |   |   |
| TC02 | As a customer, I want to view my bookings and their details, so that I can keep track of my travel plans. | The user should be already registeredThe user should be registered as a CustomerThe user should have made the booking successfully | Launch the application and log in as a customerNavigate to the "View Bookings" section.Verify that the list of all created bookings is displayedVerify that the displayed information matches the actual details | The customer should be able to access the "View Bookings" section.The customer should be able to view a list of bookings done.The displayed information should match the actual details of the travel package. | Pass |  |  |
| TC03 | As an agent, I want to modify bookings upon customer requests like change in dates, add/remove activities, etc., so that I can accommodate their travel preferences | The user should be already registeredThe user should be registered as an AgentThe user should have made the booking successfully | Launch the application and log in as an agentNavigate to the "Update Bookings" section.Enter valid data into the fields which you want to update:Customer IdTravel Package IdDeparture DateClick on the "Update Booking" button | Update Booking page opens successfully.User is able to update details in all the fields successfully.Booking is created successfully.Update Booking is added to the List of bookings. | Pass |  |  |
| TC04 | As an agent, I want to view reports on customer bookings and revenue, so that I can assess the performance of the business. | The user should be already registeredThe user should be registered as an Agent | Launch the application and log in as an agentNavigate to the "Get Bookings Report" sectionVerify the report which shows revenue by travel packageVerify that the displayed information matches the actual details | The agent should be able to access the "Get Bookings Report" section.The agent should be able to view a list of bookings done and number of bookingsThe displayed information should match the actual details of the travel package and its bookings | Pass |  |  |
| TC05 | As an agent, I want to send notifications to customers regarding their bookings, so that they stay informed. | The user should be already registeredThe user should be registered as an Agent | Launch the application and log in as an agentNavigate to the "Create Booking" section.Create the booking successfullyNotification is automatically sent to the customer on booking | User is able to receive Email notification after the booking is done successfully | Pass |  |  |
| TC06 | As an agent, I want to manage agent accounts (update profile), so that I can control access and permissions. | The user should be already registeredThe user should be registered as an Agent | Launch the application and log in as an agentNavigate to the "Update Profile" section.Enter valid data into the fields which you want to update:First NameLast NameDate of BirthClick on the "Update Profile" button | Update Profile page opens successfully.User is able to update details in all the fields successfully.Profile is updated successfully.Updated Profile changes are visible. | Pass |  |  |

Sprint 3 covers **Epic 5 : Payment Processing.**



| **UAT ID#** | **User Story** | **Preconditions / Data** | **Steps To Execute** | **Expected Results** | **Pass/Fail** | **Retest Date** | **Defect / Comments** |
| TC01 | As a customer, I want to provide my payment information securely, so that I can complete the booking process. | The user should be already registeredThe user should be registered as a CustomerThe user should have a supported valid card. | Launch the application and log in as a customerNavigate to the "Create Booking" section.Verify that the "Create Booking" form is displayed with the following fields and enter valid data for the fields.Click on the "Provide payment details" button.Enter Card Details.Click on the “Pay“ button | Money is debited from the customer's account.A payment status message is displayed to the customer.Booking is created successfully.Created Booking is added to the List of bookings. | Pass |   |   |
| TC02 | As a customer, I want to receive confirmation of my payment and booking so that I have proof of payment and booking. | The user should be already registeredThe user should be registered as a CustomerThe payment was successful | User (Customer) should make the successful payment for the bookingCustomer should check their email for payment confirmation and successful booking details. | The customer receives an email for a successful payment.Verify that the list of all created bookings is displayed | Pass |  |  |
| TC03 | As an agent, I want to integrate a payment processing API into the system, so that payments can be made by the customer using the application. | The agent has an active stripe account.The agent has a valid private and public API keys.The agent has completed all the steps at stripe dashboard required to process payment such as bank details. | The agent needs create a developer account on stripe<https://stripe.com/en-ca> .The agent activates the developer API keys.The agent provides the necessary details at stripe dashboard such as bank details and verification. | Payment integration is successfulAgent successfully receives the payment in their bank account. | Pass |  |  |
| TC04 | As a customer, I want the ability to cancel bookings within the system, ensuring my reservations are properly cancelled and refunded if applicable. | The user should be already registeredThe user should be registered as a CustomerThe user should have a complete booking. | Launch the application and log in as a customerNavigate to the "View Bookings" section.Select the booking customer wants to cancel.Click on cancel booking option. | The booking is successfully cancelled.The customer receives the refund if applicable. | Pass |  |  |
| TC05 | As an agent, I want the capability to cancel bookings on behalf of customers within the system, ensuring their reservations are properly canceled and refunded if applicable. | The booking should already be created with completed payment. | Launch the application and log in as a agentNavigate to the "View Bookings" section.Select the booking agents wants to cancel.Click on cancel booking option. | The booking is successfully cancelled.The customer receives the refund if applicable. | Pass |  |  |
| TC06 | As an agent, I need the ability to delete travel packages that were created on the system, allowing me to remove outdated or unavailable travel options and keep the listings up-to-date. | The user should be already registeredThe user should be registered as a Agent | Launch the application and log in as a agentNavigate to the "View Travel Package" section.Select the package agents wants to cancel.Click on delete package option. | The travel package is not visible under “view packages“ to the agent.The travel package is not visible under “view packages“ to the customer. | Pass |  |  |

### Inspections:



| Class Name: | Bookings |
| Class Name is a Noun (not a verb) | (Bookings) is a noun |
| Variables and methods of the class follow the same naming convention (all lowercase, or camelCase or lower\_case) | Follows naming convention standards(camelCase) |
| No code duplication in the functions | No duplicate functionality |
| Results | PASS |



| Class Name: | TravelPackage |
| Class Name is a Noun (not a verb) | (TravelPackage) is a noun |
| Variables and methods of the class follow the same naming convention (all lowercase, or camelCase or lower\_case) | Follows naming convention standards(camelCase) |
| No code duplication in the functions | No duplicate functionality |
| Results | PASS |



| Class Name: | User |
| Class Name is a Noun (not a verb) | (User) is a noun |
| Variables and methods of the class follow the same naming convention (all lowercase, or camelCase or lower\_case) | Follows naming convention standards(camelCase)attachments\vjSGFBKNjpzm7JfjgAC3iVw8ePqULrmsTKwloeqZXW5YH1jKuOdAN6jxwT0fo4yxkpHCPRsM8Vt3pCYaTkVv8ga_alFovQDQv7m_tA_Yf19G4erTA8kY1sfSFQpz17__VzZQQz_8EXIFhozUybuWOEI |
| No code duplication in the functions | No duplicate functionality |
| Results | PASS |



| Class Name: | Flight |
| Class Name is a Noun (not a verb) | (Flight) is a noun |
| Variables and methods of the class follow the same naming convention (all lowercase, or camelCase or lower\_case) | Follows naming convention standards(camelCase) |
| No code duplication in the functions | No duplicate functionalityattachments\6sEsgSFDsHhP6WrleFxgCEb6EYIws1CHioRb3QkssGZNuw5T7-y1ofZLmdRULV78p3zFGNfEHmRdqeIYVtih37lo1-gMQzkovfUIpO1pnJ9qUWTNC7XIRFVN_hTUAv0b1E44MAEpGcRz8VYsoBBgHcU |
| Results | PASS |



| Class Name: | Hotel |
| Class Name is a Noun (not a verb) | (Hotel) is a noun |
| Variables and methods of the class follow the same naming convention (all lowercase, or camelCase or lower\_case) | Follows naming convention standards(camelCase) |
| No code duplication in the functions | No duplicate functionality |
| Results | PASS |



| Class Name: | Activities |
| Class Name is a Noun (not a verb) | (Activities) is a noun |
| Variables and methods of the class follow the same naming convention (all lowercase, or camelCase or lower\_case) | Follows naming convention standards(camelCase) |
| No code duplication in the functions | No duplicate functionality |
| Results | PASS |



| Check for:  | Documentation |
| Type | Comments |
| Comments should be clear and useful | attachments\v0IxZJLtTCBY4h5dsDN_5luL4QjggtoA1XcEfeQu4Xp34ErHmEByIvMM0n-Rt0J-xGqelkN_nhneOfG3vZB-oY-afOG7NSCKSBqdbF8nFfDDKaBnOVviTwzZL3l5uvLdckUQVvUn79wZnD8vfMUbgWI |
| Results | PASS |



| Check for:  | Modularity |
| Type | Modules |
| Code is clearly organized into modules that are easily identifiable  | attachments\NezSu_k-PU-h3ThpKN1-ganf0E7078cCNaHTLPYit7qXFL4SCXwWn0IoA2ml_xGwnenF1qENn-8GPHg3U0dauedN5WG15hMw7mnVBWg7lTAlCjP_ITj8EAxtnvszyHWo7ae177xpYJorsX2ucwarwI8 |
| Results | PASS |

