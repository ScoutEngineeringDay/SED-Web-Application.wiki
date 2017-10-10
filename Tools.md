# Website Application
* Django:
   * Cost:
      * Free and Open source
   * Description: 
      * Django is a high-level Python Web framework that encourages rapid development and clean, pragmatic design. Built by experienced developers, it takes care of much of the hassle of Web development, so you can focus on writing your app without needing to reinvent the wheel. It’s free and open source.
   * Our purposes:
      * Website has already created using this framework. It provides a simple way to create websites using Python language. It provides built in Administration functionalities to make quick modification to the database data without going directly to the console.
* ChartJS:
   * Cost:
      * Free and Open Source
   * Description: 
      * A simple, clean and engaging HTML5 based JavaScript charts. Chart.js is an easy way to include animated, interactive graphs on your website.
   * Our purposes:
      * Will be integrated into the site to provide analytics to for website admins.
* jQuery:
   * Cost:
      * Free and Open Source
   * Description: 
      * A fast, small, and feature-rich JavaScript library. It makes things like HTML document traversal and manipulation, event handling, animation, and Ajax much simpler with an easy-to-use API that works across a multitude of browsers. 
   * Our purposes:
      * This is used throughout the website to allow more complex logic and adds the ability to generate QR codes.
* Html2Canvas:
   * Cost:
      * Free and Open Source
   * Description: 
      * This script allows you to take "screenshots" of webpages or parts of it, directly on the users browser. 
   * Our purposes:
      * This is used to convert the badges into images to add to the printable PDF.
* jsPDF:
   * Cost:
      * Free and Open Source
   * Description: 
      * HTML5 client solution for generating PDFs
   * Our purposes:
      * We use this to create the badges to print them off.
* BootStrap:
   * Cost:
      * Free and Open Source
   * Description: 
      * Bootstrap is an open source toolkit for developing with HTML, CSS, and JS. Quickly prototype your ideas or build your entire app with our Sass variables and mixins, responsive grid system, extensive prebuilt components, and powerful plugins built on jQuery.
   * Our purposes:
      * Easy stylizing of the website that is mobile friendly.
# DevOps Tools
* Github:
   * Cost: 
      * Free and Open Sources
      * Business Edition (/month, /month, 1/month)
   * Description:
      * A development platform inspired by the way you work. From open source to business, you can host and review code, manage projects, and build software alongside millions of other developers. 
   * Our purposes:
      * Use to store the code and documentations.
* PlantUML:
   * Cost: 
      * Free and Open Sources
   * Description:
      * Easily create UML Diagrams from simple markdown textual description. 
      * UML Diagrams: Sequence, Usecase, Class, Activity, Component, State, Object, Deployment, Timing.
      * Non-UML Diagrams: Wireframe graphic interface, Archimate, Specification and Description Language (SDL), Ditaa Diagram, Gantt diagram, and Mathematic with AsciiMath or JlaTeXMath notation.
   * Our purposes:
      * Use to generate diagrams and keep them in version control within the Github repository
* Vagrant:
   * Cost: 
      * Free and Open Sources
   * Description: 
      * Vagrant is a tool for building and managing virtual machine environments in a single workflow. With an easy-to-use workflow and focus on automation, Vagrant lowers development environment setup time, increases production parity, and makes the "works on my machine" excuse a relic of the past.
   * Our purposes:
      * To create and provision virtual machine (through Oracle Virtualbox) for work environment where all members machines will be consistent. 
* Ansible:
   * Cost:
      * Free and Open Sources
   * Description: 
      * Ansible is simplest way to automate apps and IT infrastructure. Application Deployment + Configuration Management + Continuous Delivery.
   * Our purposes:
      * To create a form of automation to pull data from the repos and setup the work environment within the Vagrant virtual machine.
* Vault:
   * Cost: 
      * Free and Open Sources
   * Description: 
      * Vault secures, stores, and tightly controls access to tokens, passwords, certificates, API keys, and other secrets in modern computing. Vault handles leasing, key revocation, key rolling, and auditing. 
   * Our purposes:
      * To encrypt secrets.
* Docker:
   * Cost: 
      * Free and Open Sources
   * Description:
      * Docker create containers which provides additional layer of abstraction and automation of operating-system-level visualization.
   * Our purposes:
       * To work environment and utilize the pre-existing docker images.
* Terraform: 
   * Cost: 
      * Free and Open Sources
   * Description: 
      * Is a method to safely and predictably create, change, and improve production infrastructure. It is an open source tool that codifies APIs into declarative configuration files that can be shared amongst team members, treated as code, edited, reviewed, and versioned. 
   * Our purposes:
      * To deploy the website, database and necessary environment variables directly to AWS ec2.  

# Database
* MySQL:
   * Cost: 
      * Free and Open Sources
   * Description: 
      * A relational database management system (RDBMS)
   * Our purposes:
       * Will store our data from the SED event.

# Cloud/Webhosting
* AWS Elastic Compute Cloud (EC2):
   * Cost:
      * AWS Free Usage Tier (1st year is free for up to ) 
      * T2.micro: .0116/Hour
   * Description: 
      * It is a web service that provides secure, resizable compute capacity in the cloud. It is designed to make web-scale cloud computing easier for developers.
   * Our purposes: 
      * Use as a Linux Server to host the website.
* AWS Simple Storage Service (S3):
   * Cost: 
      * AWS Free Usage Tier (1st year is free for up to 5GB-Standard Storage: 20,000 Get Requests, 2,000 Put Requests, and 15 GB of data transfer out each month for one year) 
      * First 50TB/month (Standard Storage): .023/GB
   * Description: 
      * It is an object storage built to store and retrieve any amount of data from anywhere websites and mobile apps, corporate applications, and data from IoT sensors or devices.
   * Our purposes: 
      * Used to store the SED images. 

_**Most descriptions are taken from the tools sites directly._
