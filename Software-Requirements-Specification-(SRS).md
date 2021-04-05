## 1. Introduction

### 1.1 Purpose
The purpose of this document is to build an online system to support people who are interested in participating in amateur sports events. 

### 1.2 Project Scope
Our platform aims to assist people in finding and participating nearby amateur sports events easily. The system will allow users to either share an event they are organizing to gather participants or to discover nearby events to potentially participate. Our goal is, above all, to provide a comfortable user experience along with bringing people together.

### 1.3 Definitions, Acronyms and Abbreviations
_To be updated_

### 1.4 Document Overview
Rest of this document will cover, in detail, the structure of the project, it's features and different types of requirements following the IEEE SRS documentation standards. 

### 1.5 References
* Project description provided to us by our instructors on Moodle
* An [SRS template](https://github.com/bounswe/2021SpringGroup4/wiki/SRS-Template/_) you can find on our wiki

## 2. Product Overview

### 2.1 Product Perspective
This product is built by the students of the Fundamentals of Software Engineering course at Boğaziçi University per instruction of course instructors. It's a new, self-contained product. It offers an android based mobile and a web interface. On a high-level, a relational database will store the following information.

* **Users:** Includes related information and details about each user registered in the system, such as their login info, kinds of sports they are interested in and their skill level. Also a reference to any active or past events they have created or participated in.

* **Events:** Includes any information related to events that have been created, such as location, reference to the organizing user, type of sport/sports in contains, number of people who can participate, users who have applied to participate, users who have been selected to participate by the organizer.

* **Sports:** Includes information about each type of sport that is recognized by the system, such as references to equipments related to it, analysis information of previous participants of the sport such as age, analysis information of previous events of the sport such as region and season and it's popularity. 

### 2.2 Product Functions
_This section will be updated, ideally with a top level data flow diagram after the specifics have been decided upon._

### 2.3 Product Constraints
* There shall be android base mobile and web interfaces.
* The system must use [W3C Activity Stream Standard 2.0](https://www.wikidata.org/wiki/Wikidata:Main_Page) to implement subscriptions and notifications.
* The semantic tagging should be supported with [Wikidata.org](https://www.wikidata.org/wiki/Wikidata:Main_Page).

### 2.4 User Characteristics 

