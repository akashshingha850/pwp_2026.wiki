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

## <mark>List of implemented resources</mark>

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. <mark>You can also list unimplemented resources if you think they are worth mentioning*</mark>

| Resource name | Resource url | Resource description | Supported Methods | Implemented | Class |
|:---: |:---:|:---:|:---:|:---:|:---:|
| CameraList | `/api/cameras/` | List all cameras or create a new one | GET, POST | Yes | `CameraList` |
| CameraDetail | `/api/cameras/<id>/` | Retrieve, update, or delete a specific camera | GET, PUT, PATCH, DELETE | Yes | `CameraDetail` |
| CameraMotionsList | `/api/cameras/<id>/motions/` | List all motion events for a specific camera | GET | Yes | `CameraMotionsList` |
| CameraImagesList | `/api/cameras/<id>/images/` | List all images captured by a specific camera | GET | Yes | `CameraImagesList` |
| MotionEventList | `/api/motions/` | List all motion events or create a new one | GET, POST | Yes | `MotionEventList` |
| MotionEventDetail | `/api/motions/<id>/` | Retrieve, update, or delete a specific motion event | GET, PUT, PATCH, DELETE | Yes | `MotionEventDetail` |
| MotionEventImagesList | `/api/motions/<id>/images/` | List all images associated with a specific motion event | GET | Yes | `MotionEventImagesList` |
| ImageList | `/api/images/` | List all images or upload a new one | GET, POST | Yes | `ImageList` |
| ImageDetail | `/api/images/<id>/` | Retrieve, update, or delete a specific image | GET, PUT, PATCH, DELETE | Yes | `ImageDetail` |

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
<mark>Functional tests revealed several issues during development:</mark>

- **Invalid URL accepted by DRF but rejected by JSON Schema**: The `address` field on `Camera` and the `filepath` field on `Image` both use Django's `URLField`, which has lenient validation. Adding `"format": "uri"` to the JSON schema (validated with `jsonschema`'s `FormatChecker`) caught malformed URLs that DRF would otherwise silently accept.
- **Stale foreign key IDs in POST requests**: Tests that sent non-existent `camera` or `motion_event` IDs (e.g. `camera: 9999`) initially returned a 500 error because the FK constraint check was not being surfaced correctly. DRF's relational field validation now returns a proper `400 Bad Request`.
- **Unintended extra properties accepted**: Before `"additionalProperties": false` was added to the schemas, payloads with unknown fields were silently ignored rather than rejected. Tests that sent bogus extra keys confirmed this was fixed once the schema constraint was in place.
- **Partial update (PATCH) requiring all fields**: Early schema definitions had all fields in `required` regardless of the `partial` flag, so PATCH requests always failed validation. The `_json_schema(partial=False)` helper was introduced to omit `required` for partial updates.

---

## <mark>REST conformance</mark>

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in presenting the 4 principles: <strong>Addressability, Uniform interface, Statelessness and Connectedness</strong>. Provide examples (e.g. how does each HTTP method work in your API). 
</bloquote>

</details>

---

The EyesEdge API adheres to the four core REST principles as follows:

**Addressability** — Every resource has a unique, stable URL. Cameras are identified by `/api/cameras/<id>/`, motion events by `/api/motions/<id>/`, and images by `/api/images/<id>/`. Sub-resources such as images belonging to a specific camera are accessible at a nested path, e.g. `/api/cameras/<id>/images/`, without introducing ambiguity.

**Uniform Interface** — HTTP methods map directly to CRUD operations and are consistent across all resources:
- `GET /api/cameras/` returns a list; `GET /api/cameras/1/` returns a single resource.
- `POST /api/cameras/` creates a new camera with the JSON body supplying the data.
- `PUT /api/cameras/1/` replaces a camera's fields entirely; `PATCH /api/cameras/1/` applies a partial update.
- `DELETE /api/cameras/1/` removes the resource and returns `204 No Content`.

**Statelessness** — The server holds no session state between requests. Each HTTP request is self-contained: all information needed to process it (resource identifier in the URL, data in the body, content negotiation in headers) is supplied by the client. Django REST Framework's default renderer/parser chain fulfils this requirement.

**Connectedness** — Resources reference each other through IDs that clients can use to construct related URLs. For example, an `Image` response includes a `camera` field (the camera's ID) and a `motion_event` field (the motion event's ID). A client can follow these to `GET /api/cameras/<camera>/` or `GET /api/motions/<motion_event>/`. The nested routes (`/api/cameras/<id>/motions/`, `/api/cameras/<id>/images/`, `/api/motions/<id>/images/`) make traversal of the resource graph explicit in the URL structure.

---

## <mark>Extras</mark>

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

