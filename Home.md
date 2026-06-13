## Assigned Scenario

A Day in the Life of Marcus
Morning
Marcus opens the equipment room for a small community sports center. A coach asks to borrow ten basketballs for practice, but Marcus is not sure how many are already checked out. “If I lend out more than we have, another team will be stuck,” he thinks.

Late Morning
A tennis instructor returns two rackets, but one has a cracked frame. Marcus writes it down on a sticky note, then realizes damaged equipment should not be available for checkout until it is repaired or replaced.

Lunch
During lunch, Marcus reviews the afternoon schedule. Two teams have requested the same set of training cones at overlapping times. “Reservations need times, not just item names,” he says.

Afternoon
A student comes in to return soccer balls late from yesterday’s practice. Marcus wonders whether late returns should be flagged, especially when another group was waiting for the same items.

Evening
Before closing, Marcus looks around the equipment room. Some items are checked out, some are damaged, and some were returned late. “We need a simple way to track availability, condition, reservations, and responsibility,” he thinks.

## Business requirement
Software for employees to track the status, availability, condition, and assignment of equipment at a community sports center.

## Use Cases
- Enter equipment into catalog
- Assign equipment to individuals and time slots
- Update the status/condition of an item
- Assign damages to a user's account
- Create users that can check out equipment

## Functional Requirements

### Equipment Catalog

[View list of equipment](https://github.com/jacobsmith/cs690-community-sports-center-project/issues/2)

[Add new equipment into catalog](https://github.com/jacobsmith/cs690-community-sports-center-project/issues/1)

[Archive/Unarchive piece of equipment](https://github.com/jacobsmith/cs690-community-sports-center-project/issues/3)


### Assignment

[Assign piece of equipment to user for given time](https://github.com/jacobsmith/cs690-community-sports-center-project/issues/6)

[User with outstanding balance cannot check out additional items](https://github.com/jacobsmith/cs690-community-sports-center-project/issues/5)

[Damaged equipment cannot be checked out](https://github.com/jacobsmith/cs690-community-sports-center-project/issues/4)

[Equipment can be checked back in](https://github.com/jacobsmith/cs690-community-sports-center-project/issues/13)

### Status/Condition
[Update condition to one of damaged | undamaged](https://github.com/jacobsmith/cs690-community-sports-center-project/issues/7)

[View all damaged equipment](https://github.com/jacobsmith/cs690-community-sports-center-project/issues/8)


### Assign Damages
[Place refundable amount of equipment value on user's balance until item is returned](https://github.com/jacobsmith/cs690-community-sports-center-project/issues/10)

[Track damage amount on user account](https://github.com/jacobsmith/cs690-community-sports-center-project/issues/9)


### Create Users
[Take name and phone number for each user](https://github.com/jacobsmith/cs690-community-sports-center-project/issues/11)

[Keep an itemized balance on the user's account](https://github.com/jacobsmith/cs690-community-sports-center-project/issues/12)

## Non-Functional Requirements

1. System should be self-documenting and easy for anyone to use with little to no training.

This assumes that, like many community centers, a broad array of people may be using this software, including people who may not be familiar with computers. As such, we should not include "short cuts" or jargon, but rather make sure it is approachable and easy to interact with.

2. System should be built in a way that future expansion could allow for users to self-checkout

Due to time and scope issues, we are not planning to implement a self-service checkout for users. However, we should keep that idea in mind from a software architecture standpoint to allow for the development of that in the future.

## Prioritization

Tickets are prioritized in the following large groups:

### High
- Catalog and checkout system
Without the ability to add items to a catalog and then check them out to people, none of the other functionality matters. Included in this is also requiring a name and phone number of the checking out user. This way, even if the software does not yet handle damages, etc., a human could call them and request payment for damages (or ask them to return the item if they forgot).

### Medium
- User monetization in-app
This is going under the assumption that damage is a somewhat common problem and needs to be accounted for to ensure the long-term stability of the community center. With this, we can keep track of how much a given user owes.

### Low
A few "nice-to-have" features, like archiving/unarchiving pieces of equipment and placing additional checks around who can check something out (i.e., users who have not yet paid for damages cannot check out additional equipment). These could be handled by humans with training, so are lower priority, but would make the software nicer to use and more robust.


## Constraints

1. UI will be console-based
2. Requires the latest dotnet version (currently 10)


## Prototype Drawing

This does not have all of the views, but gives an idea for the flow the application would expect to expose. These user interfaces will be simplified to work inside of a console-based application.

<img width="1418" height="486" alt="image" src="https://github.com/user-attachments/assets/f88657ec-e0ec-471a-a3a1-4329928e291e" />
