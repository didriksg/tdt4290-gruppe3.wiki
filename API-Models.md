# User
A user model describes a user that can use the system. It consists of:

- email: A user's email address. This will also be the username when logging in.
- name: The full name of a user. This is mostly for convenience
- password: The user's password. This is hashed before saving it to the database.
- registeredDate: A Date object describing when the user was created.  

# Case
A case model describes the content of a case. Some of these fields are optional, and not required when they are created. It consists of:

- gericaNumber (**required**): GericaID referring to a user in Gerica.
- priority (**required**): Priority assigned to a case. Will be used when sorting the cases.
- isChildrenCase (**required**): Describe if this is a children case. If false, a case is considered an adult case.
- startupDate (**required**): Expected start-up date. Only the week/month is shown in the frontend, but a date object is chosen so sorting on a date makes sense for multiple years.
- registeredDate (**required**): The date a case was registered/received.
- category (**required**): Short category describing the case. It should only be one of the accepted categories. 
- referredFrom (**required**): Whom the case was referred from.
- district (**required**): The district of where the user referred to is located.
- important (**required**): Specify whether or not a case is considered important or not. If a case is considered important, it is placed before all other cases in with the same priority. 
- state: (**required**, but it's assigned when a case is created, so no need to worry about it): Number describing the state of the case. When case is created, it is initialized to be `0`
- userResponsible: The MongoDB ObjectID of the user responsible for the case. 
- lastChanged: Date describing then a case last was updated. 