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

MD. Nur-E Ferdaus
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

<bloquote>
One of the most important improvements which I would like to implement in the API is to add proper role-based access control, since right now there is no distinction between an administrator who can create events and a normal user who can only purchase tickets, anyone with a valid token can technically hit any endpoint, which is not realistic in a real ticketing system. The token uniqueness bug I fixed during deadline 4 testing also indicated that there was a deeper issue, and keeping that in mind I would like to redesign the authentication to use refresh tokens in addition to access tokens so that the sessions are managed in a safer and more secure manner and the user does not get locked out unexpectedly after logout. In the case of the orders resource in particular, I would like to add the possibility to buy several tickets at once instead of one order row per ticket since the current design is working but creates unnecessary rows in the database and makes it more difficult for the client to display an order summary in a clean way. On the client side, the frontend at the moment only consumes four API endpoints, so a significant improvement would be to make it fully hypermedia driven so it reads Mason controls in each response and dynamically builds the UI instead of hardcoded URLs in the JavaScript.
</bloquote>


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

<bloquote>
The first thing that I would do differently, in case I started this project again, is that I would plan the authentication layer earlier in the project instead of adding it later since we ran into the token revocation bug precisely because auth was bolted on afterwards at an already built core API. I would also write functional tests much earlier in the process because during the deadline 3 work, the test suite were able to identify real bugs that were missed during the manual testing, such as the ticket inventory were not decrementing correctly and the event time constraint showing up as an unexpected 409 at the API layer, which taught me that tests are most useful during the development process, not the end of the process.  I would also reconsider the order resource design because a single row per ticket sounded simple at that time but created complexities in the client and made partial cancellations of multiple-ticket purchases a bit tricky to handle appropriately.
</bloquote>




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

<bloquote>
I think the hardest part of the project to me was maintaining the implementation in sync with the documentation and database logic at the same time, in particular with ticket inventory updates, nested resources, and validation rules. The testing stage was quite helpful to me since it revealed problems such as the wrong status codes, invalid request processing and endpoint problems that were difficult to identify during manual testing. The documentation was the simplest thing to do after the API structure and the database relationship were clearly finalized.
</bloquote>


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

<bloquote>
I believe that the course was very practical as it followed the entire workflow of a real project of REST API, starting with planning and database design and moving to implementation, deployment, testing and client integration. The deadline-based structure was really helpful as it helped us to keep the project organized and easier to handle step by step. The one thing that might be improved is to provide a bit more examples or direction about the depth of technical documentation that should be required in the wiki reports, particularly in the later deadlines. Overall the course was a valuable hands-on experience.
</bloquote>

---

# Use of AI

**AI is forbidden in this section**