All detail-route URL parameters use the `<int:pk>` converter in every app (`cameras`, `motions`, `images`). This converter validates that the segment is a positive integer before the request reaches the view, returning a `404 Not Found` automatically for non-integer values (e.g. `/api/cameras/abc/`) without any extra view-level code.

Using `pk` (primary key) as the converting property is the natural choice for Django models because it maps directly to the database row identifier and avoids exposing implementation-specific natural keys (like a camera's URL address, which could contain special characters and would require additional URL encoding).

The main trade-off is that integer primary keys expose the sequential nature of the database (IDs are enumerable). For this use-case — a local security camera system without public access — this is acceptable. An alternative such as UUID-based slugs would be considered if authentication and public access were added.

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

All three serializers (`CameraSerializer`, `MotionEventSerializer`, `ImageSerializer`) validate incoming payloads against a JSON Schema defined in a static `_json_schema()` method. Validation is performed by the `validate_payload_with_schema` helper in `eyesedge/schema_validation.py` using the `jsonschema` library with `FormatChecker` enabled.

Key decisions per field type:

- **URI fields** (`address` on Camera, `filepath` on Image): `"format": "uri"` with `FormatChecker` is used instead of relying solely on DRF's `URLField`. This ensures strict RFC-3986 compliance at the schema layer before the model layer is reached.
- **Enum fields** (`resolution`, `status` on Camera): `"enum": [...]` lists the exact allowed values mirroring the model's `choices`. This is preferred over a regex because the set of valid values is small and well-defined, and an enum produces a clear error message.
- **Numeric range fields** (`fps`, `duration`, `threshold`, `filesize`): `"minimum"` (and `"maximum"` for `threshold`) bounds are added to catch logically invalid values (e.g. negative frame rates) before the database constraint is hit.
- **Foreign key fields** (`camera`, `motion_event`): validated as `"type": "integer", "minimum": 1` to reject zero or negative IDs early.
- **`additionalProperties: false`**: applied on all schemas to reject payloads with unexpected keys, preventing silent data loss from typos in field names.
- **Partial updates (PATCH)**: the `_json_schema(partial=True)` variant omits the `required` array entirely, so PATCH requests only need to supply the fields being changed.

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

Server-side caching has not been implemented in this iteration. The API is designed for a local network security camera system with a small, bounded dataset (cameras, motion events, images). The expected request volume does not justify caching overhead at this stage.

For each GET endpoint, caching was considered as follows:

- `GET /api/cameras/` and `GET /api/cameras/<id>/`: Camera configurations change infrequently but invalidation would need to trigger on any PUT/PATCH/DELETE. Caching deferred to a future iteration.
- `GET /api/motions/` and `GET /api/motions/<id>/`: Motion events are append-only in normal operation but can be updated. Short-lived caching (e.g. 30 seconds) could help if query volume increases.
- `GET /api/images/` and `GET /api/images/<id>/`: Images are also append-only. Caching individual image metadata is feasible but was not prioritised.
- Nested list endpoints (`/cameras/<id>/motions/`, `/cameras/<id>/images/`, `/motions/<id>/images/`): These are derived views and would require invalidation whenever the child resource changes.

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

Authentication has not been implemented in this iteration. All API endpoints are currently open with no access control. The `api-auth/` route from Django REST Framework's browsable API is registered in the root URL configuration, but no authentication classes or permission classes have been applied to any view.

Reasoning: The EyesEdge API is intended for a local network deployment where the camera system is operated by a single administrator. In this context, network-level access control (e.g. binding to a private interface) is the primary security boundary.

Planned future approach: Token-based authentication (DRF's `TokenAuthentication`) would be the most straightforward extension. API keys (tokens) would be generated per client application (e.g. the edge monitor daemon, the dashboard) and distributed manually by the administrator on first setup. Write operations (POST, PUT, PATCH, DELETE) would require a valid token; read-only GET endpoints could remain open or be restricted depending on privacy requirements.

---

# <mark>Use of AI</mark>

---

GitHub Copilot (Free) was used during this deliverable to assist with boilerplate code generation and documentation. Specifically:

- **Serializer JSON schema definitions**: The structure of `_json_schema()` methods was drafted with Copilot assistance and then reviewed and adjusted to match the actual model field constraints.
- **Test case scaffolding**: Initial test class skeletons (setUp + basic CRUD test structure) were partially generated and then extended with edge-case tests manually.
- **Docstrings**: Module and method docstrings were generated with Copilot and reviewed for accuracy.

All generated code was reviewed, corrected where needed, and is clearly integrated into the project under the respective app directories.

---

# <mark>Resources allocation</mark>
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| API models & serializers |	 | 8h |
| API views & routing      | 	 | 6h |
| Test suite (unit + API)  | 	 | 6h |
| Schema validation logic  | 	 | 3h |
| Documentation/markdown   | 	 | 2h |


