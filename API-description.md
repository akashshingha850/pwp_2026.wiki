# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

The EyesEdge Web API is a RESTful API interface for a motion-detecting security camera system built with edge computing hardware. The API is built to manage camera streams, captured images, motion events, object detections, and alert notifications.

The main functionality of this API includes:
- Managing camera configurations and settings
- Storing and retrieving captured images
- Recording and querying motion detection events
- Storing object detection results from YOLO and COCO dataset analysis
- Managing alert notifications for motion events

An edge computer with an attached camera performs real-time motion detection and object recognition. When motion is detected, the edge computer captures images and sends detection data to this API via POST requests. A client application then retrieves this data via GET requests to display live and historical footage to users.

The API could serve as the camera management service and central data storage in a larger security monitoring architecture. For example, as a part of an Intelligent Home Security Platform where there will be home automation controllers, notification services and analytics services which will use this api to get necessary data. 

The API uses persistent storage with SQLite or JSON for data management and local storage for images. It exposes the main resources through the following endpoints with related parameters (not decided yet): `/cameras`, `/images`, `/motions`, `/detections`, and `/alerts`. Each resource supports standard CRUD operations for creating, reading, updating, and deleting data.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

The EyesEdge API is built around the following main concepts:

**Camera**: Represents a physical security camera device. Each camera has configuration settings such as resolution (720p, 1080p, 4K), image quality, compression level, motion detection sensitivity, object detection settings, and network parameters. A camera can capture multiple images and trigger multiple motion events.

**Image**: Represents a captured photograph from a camera. Images are captured automatically when motion is detected. Each image is associated with one camera and may be linked to a motion event.

**Motion**: Represents a motion detection event. When the edge computer detects movement in the camera feed, it creates a motion record with timestamp and metadata. Each motion event is associated with one camera and may have multiple detections and one or more images attached.

**Detection**: Represents an object detected within a captured image using YOLO with the COCO dataset. Each detection includes the object class name (from 80 COCO classes) and a confidence score. Multiple detections can be associated with a single motion event or image.

**Alert**: Represents a notification triggered by detection events. Alerts are created based on configured rules and can notify users of activity. Each alert is linked to a detection event.

**Relations**:
- A camera has zero or more images
- A camera has zero or more motion events
- A motion event belongs to one camera
- A motion event has zero or more images
- A motion event has zero or more detections
- A motion event may trigger one alert
- An image belongs to one camera
- An image may be associated with one motion event
- A detection belongs to one motion event or image

**Diagram**

![Entity Relations](./uploads/Entity%20relation.png)

---

## API Consumers
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

**Client Application (Web Interface)**

The client application is a web-based interface that allows users to monitor their security cameras and review motion events. The client uses this API to:
- Retrieve the list of configured cameras via GET `/cameras`
- Fetch captured images for viewing via GET `/images`
- Query motion events and display them in a timeline view via GET `/motions`
- View object detection results (class names and confidence scores) via GET `/detections`
- Configure alert settings and view triggered alerts via GET and POST `/alerts`
- Modify camera settings such as resolution and sensitivity via PUT `/cameras`

The client provides a 5-tab GUI interface with the following sections: Liveview for real-time monitoring, Playback for historical footage review, Logs for system events and motion history, Analytics for detection statistics and reports, and Settings for camera configuration.


**Home Automation Controller Service**
The home automation controller could be an automated service that coordinates different responses across multiple smart home devices based on the data retreived from camera detection events. This service could use the API to:

- Check for recent motion events using GET `/motions?timestamp=last_checked`
- Get object detection data using GET `/detections`
- Fetch camera status and configuration via GET /`cameras/{camera_id}`
- Query triggered alerts via GET `/alerts?status=active`
- Create custom alert rules via POST `/alerts`

For example, when a person is detected at the front door camera between 6 PM and 6 AM (retrieved via GET /detections?class=person&camera=front_door), it automatically send a notification to the owner.





## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---

**Frigate NVR API**
Frigate is an open-source network video recorder (NVR) with real-time object detection capabilities. The Frigate HTTP API provides similar functionality to the EyesEdge API. repository: https://github.com/blakeblackshear/frigate
documentation: https://docs.frigate.video/api

Functionality provided by Frigate API:
- Tight integration with Home Assistant
- Designed to minimize resource use and maximize performance by only looking for objects when and where it is necessary
- Leverages multiprocessing heavily with an emphasis on realtime 
- 24/7 recording
- Object detection with TensorFlow
- WebRTC & MSE support for low-latency live view


The Frigate API can be classified as a CRUD REST API. It provides standard HTTP methods (GET, POST, DELETE) for managing resources. The API uses resource-based URLs such as `/api/events`, `/api/exports`, and `/api/recordings`. Responses are returned in JSON format. The API does not include hypermedia links in responses to guide clients to related resources.

Example client: Home Assistant is a popular home automation platform that integrates with the Frigate API. Home Assistant uses the Frigate API to display camera feeds, show detected objects, trigger automations based on detection events, and manage recordings. The integration allows users to view camera status and events within the Home Assistant dashboard.

**Note After Deadline 1 Meeting**: The Frigate API will be used as a reference for the implementation of the EyesEdge API. MQTT should be used like pub/sub for real-time communication between the edge computer and the API, while the RESTful API will be used for data management and client interactions. documentation link of the frigate API has been updated along with the project repo to reflect this change in design. updated documentation: https://docs.frigate.video/api/rest-api
---

# Use of AI
---
 <!-- If you have use AI during this deliverable, explain what tool/s you have used and how. -->

No AI tools were used to generate text content in this deliverable. All text was written by the team members. AI (ChatGPT free version) was only used for grammar checking purposes text refinement to ensure clarity and correctness of the written content.


---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Overview and API description|Akash Bappy, Taufiq Ahmed, Mesbahul Islam|3 hours| 
|Main concepts and relations|Akash Bappy, Taufiq Ahmed, Mesbahul Islam|2 hours| 
|API uses|Akash Bappy, Taufiq Ahmed, Mesbahul Islam|2 hours| 
|Related work|Akash Bappy, Taufiq Ahmed, Mesbahul Islam|2 hours| 
|Review and editing|Akash Bappy, Taufiq Ahmed, Mesbahul Islam|3 hours| 