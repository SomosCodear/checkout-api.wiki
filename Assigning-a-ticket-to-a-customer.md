After [creating the customer](./creating-an-attendee-customer), the front-end asks the API to assign a ticket to they. The operation might look like a POST, because it's semantically a sale of a ticket, therefore the _creation of a ticket assignment_, but remember that **all tickets are pre-created in the database**. So, nothing but `UPDATE`s are happening here.

### Resource definition

A ticket is defined as:

```ts
type Ticket = {
  status: TicketStatus;
  price: number;  
  dateBooked: string;
}
```

Possible `TicketStatus` values are: `"forSale" | "booked" | "owned" | "blocked"`:

- **forSale:** the ticket can be assigned to a customer.
- **booked:** the ticket is currently assigned to a customer, pending payment.
- **owned:** the ticket is assigned to and paid by a customer.
- **blocked:** the ticket is not for sale.

#### Relationships

- A ticket always has a `TicketType`. For purchasable tickets, the `ticketTypeId` is always `attendee`.
- A ticket always has an `Event`. In this case, it'll always be `1` (listed as "Córdoba WebConf 2019").
- A ticket can have a `Customer` (which points to the ID the caller supplied as the new owner of the ticket).
- A ticket can have a `Purchase` (which points to the ID of the purchase that paid this ticket).

### Use case

A ticket is assigned by calling `/api/tickets` with the following payload:

```js
// POST /api/tickets
// Content-Type: application/json

```
{
  "data": {
    "type": "ticket",
    "attributes": {},
    "relationships": {
      "customer": {
        "data": {
          "id": "e712aeeb-a2c7-4256-9327-0233933724b8",
          "type": "customer"
        }
      }
    }
  }
}
```

Notice that the request has no attributes. This is because the only data required to assign a ticket is the ID of the related customer. Therefore, it only uses relationships.

If all goes well, the API will respond with a ticket ID and a booking timestamp:

```js
{
  "data": {
    "type": "ticket",
    "id": "ea5db6a4-0acd-49f5-a062-818f860237d5",
    "attributes": {
      "price": "500.00",
      "status": "booked",
      "dateBooked": "2019-03-17T18:45:37.720Z"
    },
    "relationships": {
      "event": {
        "data": {
          "id": 1,
          "type": "event"
        }
      },
      "ticketType": {
        "data": {
          "id": "attendee",
          "type": "ticketType"
        }
      },
      "customer": {
        "data": {
          "id": "e712aeeb-a2c7-4256-9327-0233933724b8",
          "type": "customer"
        }
      }
    }
  },
  "included": []
}
```