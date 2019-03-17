An attendee customer is a person who wants to attend WebConf and will eventually own a ticket.

### Resource definition

```ts
type Customer = {
  fullName: string;
  emailAddress: string;
  identificationType: "DNI" | "PSP" | "CI";
  identificationNumber: string;
}
```

### Use case

> See [the Checkout spec](https://xd.adobe.com/spec/f4fda17e-eee3-4d62-4c0e-66e1b7f07aec-82cc/screen/ccbc397e-3e9d-45ce-8669-73206c36975c/Desktop-Ticket-Data/) for a better understanding of the UI description.

When a user fills in a ticket or tickets and clicks the "Pagar" (pay) button on the ticket editor, the front-end calls `/api/customers` for each person registered with a payload like the following:

```js
// POST /api/customers
// Content-Type: application/json

{
  "data": {
     "type": "customer",
     "attributes": {
        "fullName": "Happy Webconfer",
        "emailAddress": "happy@webconf.tech",
        "identificationType": "DNI",
        "identificationNumber": "43210987"
     }
  }
}
```

The API will respond with the same object, plus an [UUID v4](https://en.wikipedia.org/wiki/Universally_unique_identifier) as identifier:

```js
// POST /api/customers
// Content-Type: application/json

{
  "data": {
     "type": "customer",
     "id": "d36eed9d-5cfb-4d0a-a95e-dc2e4e52d6df",
     "attributes": {
        "fullName": "Happy Webconfer",
        "emailAddress": "happy@webconf.tech",
        "identificationType": "DNI",
        "identificationNumber": "43210987"
     }
  }
}
```
