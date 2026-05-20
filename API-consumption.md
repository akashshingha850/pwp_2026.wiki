# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP,  JSP or any other block script language).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, must create an auxiliary service that interacts with your API (and possibly the client). More information in Exercise 4.

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 25 points)</strong>
</summary>

<bloquote>
You can get a maximum of 25 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
**EyesEdge** is a web-based management console for a distributed motion-detecting security camera system. Users log in with API credentials and can monitor all registered cameras, view motion events triggered by edge devices (Raspberry Pi cameras), and inspect captured images in a gallery. The client is a Single-Page Application (SPA) built with vanilla JavaScript and styled with DaisyUI + Tailwind CSS, served as static files by Django.

The RESTful API behind the client provides full CRUD management of four core resources:

- **Cameras** — register and configure physical cameras (address/URL, resolution, FPS, status).
- **Motion Events** — records created automatically when a camera detects motion, linked to a camera, with duration and sensitivity threshold.
- **Images** — JPEG files captured at the moment of motion, linked to a motion event, with file URL and size.
<!-- - **Detections / Alerts** — YOLO object-detection results and notification records associated with motion events (managed server-side). -->

A user operates this client to get a real-time overview of the security system: how many cameras are online, how many motion events have been recorded, and to browse or investigate any captured image.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---

**Use Cases and Covered API Resources**

| Use Case | Actor | API Resource(s) |
|---|---|---|
| Log in / obtain session token | User | `POST /api/token/` |
| View dashboard statistics | User | `GET /api/cameras/`, `GET /api/motions/`, `GET /api/images/` |
| List cameras | User | `GET /api/cameras/` |
| Register a new camera | User | `POST /api/cameras/` |
| Edit camera configuration | User | `PUT /api/cameras/<uuid>/` |
| Delete a camera | User | `DELETE /api/cameras/<uuid>/` |
| Browse all motion events | User | `GET /api/motions/` |
| View images for a motion event | User | `GET /api/motions/<uuid>/images/` |
| Browse all images | User | `GET /api/images/` |
| View a specific image | User | `GET /api/images/<uuid>/` |

<mark> ADD DRAWIO FIGURE </mark>
```
                ┌──────────────────────────────────────────────────────┐
                │                   EyesEdge Client                    │
                │                                                      │
                │  ┌─────────────┐   ┌───────────────────────────┐    │
                │  │   Log In    │   │      Dashboard            │    │
                │  │ /api/token/ │   │ /cameras/ /motions/       │    │
                │  └──────┬──────┘   │ /images/                  │    │
                │         │          └───────────────────────────┘    │
                │  ┌──────▼────────────────────────────────────────┐  │
                │  │                  Cameras                       │  │
                │  │  List (GET)  Add (POST)  Edit (PUT)  Del (DEL) │  │
                │  └─────────────────────────────────────────────  ┘  │
                │  ┌──────────────────────────────────────────────┐   │
                │  │               Motion Events                   │   │
                │  │     List (GET /motions/)                      │   │
                │  │     View Images (GET /motions/<id>/images/)   │   │
                │  └──────────────────────────────────────────────┘   │
                │  ┌──────────────────────────────────────────────┐   │
                │  │                  Images                       │   │
                │  │     Gallery (GET /images/)                    │   │
                │  └──────────────────────────────────────────────┘   │
                └──────────────────────────────────────────────────────┘
```

---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="https://zapier.com/blog/best-wireframe-tools/">https://zapier.com/blog/best-wireframe-tools/</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---
<mark> ADD DRAWIO FIGURE </mark>

The client uses a fixed sidebar + main content layout (DaisyUI drawer pattern):

```
┌────────────────────────────────────────────────────────────────┐
│  ☰  EyesEdge                                   [user@email]    │
├──────────────┬─────────────────────────────────────────────────┤
│              │                                                  │
│  ● Dashboard │   ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  ● Cameras   │   │  Cameras │  │ Motions  │  │  Images  │    │
│  ● Motions   │   │    12    │  │   87     │  │   214    │    │
│  ● Images    │   └──────────┘  └──────────┘  └──────────┘    │
│              │                                                  │
│  [Logout]    │   Latest motion event: 2026-05-17 10:00:45     │
│              │   Camera: 60ddc147 | Duration: 2.3s             │
│              │                                                  │
│              │   ─────────────────────────────────────────    │
│              │   (table / gallery / form area rendered here)   │
│              │                                                  │
└──────────────┴─────────────────────────────────────────────────┘
```

