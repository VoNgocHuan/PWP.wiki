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

Niklas Raesalmi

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

In its current state, the API treats all users as equals while it should be differentiating regular users from event organizers. Endpoints like POST /api/events/ should be restricted to organizers only, and individual event edits and delete should be restricted to only the organizers of that specific event. Also the delete ticket function should return the deleted ticket back to the available tickets as right now it vanishes from both.

The client application could be improved by automating the CI/CD pipeline using e.g. Github Actions. Currently the deployment process in done manually from start to finish. This would speed up the maintenance and updating of the service by minimizing the human error during the process, adding automatic tests to check for issues before making the change, and making it easier to reverse changes if there are issues that arise. Also using Docker compose for running the application limits its scalability and robustness. Switching from using Regular VMs with CSC Cloud cPouta to Rahti that uses OpenStack with Kubernetes would allow for auto-scaling with nodes, automatic replacement of failing pods for resilience, automated deployments and health checks, among other improvements. This would allow high availability and service robustness even under heavy loads.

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

If I were to start this project again, I would implement a CI/CD pipeline from the start instead of struggling with manual deployments throughout the project. I would also spend more time with designing the database schema in the beginning to avoid possible changes later into the development.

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

The largest issues with the project work were with authentication token handling and test issues. 

The authentication issue stemmed from initially trying to implement a stateful authentication structure and then moving it to stateless using JWT tokens. with JWT when I tried to implement the log out logic, I ran into issues as I was trying to add a blacklist for logged out users so the same token could not be used to authenticate again. The fix was to simplify the design and to just store the token in localStorage in frontend and remove it with log out so no backend logic was needed for it.

I was also having difficulties with the tests failing even while the system was doing the expected behaviour when tested manually. This was due to all tests using the same database for all runs and same emails were used in multiple tests which caused mismatches in the database and failures in the tests. Unique UUID based emails fixed the issue.

The easiest part of the project for me was the Dockerization and deployment of the system as I have done it in the past multiple times and studied it for my traineeship at the university last summer. Adding Dockerfiles, setting up the docker compose file and uploading everything to a vm in cPouta was straightforward and no issues were encountered during it.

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

The course was fun and engaging, the rhythm and order of steps was perfect for learning how to properly develop a REST API using standardized techniques. I think its good that the course spans over 2 periods to have time to delve into each section and to learn it properly before moving on. The project based structure is the highlight of the course in my opinion, and it worked especially well to first learn the topic through exercises and then implement it into the project as a group. I think the documentation writing could be made easier if the guides and tips on how to write them were moved elsewhere as its difficult to maneuver through it in the editing mode in Github.

---

# Use of AI

**AI is forbidden in this section**

