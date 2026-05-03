# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP,  JSP or any other block script language).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, must create an auxiliary service that interacts with your API (and possibly the client). More information in Exercise 4.

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 25 points)</strong>
</summary>

<bloquote>
You can get a maximum of 25 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---

The Ticketing Client is a browser-based client that consumes the Ticketing REST API. It's a client that allows users to interact with the backend through a simple web interface.

Goals of the Application:
Browse events: View all available events with details (title, venue, city, date)
Purchase tickets: Buy tickets for events directly from the web interface
Manage personal order: View purchased tickets, cancel orders
User authentication: Login/logout via email and password
Search events: Filter events by title, venue, or city

it is a simple, user-friendly web interface to discover and buy tickets without dealing with API calls directly. 

RESTful API Functionality Consumed:

| API Endpoint | Method | Function in Client |
| --- | --- | --- |
| /api/auth/login/ | POST | User login with email/password |
| /api/auth/logout/ | POST | User logout (revoke token) |
| /api/events/ | GET | Load and display all events with tickets |
| /api/orders/ | POST | Purchase a ticket |

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---

<img width="551" height="712" alt="image" src="https://github.com/user-attachments/assets/af882ead-ea46-45d3-8d1b-4a8282ed8da9" />


|Use Case | Actor | API Resource | Method | Description |
|--- | --- | --- | --- | --- |
| Browse Events | Guest, Authenticated | /api/events/ | GET | Retrieve all events with ticket details |
| Search Events | Guest, Authenticated | /api/events/ | GET | Filter events client-side by title, venue, or city |
| Login | Guest | /api/auth/login/ | POST | Authenticate user with email/password, receive JWT token |
| Purchase Ticket | Authenticated | /api/orders/ | POST | Create order to buy a ticket |
| View My Tickets | Authenticated | /api/users/{id}/orders/ | GET | Retrieve all orders belonging to the logged-in user |
| Cancel Order | Authenticated | /api/orders/{id}/ | DELETE | Cancel/delete an unused order |
| Logout | Authenticated | /api/auth/logout/ | POST | Revoke JWT token and end session |


---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="https://zapier.com/blog/best-wireframe-tools/">https://zapier.com/blog/best-wireframe-tools/</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---


<img width="600" height="400" alt="Rough_sketch" src="https://github.com/user-attachments/assets/dfa374db-c0cd-4469-9784-0ac5a0f66c9a" />



---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (show the possible screens that you can access from one specific screen, that is a hierarchy of screens)

</bloquote>

</details>

---

:pencil2: *Add your diagrams here*

<img width="600" height="400" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/38a4f91d-cba3-41e9-8a7b-ae41e5ecfb16" />

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

:pencil2: *Implement your client and include a few screenshots of the final version of the client to show that meets the requirements*

<img width="1237" height="644" alt="image" src="https://github.com/user-attachments/assets/0959bccb-ead9-46eb-91a4-c5aaae0684ea" />

<img width="1234" height="644" alt="image (1)" src="https://github.com/user-attachments/assets/f18910c4-eeba-4c9d-a588-e65b674e4ae5" />

<img width="1237" height="644" alt="image (2)" src="https://github.com/user-attachments/assets/0749bd51-4a22-40fb-99d4-35521254e00e" />

---


# Auxiliary Service

## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 


</bloquote>

</details>

---

The auxiliary service is a Ticket Confirmation Email Service. It is an independent Flask microservice that sends confirmation emails when users purchase tickets through the Ticketing API.

When a user buys a ticket, the main Ticketing API first creates the order and stores it in the database. After the order has been successfully created, the API sends an HTTP request to the Email Service. The Email Service then formats a confirmation email and sends it through SMTP. For development and demonstration, the SMTP server is MailHog, which is a fake local email inbox. 

Sending emails directly inside the main API would be problematic because SMTP communication can be slow, unreliable, and dependent on external mail provider configuration, so we made a separate service to accomplish this. 

<img width="720" height="156" alt="image" src="https://github.com/user-attachments/assets/a9497020-ae3a-4950-9534-690b5d0bcf70" />

the auxiliary service uses MailHog as a fake SMTP server for testing and demonstration. 

---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

:pencil2: *Do not need to write anything here. Implement your service*

---


# Use of AI

---

We have used deepseek for error dectection and handling.

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|bug test|MD. Nur-E Ferdaus| 17 hours | 
|Auxiliary|Niklas Raesalmi| 18 hours | 
|Client|Huan Vo| 20 hours | 
|client|Niranjan Sreegith| 18 hours| 
|||| 