- **Sidebar (dark):** navigation links — Dashboard, Cameras, Motion Events, Images; username display; Logout button.
- **Main area (light):** context-dependent view rendered in place without full page reloads.
- On mobile the sidebar collapses to a hamburger menu (DaisyUI drawer toggle).

---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (show the possible screens that you can access from one specific screen, that is a hierarchy of screens)

</bloquote>

</details>

---

```
[Login Screen]
      │
      │ (valid credentials → token stored)
      ▼
[Dashboard]
      ├──► [Cameras]
      │         ├──► [Add Camera Modal]
      │         ├──► [Edit Camera (inline form)]
      │         └──► [Delete Confirmation Modal]
      │
      ├──► [Motion Events]
      │         └──► [Information for Motion Event]
      │
      └──► [Images Gallery]
```

Every screen except Login is accessible directly from the sidebar. The Images-for-Motion-Event sub-view is reached by clicking a row in the Motion Events list. All modals (Add, Edit, Delete confirm) appear as overlays on the Cameras screen without navigating away.

## Client implementation

<details>
<summary>
<mark>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</mark>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

The client source is located in `api/eyesedge/` and is served as static files by the Django development server (no separate build step). The main entry point is `api/eyesedge/templates/eyesedge/client.html`. JavaScript modules in `api/eyesedge/static/eyesedge/js/` handle authentication (`auth.js`), HTTP calls (`api_client.js`), SPA navigation (`navigation.js`), and each view (`dashboard.js`, `cameras.js`, `motions.js`, `images.js`).

<mark> **Screenshots below show the final client:** </mark>

**Login page**
![Login page](uploads/user_interface/login.png)

**Dashboard summary cards**
![Dashboard summary cards](uploads/user_interface/dashboard.png)

**Cameras table with Add/Edit controls**
![Cameras table](uploads/user_interface/camera.png)

**Motion Events list**
![Motion Events list](uploads/user_interface/motion%20enent.png)

**Image gallery**
![Image gallery](uploads/user_interface/images.png)
---


# Auxiliary Service

## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 


</bloquote>

</details>

---

The system includes two closely related services that together form the edge-to-cloud pipeline: the **Auxiliary service** running on each Raspberry Pi, and the **Bridge service** running in the cloud (or locally alongside the API).

#### Auxiliary Service (Raspberry Pi edge device — `auxiliary/`)

The auxiliary service runs on each Raspberry Pi camera node. Its role is to:

1. Capture a continuous video stream from the Pi camera module using **Picamera2** at a configurable resolution (default 1920×1080) and frame rate (default 25 fps).
2. Perform **motion detection** on a downscaled luminance image (default 320×240) using background subtraction and a configurable pixel-change threshold. When the fraction of changed pixels exceeds `motion_threshold` (default 5 %), a motion event is triggered.
3. Capture a full-resolution JPEG at the moment of detection, encode it as **base64**, and publish a JSON payload to the MQTT topic `pwp/motion`:
   ```json
   { "camera_id": "<pi-mac-address>", "motion_id": "<unix-timestamp>", "image_b64": "<base64-jpeg>" }
   ```
4. Subscribe to the MQTT topic `pwp/config` to receive dynamic configuration updates (resolution, fps) pushed by the bridge when camera settings change in the REST API.

All thresholds and resolutions are read from `config.yaml` at startup, so the Pi can be reconfigured without redeployment.

#### Bridge Service (`bridge/`)

The bridge service acts as the translation layer between the MQTT bus and the REST API. It:

1. **Subscribes** to `pwp/motion` on the MQTT broker (EMQX Cloud, TLS port 8883).
2. **Decodes** the incoming base64 JPEG and saves it to a local `captures/` directory.
3. **Translates** the MQTT event into two REST API calls:
   - `POST /api/motions/` — creates a MotionEvent record linked to the camera UUID.
   - `POST /api/images/` — creates an Image record with the file URL and size.
4. **Polls** `GET /api/cameras/` every `POLL_INTERVAL` seconds (default 10 s). When it detects a configuration change (resolution or fps), it publishes the new config to `pwp/config` so the Pi reconfigures its camera automatically.
5. **Serves** saved JPEGs over a tiny embedded HTTP server on port 9000, providing the `filepath` URLs that the web client displays in the image gallery.

