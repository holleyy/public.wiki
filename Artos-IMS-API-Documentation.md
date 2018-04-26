Welcome to the Artos Inventory Management System (IMS) API documentation.

The IMS API allows you to manage your ticket inventory in a simple, programmatic way using REST HTTP requests. The endpoints are simple, allowing you to easily make calls to retrieve information or to execute actions.

The API documentation will start with a general overview on authentication, followed by reference information about specific endpoints.

We will walk through the necessary steps needed to integrate our IMS with your festival. Including creating an event on our IMS (including adding a plan, creating price points), managing the event (locking and reserving functions).

## Contents:

- [Glossary](#glossary)
- [Authentication](#authentication)
- [Creating your festival](#creating-your-festival-on-the-ims) (Promoter specific)
  - [Creating a plan](#creation-of-the-plan)
  - [Creating an event](#event-creation)
  - [Creating a price point](#add-more-price-points)
- [Selling your festival](#selling-your-festival-on-the-ims) (Seller specific)
  - [Locking a seat](#locking-seats)
  - [Unlocking a seat](#unlocking-seats)
  - [Reserving a seat](#reserving-seats)
  - [Cancelling a reservation](#cancelling-reservations)
  - [Retrieving events](#retrieve-event-listings)
  - [Retrieving price points for an event](#retrieve-price-points-for-an-event)
  - [Retrieving sections for an event](#retrieve-section-data)

## Glossary

- Event - Your festival 
- Venue - Where your festival is being held
- (Seating) Plan - The plan for attendees at your festival
- Price Points - Tickets which deliver a similar experience to your customers, so General Admission, Fast Track, VIP, etc. For festivals, this may be used to have tiered pricing.
- Sections - In a seated venue this would refer to upper tier, lower tier - in case of a festival, it could be however many kinds of ticket you need (General Admission, VIP, VIP+).

## Overview

### Base URL

All URLs referenced below have the following base:

```html
https://api.artos.io/v1
```



### Authentication

- Access is provided to authorised clients only using OAuth. Please request access by contacting alex.holley@artos.io.
- With the *clientId* and *clientSecret* we give the client, you must have to retrieve a JWT token by calling our authentication system:

```bash
curl -XPOST 'https://artos.eu.auth0.com/oauth/token' -H 'Content-type: application/json' -d "{\"grant_type\":\"client_credentials\",\"client_id\": \"${clientId}\",\"client_secret\": \"${clientSecret}\",\"audience\": \"https://api.artos.io\"}"
```

This returns a token that then has to be included in every request to the IMS using the Authentication header. The token in only valid for 3 hours so it has to be requested on a regular basis.

### Creating your festival on the IMS

#### Creation of the plan

The following documents the end points for plan creation on the IMS. You will be able to access the IMS, add a plan, attach a section and attach pr tiers of pricing.

The important thing to note is that every event must have a plan attached. A plan contains price points (So basically any « type » of ticket that falls under the same *price* && type.) and sections (in a seated venue this would refer to upper tier, lower tier - in case of a festival, either one large section under GA).

**Method:** POST 

**Endpoint:** 

```json
/seatingPlans
```

**Description:** Creates a seating plan for a venue

**Sample Request** (JSON)

```json
{
  "name": "string",
  "pricePoints": [
    {
      "name": "string"
    }
  ],
  "sections": [
    {
      "name": "string",
      "seats": [],
      "ga": [
        {
          "ref": "string",
          "rank": 0,
          "num": 1000,
          "pricePoint": "string"
        }
      ]
    }
  ],
  "venue": "/venues/1"
}
```

**Sample Response** (JSON)

```json
{
  "href": "/seatingPlans/1",
  "name": "string",
  "pricePoints": [
    {
      "name": "string"
    }
  ],
  "sections": [
    {
      "name": "string",
      "seats": [],
      "ga": [
        {
          "ref": "string",
          "rank": 0,
          "num": 1000,
          "pricePoint": "string"
        }
      ]
    }
  ],
  "venue": "/venues/1",
  "owner": "string"
}
```

**Resource Properties & Description**

*Add the ability to add price points from an event already created*

| Name          | Data Type | Required/Optional                 | Description                                                  |
| ------------- | --------- | --------------------------------- | ------------------------------------------------------------ |
| `name`        | string    | Required                          | Name of the seating plan being created                       |
| `seats`       | N/A       | Required                          | Not needed for GA, but you'll need to create an empty array so the IMS moves on to realising this is a GA event. ie. `"seats":[]` |
| `pricePoints` | string    | Required                          | 'A grouping of tickets that offer the same experience, eg, GA *or* VIP *or* Enhanced Experience' |
| `sections`    | string    | Required                          | Sections are containers inside of events (see above)         |
| `ga`          | string    | Required (to create a GA section) | Represents the creation of general admission (unseated), see other properties (below) for the properties specific to this object |
| `venue`       | string    | Required                          | The `venue` where the event is being held (e.g. The Polo Field) |
| `owner`       | N/A       | N/A                               | The user this seating plan is attached to                    |

**Other Properties**

**Object: GA**

The following breakdown the properties for the `ga` object specified above. This is needed to create a general allocation section within your seating plan.

*Resource Properties & Description*

| Name   | Data Type | Required/Optional         | Description                                                  |
| ------ | --------- | ------------------------- | ------------------------------------------------------------ |
| `ref`  | string    | Required                  | Reference for the section created                            |
| `name` | string    | Required (within section) | The name of the section being created                        |
| `num`  | number    | Required                  | How many tickets will be inside of the general admission section |

#### Event Creation

The following documents the end points for event creation on the IMS. You will be able to access the IMS, add an event. The request will return an `id` number that you will need to reference in future calls to the API.

**Method:** POST 

**Endpoint:** 

```json
/events
```

**Description:** Creates a new event on the IMS

**Sample Request**:

```json
{
  "name": "Gorillaz",
  "lockExpire": 0,
  "maxTickets": 0
}
```

**Sample Response:**

```json
{
  "href": "string",
  "name": "string",
  "lockExpire": 0,
  "promoterHref": "string",
  "maxTickets": 0,
  "hasPlan": true
}
```

**Resource Properties & Description**

| Name         | Data Type | Required/Optional | Description                                                  |
| ------------ | --------- | ----------------- | ------------------------------------------------------------ |
| `name`       | string    | Required          | The name of the event                                        |
| `lockExpire` | integer   | Required          | Time until the lock is expired in seconds. By lock, we mean how long will the user be able to keep tickets in their basket |
| `maxTickets` | integer   | Required          | Maximum number of allocations that can be locked or reserved together |

#### Add more price points

**Method:** POST

**Endpoint:**

```json
/pricePoints
```

**Description:** Creates a new price point on the IMS

**Sample Request (JSON):**

```json
{
  "name": "string",
  "eventId": "/events/1"
}
```

**Sample Response (JSON):**

```json
{
  "href": "/pricePoints/1",
  "name": "string",
  "eventId": "/events/1"
}
```

**Resource Properties & Description**

(PO note: I could do with an explainer on what 'key' is in this instance)

| Name        | Data Type | Required/Optional | Description                                    |
| ----------- | --------- | ----------------- | ---------------------------------------------- |
| `name`      | string    | Required          | The name of the price point to be created      |
| `eventHref` | string    | Required          | The event the price point is being attached to |

### Selling your festival on the IMS

#### Locking seats

**Method:** POST

**Endpoint:**

```json
/{eventHref}/locks/general
```

**Description:** Puts selected general allocation seat(s) into a time limited lock (set in event creation) to allow event owner to keep seats reserved whilst user completes purchase. The href given in the response is the lockHref you will need to to reference the lock again,

**Sample Request (JSON):**

```json
{
  "section": "/sections/4",
  "pricePoint": "/pricePoints/1",
  "number": 0
}
```

**Sample Response (JSON):**

```json
{
  "href": "string",
  "expires": 0,
  "saleChannelHref": "string"
}
```

**Resource Properties & Description**

| Command      | Data Type | Required/Optional | Description                                                  |
| ------------ | --------- | ----------------- | ------------------------------------------------------------ |
| `section`    | string    | Required          | The` section` that your general allocation tickets are located in |
| `pricePoint` | string    | Required          | The `pricePoint` of the ticket you are selling               |
| `number`     | integer   | Required          | How many tickets are to be locked                            |

#### Unlocking seats

**Method:** DELETE

**Endpoint:**

```json
/{lockHref}
```

**Description:** Removes selected seat(s) from a /locked state/ to allow event owner to release a seat from reservation if user fails to complete purchase in stated time

**Resource Properties & Description**

| Command    | Data Type | Required/Optional | Description                                    |
| ---------- | --------- | ----------------- | ---------------------------------------------- |
| `lockHref` | string    | Required          | Reference for the locked ticket to be unlocked |

#### Reserving seats

**Method:** POST

**Endpoint:**

```json
/reservations
```

**Description:**  Takes selected seat out of lock and removes from sale upon completion of ticket purchase. A reservation is a final call to obtain seats, it cannot be cancelled as a normal bahaviour and it should only be cancelled in case of refund.

**Sample Request (JSON):**

```json
{
  "lock": "string",
  "amountPaid": 0,
  "customerEmail": "string"
}
```

**Sample Response (JSON):**

```json
{
  "reservation": {
    "id": 0,
    "saleChannelId": "string",
    "active": true,
    "created": "2018-03-26T10:10:53.101Z",
    "updated": "2018-03-26T10:10:53.101Z"
  },
  "allocations": [
    {}
  ],
  "customerData": {
    "amountPaid": 0,
    "customerEmail": "string"
  }
}
```

**Resource Properties & Description**

| Command         | Data Type | Required/Optional | Description                                                  |
| --------------- | --------- | ----------------- | ------------------------------------------------------------ |
| `lock`          | string    | Required          | The `lockHref` that was given to you when you locked the seat(s). Neccesary to 1) make sure you did lock a seat before trying to reserve, 2) find which section/pricePoint you want to reserve. |
| `amountPaid`    | number    | Optional          | The amount paid by the ticket purchaser                      |
| `customerEmail` | string    | Optional          | The email of the ticket purchaser                            |

#### Cancelling reservations

**Method:** DELETE

**Endpoint:**

```json
/{reservationHref}
```

**Description:** Takes selected seat out of reservation in case of ticket refund/cancellation specified on terms of event organiser.

**Resource Properties & Description**

| Command           | Data Type | Required/Optional | Description                                        |
| ----------------- | --------- | ----------------- | -------------------------------------------------- |
| `reservationHref` | string    | Required          | Reference for the reserved ticket to be cancelled. |

#### Retrieve event listings

**Method:** GET

**Endpoint:**

```json
/events
```

**Description:** Retrieves listing of all events available for the user. The sample response below is showing the response for a user who has a singular event available to them.

**Sample Response (JSON):**

```json
[
  {
    "href": "string",
    "name": "string",
    "lockExpire": 0,
    "promoterHref": "string",
    "maxTickets": 0,
    "hasPlan": true
  }
]
```

**Resource Properties & Description**

| Name           | Data Type | Required/Optional | Description                                                  |
| -------------- | --------- | ----------------- | ------------------------------------------------------------ |
| `name`         | string    | N/A               | The name of the event                                        |
| `lockExpire`   | integer   | N/A               | Time until the lock is expired in seconds. By lock, we mean how long will the user be able to keep tickets in their basket |
| `maxTickets`   | integer   | N/A               | Maximum number of allocations that can be locked or reserved together |
| `promoterHref` | string    | N/A               | The promoter who created the event                           |

#### Retrieve price points for an event

**Method:** GET

**Endpoint:**

```json
/{eventHref}/pricePoints
```

**Description:** Retrieves all available price points for an event. The sample response below is showing the response for a user who has a singular price point available to them.

**Sample Response (JSON):**

```json
[
  {
    "href": "/pricePoints/1",
    "name": "string",
    "eventId": "/events/1"
  }
]
```

**Resource Properties & Description**

| Name      | Data Type | Required/Optional | Description                                        |
| --------- | --------- | ----------------- | -------------------------------------------------- |
| `name`    | string    | N/A               | The name of the price point attached to the event  |
| `eventId` | string    | N/A               | The ID of the event the price point is attached to |

#### Retrieve section data

**Method:** GET

**Endpoint:**

```json
/{eventHref}/sections
```

**Description:** Gets all available sections inside of an event. The sample response below is showing the response for a user who has a singular section inside the event they are referencing.

**Sample Response (JSON):**

```json
[
  {
    "href": "/sections/1",
    "name": "string",
    "eventId": "/events/1"
  }
]
```

**Resource Properties & Description**

| Name      | Data Type | Required/Optional | Description                                            |
| --------- | --------- | ----------------- | ------------------------------------------------------ |
| `name`    | string    | N/A               | The name of the section within the specified event     |
| `eventId` | string    | N/A               | The id of the event the section is attached to         |
| `href`    | string    | N/A               | The reference of the specific section within the event |

#### Flow diagrams to integrate with the system

The diagram below illustrates that the you to choose the conditions that need to be met for payment to be accepted between locking a seat and reserving (confirming) a seat. There is a 10 min window for you to do this.

![mage 2018-03-29 at 2.19.42 p](https://cl.ly/400e0y3s1G0y/download/Image%202018-03-29%20at%202.19.42%20pm.png)