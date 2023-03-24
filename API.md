# Scraper
## Rooms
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

# Frontend
## Profiles
### `GET /api/profiles/{userID}`
Response:
```
{
   name: "Test User",
   email: "testuser@tamu.edu",
   favorites: ["roomID", "roomID"]
}
```



