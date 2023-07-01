# Task Separation
To effectively manage the project development, the team adopted a task separation approach. The tasks were divided into logical units, and team members were assigned specific responsibilities based on their expertise. This ensured a streamlined development process and allowed for efficient progress tracking.

## Login & Signup
Let's take a closer look at the login interface of our library management system app, updated by me(E/19/413). This part focuses on enhancing user experience and ensuring seamless access.

If you're a new user, simply click on the "Register" button to create your unique account. The registration process is quick and easy, guiding you through the necessary steps.

During registration, we prioritize the security and accuracy of your information. We validate the email, mobile number, and password fields to ensure correctness.

For the email address, we check its format to avoid errors or typos, ensuring you receive important notifications from the library.
When providing your mobile number, we verify that it has exactly 10 digits. This step ensures accurate communication and notifications related to your library account. Setting your password requires a minimum of 8 characters. This strengthens the security of your account and protects your personal information. After successful registration, we send a confirmation email to activate your account. This step ensures the security of your account and prevents unauthorized access.

To enhance convenience, we have included a "Remember me" checkbox. This feature saves your login credentials, saving you time when accessing the app frequently.

In case you forget your password, we offer a "Forgot password" option. Clicking on the link provided will guide you through the password reset process, allowing smooth account access.


## Add Book | Books borrowed & returned update
As a member of the library management system project team, I(E/19/137) played a key role in creating and managing the book database using Firebase. Additionally, I was responsible for implementing the book update and book return functionality. Here's a comprehensive overview of my contributions:

### Database Setup and User Access Control: 
I established the Firebase Realtime Database and configured access permissions, ensuring that only authorized users had access to the system's functionalities and data. I added our group members as authenticated users with appropriate access roles.

### Book Data Structure: 
Working closely with the team, I designed and implemented the database schema to efficiently store book information. I created a "BOOKS" table with the following fields:

     Book Name (Primary Key): The unique name of the book.
     Book ID: A unique identifier assigned to each book.
     Author: The author(s) of the book.
     Number of Copies: The total number of copies available for borrowing.
### Book Addition: 
Using XML, I developed a user-friendly UI for the book addition feature. The UI allowed the admin user to input book details such as book name, ID, author, and the number of copies. Through the backend integration, the entered data was stored in the "BOOKS" table of the Firebase Realtime Database.

### Book Update: 
I implemented the book update functionality, which allowed library staff to update the status of a borrowed book. Using a simple XML file, I designed an intuitive UI to collect the necessary information, including the book name, member ID, and due date. When the update was initiated, the data was stored in the "BORROWED_BOOKS" table, and the number of available copies for the relevant book in the "BOOKS" table was reduced. I used the member ID as the key for book update records.

### Book Return: 
I developed the book return feature, enabling members to return borrowed books. When a member returned a book, the staff updated the book's status in the system. The associated entry was deleted from the "BORROWED_BOOKS" table, and the number of available copies for the corresponding book in the "BOOKS" table was incremented. I ensured that each member could only borrow one book at a time, notifying them if they attempted to borrow multiple books simultaneously. Additionally, if a book was not found in the "BOOKS" table, the system displayed a relevant message indicating its unavailability.

My contributions encompassed creating and managing the book database, designing the database schema, developing the UI for adding and updating books, and integrating the functionalities with the Firebase Realtime Database. By collaborating with the team, we ensured seamless data flow and consistent updates between the UI, "Borrowed Books" table, and "BOOKS" table. Through these efforts, we successfully implemented book update and book return functionality, enhancing the overall effectiveness of the library management system.

## Reservation

where users can reserve or request books through our app. When a user searches for a book and it is available (with more than one copy), a "Reserve Now" button will be displayed. Clicking on this button will take the user to the next page, where they can see a calendar model to choose a convenient reservation date.
Until the user selects a date from the calendar, the "Proceed" button will not be clickable. Once the user chooses a date, the "Proceed" button will change its state to clickable. Clicking on the "Proceed" button will send the user ID, reservation date, book name, and book ID details to the Reservation table in the database. Simultaneously, the number of copies for that book in the Book table will be decreased by one. This ensures that only the available number of copies are reserved, and the availability is updated for other users.
After the reservation is successfully completed, a message saying "Reservation is successful" will pop up, and the app will return to the book search page.

## Requesting


In the situation where a book is available in the library but there are currently no copies, a "Request Now" button will be displayed instead of the "Reserve Now" button. When the user clicks on the "Request Now" button, a message saying "Request successful" will pop up, and the book search screen will be displayed again. The book's name, book ID, and user ID will be sent to the Request table in the database.
This way, users can reserve available books and request unavailable books, allowing them to know when a book will be returned to the library and giving them a chance to reserve it.


## Book Search

The book search functionality in our library database management system mobile app allows users to search for books by their names and retrieve detailed information about them. This feature was implemented using Android Studio and Firebase as the backend database.(This part was developed by E/19/133)

### Functionality

- **User Input**: Users enter the name of the book they want to search for in the designated search bar.
- **Case Insensitivity**: To enhance user experience, we implemented a case-insensitive search mechanism. This means that the app retrieves book information regardless of the case used in the search query.
- **Data Retrieval**: The app compares the user's input with the book names stored in the Firebase database.
  - If a match is found, the app retrieves the book's details, including the book name, author, number of copies available, and book ID.
  - If no match is found, the app displays a "failed to read" message, indicating that the book was not found in the database.
- **Firebase Integration**: We utilized Firebase as our backend database to store the book information. The book name serves as the key to access the corresponding data, which includes the book's details.
- **Success Message**: Upon successful retrieval of book information, the app displays a "successfully read" message, providing feedback to the user.
- **Empty Search**: If the user leaves the search bar empty and tries to search, the app displays a "please enter book name" message, prompting the user to provide a valid book name.

