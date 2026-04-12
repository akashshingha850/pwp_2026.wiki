# Important information for Deadline 4


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>are going to make the API available for others to use. To that end, they are going to write documentation and deploy the API in a network infrastucture to make it available for others to sue</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Write API documentation</li>
<li>Deploy an API in an infrastucture (either Docker or server)</li>
</ul>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 19 points)</strong>
</summary>

<bloquote>
You can get a maximum of 19 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API documentation

## API Documentation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 3 to document the API. 

For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li>
<li><em>If you are using an hypermedia type you must provide the profile utilized, including:</em> 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
</ul>

</bloquote>

</details>

---


API documentation is available at:

- Interactive docs (Swagger UI): `http://86.50.20.115/api/docs/`
- OpenAPI schema endpoint: `http://86.50.20.115/api/schema/`
- OpenAPI source file in repository: [openapi.yaml](../openapi.yaml)

 Covered API resources in documentation:

- Auth token endpoint
- Cameras endpoints
- Motions endpoints
- Images endpoints


---

# Web API deployment

**NOTE: This section might have some changes along the course, please stay tunned to possible modifications. They will be discussed in Discord / Lovelace**


## Deployment architecture
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide an architecture diagram of the system ready for production deployment, including all the different components as well as their connections. 


</bloquote>

</details>

---

Deployment architecture diagram:

![Deployment architecture](uploads/deployment-architecture.jpg)

<!-- Source file (editable): [uploads/deployment-architecture.drawio](uploads/deployment-architecture.drawio) -->

---

### Tools description

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
List all components you are using and a description of the role and functionality that this component has in the system. Explain why this component is necessary for and list alternatives. 

</bloquote>

</details>

---

Components currently implemented in the API project:

- Django + Django REST Framework for API implementation
- DRF Token Authentication for secured endpoints
- `django-filter` for query parameter filtering
- OpenAPI 3.0 documentation + Swagger UI integration
- Automated tests in app test suites
- Coverage setup and HTML report generation

[LEFT] Deployment-specific tool description is still missing.

TODO:

- Document production runtime choice (for example Gunicorn/Uvicorn + Nginx).
- Document infrastructure approach (Docker/server) and why it was selected.
- Document TLS/certificate tooling and alternatives.

---

## Deployment

<details>
<summary>
:computer: Content that must be included in this section
</summary>

<bloquote>
You must deploy the Wep API in environment similar to the one proposed in Exercise 3 and show that is working
&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
<strong>The code repository must contain: </strong>
<ol>
	<li>Scripts needed to setup the environment and deploy the web apit&nbsp;</li>
	<li>Software needed to create and maintain the certificates </li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>List of components that must be installed</li>
			<li>How to setup the environment</li>
			<li>How to deploy the web api into the environment</li>
			<li>How to run the different tests to check that your environment is properly configure</li>
		</ul>
	</li>
</ol>
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or created by AI.</strong>
</bloquote>

</details>

---

Deployment status checklist:

- [LEFT] Scripts to setup environment and deploy the web API
- [LEFT] Certificate creation/maintenance software
- [DONE] API-side README with setup and test instructions: [api/README.md](../api/README.md)
- [LEFT] Clear note of self-implemented vs borrowed/AI-generated deployment code

---

# Use of AI

---

GitHub Copilot (Free) was used during this deliverable to assist with API documentation and deployment documentation tasks. Specifically:

- **OpenAPI documentation drafting and refinement**: AI assistance was used to draft and refine endpoint descriptions, request/response examples, and error response structures in [openapi.yaml](../openapi.yaml). The team then manually verified all documented paths and fields against implemented Django views and serializers.
- **Documentation structure and wording**: AI was used to improve clarity and consistency in this chapter, including checklist wording, component descriptions, and section organization.

All AI-assisted outputs were reviewed and validated manually before submission by:

- Comparing documented endpoints with implemented API routes and behavior.
- Verifying documentation links and deployment assets in the repository.
- Running API tests and checking that documented authentication and response behavior matches implementation.

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|OpenAPI specification and endpoint mapping|Akash Bappy, Taufiq Ahmed, Mesbahul Islam|6 h| 
|Swagger UI and docs route integration| Taufiq Ahmed, Mesbahul Islam |3 h| 
|Testing and coverage validation|Akash Bappy, Taufiq Ahmed |4 h| 
|Architecture diagram and wiki write-up|Akash Bappy, Mesbahul Islam|5 h| 
|Deployment scripts and environment setup|Akash Bappy, Taufiq Ahmed, Mesbahul Islam|6 h| 
