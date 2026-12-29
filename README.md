# SwiftShip: Logistics REST API

## Product vision
Reliable parcel delivery for small online sellers, who need proof of delivery and clear tracking of their cash.

## Unique backend features
- **OTP proof of delivery:** each booking gets a 6-digit code. The customer shares it with the receiver, and the parcel cannot be marked Delivered without it. This targets fake "delivered" updates.
- **COD settlement tracking:** Pending, Collected, Settled, so sellers know where their money is.
- **Rider assignment:** riders collection, with each assignment recorded in shipment history.

## Database design
- **User:** hashed password hidden by default; role cannot be set through registration.
- **Shipment:** sender, receiver and history are embedded because they are read together and must keep their values from booking time. `user` and `rider` are references.
- **Rider:** separate collection, since one rider handles many shipments.

## Pricing (PKR)
Standard: 200 for the first kg, 80 per extra kg. Express: 350, then 140. Calculated on the server. Revenue counts Delivered shipments only.

## Setup
1. `npm install`
2. Copy `.env.example` to `.env` and set MONGO_URI and JWT_SECRET
3. `npm run seed`
4. `npm run dev`

## Demo credentials
| Role | Email | Password |
|---|---|---|
| Admin | admin@demo.com | Admin@123 |
| Customer | customer@demo.com | Customer@123 |

## Live URL
ADD_YOUR_DEPLOYED_URL_HERE

## Testing
Import `postman_collection.json` and run the requests in order. Tokens and ids are saved automatically.

## Endpoints
Private and admin routes need `Authorization: Bearer <token>`. Errors: `{"success":false,"message":"..."}`

### Register
`POST /api/auth/register` (public)

Request:
```json
{"name":"Test User","email":"test@demo.com","password":"secret123","phone":"03001112222"}
```
Response (shortened):
```json
{"success":true,"token":"<jwt>","user":{"_id":"<id>","name":"Demo Customer","role":"customer"}}
```

### Login customer
`POST /api/auth/login` (public)

Request:
```json
{"email":"customer@demo.com","password":"Customer@123"}
```
Response (shortened):
```json
{"success":true,"token":"<jwt>","user":{"_id":"<id>","name":"Demo Customer","role":"customer"}}
```

### Login admin
`POST /api/auth/login` (public)

Request:
```json
{"email":"admin@demo.com","password":"Admin@123"}
```
Response (shortened):
```json
{"success":true,"token":"<jwt>","user":{"_id":"<id>","name":"Demo Customer","role":"customer"}}
```

### My profile
`GET /api/auth/me` (customer)

Response (shortened):
```json
{"success":true,"user":{"name":"Demo Customer","email":"customer@demo.com"}}
```

### Create shipment
`POST /api/shipments` (customer)

Request:
```json
{"sender":{"name":"Ali","phone":"03001234567","city":"Karachi","address":"House 1, Main Road"},"receiver":{"name":"Sara","phone":"03001234567","city":"Lahore","address":"House 1, Main Road"},"packageDetails":{"category":"Documents","weightKg":2.5,"deliveryType":"Express"},"paymentMethod":"COD","codAmount":1500}
```
Response (shortened):
```json
{"success":true,"shipment":{"_id":"<id>","trackingId":"TRK-482910","status":"Pending","price":630,"codStatus":"Pending","deliveryOtp":"<6 digits>"}}
```

### Track (public)
`GET /api/shipments/track/{{trackingId}}` (public)

Response (shortened):
```json
{"success":true,"shipment":{"trackingId":"TRK-482910","status":"Pending","from":"Karachi","to":"Lahore","timeline":[{"status":"Pending","timestamp":"<date>"}]}}
```

### My shipments
`GET /api/shipments/my-shipments?status=Pending` (customer)

Response (shortened):
```json
{"success":true,"count":1,"shipments":[{"_id":"<id>","trackingId":"TRK-482910","status":"Pending","price":630,"codStatus":"Pending","deliveryOtp":"<6 digits>"}]}
```

### Stats
`GET /api/admin/stats` (admin)

Response (shortened):
```json
{"success":true,"stats":{"total":1,"pending":1,"inTransit":0,"delivered":0,"revenue":0}}
```

### All shipments
`GET /api/admin/shipments?search=Karachi&page=1&limit=10` (admin)

Response (shortened):
```json
{"success":true,"page":1,"pages":1,"total":1,"shipments":[{"_id":"<id>","trackingId":"TRK-482910","status":"Pending","price":630,"codStatus":"Pending","deliveryOtp":"<6 digits>"}]}
```

### Add rider
`POST /api/admin/riders` (admin)

Request:
```json
{"name":"Bilal","phone":"03112223334","city":"Lahore"}
```
Response (shortened):
```json
{"success":true,"rider":{"_id":"<id>","name":"Bilal","active":true}}
```

### List riders
`GET /api/admin/riders` (admin)

Response (shortened):
```json
{"success":true,"riders":[{"_id":"<id>","name":"Bilal"}]}
```

### Assign rider
`PATCH /api/admin/shipments/{{shipmentId}}/assign` (admin)

Request:
```json
{"riderId":"{{riderId}}"}
```
Response (shortened):
```json
{"success":true,"shipment":{"rider":"<riderId>"}}
```

### Update status
`PATCH /api/admin/shipments/{{shipmentId}}/status` (admin)

Request:
```json
{"status":"In Transit","note":"Left Karachi hub"}
```
Response (shortened):
```json
{"success":true,"shipment":{"status":"In Transit"}}
```

### Deliver with OTP
`PATCH /api/admin/shipments/{{shipmentId}}/status` (admin)

Request:
```json
{"status":"Delivered","otp":"{{otp}}"}
```
Response (shortened):
```json
{"success":true,"shipment":{"status":"Delivered","codStatus":"Collected"}}
```

### Settle COD
`PATCH /api/admin/shipments/{{shipmentId}}/settle-cod` (admin)

Response (shortened):
```json
{"success":true,"shipment":{"codStatus":"Settled"}}
```

### Create second shipment
`POST /api/shipments` (customer)

Request:
```json
{"sender":{"name":"Ali","phone":"03001234567","city":"Karachi","address":"House 1, Main Road"},"receiver":{"name":"Sara","phone":"03001234567","city":"Lahore","address":"House 1, Main Road"},"packageDetails":{"category":"Documents","weightKg":2.5,"deliveryType":"Express"},"paymentMethod":"COD","codAmount":1500}
```
Response (shortened):
```json
{"success":true,"shipment":{"_id":"<id>","trackingId":"TRK-482910","status":"Pending","price":630,"codStatus":"Pending","deliveryOtp":"<6 digits>"}}
```

### Cancel shipment
`PATCH /api/shipments/{{shipmentId}}/cancel` (customer)

Response (shortened):
```json
{"success":true,"shipment":{"status":"Cancelled"}}
```

### Delete shipment
`DELETE /api/admin/shipments/{{shipmentId}}` (admin)

Response (shortened):
```json
{"success":true,"message":"Shipment deleted"}
```
