# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. Please, remember that the API should be use a Resource Oriented Architecture</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

### REST API Resource Table

| Resource name                        | Resource URL                                          | Resource description                                                                                    | Supported methods | Implemented |
|---                                   |---                                                    |---                                                                                                      |---                | ---         |
| API Index                            | `/api/`                                               | Entry point for API; returns basic API info and links to top-level collections (users, events, orders). | GET               | YES         |
| Users (collection)                   | `/api/users/`                                         | List users (optionally filter by status) and create a new user account.                                 | GET, POST         | YES         |
| User (item)                          | `/api/users/<int:user_id>/`                           | Get, update, or disable a single user (e.g., set status to `disabled`).                                 | GET, PUT, DELETE  | YES         |
| Events (collection)                  | `/api/events/`                                        | List events (optionally filter by city/status/date) and create a new event.                             | GET, POST         | YES         |
| Event (item)                         | `/api/events/<int:event_id>/`                         | Get, update, or cancel an event (e.g., set status to `cancelled`).                                      | GET, PUT, DELETE  | YES         |
| Tickets for an event (collection)    | `/api/events/<int:event_id>/tickets/`                 | List ticket types for an event and create a new ticket type (Standard/VIP etc.).                        | GET, POST         | YES         |
| Ticket type (item)                   | `/api/events/<int:event_id>/tickets/<int:ticket_id>/` | Get or delete a ticket type.                                                                            | GET, DELETE       | YES         |
| Orders (collection)                  | `/api/orders/`                                        | List orders (admin/global view) and create an order (one row = one purchased ticket).                   | GET, POST         | YES         |
| Order (item)                         | `/api/orders/<int:order_id>/`                         | Get an order or delete/refund an order (if supported).                                                  | GET, DELETE       | YES         |
| Orders by user (collection)          | `/api/users/<int:user_id>/orders/`                    | List all orders for a specific user.                                                                    | GET               | YES         |
| Tickets availability (event summary) | `/api/events/<int:event_id>/availability/`            | Convenience resource: returns ticket types + remaining counts for an event (read-only).                 | GET               | NO          |

---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application. We mean the entry point, the main endpoint of your API.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated with the help of AI. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
:pencil2: *Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests.*

While building the ticketing REST API, the functional test suite was the main tool that helped us catch integration bugs, issues that don’t show up when only looking at individual model methods or running manual requests. We built the tests around a clean in-memory SQLite setup with per-test transaction rollback to keep runs deterministic and fast.

1. Test Environment Issues:
- Our first failures were not “API logic bugs” but testing setup mistakes: We initially didn’t provide a Flask client fixture, which prevented API tests from running at all. Fixing this ensured every test could make real HTTP requests through Flask’s test client. We also hit a 404 when testing the entry endpoint because the route is under the API blueprint prefix (/api/), not /. We corrected the test to call /api/ and verified the returned API metadata structure.
2. Hierarchy correctness: tickets must belong to the event in the URI
- A major “REST hierarchy” issue we found early was that the tickets collection endpoint could accidentally return tickets outside the event context (i.e., not filtering by the event from the URL). We fixed the implementation to ensure /api/events/<event>/tickets/ only returns tickets for that event, and wrote tests that check this expected behavior using real nested URIs.
3) Request validation: 415 vs 400 vs 409 became consistent
- Functional tests forced us to make error handling consistent across resources:
+ 415 UnsupportedMediaType for non-JSON requests (data="Not JSON", content-type text/plain).
+ 400 BadRequest when JSON is provided but does not match required schema (missing required fields).
+ 409 Conflict when database constraints or business rules fail (duplicate email, invalid event times, duplicate ticket name per event, sold-out tickets). 
This was important because manual testing often misses these “negative paths,” but the test suite makes sure each error category stays stable as code evolves.
4) Event time constraint errors (DB constraint discovered through API behavior):
The event model includes a DB check constraint requiring starts_at < ends_at if ends_at is present. Model-level tests verified it, but functional tests revealed how it appears at the API layer as a 409 Conflict when a client submits an invalid time range.
5) Orders and inventory logic (sold out + remaining adjustments):
The most “business logic” bugs were found through order tests. We added explicit tests to ensure creating an order decrements ticket.remaining, and that sold-out tickets return 409 with an appropriate message. We also found an important edge case: deleting an order increments ticket.remaining, and this must never violate the DB check remaining <= capacity. That led us to ensure our tests create realistic states (e.g., remaining < capacity before deletion) and verify remaining is restored correctly after order deletion.
6) “Protected operations”: preventing deletes/updates when dependent orders exist
The event and ticket endpoints include behavior where certain operations should fail if orders exist (e.g., deleting a ticket with orders, deleting an event with orders). Functional tests confirmed these operations correctly return 409 Conflict and that the rules are enforced through real API calls, not just DB internals.
7) Converters and addressability consistency:
Finally, we tested the URL converters directly to ensure that: valid IDs resolve to model instances, invalid IDs return 404 NotFound cleanly (instead of causing internal errors), and reverse URL building is consistent (to_url uses object IDs). 


