Meeting Invite: <https://concordia-ca.zoom.us/j/82798853241>
------------------------------------------------------------

Meeting Agenda:
---------------

![attachments\image-20230612-231948.png](attachments\image-20230612-231948.png)  
User Story Estimation
---------------------



| **Item ID**  | **Story** | **Estimation by member** **(hours)** | **Estimated time to complete (hours)** | **Priority** |
| --- | --- | --- | --- | --- |
| 1. 
 | TBS-247631a9d3-1451-3466-8bf3-0efa6ba0fae4System JIRA | Anant - 8Jwalit - 9Manan - 8Anushka - 10Shubhang - 11 | 8 | 1 - Highest |
| 2. | TBS-257631a9d3-1451-3466-8bf3-0efa6ba0fae4System JIRA | Anant - 5Jwalit - 7Manan - 6Anushka - 6Shubhang - 8 | 6 | 3 - Medium |
| 3. | TBS-267631a9d3-1451-3466-8bf3-0efa6ba0fae4System JIRA | Anant - 8Jwalit - 9Manan - 7Anushka - 9Shubhang - 10 | 9 | 1 - Highest |
| 4. | TBS-1047631a9d3-1451-3466-8bf3-0efa6ba0fae4System JIRA | Anant - 7Jwalit - 6Manan - 6Anushka - 4Shubhang - 5 | 6 | 2 - High |
| 5. | TBS-1057631a9d3-1451-3466-8bf3-0efa6ba0fae4System JIRA | Anant - 6Jwalit - 3Manan - 5Anushka - 5Shubhang - 4 | 5 | 3 - Medium |
| 6. | TBS-1067631a9d3-1451-3466-8bf3-0efa6ba0fae4System JIRA | Anant - 7Jwalit - 6Manan - 6Anushka - 8Shubhang - 6 | 6 | 3 - Medium |

Hours to be worked by each member
---------------------------------



| **Member** | **June 11** | **June 12** | **June 13** | **June 14** | **June 15** | **June 16** | **June 17** | **June 18** | **June 19** | **June 20** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Anushka | 4 | 4 | 3 | 5 | 6 | 5 | 3 | 7 | 6 | 4 |
| Manan | 4 | 4 | 3 | 5 | 5 | 6 | 3 | 7 | 6 | 4 |
| Jwalit | 4 | 4 | 3 | 5 | 5 | 6 | 3 | 7 | 6 | 4 |
| Shubhang | 4 | 4 | 3 | 5 | 6 | 5 | 3 | 7 | 6 | 4 |
| Anant | 4 | 4 | 6 | 3 | 5 | 5 | 2 | 7 | 6 | 4 |

Sprint backlog with task breakdown
----------------------------------



| **Item ID** | **Story** | **Task** |
| --- | --- | --- |
| 1. | TBS-247631a9d3-1451-3466-8bf3-0efa6ba0fae4System JIRA | 1. Design a secure payment form for collecting customer payment information.
2. Implement client-side validation for the payment form to ensure data integrity.
3. Implement server-side validation and sanitization of payment information to prevent security vulnerabilities.
4. Integrate a secure payment gateway or API to handle payment processing.
5. Implement encryption and secure storage mechanisms for storing customer payment information.
 |
| 2. | TBS-257631a9d3-1451-3466-8bf3-0efa6ba0fae4System JIRA | 1. Design an email template for booking confirmation notifications.
2. Implement email notifications to send booking confirmation to customers after successful payment.
3. Generate and include booking details (e.g., package information, reservation IDs, payment details) in the confirmation email.
4. Test the functionality of email notifications and cover all edge-cases.
 |
| 3. | TBS-267631a9d3-1451-3466-8bf3-0efa6ba0fae4System JIRA | 1. Research and select a suitable payment processing API (e.g., Stripe, PayPal).
2. Configure the payment processing API credentials and settings in the system.
3. Implement server-side API integration to initiate payment transactions and handle callbacks or webhooks.
4. Test the payment integration thoroughly and handle edge cases (e.g., failed payments) appropriately.
5. Implement logging and error handling mechanisms for payment processing API interactions. These will be useful for ticket resolution.
 |
