# Appendix. Extra work
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
List here all what can be consired as extra work.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria</strong>
</summary>

<bloquote>
You can get a maximum of 15 points. Those points can only be used if the student has the minimum points to pass the course. Hence, extra work cannot be used to get enough points to pass the course.
</bloquote>

</details>

---

The Event Location Map service provides venue location visualization for events by integrating with OpenStreetMap's mapping services. It allows users to view event venue locations on an interactive map directly in their browser. The goal is to help users visualize event locations.

This is a **client-side auxiliary service** that:
- Runs in the user's browser (JavaScript)
- Communicates directly with external services (OpenStreetMap, Nominatim API)
- Does not perform heavy processing on the API server
- Provides enhanced UI functionality without overloading the backend


<img width="663" height="523" alt="image" src="https://github.com/user-attachments/assets/5284011c-4350-4214-babc-ea06f900ed32" />


# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

We utilized the tool OpenCode with the model MiniMax M2.5 Free to format the embedding of the map into the frontend layout with the following prompt:

    Add an embedded map display to each of the events in the frontend using OpenStreetMap. The map should show the venue location for each event using the venue name and city from the event data. There should be a button that opens and closes the map. The first time that the map is opened, the Nominatim API should be used to find the coordinates and they should be cached for later use.

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Technology research, initial implementation|Niranjan|2 hours| 
|Technology research, code review, debugging|Niklas|3 hours| 
|Code review|Huan|1 hours| 
|Code review|Ferdaus|1 hours| 
