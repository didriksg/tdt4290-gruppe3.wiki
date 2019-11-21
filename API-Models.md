# User
A user model describes a user that can use the system. It consists of:

- email (**required**): A user's email address. This will also be the username when logging in.
- name (**required**): The full name of a user. This is mostly for convenience
- password (**required**): The user's password. This is hashed before saving it to the database.
- registeredDate: A Date object describing when the user was created. Will be assigned automatically.

# Case
A case model describes the content of a case. Some of these fields are optional, and not required when they are created. It consists of:

- ID (**required**): ID referring to a case.
- priority (**required**): Priority assigned to a case. Will be used when sorting the cases.
- isChildrenCase (**required**): Describe if this is a children type case. If false, a case is considered an adult case.
- startupDate (**required**): Expected start-up date. Only the week/month is shown in the frontend, but a date object is chosen so sorting on a date makes sense for multiple years.
- registeredDate (**required**): The date a case was registered/received.
- category (**required**): Short category describing the case. It should only be one of the accepted categories. 
- referredFrom (**required**): Whom the case was referred from.
- district (**required**): The district of where the user referred to is located.
- important (**required**): Specify whether or not a case is considered important or not. Check the documentation of the field further down on the page.
- state: (**required**, but it's assigned when a case is created, so no need to worry about it): Number describing the state of the case. When a case is created, it is initialized to be `0` see the **Case states** for more info about different states.
- createdBy: The MongoDB ObjectID of the user that created the case.
- userResponsible: The MongoDB ObjectID of the user responsible for the case. 
- lastChanged: Date describing then a case last was updated. 


### Case state
The `state` is meant to describe if a case is considered to be **Available**, **Active** or ~~**Finished**~~. The `state` field is described as an int mapping to the described states.

#### 0: Available
A case is available to be chosen. This is the default state for a new case, and every new case will be considered available until a user sets themselves as active in this case.

#### 1: Active
Once a user assigns themselves to a case, the case is considered as **active**. Only one user can be assigned to a case at the same time, and no other users should be able to assign themselves to an active case. A user can remove themselves as assigned on a case. The case will then be considered as **available** again. A user is also able to set the case as **Finished**

#### 2: Finished (**DEPRECATED**)
~~A case is considered finished when a user has completed the case. A case can only go to this state from the **active** state, as finishing an unstarted case doesn't make sense.~~

### State diagram for cases (**NO LONGER RELEVANT**)
![state diagram for cases](https://i.imgur.com/vKstkBC.png)

## Important
A case that marked as important will be sorted first in the queue for the cases in the same priority.

## Referred from
This field cannot be in clear text and need to be referred to as codes that the users of the system know, and will not be documented here.