| 4. | TBS-1047631a9d3-1451-3466-8bf3-0efa6ba0fae4System JIRA | 1. Redesign a user interface (UI) for displaying and managing customer bookings to include a cancellation option.
2. Implement the backend API endpoints to retrieve the list of bookings associated with a specific customer.
3. Add a cancellation button or action in the UI for each booking.
4. Implement backend logic to handle booking cancellations and update the booking status accordingly.
5. Test all the scenarios for error handling to handle scenarios where cancellations fail.
 |
| 5. | TBS-1057631a9d3-1451-3466-8bf3-0efa6ba0fae4System JIRA | 1. Add the necessary UI elements and permissions for agents to view and manage customer bookings.
2. Implement backend API endpoints to allow cancellation on behalf of customers.
3. Implement the cancellation logic, including updating the booking status.
4. Test all the scenarios for error handling to handle scenarios where cancellations fail.
 |
| 6. | TBS-1067631a9d3-1451-3466-8bf3-0efa6ba0fae4System JIRA | 1. Redesign the user interface (UI) for managing travel packages, to include an option to delete packages.
2. Add a delete button or action in the UI for deleting the package.
3. Implement backend logic to handle package deletion and remove the package from the database.
4. Update the UI and associated components to reflect the removal of the deleted package without needing to refresh the page.
5. Implement error handling to handle scenarios where package deletion fails.
6. Test the feature to make sure package deletion is successfully implemented.
 |

Task Assignment
---------------

System JIRAkey,summary,due,assignee,priority,timeoriginalestimate,parentissuekey,summary,duedate,assignee,priority,timeoriginalestimate,parent30project="Travel Booking System" AND type=Subtask AND parent IN (TBS-24, TBS-25, TBS-26, TBS-104, TBS-105, TBS-106) ORDER BY created DESC, priority DESC, updated DESC 7631a9d3-1451-3466-8bf3-0efa6ba0fae4Risks
-----

### Technology Risk



| **Risk ID** | **Description** | **Plan** |
| --- | --- | --- |
| R1 | The project has dependencies on external services or APIs such as STRIPE, and any disruptions or limitations in those services can impact the project's progress. | We have contingency plans in place, such as alternative service providers or backup solutions, to mitigate the risk of dependencies on third-party services. |
| R2 | Integrating and managing the code can be complicated and tenuous task | Used code managements and collaboration tools(e.g., GitHub) |

### People Risk



| **Risk ID** | **Description** | **Plan** |
| --- | --- | --- |
| R3 | Team members' motivation and engagement levels can have a significant impact on their performance and productivity. There is a risk of decreased motivation or disengagement, especially during long or challenging sprints. | Regularly assessing team morale, providing feedback and recognition, and creating a supportive work environment can help mitigate this risk. |
| R4 | Unclear ownership or responsibility for different aspects of the project can lead to delays and subpar results.  | Through sprint meetings, decisions on rectified delegation of responsibilities.  |
| R5 | Poor communication between developers, designers, and stakeholders can result in misunderstandings and misaligned expectations.  | Communicating through meetings and chat for update, suggestions and issue reporting purposes, along with the proper demarcation of tasks before the start of the sprint helped us avoid this risk  |

### Requirements Risk



| **Risk ID** | **Description** | **Plan** |
| --- | --- | --- |
| R6 | There is a risk that some of the project requirements are not fully defined or documented, leading to ambiguity and potential misunderstandings. This can result in rework, scope creep, or delays in delivering the desired functionality. | Mitigating this risk involves conducting thorough requirement analysis, engaging stakeholders to gather comprehensive information, and documenting requirements in a clear and concise manner. |
| R7 | Dependencies between different requirements can introduce risks, especially if changes or delays in one requirement impact others. | It is important to identify and manage requirement dependencies effectively, ensuring proper coordination and communication among team members and stakeholders to address any potential conflicts or impacts on the overall project schedule. |

### Tools Risk



| **Risk ID** | **Description** | **Plan** |
| --- | --- | --- |
| R8 | There is a risk that the selected tools, frameworks, or libraries may not be fully compatible with each other or with the project requirements. This can result in integration challenges, code conflicts, or unexpected errors. | To mitigate this risk, it is important to carefully evaluate the compatibility of tools during the selection process, conduct thorough testing, and ensure proper configuration and version management. |