<mark> The bridge requires a `CAMERA_MAP` environment variable mapping each Pi's MAC address to its Camera UUID in the API, enabling multi-camera deployments. </mark>

---

<mark>### Functional requirements</mark>

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

```
 ┌──────────────────────────────┐
 │   Raspberry Pi (auxiliary/)  │
 │                              │
 │  ┌──────────────────────┐   │
 │  │  motion.py           │   │
 │  │  (Picamera2 + NumPy) │   │
 │  │  Detects motion      │   │
 │  │  Captures JPEG       │   │
 │  └──────────┬───────────┘   │
 │             │ PUBLISH        │
 │             │ pwp/motion     │
 │  ┌──────────▼───────────┐   │
 │  │ MQTT client (paho)   │   │       ┌────────────────────────┐
 │  │ SUBSCRIBE pwp/config │   │       │  EMQX Cloud MQTT Broker│
 │  └──────────────────────┘   │◄─────►│  (TLS 8883)            │
 └──────────────────────────────┘       │  Topics:               │
                                        │   pwp/motion           │
                                        │   pwp/config           │
 ┌──────────────────────────────┐       └────────────┬───────────┘
 │   Bridge Service (bridge/)   │◄───────────────────┘
 │                              │
 │  ┌───────────────────────┐  │
 │  │ MQTT subscriber       │  │   POST /api/motions/
 │  │ pwp/motion handler    │──┼──────────────────────►┐
 │  │  - decode JPEG        │  │   POST /api/images/    │
 │  │  - save to captures/  │──┼──────────────────────► │
 │  └───────────────────────┘  │                        │
 │  ┌───────────────────────┐  │   GET /api/cameras/    │
 │  │ Config poll loop      │──┼──────────────────────► │
 │  │ PUBLISH pwp/config    │  │                        │
 │  └───────────────────────┘  │              ┌─────────▼─────────────┐
 │  ┌───────────────────────┐  │              │   Django REST API      │
 │  │ HTTP file server :9000│  │              │   (api/)               │
 │  │ serves captures/*.jpg │  │              │   /api/cameras/        │
 │  └───────────────────────┘  │              │   /api/motions/        │
 └──────────────────────────────┘              │   /api/images/         │
              │ image URLs                     └──────────┬────────────┘
              │ (http://bridge:9000/...)                   │
              ▼                                            │
 ┌────────────────────────────┐      HTTP / JSON           │
 │  Web Client (SPA)          │◄──────────────────────────┘
 │  Dashboard / Cameras /     │
 │  Motions / Images          │
 └────────────────────────────┘
```

---
## Auxiliary service implementation

<details>
<summary>
<mark>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</mark>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated by AI.</strong>
</bloquote>

</details>

---

:pencil2: *Do not need to write anything here. Implement your service*

---


# Use of AI

---

<mark>**Claude (Anthropic)** was used during this deliverable for the following tasks: </mark>

- **Code generation assistance**: Generating boilerplate JavaScript module structure (`api_client.js`, navigation pattern) and Django view scaffolding, which were then reviewed, adapted, and integrated manually.
- **Bridge service logic**: Drafting the MQTT-to-REST translation logic in `bridge.py`, including the base64 decode-and-save flow and the config poll loop. The generated code was audited and modified to match the project's data model and environment configuration.
- **Documentation**: Drafting inline docstrings for public functions in the bridge and auxiliary services. All docstrings were reviewed for accuracy against actual implementation.
- **Wiki / documentation pages**: Generating initial drafts of the wiki text (this page and related architecture pages), which were then edited for correctness.

All AI-generated code is identified with comments in the respective source files.

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| Bridge service implementation |Akash Bappy, Taufiq Ahmed | 8 h |
| Auxiliary motion detection service |Akash Bappy, Mesbahul Islam  | 6 h |
| Web client (SPA) — HTML/CSS/JS | Taufiq Ahmed, Mesbahul Islam  | 10 h |
| Integration testing (bridge ↔ API ↔ client) |Akash Bappy, Taufiq Ahmed, Mesbahul Islam  | 4 h |
| Documentation & wiki |Akash Bappy, Taufiq Ahmed, Mesbahul Islam  | 3 h |