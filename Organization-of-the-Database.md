The database has more than 60 tables (in 2023). Here are some explanations to help you understand more quickly how it is organized

# names, tables, fields it's a little complicated

Grottocenter is a project that was developed in 2013, in 2021 we changed the organization of the database. The implementation of APIs required the use of a clearer vocabulary for users. There are therefore differences between what is in the Database and what is really used, between the names displayed by the APIs and the names of tables or fields.
Fortunately [a page will help you understand everything](https://github.com/GrottoCenter/grottocenter-api/wiki/Vocabulary)

# t_ h_ j_ tables

Tables are prefixed with a t, an h or a j

The t_ tables contain the data. The h_ tables contain the history of changes on the t_ tables.
The h_ tables are identical to the t_ tables because it is on these tables that the creations / modifications take place. Any modification on the h_ table is then copied to the t_ table by a trigger. [A page explains how it works in detail](https://github.com/GrottoCenter/grottocenter-api/wiki/Automated-data-versioning)

![image](https://user-images.githubusercontent.com/1165144/218799268-398ec541-4e60-4b03-8ea0-8875cce98198.png)

The j_ tables are junction tables

![image](https://user-images.githubusercontent.com/1165144/218800215-890b0a63-41e5-40ad-bb09-f685cb94a237.png)

The name is pretty clear normally

# Fields present in the tables corresponding to elements modified by contributors

Some fields are present in many tables

![image](https://user-images.githubusercontent.com/1165144/218801226-8397c7f3-0b51-4cf4-8785-b3da9be2edbe.png)

id_author corresponds to the person who created the element and date_inscription to the date of this creation
id_reviewer and date_reviewed correspond to information related to the last modification. All intermediate interventions are accessible in the corresponding h_ table

In Grottocenter nothing is deleted, we pass the is_deleted field to 1
Often when an element is deleted it is because it corresponds to a duplicate. We will register the id of the object which is kept in redirect_to

# FAQ

Here are some answers before you ask the question...

## Why are there coordinates in t_cave and t_entrance?

![image](https://user-images.githubusercontent.com/1165144/219884392-19f641f9-48d9-4754-847d-bb7b2d4c01ac.png)

Entrances are points on the map, we can locate them. It's normal that they have coordinates. The cave is the underground part, it cannot have a location, but we need to indicate them on the map when they are connected to several entrances (a network). The coordinates of the caves are therefore the average of the coordinates of the entrances associated with it. The coordinates of the cave and the entrance are identical if the cave is connected to a single entrance.

And why are you storing latitude and longitude rather than a point?
It's something to do, we hope to be able to change this documentation quickly

