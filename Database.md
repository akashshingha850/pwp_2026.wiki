# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

## EyesEdge Database Models

### Camera Model
**Description**: Stores configuration and settings for physical security cameras in the monitoring system.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|INT|Auto increment, Primary Key|Auto-generated unique identifier|Primary Key, Auto-generated| |
|address|VARCHAR(255)|Must be valid URL, unique|Network address of the camera|Unique, Required| |
|resolution|VARCHAR(15)|Values: "1280x720", "1920x1080", "3840x2160"|Camera resolution setting|Required, Choices limited| |
|fps|INT|Must be positive|Frame rate per second|Default: 25| |
|status|VARCHAR(20)|Max 20 chars|Current status of camera|Default: "active"| |

### MotionEvent Model
**Description**: Records motion detection events triggered by cameras with timing and threshold information.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|INT|Auto increment, Primary Key|Auto-generated unique identifier|Primary Key, Auto-generated| |
|camera_id|INT|Must reference existing Camera|Camera that detected the motion|Required, Foreign Key|FK to Camera.id|
|timestamp|DATETIME|Auto-generated|When motion was detected|Auto-generated on create| |
|created_at|DATETIME|Auto-generated|Record creation timestamp|Auto-generated on create| |
|threshold|FLOAT|Numeric value|Sensitivity threshold used|Default: 0.25| |
<!-- |duration|FLOAT|Must be positive|Duration of motion event in seconds|Required| | -->

### Image Model
**Description**: Stores captured images from cameras during motion events with metadata and file information.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|INT|Auto increment, Primary Key|Auto-generated unique identifier|Primary Key, Auto-generated| |
|motion_event_id|INT|Must reference existing MotionEvent|Associated motion detection event|Required, Foreign Key|FK to MotionEvent.id|
|filepath|VARCHAR(255)|Valid file path or URL|Path/URL to the image file|Required| |
|filesize|INT|Must be positive or null|Size of image file in bytes|Optional, Nullable| |
|created_at|DATETIME|Auto-generated|Image capture timestamp|Auto-generated on create| |
<!-- |camera_id|INT|Must reference existing Camera|Camera that captured the image|Required, Foreign Key|FK to Camera.id| -->

### Detection Model
**Description**: Stores object detection results from YOLO analysis performed on images, including detected object classes and confidence scores.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|INT|Auto increment, Primary Key|Auto-generated unique identifier|Primary Key, Auto-generated| |
|image_id|INT|Must reference Image or null|Image where object was detected|Optional, Nullable, Foreign Key|FK to Image.id|
|object_class|VARCHAR(100)|Max 100 chars|Name of detected object class (COCO dataset)|Required| |
|confidence|FLOAT|Range 0.0-1.0|Detection confidence score|Required| |
|created_at|DATETIME|Auto-generated|Detection analysis timestamp|Auto-generated on create| |
<!-- |motion_event_id|INT|Must reference MotionEvent or null|Associated motion event|Optional, Nullable, Foreign Key|FK to MotionEvent.id| -->

### Alert Model
**Description**: Manages notifications and alerts triggered by object detections, tracking delivery status and messages.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|INT|Auto increment, Primary Key|Auto-generated unique identifier|Primary Key, Auto-generated| |
|detection_id|INT|Must reference existing Detection|Detection that triggered the alert|Required, Foreign Key|FK to Detection.id|
|message|VARCHAR(255)|Max 255 chars|Alert message content|Required| |
|created_at|DATETIME|Auto-generated|Alert creation timestamp|Auto-generated on create| |
|delivered|BOOLEAN|True/False|Whether alert has been delivered|Default: False| |

##  Database Relationships Diagram
<!-- https://dbdesigner.page.link/vY7VkvyUHoMXMyJd9  -->

