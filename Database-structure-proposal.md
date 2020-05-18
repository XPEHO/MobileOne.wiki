# Firebase structure documentation

https://firebase.google.com/docs/database/web/structure-data

# Collections

* Users
* Owner
* Guest
* WishLists
* Items
* Share
* LoyaltyCard

# Objects

## User
`
"users": {
 "u1": {
  "photoUrl": "http://toto.com",
  "name": "Piotr",
  "email": "piotr.fleury@gmail.com",
  "password": "********" // must be encrypted
 }
}
`

## Owner
`
"owner": {
 "u1": {
  "o1": "w1",
  "o2": "w2
 },
 "u2": { ... }
}
`

## Guest
`
"guest": {
 "u2": {
  "g1": "w1",
  "g2": "w2"
 }
 "u3": { ... }
}
`

## WishList

`
"wishlists": {
 "w1": { 
  "label": "Courses",
  "itemCounts": "4",
  "timestamp": 1459361875337
 },
 "w2": { ... },
 "w3": { ... }
}
`

## Items
`
"items": {
 "w1": {
   "i1": {
    "label": "carottes",
    "quantity": "1.0",
    "unit": "unit"
   },
   "i2": { ... },
   "i3": { ... }
  } 
}
`

## Share
`
"shared": {
 "w1": {
   "s1": "u2"
   "s2": "u3"
  }
}
`

## LoyaltyCards
`
"loyaltyCards": {
 "u1": {
  "lc1": {
   "label": "Leclerc",
   "barCode": "123456789",
   "color": "#0000FF"
  },
  "lc2": { ... }
 }
 "u2": { ... }
}
`