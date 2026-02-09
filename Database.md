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
|id|Integer|Auto increment, Primary Key|Auto-generated unique identifier|Primary Key, Auto-generated| |
|address|URLField|Must be valid URL, unique|Network address of the camera|Unique, Required| |
|resolution|CharField|Max 15 chars, choices: "1280x720", "1920x1080"|Camera resolution setting|Required, Choices limited| |
|fps|PositiveIntegerField|Must be positive|Frame rate per second|Default: 25| |
|status|CharField|Max 20 chars|Current status of camera|Default: "active"| |

### MotionEvent Model
**Description**: Records motion detection events triggered by cameras with timing and threshold information.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|Auto increment, Primary Key|Auto-generated unique identifier|Primary Key, Auto-generated| |
|camera|ForeignKey|Must reference existing Camera|Camera that detected the motion|Required|FK to Camera.id|
|timestamp|DateTimeField|Auto-generated|When motion was detected|Auto-generated on create| |
|created_at|DateTimeField|Auto-generated|Record creation timestamp|Auto-generated on create| |
|threshold|FloatField|Must be float |Sensitivity threshold used|Default: 0.25| |

### Image Model
**Description**: Stores captured images from cameras during motion events with metadata and file information.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|Auto increment, Primary Key|Auto-generated unique identifier|Primary Key, Auto-generated| |
|camera|ForeignKey|Must reference existing Camera|Camera that captured the image|Required|FK to Camera.id|
|motion_event|ForeignKey|Must reference existing MotionEvent|Associated motion detection event|Required|FK to MotionEvent.id|
|filepath|URLField|Must be valid URL|Path/URL to the image file|Required| |
|filesize|PositiveIntegerField|Must be positive or <mark>null|Size of image file in bytes|Optional, <mark>Nullable| |
|created_at|DateTimeField|Auto-generated|Image capture timestamp|Auto-generated on create| |

### Detection Model
**Description**: Stores object detection results from YOLO analysis performed on images, including detected object classes and confidence scores.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|Auto increment, Primary Key|Auto-generated unique identifier|Primary Key, Auto-generated| |
|motion_event|ForeignKey|Must reference MotionEvent or null|Associated motion event|Optional, Nullable|FK to MotionEvent.id|
|image|ForeignKey|Must reference Image or null|Image where object was detected|Optional, Nullable|FK to Image.id|
|object_class|CharField|Max 100 chars|Name of detected object class (COCO dataset)|Required| |
|confidence|FloatField|Must be float 0.0-1.0|Detection confidence score|Required| |
|created_at|DateTimeField|Auto-generated|Detection analysis timestamp|Auto-generated on create| |

### Alert Model
**Description**: Manages notifications and alerts triggered by object detections, tracking delivery status and messages.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|Integer|Auto increment, Primary Key|Auto-generated unique identifier|Primary Key, Auto-generated| |
|detection|ForeignKey|Must reference existing Detection|Detection that triggered the alert|Required|FK to Detection.id|
|message|CharField|Max 255 chars|Alert message content|Required| |
|created_at|DateTimeField|Auto-generated|Alert creation timestamp|Auto-generated on create| |
|delivered|BooleanField|True/False|Whether alert has been delivered|Default: False| |

##  <mark> Database Relationships Diagram

<iframe width="100%" height="500px" allowtransparency="true" allowfullscreen="true" scrolling="no" title="{{ $t('sharable_link.embedded_db_designer_iframe') }}" frameborder="0" src='https://erd.dbdesigner.net/designer/schema/1770644290-eyesedge?embed=true'></iframe> 

```
┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐
│     Camera      │──────▶│   MotionEvent   │──────▶│     Image       │
│                 │       │                 │       │                 │
│ • id (PK)       │       │ • id (PK)       │       │ • id (PK)       │
│ • address       │       │ • camera_id(FK) │       │ • camera_id(FK) │
│ • resolution    │       │ • timestamp     │       │ • motion_id(FK) │
│ • fps           │       │ • duration      │       │ • filepath      │
│ • sensitivity   │       │ • created_at    │       │ • filesize      │
│ • status        │       │ • threshold     │       │ • created_at    │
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
```

**Relationship Types:**
- Camera -> MotionEvent (1:N)
- Camera -> Image (1:N)  
- MotionEvent -> Image (1:N)
- <mark>MotionEvent -> Detection (1:N) [Optional]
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

## <mark>Database Implementation

### Technology Stack
- **Database**: SQLite3 (development)
- **ORM Framework**: Django ORM (Django 5.2.11)
- **Programming Language**: Python 3.x
- **Database Location**: `/api/db.sqlite3`

### Dependencies
The following packages are required (defined in `api/requirements.txt`):
```
asgiref==3.11.1
Django==5.2.11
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

3. **Create Superuser (Optional)**
   ```bash
   python manage.py createsuperuser
   ```

4. **Populate Database (if needed)**
   ```bash
   python manage.py shell
   # Use Django ORM to create sample data
   ```

### ORM Models Structure

The database is implemented using Django Models in the following apps:

- **`cameras/models.py`** - Camera model with resolution choices and configuration
- **`motions/models.py`** - MotionEvent model for motion detection tracking  
- **`images/models.py`** - Image model for captured photographs
- **`detections/models.py`** - Detection model for YOLO object recognition results
- **`alerts/models.py`** - Alert model for notification management

### Key Implementation Features

1. **Cascading Deletes**: All foreign key relationships use `CASCADE` to maintain referential integrity
2. **Auto Timestamps**: `created_at` fields automatically track record creation time
3. **Validation**: Built-in Django field validation for URLs, positive integers, and choices
4. **Related Names**: Meaningful reverse relationship names for efficient querying
5. **String Representations**: Custom `__str__` methods for readable object representation

### Database File
- Location: `api/db.sqlite3`
- Type: SQLite3 database file
- Contains: All table structures and populated data for testing

---

# <mark>Use of AI

**AI Tools Used**: GitHub Copilot

**Usage Description**: 
- AI was used to assist in generating Django model code based on the database design specifications. It provided suggestions for field types, relationships, and validation based on the requirements outlined in the documentation.
- AI also helped in writing migration commands and providing boilerplate code for model definitions, which accelerated the development process.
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