![Database Diagram](uploads/database_diagram.png)
<!-- 
```
┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐
│     Camera      │──────▶│   MotionEvent   │──────▶│     Image       │
│                 │       │                 │       │                 │
│ • id (PK)       │       │ • id (PK)       │       │ • id (PK)       │
│ • address       │       │ • camera_id(FK) │       │ • camera_id(FK) │
│ • resolution    │       │ • timestamp     │       │ • motion_id(FK) │
│ • fps           │       │ • duration      │       │ • filepath      │
│ • status	      │       │ • created_at    │       │ • filesize      │
│ •               │       │ • threshold     │       │ • created_at    │
└─────────────────┘       └─────────────────┘       └─────────────────┘
         │                          │                          │
         │                          │                          │
         └──────────────────────────┼──────────────────────────┘
                                    │
                                    ▼
                           ┌─────────────────┐       ┌─────────────────┐
                           │   Detection     │──────▶│     Alert       │
                           │                 │       │                 │
                           │ • id (PK)       │       │ • id (PK)       │
                           │ • motion_id(FK) │       │ • detection(FK) │
                           │ • image_id (FK) │       │ • message       │
                           │ • object_class  │       │ • created_at    │
                           │ • confidence    │       │ • delivered     │
                           │ • created_at    │       │                 │
                           └─────────────────┘       └─────────────────┘
``` -->

**Relationship Types:**
- Camera -> MotionEvent (1:N)
- Camera -> Image (1:N)  
- MotionEvent -> Image (1:N)
- MotionEvent -> Detection (1:N) [Optional]
- Image -> Detection (1:N) [Optional]
- Detection -> Alert (1:N)

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

## Database Implementation

### Technology Stack
- **Database**: SQLite3 (development)
- **ORM Framework**: Django ORM (Django 6.0.2)
- **Programming Language**: Python 3.x
- **Database Location**: `/api/db.sqlite3`

### Dependencies
The following packages are required (defined in `api/requirements.txt`):
```
asgiref==3.11.1
Django==6.0.2
djangorestframework==3.16.1
sqlparse==0.5.5
typing_extensions==4.15.0
```

### Database Setup Instructions

1. **Install Dependencies**
   ```bash
   cd api/
   pip install -r requirements.txt
   ```

2. **Database Migration**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

### ORM Models Structure

The database is implemented using Django Models in the following apps:

- **`cameras/models.py`** - Camera model with resolution choices and configuration
- **`motions/models.py`** - MotionEvent model for motion detection tracking  
- **`images/models.py`** - Image model for captured photographs
- **`detections/models.py`** - Detection model for YOLO object recognition results
- **`alerts/models.py`** - Alert model for notification management

### Key Implementation Features

1. **Cascading Deletes**: All foreign key relationships use `CASCADE`
2. **Auto Timestamps**: `created_at` fields automatically track record creation time
3. **Validation**: Built-in Django field validation for URLs, positive integers, max and min values and choices
4. **Related Names**: Meaningful reverse relationship names for efficient querying
5. **String Representations**: Custom `__str__` methods for readable object representation

---

# Use of AI

**AI Tools Used**: GitHub Copilot (free)

**Usage Description**: 
- AI helped in creating the final script for `0002_seed_example_data.py` to create dummy data for the database
- AI suggestions were reviewed and modified as needed to ensure they fit the specific requirements of the project and adhered to Django best practices.

The AI assistance helped accelerate development while maintaining code quality and following Django conventions. All generated code was reviewed and tested to ensure proper functionality and security.

---

# Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Database design and modeling|Akash Bappy, Taufiq Ahmed, Mesbahul Islam|~4 hours|
|Django model implementation|Akash Bappy, Taufiq Ahmed, Mesbahul Islam|~6 hours| 
|Database migration and setup|Akash Bappy, Mesbahul Islam|~2 hours|
|Documentation and diagrams|Akash Bappy, Taufiq Ahmed|~3 hours|
|Testing and validation|Taufiq Ahmed, Mesbahul Islam|~2 hours| 