---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in presenting the 4 principles: <strong>Addressability, Uniform interface, Statelessness and Connectedness</strong>. Provide examples (e.g. how does each HTTP method work in your API). 
</bloquote>

</details>

---

:pencil2: *Write your text here*

The API follows the core REST architectural principles: Addressability, Uniform Interface, and Statelessness.

### Addressability
The API follows the core REST architectural principles: Addressability, Uniform Interface, and Statelessness.

### Addressability
Each resource has a unique URI:

- `/api/users/`
- `/api/users/<user_id>/`
- `/api/users/<user_id>/orders/`
- `/api/events/`
- `/api/events/<event_id>/`
- `/api/events/<event_id>/tickets/`
- `/api/events/<event_id>/tickets/<ticket_id>/`
- `/api/orders/`
- `/api/orders/<order_id>/`

Nested URIs reflect relationships between resources like tickets belong to events.

Each resource can be individually accessed and manipulated using its URI.

### Uniform Interface

The API uses HTTP methods consistently following the REST conventions:

- **GET**: Retrieve a resource or a collection  
  Example: `GET /api/events/<event_id>/` returns the event data.

- **POST**: Create a new resource under a collection URI 
  Example: `POST /api/users/` creates a new user.

- **PUT**: Replace/update an existing resource  
  Example: `PUT /api/users/<user_id>/` updates the user.

- **DELETE**: Remove an existing resource 
  Example: `DELETE /api/orders/<order_id>/` deletes the order.

HTTP Status Codes Used
<ul>
<li>200 OK </li> 
<li>201 Created </li> 
<li>204 No Content </li> 
<li>400 Bad Request </li> 
<li>404 Not Found </li>
<li>409 Conflict</li>
<li>415 Unsupported Media Type </li>
</ul>
All responses are returned in JSON format.

### Statelessness

The API is fully stateless:
<ul>
<li>Each request contains all necessary information. </li> 
<li>No session data is stored on the server.</li> 
<li>Each request is processed independently. </li> 
</ul>

Example:
When creating an order, the request includes user_id and ticket_id. The server does not rely on previous requests or stored session state.

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each. Please, note that you need to **document here** those aspects if you want to be graded. Is not enough to include them in the code. 
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

:pencil2: *Write your text here*

URL converters are tools or functions that transform a URL (web address) from one format or structure into another, in our case specifically we have 4 converters for the 4 main resources: event, order, ticket and user. 
In the code of each converter (all four have the same basic structure):
-implements to_python(value): takes the raw path token and returns a User/Event/Ticket/Order model (or raises NotFound to produce a 404), and
implements to_url(value): converts a model back into the URL component (here: the primary key string) so url_for works with model instances.

Some pros of using a converter includes: cleaner view functions, no repeated lookup code and automatic 404 handling. 
It does come with downsides, mainly that each URL parameter triggers a database query so if a route uses several converters or if you call the same conversion multiple times, that can increase DB activity. Another issue with converters are their tight coupling to ORM and PKs: Converters as written depend on primary key lookup, it locks URL design to the DB schema and exposes internal IDs in URLs.

Some parameters are better left as raw primitives or query params rather than resource converters, param such as: page, limit, sort, q (search), status, ... Do not use converters since these are not resources, they are control/query parameters passed in the query string. Converters make little sense here and would complicate caching/validation. 

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

:pencil2: *Write your text here*

We validate incoming request bodies using JSON Schema with the jsonschema.validate() function. We do this for all endpoints that accept JSON input. If the request is not JSON we return an error, 415 Unsupported Media Type, and if the JSON does not match the schema we return 400 Bad Request. 