### Troubleshooting Case Sensitivity

Initially, we encountered an issue with case sensitivity during the book search process. Users had to input the exact book name with the correct case to retrieve the information successfully. However, we addressed this concern by implementing case-insensitive searching. Now, users can search for books without being concerned about the case of their input.

This enhancement significantly improves the user experience, making the book search feature more intuitive and user-friendly.

The book search functionality is implemented in the `BOOK_SEARCH` class, which extends the `AppCompatActivity` class.

## Staff Search

The staff search feature in our library database management system mobile app allows authorized staff members and administrators to retrieve detailed information about staff members by searching with their email IDs. This feature provides quick access to important staff information for administrative purposes. The staff search functionality is only available for staff and administrators.(This part was developed by E/19/133)

### Functionality

- **User Input**: Staff members or administrators enter the email ID of the staff member they want to search for in the designated search bar.
- **Data Retrieval**: The app compares the user's input with the email IDs stored in the backend database.
  - If a match is found, the app retrieves the staff member's details, including their name, NIC number, date of birth, address, gender, email, and mobile number.
  - If no match is found, the app displays a "failed to read" message, indicating that the staff member was not found in the database.
- **Success Message**: Upon successful retrieval of staff member information, the app displays a "successfully read" message, providing feedback to the user.
- **Empty Search**: If the user leaves the search bar empty and tries to search, the app displays a "please enter email ID" message, prompting the user to provide a valid email ID.

#### Access Control

The staff search feature is restricted to authorized staff members and administrators to ensure the privacy and security of staff information.

#### Efficient Management

The staff search functionality enables efficient management of staff records by providing a convenient way to retrieve staff information based on their email IDs.

#### Streamlined Workflow

By quickly accessing staff details through the search feature, administrators can streamline various administrative tasks such as payroll management, performance evaluations, and communication.

#### Data Accuracy

The staff search functionality ensures accurate retrieval of staff information from the backend database, minimizing manual errors and ensuring up-to-date records.

## Member Search

The member search feature in our library database management system mobile app allows authorized staff members and administrators to retrieve detailed information about library members by searching with their email IDs. This feature provides quick access to member information for administrative purposes. The member search functionality is only available for staff and administrators.(This part was developed by E/19/133)

### Functionality

- **User Input**: Staff members or administrators enter the email ID of the member they want to search for in the designated search bar.
- **Data Retrieval**: The app compares the user's input with the email IDs stored in the backend database.
  - If a match is found, the app retrieves the member's details, including their name, NIC number, date of birth, address, gender, email, and mobile number.
  - If no match is found, the app displays a "failed to read" message, indicating that the member was not found in the database.
- **Success Message**: Upon successful retrieval of member information, the app displays a "successfully read" message, providing feedback to the user.
- **Empty Search**: If the user leaves the search bar empty and tries to search, the app displays a "please enter email ID" message, prompting the user to provide a valid email ID.

#### Access Control

The member search feature is limited to authorized staff members and administrators, ensuring the confidentiality of member information.

#### Effective Communication

The member search functionality facilitates effective communication with library members by providing staff members with access to their contact details such as email and mobile number.

#### Membership Management

By retrieving member information through the search feature, staff members can efficiently manage membership-related tasks such as renewals, issuing library cards, and tracking borrowing history.

#### Personalized Service

With the member search functionality, staff members can provide personalized assistance to library members based on their specific needs and preferences.

### Note

The staff search and member search functionalities are designed specifically for staff members and administrators to access sensitive information. Regular users do not have access to these features.

These functionalities enhance the administrative capabilities of our library database management system, providing quick and convenient access to staff and member details for authorized personnel.



## Book List

## Dashboard
In our library management system app, we have customized the dashboard to cater to the specific needs and roles of different user categories: administrators, staff members, and regular users. Let's explore how the dashboard adapts to provide a tailored experience for each user category.

Regular users, also known as library patrons, are presented with a user-friendly dashboard that is designed specifically to meet their needs. They can easily explore the book list and search for books. Upon selecting a book, they can view all the details associated with it.

Administrators, on the other hand, have access to a comprehensive set of tools and functionalities in their dashboard, enabling them to efficiently manage the library system. They can view user details, including individual user profiles with detailed descriptions. Administrators also have the ability to change a user's category to Staff or Admin and can even delete a user if necessary. Similar functions are available for managing staff details as well.

Staff members, while not having access to staff details, can view user details in their dashboard. They also have the responsibility of handling book issuing and returns, making these functionalities readily available to them.

By tailoring the dashboard based on user categories, our library management system app ensures that each group of users has access to the specific tools and functionalities relevant to their roles and requirements. This approach optimizes efficiency and usability, creating a personalized experience for all users.

E/19/170 has implemented these customized dashboard functions to enhance the functionality and user experience of our library management system app and the dashboard interface has been expertly crafted by E/19/100 to cater to the specific needs and roles of different user categories: administrators, staff members, and regular users. 

## User Profile Details
 The "My Account" tab in our library management system app, skillfully developed by E/19/349, provides users with a comprehensive view of their personal details and offers easy management and updating capabilities.

Within the user profile tab, users can access a complete set of details associated with their account. This includes their name, email address, mobile number, and any other relevant information provided during the registration process. The user profile serves as a centralized hub for users to review and access their personal information.

As an additional feature, our app allows users to edit their user details. By simply clicking on the "Edit profile" button, users can easily make changes to their personal information whenever necessary. This ensures that their profile remains up to date, reflecting any modifications to their contact information or other relevant details.