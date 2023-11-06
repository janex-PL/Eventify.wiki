![S](https://github.com/janex-PL/Eventify/assets/26610746/5a366036-d908-404e-811e-5af79f3993a3)
***

The event organization platform's database is designed to handle various functionalities related to user management, event discovery, community interaction, event organization, and administrative control. Here is an overview of the tables and their relationships.

### Users (users)
This table stores information about the users of the platform, including their name, email, and password hash. The email field is unique, ensuring that no two users can register with the same email address.

### Event Categories (event_categories)
This table maintains a list of event categories, allowing users and events to be associated with specific interests. Each category has a name and a description.

### User Interests (user_interests)
User interests create a link between users and the event categories they are interested in. This is a many-to-many relationship as users can be interested in multiple categories and categories can have many users.

### Events (events)
The events table contains details about the events themselves, such as the title, description, location, timings, and the organizing community group. An event belongs to a specific category and has a status indicating if it's a draft or published.

### Event Tags (event_tags)
Each event can have multiple tags associated with it, which are stored in the event_tags table. Tags help in searching and categorizing events more effectively.

### Event Attendance (event_attendance)
To track which users are attending or interested in an event, the event_attendance table is used. This maintains a unique relationship between a user and an event.

### Community Groups (community_groups)
Community groups are entities that can organize events. Each group has a name, description, and contact information.

### Community Group Members (community_group_members)
This table links users to community groups and defines their role within the group, such as member or admin.

### Administrators (administrators)
The administrators table holds information about users who have administrative privileges on the platform.

### Event Reminders (event_reminders)
This is a utility table for managing reminders that are sent out to users about upcoming events they are interested in. It includes the reminder time and a flag to indicate if the reminder has been sent.

### Reports (reports)
The reports table allows users to report inappropriate or erroneous content. It is polymorphic and can reference different types of reportable entities like events, users, or groups.
