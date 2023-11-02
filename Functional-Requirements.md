***
**Table of Content**
1. [User Accounts Module](#user-accounts-module)
2. [Current Events Module](#current-events-module)
3. [Community Groups Module](#community-groups-module)
4. [Event Organization Module](#event-organization-module)
5. [Event Module](#event-module)
6. [Administration Module](#administration-module)
***

As a result of an analysis of existing solutions and personal observations of each team member, a set of functional requirements in form of modules were defined for this project.

_Functionalities marked with italics are considered optional and will be implemented only after completing all base goals_

## User Accounts Module 
This module is designed for handling the registration of new users as well as providing a login mechanism for existing users. It is an essential component for personalizing the user experience and ensuring secure access to the platform.

- **Defining User-Interested Event Categories**: Within this feature, users can specify their interests and preferences regarding different types of events. This customization allows the system to provide more relevant and tailored event recommendations.

- **Account Settings**: This includes basic user information such as name, email, and contact preferences. Users can manage their personal details and how they wish to be contacted or notified about events and updates.

- **History of Events Attended**: Users can view a log of all the events they have participated in. This not only helps them keep track of their experiences but also allows the platform to suggest future events based on past attendances.

- _**Social Media Integration for Registration/Login**: This function enables users to register or log in to the event platform using their existing social media accounts. This feature simplifies the process by allowing a one-click registration or login, leveraging the user's social network profiles._

## Current Events Module
Dynamic component of the platform that facilitates the discovery and exploration of upcoming events. It offers several filters and search criteria to help users find events that match their interests and availability.

- **Location-Based Browsing**: Users can search for events by entering a specific location or allowing the system to detect their current location. This feature helps users find local events or events in places they plan to visit.

- **Date Filters**: The module provides a calendar or date range selection tool so that users can look for events happening on specific dates, or within a particular time frame that suits their schedule.

- **Event Category Selection**: Users can filter events by categories such as music, arts, sports, conferences, workshops, etc. This categorization helps users to quickly find events that align with their interests or industry.

- **Tag-Based Navigation**: Events can be tagged with keywords, allowing users to click on or search for tags that interest them. This makes finding niche or specialized events more accessible.

## Community Groups Module 
Feature that centers around the social aspect of event organization, allowing users to engage with different community groups that share similar interests and are active in organizing events.

- **Browsing Community Groups**: This function enables users to explore various community groups. It can be filtered by interests, location, or the type of events they organize, providing a platform for connecting with like-minded individuals or groups.

- **Creating New Groups**: Users are empowered to start their own community groups. This feature is crucial for fostering new communities and niches within the platform, giving users the tools to gather people around a common interest or cause.

- **Joining Existing Groups**: The module offers an easy way for users to become part of existing community groups. By joining a group, users can keep up with the group's events, participate in discussions, and connect with other members.

- **Group Page**:

  - **Basic Information Including Contact Details for Organizers**: Each group has its page with essential information, providing transparency and ease of access to the group’s purpose and contact information for the organizers, facilitating easy communication and organization.

  - **List of Events Organized by the Group**: The group page features an organized list of upcoming and past events that the group has organized, making it simple for users to find events they are interested in and participate in future activities.

  - **Member List**: It also displays a list of current members, allowing new and existing members to identify others within the group, possibly enhancing networking opportunities and community building.

## Event Organization Module

Tailored to provide event organizers with a suite of tools to efficiently manage the lifecycle of an event, from creation to completion.

- **Creation, Editing, and Deletion of Events**:

  - **Basic Information**: Organizers can input and update the core details of an event, including its title, description, and any other necessary information that attendees need to know.
  - **Location Integration with Maps**: The module offers the ability to pinpoint the exact location of the event on a map, which helps attendees find the venue and understand the geography. This is often linked with mapping services like Google Maps for convenience.
  - **Date Setting**: Organizers can specify the date of the event to inform attendees and help them plan their schedules accordingly.
  - **Duration**: Alongside the date, the duration of the event is also specified, giving a clear idea of the start and end times.
  - **Event Tags**: Tags can be added to the event to make it easily searchable and to categorize it under various themes or topics.
  - **Publication Status**: Events can be saved as drafts for further editing before publishing, or they can be published immediately for public viewing.
- **Generating Attendee Lists**: This tool allows organizers to generate and manage a list of participants, which is essential for logistics, security, and communication purposes.

- **Setting Up Email Reminders for Upcoming Events**: The module can be configured to send out email reminders to participants, ensuring that they are informed about the event’s approach and any last-minute details or changes.

## Event Module
Designed to provide detailed information on individual events, offering a comprehensive view that assists users in deciding which events to attend.

- **Basic Information, Location, Date, etc.**: Each event listing includes all the essential details such as the event's name, description, venue, date, and time. This provides users with a quick overview of what the event is about, when and where it will take place, and any other critical information they need to know.

- **Joining an Event**: The module has a feature that allows users to express their intention to attend by joining or RSVPing to the event. This can often give them access to additional details, reminders, and updates about the event.

- **Reporting Events to Administration**: Users can report errors, inappropriate content, or other issues related to an event directly to the platform administrators. This ensures that the event listings remain accurate and appropriate for all users.

- **Sharing Events on Social Media**: There is also functionality that enables users to share events they are interested in or planning to attend on their social media accounts. This can help to increase the event's visibility and encourage friends and followers to join in, thus amplifying the event's reach and potential attendance.

## Administration Module
Module serves as the control center for platform administrators, providing them with the necessary tools to maintain the integrity and safety of the platform.

- **Blocking and Removing Users**: This functionality gives administrators the power to enforce community guidelines by blocking users who violate platform policies. It also allows for the removal of user accounts when necessary, ensuring that the user base remains healthy and conducive to a positive experience for all.

- **Blocking and Removing Groups**: Similar to user management, this feature enables the administration to block or remove community groups that do not adhere to the rules and standards set by the platform. This is vital for preventing the proliferation of harmful or inappropriate content.

- **Blocking and Removing Events**: Administrators have the ability to block or remove events listed on the platform. This can be due to various reasons such as inaccurate information, non-compliance with terms of service, or if the event is deemed inappropriate or unsafe for the public.

- **Adding and Removing Administrators**: This aspect of the module deals with the management of administrative privileges. Admins can add new administrators to help manage the platform and remove administrative access when it is no longer required or appropriate.