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


API documentation sources:

- Interactive docs (Swagger UI): http://86.50.20.115/api/docs/
- OpenAPI schema endpoint: http://86.50.20.115/api/schema/
- OpenAPI source file in repository: [openapi.yaml](../api/openapi.yaml)

### API-wide conventions

- Base path: `/api`
- Authentication: DRF Token authentication (`Authorization: Token <token>`)
- Request media type (POST/PUT): `application/json`
- Response media type: `application/json`

Common request headers:

- `Authorization: Token <token>` (required for all endpoints except token creation)
- `Content-Type: application/json` (required for POST/PUT)
- `Accept: application/json`

Common response headers:

- `Content-Type: application/json`
- `Location` on resource creation (`201 Created`)

Common error formats:

- Authentication/permission/not found:

```json
{
	"detail": "Not authenticated."
}
```

- Validation error:

```json
{
	"field_name": [
		"This field is required."
	]
}
```

### Resource: Authentication token

Endpoint: `/token/`

Methods:

- `POST` obtain auth token

Request headers:

- `Content-Type: application/json`
- `Accept: application/json`

Request body example:

```json
{
	"username": "admin",
	"password": "secret123"
}
```

Success response (`200`):

```json
{
	"token": "9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b"
}
```

Error conditions:

- `400 Bad Request` invalid payload or credentials

### Resource: Cameras collection

Endpoint: `/cameras/`

Methods:

- `GET` list cameras
- `POST` create camera

Supported query parameters for `GET`:

- `address`, `resolution`, `fps`, `status`

`GET` success response (`200`) body example:

```json
[
	{
		"id": 1,
		"address": "http://192.168.1.100/stream",
		"resolution": "1920x1080",
		"fps": 25,
		"status": "active"
	}
]
```

`POST` request body example:

```json
{
	"address": "http://192.168.1.100/stream",
	"resolution": "1920x1080",
	"fps": 25,
	"status": "active"
}
```

`POST` success response (`201`) body example:

```json
{
	"id": 2,
	"address": "http://192.168.1.101/stream",
	"resolution": "1280x720",
	"fps": 20,
	"status": "active"
}
```

Error conditions:

- `401 Unauthorized` missing/invalid token
- `400 Bad Request` validation error

### Resource: Camera item

Endpoint: `/cameras/{id}/`

Methods:

- `GET` retrieve camera
- `PUT` update camera
- `DELETE` delete camera

`PUT` request body example:

```json
{
	"address": "http://192.168.1.100/stream",
	"resolution": "3840x2160",
	"fps": 30,
	"status": "active"
}
```

`PUT` success response (`200`) body example:

```json
{
	"id": 1,
	"address": "http://192.168.1.100/stream",
	"resolution": "3840x2160",
	"fps": 30,
	"status": "active"
}
```

`DELETE` success response:

- `204 No Content`

Error conditions:

- `401 Unauthorized`
- `404 Not Found`
- `400 Bad Request` (on invalid `PUT` payload)

### Resource: Camera motions subresource

Endpoint: `/cameras/{id}/motions/`

Methods:

- `GET` list motion events for camera
- `POST` create motion event for camera

Query parameters for `GET`:

- `duration`, `threshold`, `timestamp`

`POST` request body example:

```json
{
	"duration": 4.2,
	"threshold": 0.35
}
```

`POST` success response (`201`) body example:

```json
{
	"id": 10,
	"camera": 1,
	"timestamp": "2026-04-12T10:30:00Z",
	"duration": 4.2,
	"threshold": 0.35,
	"created_at": "2026-04-12T10:30:00Z"
}
```

Error conditions:

- `401 Unauthorized`
- `400 Bad Request`
- `404 Not Found` (camera does not exist)

### Resource: Motions collection

Endpoint: `/motions/`

Methods:

- `GET` list motion events
- `POST` create motion event

Supported query parameters for `GET`:

- `id`, `camera`, `duration`, `threshold`, `timestamp`, `created_at`

`POST` request body example:

```json
{
	"camera": 1,
	"duration": 5.5,
	"threshold": 0.25
}
```

`POST` success response (`201`) body example:

