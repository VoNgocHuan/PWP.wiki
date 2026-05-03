# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

:pencil2: *The table can have the following structure*

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
||||||| 
||||||| 
||||||| 

This database supports an event ticketing platform. It stores information about users, events, tickets, and orders. The database is designed to ensure data consistency, support concurrent transactions, and maintain relationships between key entities such as user, event, ticket, order. Each table represents a core concept in the ticketing system and relationships are enforced using foreign keys.

<li> <strong>USER</strong> </li>

<bloquote>

This database table contains information about the individual users on the platform. A user can view and purchase tickets and modify their user details such as name and email or disable their account

</bloquote>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|Integer|Not null|-|Must be unique|Primary key| 
|name|String, max length 120 char|Not null|Must be full name|First name Last name|-| 
|email|String, max length 250 char|Not null|Email format required|Must be unique|-| 
|status|String|Not null, active or disabled|Shows if the user has deleted their account|active by default|If disabled, account usage not possible| 
|created_at|DateTime|Not null|Shows when user was created|Takes current time when created|-| 


<li> <strong>EVENT</strong> </li>

<bloquote>

This table consists of information about events posted on the platform. An event contains multiple ticket types and availability information.

</bloquote>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|Integer|Not null|-|Must be unique|Primary key| 
|title|String, max length 250 char|Not null|Event name|-|-| 
|venue|String, max length 200 char|Not null|Event place|-|-| 
|city|String, max length 200 char|Not null|City of the event|-|-|
|description|Text| Can be null|Can give details such as agenda, what to wear, etc.|-|-|
|starts_at|DateTime|Not null|Shows when event starts|-|-| 
|ends_at|DateTime|Can be null|Shows when event ends|-|-| 
|status|String, max length 20 char|Not null, must be either active or cancelled|Shows if event has been cancelled|Default is active|-|
|created_at|DateTime|Not null|Shows when event was created|Takes current time when created|-| 

<li> <strong>TICKET</strong> </li>

<bloquote>

Presents different kinds of tickets available for an event. Stores information about remaining tickets.

</bloquote>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|Integer|Not null|-|Must be unique|Primary key| 
|event_id|Integer|Not null|Links ticket with event||Foreign key for Event.id| 
|name|String, max len 100 char|Not null|Ticket type name like Standard, VIP, etc.|Must be unique per event|| 
|price|Numeric|>= 0|Not null|-|-| 
|capacity|>= 0|Not null|Number of tickets for this ticket type|-|-|
|remaining|>= 0|Not null|Number of tickets left for this ticket type|Can not be more than capacity|-|

<li> <strong>ORDER</strong> </li>

<bloquote>

Contains information about a single ticket purchase. One row in orders equals one ticket, so buying 3 tickets results in 3 rows for simplified design.

</bloquote>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|Integer|Not null|-|Must be unique|Primary key| 
|user_id|Integer|Not null|Links user with purchased ticket|-|Foreign key for User.id| 
|ticket_id|Integer|Not null|Links purchase with ticket type|-|Foreign key for Ticket.id| 
|status|String, max len 20 char|either used or not_used|Shows whether the ticket has been used yet to access the event|default is not_used|-| 
|created_at|DateTime|Not null|Shows when event was created|Takes current time when created|-| 

![Ticket_DB-Relations](https://github.com/user-attachments/assets/8a06d544-a8e6-4edb-a976-eb5f2c49b9eb)

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

# Use of AI

---

GitHub Copilot (VS Code extension) was used as an AI-assisted programming tool for code suggestions, autocompletion, and debugging assistance.

---

# Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Database design|Niklas Raesalmi, MD. Nur-E Ferdaus, Huan Vo|6-8 hours| 
|ORM models|Niranjan Sreegith, MD. Nur-E Ferdaus|1-2 hours| 
|Database setup & population scripts|Niranjan Sreegith, Niklas Raesalmi|5-7 hours| 
|README & Documentation|Niranjan Sreegith, Niklas Raesalmi, MD. Nur-E Ferdaus, Huan Vo|3-4 hours| 