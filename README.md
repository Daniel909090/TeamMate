# TeamMate

<p align="center">
  <img src="images/teammate_welcome1.png" width="350">
</p>

---
## Overview

TeamMate is an Android sports-team management application designed to centralise communication, scheduling, attendance and team organisation within one platform.

The application is built for **coaches, players, parents and club members**, with different access levels based on each user's role.

TeamMate was developed using **Java and Android Studio**, with **Firebase Authentication** and **Firebase Firestore** providing cloud-based authentication, data storage and synchronisation.

The application is currently being used by local sports teams in **Motherwell and Hamilton, Scotland**, providing practical feedback from real users and real team-management workflows.


Each local sports team can **personalise its TeamMate workspace to reflect its own identity and operating needs.**

### Teams can customise elements such as:
- team logo and branding
- dashboard identity
- team name and profile information
- team-specific events and schedules
- membership and role structure
This allows different clubs to use the same TeamMate platform while maintaining their own recognisable team environment.



---

<p align="center">
  <img src="images/teammate_welcome2.png" width="350">
</p>

---

## Business Purpose

Platforms such as **Glass and Spond** already provide useful sports-management functionality, but **TeamMate** is designed to bring the core tools required by local sports teams into one configurable environment, combining team management, events, attendance, communication, role-based access, notifications, and team-specific customisation.


The aim is not simply to reproduce individual functions already available elsewhere, but to provide a configurable team-management environment where coaches, players, parents and club members can access the tools relevant to their role from one application.


### The platform helps teams:

- organise matches and training sessions
- monitor player availability
- communicate with players and parents
- manage team membership
- distribute announcements
- track event responses
- reduce missed communications
- maintain a central record of team activity

The aim is to reduce administrative work for coaches while making team information easier for players and parents to access.

---

## Core Workflow

```text
User Registration / Login
          |
          v
     Firebase Auth
          |
          v
      Team Access
          |
    +-----+------+
    |            |
    v            v
 Create Team   Join Team
    |          Invite Code
    +-----+------+
          |
          v
      Team Dashboard
          |
   +------+------+------+
   |      |      |      |
 Events Messages Teams Settings
   |
   v
Create Match / Training
   |
   v
Notify Team Members
   |
   v
RSVP / Attendance
   |
   v
Coach Response Overview
```

---

## Main Features

- User registration and secure login
- Team creation
- Team joining through invitation codes
- Coach, Player, Parent and Club Member roles
- Event and match creation
- Training session management
- RSVP and attendance tracking
- Event reminders
- Team messaging
- Club announcements
- Team member management
- Event location support
- User profile management
- Firebase cloud data synchronisation
- Notification support

---

## Role-Based Access

TeamMate uses role-based functionality so that different users can access the features relevant to their responsibilities.


### Coach

Coaches have administrative control over team organisation and can manage events, members and attendance.

### Player

Players can access team information, view events, respond to attendance requests and communicate with the team.

### Parent

Parents can monitor relevant team events, attendance and communications.

### Club Member

Club members can access general team information and communication features according to their assigned permissions.

---

## Event Management

One of the core TeamMate workflows is event management.

Coaches can create events such as:

- football matches
- training sessions
- meetings
- other team activities

An event can contain:

- title
- date
- meeting time
- start time
- location
- description
- attendance status

Team members can then respond to the event and coaches can monitor attendance.


---


## Cloud Architecture

TeamMate uses Firebase services as its backend platform.

```text
Android Application
        |
        v
Firebase Authentication
        |
        v
Authenticated User
        |
        v
Firebase Firestore
        |
   +----+----+---------+
   |         |         |
 Teams     Events    Users
   |         |         |
   +---------+---------+
             |
             v
       Team Dashboard
```

Firebase Firestore provides persistent cloud storage, meaning the application does not require a separate local database installation.

---

## Technology Stack

- Java
- Android Studio
- Android SDK
- XML layouts
- Firebase Authentication
- Firebase Firestore
- Firebase Cloud services
- Google Places / Maps integration
- Git
- GitHub

---

## Software Engineering

The project includes more than UI development.

The development process involved:

- requirements analysis
- user stories
- role and permission design
- wireframing
- UML class diagrams
- package diagrams
- activity diagrams
- sequence diagrams
- Firebase integration
- cloud data modelling
- application navigation
- validation
- debugging
- deployment packaging
- manual functional testing
- usability testing
- GitHub source control

---

## Deployment

TeamMate is distributed as an Android APK.


Once installed, users can:

1. Register or log in.
2. Create or join a team.
3. Manage team events.
4. Respond to attendance requests.
5. Communicate with team members.
6. Monitor team activity.

---

## Current Implementation

TeamMate has progressed beyond a development-only prototype.

The application is currently being used by **local sports teams in Motherwell and Hamilton, Scotland**, where they can customize each dashboard with their team.



---

## Screenshots

### App logo 

<p align="center">
  <img src="images/teammate_welcome1.png" width="300"> 
</p>

### App Login Screen 

<p align="center">
&#x20; <img src="images/teammate_welcome2.png" width="300">
</p>

### Match and Attendance Management

<p align="center">
&#x20; \<img src="images/teammate_welcome3.png" width="350">
</p>

### Team Dashboard

<p align="center">
  <img src="images/teammate_welcome6.png" width="350">
</p>

### Account and Settings

<p align="center">
&#x20; \<img src="images/teammate_welcome5.png" width="350">
</p>



---

## Project Status

**Active development and real-world use.**

TeamMate is currently being used by local sports teams in **Motherwell and Hamilton, Scotland**, while further improvements continue based on practical feedback and operational requirements.

---

## Development Team

TeamMate was developed by **Dev Distinct Team**.

- Daniel Virlan
- Eva Watson
- David Patrick
- Ethan Roy
  