Instead of keeping separate .json schema files as had initially thought, we switched over to defining the schemas as static methods in the model classes. As the material suggested we thought this is better and makes them easier to maintain when the database model changes.

### User schema
- Required: name, email
- `status` is optional and restricted to 'active' or 'disabled'.
- We only validate basic structure in JSON schema; additional rules like, for example, “name must contain a space” and unique email are enforced by database constraints. 

### Event schema
- Required: title, venue, city, starts_at
- The `starts_at` is a string (datetime) and is converted to a Python datetime in Event.deserialize().
- `ends_at` can be omitted or set to 'null'.
- `status` is optional and restricted to 'active' or 'cancelled'
- The rule 'ends_at must be after starts_at (if provided)' is enforced by a database check constraint and invalid values result in 409 Conflict. 

### Ticket schema
- Required: name, price, capacity
- `price` must be a non-negative number and `capacity` must be a non-negative integer
- `remaining` is not provided by the client on create, instead, we set, remaining = capacity, in Ticket.deserialize() so ticket inventory always starts correctly.
- Ticket name uniqueness per event is enforced by a DB unique constraint.
### Order schema
- Required: user_id, ticket_id (both int)
- Business rules are validated in code like if the user or ticket does not exist we return 404, and if the ticket is sold out we return 409 error. 

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

:pencil2: *Write your text here*

The Ticketing API uses Redis for server-side caching to improve performance for frequently accessed resources.

| GET endpoint | Cached? | Cache time | Reason |
|---|---|---|---|
| `/api/users/` | Yes | 5 minutes | The full user list does not change often. |
| `/api/users/{id}/` | Yes | 5 minutes | Individual user details are usually stable. |
| `/api/events/` | Yes | 5 minutes | Event lists are commonly requested and do not change constantly. |
| `/api/events/{id}/` | Yes | 2 minutes | Event details may change, so the cache time is shorter. |
| `/api/events/{id}/tickets/` | Yes | 2 minutes | Ticket availability can change when tickets are bought. |
| `/api/orders/` | No | N/A | Orders are private user-specific data and should always be fresh. |
| `/api/users/{id}/orders/` | No | N/A | User order history is private and can change often. |

Manual cache clearing happens when related data is changed. For example, user cache is cleared when a user is created, updated, or deleted. Event and ticket caches are cleared when events or tickets are changed. Order creation or cancellation can also clear ticket-related cache because ticket availability may change.

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

:pencil2: *Write your text here*

The API uses **JWT authentication**. A user logs in with email and password, and the API returns a token. For protected endpoints, the client sends the token in the request header:

```http
Authorization: Bearer <token>
```

| Resource | Authentication requirement | Reason |
|---|---|---|
| Login | Not required | Users need to log in before having a token. |
| Register user | Not required | New users must be able to create an account. |
| Users | Required | User information should not be public. |
| Events `GET` | Not required | Events are public and can be browsed by anyone. |
| Events create/update/delete | Required | Only authenticated users should modify events. |
| Tickets `GET` | Not required | Ticket information for events is public. |
| Tickets create/update/delete | Required | Only authenticated users should manage tickets. |
| Orders | Required | Orders are private and linked to a specific user. |
| Logout | Required | Only logged-in users can log out. |

API keys are not currently distributed manually. If API keys are added later, they would be generated for registered users or trusted clients, shown only once when created, and sent in requests using a header such as:

```http
X-API-Key: <api-key>
```
---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

### VSCode Github Copilot
- Used for autofiling functions and line-by-line code suggestions. There aren't any logs to show for this as there were no prompts made. 
- Used for generating some docstrings.

### GPT 5 series (free version)

Prompt:
"I have a Flask ticketing app and I need a pytest test suite for it. I have provided you as an attachment the ticketing logic files. It uses SQLAlchemy and I want SQLite test database. Can you make separate test files for API tests, model tests, utility tests, and views? The app has users, events, tickets and orders, so include tests for creating and fetching those and a few model tests to check that objects can be created properly. For the API tests use class based pytest structure."

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Users API implementation|Niranjan|12 hours| 
|Events API implementation|Niklas|12 hours| 
|Tickets API implementation|Huan|12 hours| 
|Orders API implementation|Ferdaus|12 hours| 
|Functional testing suite|Huan & Niranjan|8 hours| 
|Documentation & REST analysis|Ferdaus & Niklas|5 hours|



