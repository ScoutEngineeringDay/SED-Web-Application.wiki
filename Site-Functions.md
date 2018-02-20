* Navbar
  - The Navbar is not a web page but a section of code that is affixed to the top of every web page using Django to call the Navbar HTML file. This is a simple, mobile-friendly, Bootstrap navbar that has different values enabled depending on if the user is logged in and the privileges attached to the account. By default, the navbar will display links to the Home page, About Page, Course List, Contact page and login page. When logged in as an admin the user all the links are available, which includes Scout list, Workshop list Reports (not currently implemented), Get Badge, username (this brings the user to the admin page if available) and Logout. The navbar is programmed to show different sets of these links depending on the user’s privileges and is not limited to the default and admin. 

* HomePage
  - The Homepage is a simple page that shows the basic essential information about the event using Bootstrap Jumbotron objects that are mobile friendly. The top Jumbotron queries the database to get information about the event. It will also enable the “Register Scouts Now” button depending on if the current date and time fall within the open registration time frame or if the user is logged in with an account with the permissions to register for the event. In addition, the home page has an image carousel that contains images from past events for the context of the event.

* About Page
  - The About page displays to the user relevant information about the event that is stored in the database and utilizes Google Maps API to show the location of the event and provide directions.

* Admin Site
  - The admin site is a built-in functionality of Django and allows the user to search and edit information in the database. The site is only accessible to users logged into the web application with admin privileges and all the tables located in the database are accessible. This is where information about the event, Stripe account, Scouts, Workshops and more can be found, removed and edited. Using this tool administrative users can make changes to the web application’s content, change scout information and update the event year to year. 
 
* Login and Logout Page
  - These are simple pages that allow the users to log in and out of the web application using Bootstrap objects. If any user tries to access a site that requires permissions and is not logged in they will be redirected to the login page automatically. 

* Course Pages
  - There are two types of Course pages one that displays all the courses available at the event and the pages that are dynamically created for each course and populated with information from the database. This is where users can go to learn more about each course. 

* Workshop Pages
  - These pages are similar to the Course pages except a workshop is an instance of a course that scouts can sign up for. The Workshop list is a Bootstrap table that allows the user to sort and search for a workshop and is only viewable if the user has the permissions. Each workshop has a workshop page that is dynamically created based on the information in the database. The workshop page has a table with the attendees of the workshop that is used to take attendance and mark if they competed in the workshop or not. 

* Contact Page
  - The contact page contains a Django form that can be filled out with any type of support inquiry and will send an email to support@sedteam.org which will be responded to by someone on the SED Technical Team.

* Registration
  - Registration is a multi-page Django form that allows users to register for the event. The form collects information about the register, the attendee and which workshops to attend. The registration also invokes the Stipe API for online payment by creating a tunnel to the Stripe servers which allows the website to not interact with any credit card information. When registration is complete the database is updated with the information gathered and a confirmation email is sent to the user’s indicated email with a confirmation number.

* Badge Pages
  - There are three badge pages, one is to find badges, another to show a single indicated badge and one this will show all the badges and all are only accessible by administrative users. The badges are dynamically created on the client side based on the information located in the database and will display all the relevant information and a QR code that can be read by any QR code reader application and will direct them to the attendee’s information page if they are logged in with the required permissions.

* Scout Pages
  - Similar to the workshop pages there are two types of Scout pages, a Scout list page and a dynamically created page for each scout; these pages are only accessible with the required permissions. The Scout list page contains a table that lists all the scouts and allows the users to search and sort the scouts based on information in the columns. The individual Scout pages are used to check individual scouts in and out of the event and workshops as well provide information to the user. Different amounts of information are provided on the Scout page depending on the permission level of the user, such as medical information will not be viewable by most permissions but will be viewable by some. 