```json
{
	"id": 11,
	"camera": 1,
	"timestamp": "2026-04-12T10:40:00Z",
	"duration": 5.5,
	"threshold": 0.25,
	"created_at": "2026-04-12T10:40:00Z"
}
```

Error conditions:

- `401 Unauthorized`
- `400 Bad Request`

### Resource: Motion item

Endpoint: `/motions/{id}/`

Methods:

- `GET` retrieve motion event
- `PUT` update motion event
- `DELETE` delete motion event

`PUT` request body example:

```json
{
	"camera": 1,
	"duration": 6.0,
	"threshold": 0.3
}
```

`PUT` success response (`200`) body example:

```json
{
	"id": 11,
	"camera": 1,
	"timestamp": "2026-04-12T10:40:00Z",
	"duration": 6.0,
	"threshold": 0.3,
	"created_at": "2026-04-12T10:40:00Z"
}
```

`DELETE` success response:

- `204 No Content`

Error conditions:

- `401 Unauthorized`
- `404 Not Found`
- `400 Bad Request` (on invalid `PUT` payload)

### Resource: Motion images subresource

Endpoint: `/motions/{id}/images/`

Methods:

- `GET` list images for motion event
- `POST` create image under motion event

Query parameters for `GET`:

- `id`, `filepath`, `filesize`, `created_at`, `motion_event`

`POST` request body example:

```json
{
	"filepath": "http://storage.local/snapshots/210.jpg",
	"filesize": 85412
}
```

`POST` success response (`201`) body example:

```json
{
	"id": 210,
	"camera": 1,
	"motion_event": 11,
	"filepath": "http://storage.local/snapshots/210.jpg",
	"filesize": 85412,
	"created_at": "2026-04-12T10:40:02Z"
}
```

Error conditions:

- `401 Unauthorized`
- `400 Bad Request`
- `404 Not Found` (motion event does not exist)

### Resource: Images collection

Endpoint: `/images/`

Methods:

- `GET` list images
- `POST` create image

Supported query parameters for `GET`:

- `motion_event`

`POST` request body example:

```json
{
	"motion_event": 11,
	"filepath": "http://storage.local/snapshots/220.jpg",
	"filesize": 102400
}
```

`POST` success response (`201`) body example:

```json
{
	"id": 220,
	"camera": 1,
	"motion_event": 11,
	"filepath": "http://storage.local/snapshots/220.jpg",
	"filesize": 102400,
	"created_at": "2026-04-12T10:45:01Z"
}
```

Error conditions:

- `401 Unauthorized`
- `400 Bad Request`

### Resource: Image item

Endpoint: `/images/{id}/`

Methods:

- `GET` retrieve image
- `PUT` update image
- `DELETE` delete image

`PUT` request body example:

```json
{
	"motion_event": 11,
	"filepath": "http://storage.local/snapshots/220-updated.jpg",
	"filesize": 103500
}
```

`PUT` success response (`200`) body example:

```json
{
	"id": 220,
	"camera": 1,
	"motion_event": 11,
	"filepath": "http://storage.local/snapshots/220-updated.jpg",
	"filesize": 103500,
	"created_at": "2026-04-12T10:45:01Z"
}
```

`DELETE` success response:

- `204 No Content`

Error conditions:

- `401 Unauthorized`
- `404 Not Found`
- `400 Bad Request` (on invalid `PUT` payload)

### Hypermedia profile

This API currently uses plain JSON representations and does not implement a hypermedia media type.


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

For deployment:

- Gunicorn production with 3 workers bound to port 8000 and Nginx installed natively on the VM for reverse proxy. 

- Docker because the app becomes easier to reproduce accross our machines (consisting of Windows, Linux and Macs) and the VM. Simpler deployment from VM and more portable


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

- Deployment automation script: [api/scripts/deploy_vm.sh](../api/scripts/deploy_vm.sh)
- Full deployment guide (starts after SSH into VM): [api/DEPLOYMENT_README.md](../api/DEPLOYMENT_README.md)
- The deployment script performs: git pull from deployment branch, Docker image rebuild, old container replacement, and container re-run.
- Runtime environment template: [api/.env.example](../api/.env.example)
- Container runtime definition: [api/Dockerfile](../api/Dockerfile)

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
