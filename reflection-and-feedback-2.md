# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

**Each student should complete one different reflection section**

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
Reflection is individual, so each student must fill his/her own reflection section. 

</bloquote>

</details>


---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

## Student name
---



:pencil2: *Write the name of the student that wrote this section*

Niranjan Sreegith

---
## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---



:pencil2: *Write here your text*

In the future, the first thing that came to mind was that I would improve the API by making it more complete for actual ticket sales, because what we have currently is very rudimentary, restricted by the scope of this course (which is good or else it would be a lot of work). One important improvement would be adding "pagination" and filtering for the events because, at the moment, the client mainly loads the event list directly, which works for a small demo database, but it would not scale well if the system had hundreds of events or ticket types. I would not use this system if those features were not there.
Another improvement I would make to the API is to add clearer permission levels, as right now, authentication only checks for users logging in. In a real ticketing system, normal users should, as it is, only really be able to browse events and buy tickets, while we also need event creation, ticket creation, event editing, and deletion done by organizers or administrators who can log in. I would add roles to the user model and check those roles and in that way protecting protected actions. For the application, I would split the frontend JavaScript into smaller parts. Right now, authentication, event list, ticket purchasing, orders, map, and error handling are all in one file. That is way too much. I mean, it works, but it becomes harder to maintain as the project grows.
And I think finally for the deployment I would add a CI/CD pipeline, for example with GitHub Actions, so tests could run automatically before deployment. This would reduce mistakes and also make updating the application so much more seamless.

---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---


:pencil2: *Write here your text*

I would think about authentication and authorization earlier because in this project the basic API was implemented first and authentication was added later and that made some parts more difficult, because after adding login and tokens, many endpoints also needed permission checks and frontend changes. Another thing I learned is that tests are most useful when they are written during development, not only at the end. Especially the automated tests found problems that were easy to miss. I would also test the full Docker environment earlier, because the system errors encountered after that implementation or during it were different and it would have been nice to begin with it, now that i know how everything else is built. On a lesser note i would have liked to review the database schema, but that is less clear, as I am not too sure how to define it very well in advance when still designing the system.
I would also definitely keep the documentation updated at the same time as the code. Naturally, parts of the project changed during development, especially and if I had updated the documentation immediately after each change, the final reporting would have been easier and more accurate.

---



## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

:pencil2: *Write here your text*

The hardest part of the project was making all parts of the system work together consistently as the course progressed. Like a single ticket purchase means that the user must be authenticated, then the request must be valid, the ticket must still be available, after the order the remaining ticket count must change, etc. Each part was understandable alone, but debugging the whole flow (especially incrementally) took more effort. Another difficult area was keeping the frontend and backend in sync. Sometimes the backend response was technically correct, but the frontend did not show the error clearly.

The easiest part was implementing the basic resource structure, and also the course examples helped a lot with many things like the Flask routes and SQLAlchemy.

---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

:pencil2: *Write here your text*

I think the course was useful because it forced us to build a working API (something I had been trying to do as a personal project but lacked motivation), and I did kind of like how it was step by step instead of only learning concepts separately. I also appreciated the early exercises on Flask and SQLAlchemy, it made the final project much easier to understand.

The course material was rightfully quite heavy because many tools were introduced. Flask, SQLAlchemy, REST principles, hypermedia, API clients, RabbitMQ, TLS, etc. just to name the main ones I can think of immediately, but yeah it is all necessary and in some way appropriate for a 4 month long course. It definitely made it more interesting as a course but at times it was hard for me to keep up or recollect what i had done previously. I think the course could be improved with more troubleshooting examples, especially for things like deployment. We were lucky to have a member in our team who was already familiar with this. And although I am not sure how to do it, I think having the sensorhub examples run along for more of the extras and later parts of the project would have been nice too.

---

# Use of AI

**AI is forbidden in this section**
