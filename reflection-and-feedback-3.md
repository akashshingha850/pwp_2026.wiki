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

**Name:** Mesbahul Islam. 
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

- As we are not collecting and storing images right now, I would map an S3 bucket to the POST image endpoint so that the images can be stored and fetched when needed in the future.
- Implement proper caching for images and motion events. Right now we are using MemoryCache which is volatite. Something more secure would be a better option. 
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

If I started the project after the course, I would plan the deployment and operations earlier. I learned that working in a production-like environment (VPS, server setup, and deployment) change design choices, logging, and error handling from day one. I would also define the REST API structure and naming conventions at first, so the endpoints, payloads, and documentation stay consistent as the project grows.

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

The hardest part was deploying and maintaining the service on a VPS, especially handling configuration, environment variables, and keeping deployments consistent. The easier parts of the project were designing the REST API. Once we agreed on the resource structure and url patterns, adding the endpoints were just following a pattern.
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

It could be improved by adding a short, structured guide for VPS deployment and production best practices early in the course. Specially for CSC because it was confusing at first whether Openshift or a VPS would be the better choice in terms of maintenance and deployment. 

---

# Use of AI


**AI is forbidden in this section**