Lets put API routes and documentation here.

Example:
## Scraper
### `POST /api/rooms/`
**Puts a new room in the database**

Fields:
```
{
   price: 1000,
   address: "308 Negra Arroyo Lane",
   availability: true,
   bedrooms: 4,
   bathrooms: 4,
   pictures_url: ["exurl.com","exurl2.com"],
   perks: ["Pool", "Air Conditioning"],
   rent_url: "zillow.com"
}
```
Response:
```
{
   roomID: "123abc"
}
```

### `PUT /api/rooms/{roomID}`
**Update a room**

Fields:
```
{
   price: 1020
}
```

## Frontend
### `GET /api/profiles/{userID}`
Response:
```
{
   email: "test@tamu.edu"
   name: "Test User"
}
```



