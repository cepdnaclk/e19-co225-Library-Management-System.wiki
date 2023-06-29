# Task Separation
To effectively manage the project development, the team adopted a task separation approach. The tasks were divided into logical units, and team members were assigned specific responsibilities based on their expertise. This ensured a streamlined development process and allowed for efficient progress tracking.

## Login & Signup

## Add Book & Books borrowed , returned update
As a member of the library management system project team, I(E/19/137) played a key role in creating and managing the book database using Firebase. Additionally, I was responsible for implementing the book update and book return functionality. Here's a comprehensive overview of my contributions:

**### Database Setup and User Access Control:** I established the Firebase Realtime Database and configured access permissions, ensuring that only authorized users had access to the system's functionalities and data. I added our group members as authenticated users with appropriate access roles.

**### Book Data Structure:** Working closely with the team, I designed and implemented the database schema to efficiently store book information. I created a "BOOKS" table with the following fields:

     Book Name (Primary Key): The unique name of the book.
     Book ID: A unique identifier assigned to each book.
     Author: The author(s) of the book.
     Number of Copies: The total number of copies available for borrowing.
**### Book Addition:** Using XML, I developed a user-friendly UI for the book addition feature. The UI allowed the admin user to input book details such as book name, ID, author, and the number of copies. Through the backend integration, the entered data was stored in the "BOOKS" table of the Firebase Realtime Database.

### **Book Update:** I implemented the book update functionality, which allowed library staff to update the status of a borrowed book. Using a simple XML file, I designed an intuitive UI to collect the necessary information, including the book name, member ID, and due date. When the update was initiated, the data was stored in the "BORROWED_BOOKS" table, and the number of available copies for the relevant book in the "BOOKS" table was reduced. I used the member ID as the key for book update records.

### **Book Return:** I developed the book return feature, enabling members to return borrowed books. When a member returned a book, the staff updated the book's status in the system. The associated entry was deleted from the "BORROWED_BOOKS" table, and the number of available copies for the corresponding book in the "BOOKS" table was incremented. I ensured that each member could only borrow one book at a time, notifying them if they attempted to borrow multiple books simultaneously. Additionally, if a book was not found in the "BOOKS" table, the system displayed a relevant message indicating its unavailability.

My contributions encompassed creating and managing the book database, designing the database schema, developing the UI for adding and updating books, and integrating the functionalities with the Firebase Realtime Database. By collaborating with the team, we ensured seamless data flow and consistent updates between the UI, "Borrowed Books" table, and "BOOKS" table. Through these efforts, we successfully implemented book update and book return functionality, enhancing the overall effectiveness of the library management system.

## Reservation

## Book Search

## Book List

## Dashboard