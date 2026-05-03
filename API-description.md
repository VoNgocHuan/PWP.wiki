# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a Web API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

The “Platform for real-time ticket sales” is an events management interface which allows the management of events and their details, ticket type availability, purchasing of tickets and management of users. The API will be configured to accommodate the real time transaction of event ticket sales and still exhibit consistency and reliability of the same during concurrent access.

This API would be a single element of a larger distributed event management ecosystem. User-facing web or mobile applications, payment processing services, and notification service may be included in other elements of this ecosystem. However, this API is only dedicated to storage and exposing of core event and ticketing information via a RESTful interface.

The primary functionality exemplified by the API is:
* Browsing available events.
* Verifying availability of ticket.
* Reservation and purchase of different ticket types.
The API contains the ticketing logic and data access in a simple HTTP-based interface. It does not contain detailed user interfaces, or execution of the payment process, which are the functions of other components in the bigger system. This division enables the API to be focused and reusable as well as scalable.


---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Identify and define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

The API is constructed upon a few practical ideas which are key to the event ticketing systems. The concepts are what determine the data model and inform how the API resources will be designed in subsequent stages of the project.

**User:**

Refers to an individual customer of the event ticketing platform. The user can search events, buy tickets and view their reservations. The system records basic user data and history regarding activities as far as ticket purchases are concerned.
  
**Event:**

It is a phenomena like a concert, conference, or sport match. Descriptive information in an event includes name, location, date and desctiption. 

**Ticket:**

It represents a single ticket that is related to a certain event. Reservable tickets in an event contain details such as id, event, name, price, capacity and remaining tickets. Tickets are utilized in making sure that there is no overcapacity of the events. A reserved ticket contains information such as user id, ticket id, reservation date and status for showing whether the ticket has been used yet or not.

**Relations among concepts:**
* A user can create zero, one or more orders.
* An order can contains one or more tickets of different types.
* Each ticket only belongs to exactly one event.
* An Event can have one, many or none tickets.
* A ticket order will reduce the amount of available tickets by the amount purchased.

**Example API resources:**
* /users
* /events
* /ticket
* /orders

**Concept diagram:**

![Ticket](https://github.com/user-attachments/assets/39484585-ed0c-488a-981e-f031b674f5a1)

<sub>This figure shows the interaction between the users and the events in terms of purchasing tickets.</sub>

---

## API consumers
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

The system has various clients and services that can use the Event Ticketing and Recommendation API.

**1. Human-usable client (Web or Mobile Application)**

 The API can be used in a web, mobile event ticketing application to:
* Show a list of events that are available.
* Display availability of show tickets to events of choice.
* Enable the users to book and buy tickets as well as view them.

The client communicates with the API based on the HTTP requests and processes the responses in the form of JSON to display the information to the final users.



## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Provide a link to the API documentation. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection with examples from the API. 

Finally, provide at least one example client that uses this API explaining a bit what it is doing and how it is using the API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



There are a few current platforms that offer APIs to events management and ticketing. The **Eventbrite API** is one such example that enables developers to manage events, sell and access event and attendee data.

The Eventbrite API can be defined as a **CRUD-based RESTful API**, which means that it provides resources including events, tickets and orders, which are considered to be created, read, updated and deleted with the mainstream use of the standard HTTP methods. It has representations in JSON format and resource-based URLs, according to REST principles.

One of the clients who use the Eventbrite API is an **event discovery web application** that pulls events based on location and category and allows the user to register or purchase tickets. This client communicates with the API to retrieve event listings, make orders and show the event information to the users.


---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---


# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Overview|MD. Nur-E Ferdaus|3 hours| 
|Main Concept|Niklas Raesalmi|2-3 hours| 
|API|Huan Vo|2 hours| 
|Related|Niranjan Sreegith|2 hours| 
|||| 