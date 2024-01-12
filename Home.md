# GMC API Documentation

URL
: api.bookingmc.com

BASE PATH
: /

## Description
This project consists of a REST API for the administration of reservations for vacation villas and apartments of the Miguel Cifre SA group. The documentation specifies how to interact with the API located in the domain `api.bookingmc.com`. The API only listens for HTTPS requests on port 443. Each endpoint details the attributes necessary to make the request to the API. 

## Example usage

Run the following command on a terminal:
```
curl https://api.bookingmc.com
```

The response should be:
```json
{
  "response": "The GMC App is healthy!"
}
```

## Table of Contents
1. [Auth endpoints](#auth-endpoints)
- [/login](#login)
- [/apikey](#apikey)
2. [Villa endpoints](#villa-endpoints)
- [/villa](#villa)
- [/villa/id](#villaid)
- [/villa/thumbnails](#villathumbnails)
- [/villa/images/id](#villaimagesid)
- [/villa/document/id](#villadocumentid)
- [/villa/type](#villatype)
- [/villa/type/id](#villatypeid)
- [/villa/contract](#villacontract)
- [/villa/contract/id](#villacontractid)
- [/villa/location](#villalocation)
- [/villa/location/id](#villalocationid)
- [/villa/region](#villaregion)
- [/villa/region/id](#villaregionid)
- [/villa/service](#villaservice)
- [/villa/service/id](#villaserviceid)
- [/villa/maintenance](#villamaintenance)
- [/villa/maintenance/id](#villamaintenanceid)
- [/villa/feature](#villafeature)
- [/villa/feature/id](#villafeatureid)
- [/villa/ical/id](#villaicalid)
3. [Reservation endpoints](#reservation-endpoints)
- [/reservation](#reservation)
- [/reservation/id](#reservationid)
- [/reservation/status](#reservationstatus)
- [/reservation/status/id](#reservationstatusid)
- [/reservation/price](#reservationprice)
4. [Guest endpoints](#guest-endpoints)
- [/guest](#guest)
- [/guest/id](#guestid)
5. [Salerule endpoints](#salerule-endpoints)
- [/salerule](#salerule)
- [/salerule/id](#saleruleid)
- [/salerule/season](#saleruleseason)
- [/salerule/season/id](#saleruleseasonid)
6. [Relation endpoints](#relation-endpoints)
- [/salerule-from-villa](#salerule-from-villa)
- [/villa-from-salerule](#villa-from-salerule)
- [/villa-service-from-reservation](#villa-service-from-reservation)
- [/villa-proxy-from-maintenance](#villa-proxy-from-maintenance)
- [/maintenance-from-villa](#maintenance-from-villa)
- [/villa-proxy-from-villa-feature](#villa-proxy-from-villa-feature)
- [/villa-feature-from-villa](#villa-feature-from-villa)
- [/villa-service-to-reservation-binder](#villa-service-to-reservation-binder)

## Description of the objects
### Villa object
A villa represents a house or apartment to be reserved in the system.

### Villa Thumbnail object
A thumbnail is a single image that represents a villa.

### Villa Image object
A Villa Image is an image of a specific part of the villa.

### Villa Document object
A villa document is an explanatory manual on some specific aspect of the villa.

### Villa Type object
Villa types are used to classify villas into different groups depending on whether they are apartments or villas.

### Villa Contract object
Villa contracts are the types of contracts that exist for villas, whether for guarantee, occupation, etc.

### Villa Location object
The town location represents the city or town to which the town belongs.

### Villa Region object
The region of the town represents the autonomous community or island in which a villa is located, a region also contains the reference to the country where it is located.

### Villa Service object
A villa service is a service that can be offered for a stay in the villa, it has an extra cost when booking.

### Villa Maintenance object
Villa maintenance is the maintenance services that a villa can have in terms of cleaning, gardening, etc.

### Villa Feature object
A feature of a villa is a special characteristic that the villa has, these can be a pool, ping-pong tables, etc.

### Villa iCal object
An ical is an .ics file that can be imported into calendars which contains the current reservations scheduled for a specific villa. The objective of these files is to show the availability of a villa to make new reservations. It is important to note that this information is static and is not updated with future reservations. To obtain future reservations, an ical must be generated again.

### Reservation object
A reservation represents a period of time in which a villa will not be available either because it has guests staying, because it is undergoing maintenance or because the owner is there.

### Reservation Status object
The status of a reservation represents whether the reservation is confirmed, requested or canceled among other possible states.

### Reservation Price object
The price of a reservation represents the price that a reservation for a villa would have on the specified days without including the extra services that may be requested.

### Guest object
A guest represents a person who is going to stay in a villa during a reservation, they may be the main guest (the one who made the reservation) or they may be a companion.

### Salerule object
A salerule represents a set of rules which a new reservation has to comply with for a specific villa in order to be made. The Salerules are made up of seasons that are rules with periods of effectiveness

### Salerule Season object
A season salerule is a rule that has a specific start and end day that indicates what characteristics a reservation must meet to be able to be made for the villa indicated in the season itself.


## Auth endpoints
### /login
##### Description:
This endpoint is used to generate an access token that expires after 48 hours. Its objective is to provide access to users.

##### Method:
> POST

##### Headers:
*none*

##### URL Params:
*none*

##### Request body:
```json
{
  "username": "example_username",
  "password": "example_password"
}
```

---

##### Response code: 
201

##### Response body:
```json
{
  "response": "success",
  "token": "example_token"
}
```
___

### /apikey
##### Description:
This endpoint is used to generate an access token that does not expire. It is intended to be used by other programs or APIs.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
{
  "response": "Api keys never expire, secure it properly",
  "token": "example_api_key"
}
```
___

## Villa endpoints
### /villa
##### Description:
This endpoint returns a vector of all villas available for reservations.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
| Key | Value |
|-----|-------|
|country *(optional)*|country_name *(string)*| 
|region *(optional)*|region_id *(integer)*| 
|location *(optional)*|location_id *(integer)*| 
|bathrooms *(optional)*|number_of_bathrooms *(integer)*| 
|sleeps *(optional)*|number_of_sleeps *(integer)*|


##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
[
  {
    "id": 0,
    "name": "Example villa",
    "short_description": "Example villa description...",
    "sleeps": 5,
    "rooms": 4,
    "bathrooms": 3,
    "toilets": 0,
    "location": "Example location name",
    "villa_contract_type": "occupation"
  }
]
```
___

### /villa/`id`
##### Description:
This endpoint returns an individual villa with its complete information.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
{
  "id": 622,
  "name": "Example Villa",
  "slug": "example-villa",
  "description": "Full description example.",
  "description_en": "Full description example in english",
  "description_es": "Descripción completa en español",
  "description_de": "Komplette Beispielbeschreibung auf Deutsch",
  "start_contract_date": "0001-01-01",
  "end_contract_date": "0001-01-01",
  "sleeps": 5,
  "rooms": 4,
  "bathrooms": 3,
  "toilets": 0,
  "etv_license": "Example license",
  "latitude": "0.0",
  "longitude": "0.0",
  "map_location_validate": true,
  "directions": "Explanatory text on how to get to the villa",
  "fusebox_location": "Explanatory text of where the fuse box is",
  "key_collection": "",
  "keybox_code": "0000",
  "keybox_comment": "Comments on the safe that keeps the villa's keys",
  "gate_code": "0000",
  "gate_comment": "Comments on the gate code",
  "safebox_code": "0000",
  "safebox_comment": "Comments on the safebox",
  "wifi_code": "0000",
  "wifi_comment": "Wi-Fi comments",
  "alarm_code": "0000",
  "alarm_comment": "Comments on the villa alarm",
  "location_id": 104,
  "management_resort_id": 2,
  "villa_contract_type": "occupation",
  "villa_type_id": 2,
  "cycling_friendly": false,
  "ecotax_included": false,
  "touristic_registration_number": "Example of touristic registration number",
  "locality": "Example locality",
  "postal_code": "00000",
  "resort": "Villa",
  "kind_of_way": "Street",
  "way": "Example way",
  "number": "0",
  "block": "0",
  "door": "0",
  "floor": 0,
  "minimum_occupation": 0,
  "occupation_without_supplement": 0,
  "double_beds": 0,
  "individual_beds": 0,
  "individual_sofa_bed": 0,
  "double_sofa_bed": 0,
  "king_size_bed": 0,
  "queen_size_bed": 0,
  "minimum_age_youngsters": 0,
  "bathroom_with_bathtub": 0,
  "bathroom_with_shower": 0,
  "berths": 0,
  "area_housing": 0,
  "area_plot": 0,
  "managed_by_type": "example",
  "type_of_residence": "example",
  "register_reference": "example"
}
```
___

### /villa/thumbnails
##### Description:
This endpoint returns a vector with a url to the thumbnail linked to the id of each villa.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
[
  {
    "villa_id": 0,
    "thumbnail_url": "https://example-url.com/thumbnails/example-thumbnail.jpg"
  }
]
```
___

### /villa/images/`id`
##### Description:
This endpoint returns a vector of links of the images of a villa.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
[
  "https://example-url.com/villa-example/example-image-001.jpg"
]
```
___

### /villa/document/`id`
##### Description:
This endpoint returns a vector of links of the manuals of a villa.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
[
  "https://example-url.com/villa-example/example-document-001.pdf"
]
```
___

### /villa/type
##### Description:
This endpoint returns the existing types of villas.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
[
  {
    "id": 2,
    "name": "Apartment",
    "code": "",
    "description": ""
  },
  {
    "id": 1,
    "name": "Villa",
    "code": "",
    "description": ""
  }
]
```
___

### /villa/type/`id`
##### Description:
This endpoint returns each type of villa individually.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
{
  "id": 1,
  "name": "Villa",
  "code": "",
  "description": ""
}
```
___

### /villa/contract
##### Description:
This endpoint returns all existing villa contract types in an array.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
[
  {
    "id": 1,
    "name": "occupation",
    "code": "O",
    "color": "#f7deff"
  },
  {
    "id": 2,
    "name": "guarantee",
    "code": "G",
    "color": "#ffffff"
  },
  {
    "id": 9,
    "name": "comisionista",
    "code": "C",
    "color": "#e0fff3"
  }
]
```
___

### /villa/contract/`id`
##### Description:
This endpoint individually returns each type of villa contract that exists.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
{
  "id": 1,
  "name": "occupation",
  "code": "O",
  "color": "#f7deff"
}
```
___

### /villa/location
##### Description:
This endpoint returns an array of possible locations for the villas.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
[
  {
    "id": 0,
    "name": "Example location",
    "slug": "example-location",
    "description": "Example description",
    "latitude": "0.0",
    "longitude": "0.0",
    "region_id": 0
  }
]
```
___

### /villa/location/`id`
##### Description:
This endpoint individually returns a location.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
{
  "id": 0,
  "name": "Example location",
  "slug": "example-location",
  "description": "Example description",
  "latitude": "0.0",
  "longitude": "0.0",
  "region_id": 0
}
```
___

### /villa/region
##### Description:
This endpoint returns the existing regions.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
[
  {
    "id": 0,
    "name": "Example region",
    "country": "Example country"
  }
]
```
___

### /villa/region/`id`
##### Description:
This endpoint individually returns a region.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
{
  "id": 0,
  "name": "Example region",
  "country": "Example country"
}
```
___

### /villa/service
##### Description:
This endpoint returns an array of the possible services that can be provided in a villa.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
[
  {
    "id": 0,
    "name": "Example service",
    "description": "Exmple description",
    "active": true,
    "price": 100,
    "type_of_service": "weekly"
  },
]
```
___

### /villa/service/`id`
##### Description:
This endpoint returns each villa service individually.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
[
  {
    "id": 0,
    "name": "Example service",
    "description": "Exmple description",
    "active": true,
    "price": 10,
    "type_of_service": "daily"
  },
]
```
___

### /villa/maintenance
##### Description:
This endpoint returns in the form of an array the possible maintenance services that a villa may have.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
[
  {
    "id": 0,
    "name": "Example maintenance service",
    "code": "E",
    "description": "Example description"
  }
]
```
___
### /villa/maintenance/`id`
##### Description:
This endpoint returns each maintenance service individually.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
{
  "id": 0,
  "name": "Example maintenance service",
  "code": "E",
  "description": "Example description"
}
```
___
### /villa/feature
##### Description:
This endpoint returns in the form of an array all the possible special features that a villa may have.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
[
  {
    "id": 0,
    "name": "Example feature",
    "description": "Example description"
  }
]
```
___
### /villa/feature/`id`
##### Description:
This endpoint individually returns each type of special feature of a villa.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
{
  "id": 0,
  "name": "Example feature",
  "description": "Example description"
}
```
___
### /villa/ical/`id`
##### Description:
This endpoint returns an `.ics` file for calendars with the current reservations for the villa indicated as `id` in the url. The reservations reflected in the file are those confirmed as of the endpoint's query date and range from that date up to two years in advance.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
*none*

> It returns a `.ics` file
___

## Reservation endpoints
### /reservation
##### Description:
This endpoint is responsible for listing reservations based on specified parameters and is also used to create a new reservation in a villa. This endpoint supports two HTTP methods at the same time, GET for the reservation list and POST for the creation

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
| Key | Value |
|-----|-------|
|villa *(optional)*|villa_id *(integer)*|
|agency *(optional)*|agency_id *(integer)*|
|start *(optional)*|start_date_filter *(YYYY-MM-DD)*|
|end *(optional)*|end_date_filter *(YYYY-MM-DD)*|

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
[
  {
    "id": 0,
    "start_date": "0000-00-00",
    "end_date": "0000-00-00",
    "agency": "Example agency name",
    "agency_id": 0,
    "guest_surname": "Example guest surname",
    "guests_adults": 1,
    "guests_children": 0,
    "villa_id": 0,
    "villa_name": "Example villa name",
    "bg_color": "#ff5ef3",
    "localizator": "XXXXXX",
    "booking_date": "0000-00-00",
    "portal_from": "www.example.com",
    "owner_notified": false,
    "contract_id": "",
    "internal_comments": "",
    "status_id": 0
  }
]
```

##### Method:
> POST

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
| Key | Value |
|-----|-------|
|check-salerules *(optional)*|0 for false or 1 for true *(integer)*|

##### Request body:
```json
{
  "start_date": "0000-00-00",
  "end_date": "0000-00-00",
  "arrival_time": "00:00",
  "departure_time": "00:00",
  "in_resort_arrival": false,
  "in_resort_departure": false,
  "guests_adults": 1,
  "guests_children": 0,
  "guest_type": "CUSTOMER",
  "guest_name": "Example guest name",
  "guest_surname": "Example guest surname",
  "guest_second_surname": "Example guest second surname",
  "guest_date_birth": "1970-01-01",
  "guest_date_idcard": "1970-01-01",
  "guest_country": "Example country name",
  "guest_idcard": "00000000A",
  "guest_emailaddress": "example@example.com",
  "guest_telephone": "+00 000 000 000",
  "guest_mobile": "+00 000 000 000",
  "guest_address": "Example address",
  "guest_city": "Example city name",
  "guest_postcode": "00000",
  "extra_fees_price": 0.0,
  "arrival_flight_date": "0000-00-00",
  "arrival_flight_time": "00:00",
  "arrival_flight_number": "000",
  "arrival_flight_origin_airport": "Example airport",
  "departure_flight_date": "0000-00-00",
  "departure_flight_time": "00:00",
  "departure_flight_number": "000",
  "departure_flight_origin_airport": "Example airport",
  "flight_remarks": "Example flight remarks",
  "remarks": "Example remarks",
  "internal_comments": "Example internal comments",
  "portal_from": "www.example.com",
  "status_id": 0,
  "villa_id": 0,
  "subscribe_newsletter": false
}
```
---

##### Response code: 
201

##### Response body:
```json
{
  "id": 0,
  "start_date": "0000-00-00",
  "end_date": "0000-00-00",
  "arrival_time": "00:00",
  "departure_time": "00:00",
  "in_resort_arrival": false,
  "in_resort_departure": false,
  "guests_adults": 1,
  "guests_children": 0,
  "localizator": "XXXXXX",
  "agency_reference": "Example reference",
  "contract_id": "",
  "booking_date": "0000-00-00",
  "expiration_date": "0000-00-00",
  "guest_type": "CUSTOMER",
  "guest_name": "Example guest name",
  "guest_surname": "Example guest surname",
  "guest_second_surname": "Example guest second surname",
  "guest_date_birth": "1970-01-01",
  "guest_date_idcard": "1970-01-01",
  "guest_country": "Example country name",
  "guest_idcard": "00000000A",
  "guest_emailaddress": "example@example.com",
  "guest_telephone": "+00 000 000 000",
  "guest_mobile": "+00 000 000 000",
  "guest_address": "Example address",
  "guest_city": "Example city name",
  "guest_postcode": "00000",
  "agency_commission": 0.0,
  "reservation_price": 0.0,
  "discount_price": 0.0,
  "services_price": 0.0,
  "extra_fees_price": 0.0,
  "ecotax_amount": 0.0,
  "total_price": 0.0,
  "currency_change": 1.0,
  "deposit_percentage": 100.0,
  "deposit_amount": 0.0,
  "remaining_amount": 0.0,
  "arrival_flight_date": "0000-00-00",
  "arrival_flight_time": "00:00",
  "arrival_flight_number": "000",
  "arrival_flight_origin_airport": "Example airport",
  "departure_flight_date": "0000-00-00",
  "departure_flight_time": "00:00",
  "departure_flight_number": "000",
  "departure_flight_origin_airport": "Example airport",
  "flight_remarks": "Example flight remarks",
  "remarks": "Example remarks",
  "internal_comments": "Example internal comments",
  "contract_received_date": "0000-00-00",
  "owner_notified": false,
  "portal_from": "www.example.com",
  "agency_id": 0,
  "booking_payment_method_id": 0,
  "payment_status_id": 0,
  "status_id": 0,
  "villa_id": 0,
  "promocode_id": 0,
  "subscribe_newsletter": false
}
```
___

### /reservation/`id`
##### Description:
This endpoint is responsible for displaying all the information about a specific reservation using the http get method or for updating the information of a specific reservation using the http put method. The id of the reservation on which the operations will be performed is specified in the url itself.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
{
  "id": 0,
  "start_date": "0000-00-00",
  "end_date": "0000-00-00",
  "arrival_time": "00:00",
  "departure_time": "00:00",
  "in_resort_arrival": false,
  "in_resort_departure": false,
  "guests_adults": 1,
  "guests_children": 0,
  "localizator": "XXXXXX",
  "agency_reference": "Example reference",
  "contract_id": "",
  "booking_date": "0000-00-00",
  "expiration_date": "0000-00-00",
  "guest_type": "CUSTOMER",
  "guest_name": "Example guest name",
  "guest_surname": "Example guest surname",
  "guest_second_surname": "Example guest second surname",
  "guest_date_birth": "1970-01-01",
  "guest_date_idcard": "1970-01-01",
  "guest_country": "Example country name",
  "guest_idcard": "00000000A",
  "guest_emailaddress": "example@example.com",
  "guest_telephone": "+00 000 000 000",
  "guest_mobile": "+00 000 000 000",
  "guest_address": "Example address",
  "guest_city": "Example city name",
  "guest_postcode": "00000",
  "agency_commission": 0.0,
  "reservation_price": 0.0,
  "discount_price": 0.0,
  "services_price": 0.0,
  "extra_fees_price": 0.0,
  "ecotax_amount": 0.0,
  "total_price": 0.0,
  "currency_change": 1.0,
  "deposit_percentage": 100.0,
  "deposit_amount": 0.0,
  "remaining_amount": 0.0,
  "arrival_flight_date": "0000-00-00",
  "arrival_flight_time": "00:00",
  "arrival_flight_number": "000",
  "arrival_flight_origin_airport": "Example airport",
  "departure_flight_date": "0000-00-00",
  "departure_flight_time": "00:00",
  "departure_flight_number": "000",
  "departure_flight_origin_airport": "Example airport",
  "flight_remarks": "Example flight remarks",
  "remarks": "Example remarks",
  "internal_comments": "Example internal comments",
  "contract_received_date": "0000-00-00",
  "owner_notified": false,
  "portal_from": "www.example.com",
  "agency_id": 0,
  "booking_payment_method_id": 0,
  "payment_status_id": 0,
  "status_id": 0,
  "villa_id": 0,
  "promocode_id": 0,
  "subscribe_newsletter": false
}
```

##### Method:
> PUT

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
```json
{
  "id": 0,
  "start_date": "0000-00-00",
  "end_date": "0000-00-00",
  "arrival_time": "00:00",
  "departure_time": "00:00",
  "in_resort_arrival": false,
  "in_resort_departure": false,
  "guests_adults": 1,
  "guests_children": 0,
  "guest_type": "CUSTOMER",
  "guest_name": "Example guest name",
  "guest_surname": "Example guest surname",
  "guest_second_surname": "Example guest second surname",
  "guest_date_birth": "1970-01-01",
  "guest_date_idcard": "1970-01-01",
  "guest_country": "Example country name",
  "guest_idcard": "00000000A",
  "guest_emailaddress": "example@example.com",
  "guest_telephone": "+00 000 000 000",
  "guest_mobile": "+00 000 000 000",
  "guest_address": "Example address",
  "guest_city": "Example city name",
  "guest_postcode": "00000",
  "extra_fees_price": 0.0,
  "arrival_flight_date": "0000-00-00",
  "arrival_flight_time": "00:00",
  "arrival_flight_number": "000",
  "arrival_flight_origin_airport": "Example airport",
  "departure_flight_date": "0000-00-00",
  "departure_flight_time": "00:00",
  "departure_flight_number": "000",
  "departure_flight_origin_airport": "Example airport",
  "flight_remarks": "Example flight remarks",
  "remarks": "Example remarks",
  "internal_comments": "Example internal comments",
  "portal_from": "www.example.com",
  "status_id": 0,
  "villa_id": 0,
  "subscribe_newsletter": false
}
```
---

##### Response code: 
200

##### Response body:
```json
{
  "id": 0,
  "start_date": "0000-00-00",
  "end_date": "0000-00-00",
  "arrival_time": "00:00",
  "departure_time": "00:00",
  "in_resort_arrival": false,
  "in_resort_departure": false,
  "guests_adults": 1,
  "guests_children": 0,
  "localizator": "XXXXXX",
  "agency_reference": "Example reference",
  "contract_id": "",
  "booking_date": "0000-00-00",
  "expiration_date": "0000-00-00",
  "guest_type": "CUSTOMER",
  "guest_name": "Example guest name",
  "guest_surname": "Example guest surname",
  "guest_second_surname": "Example guest second surname",
  "guest_date_birth": "1970-01-01",
  "guest_date_idcard": "1970-01-01",
  "guest_country": "Example country name",
  "guest_idcard": "00000000A",
  "guest_emailaddress": "example@example.com",
  "guest_telephone": "+00 000 000 000",
  "guest_mobile": "+00 000 000 000",
  "guest_address": "Example address",
  "guest_city": "Example city name",
  "guest_postcode": "00000",
  "agency_commission": 0.0,
  "reservation_price": 0.0,
  "discount_price": 0.0,
  "services_price": 0.0,
  "extra_fees_price": 0.0,
  "ecotax_amount": 0.0,
  "total_price": 0.0,
  "currency_change": 1.0,
  "deposit_percentage": 100.0,
  "deposit_amount": 0.0,
  "remaining_amount": 0.0,
  "arrival_flight_date": "0000-00-00",
  "arrival_flight_time": "00:00",
  "arrival_flight_number": "000",
  "arrival_flight_origin_airport": "Example airport",
  "departure_flight_date": "0000-00-00",
  "departure_flight_time": "00:00",
  "departure_flight_number": "000",
  "departure_flight_origin_airport": "Example airport",
  "flight_remarks": "Example flight remarks",
  "remarks": "Example remarks",
  "internal_comments": "Example internal comments",
  "contract_received_date": "0000-00-00",
  "owner_notified": false,
  "portal_from": "www.example.com",
  "agency_id": 0,
  "booking_payment_method_id": 0,
  "payment_status_id": 0,
  "status_id": 0,
  "villa_id": 0,
  "promocode_id": 0,
  "subscribe_newsletter": false
}
```
___

### /reservation/status
##### Description:
This endpoint returns all possible states that a reservation can have.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
[
  {
    "id": 1,
    "name": "Option",
    "code": "O"
  },
  {
    "id": 2,
    "name": "Requested",
    "code": "R"
  },
  {
    "id": 3,
    "name": "Confirmed",
    "code": "C"
  },
  {
    "id": 4,
    "name": "Option cancelled",
    "code": "A"
  },
  {
    "id": 5,
    "name": "Option expired",
    "code": "E"
  },
  {
    "id": 6,
    "name": "Booking Cancelled",
    "code": "Z"
  }
]
```
___

### /reservation/status/`id`
##### Description:
This endpoint individually returns a reservation status.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
{
  "id": 0,
  "name": "Example status name",
  "code": "E"
}
```
___

### /reservation/price
##### Description:
This endpoint returns the price of a possible reservation for a specific villa for a specific agency on specific dates.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
| Key | Value |
|-----|-------|
|villa *(required)*|villa_id *(integer)*|
|agency *(required)*|agency_id *(integer)*|
|start *(required)*|start_date_filter *(YYYY-MM-DD)*|
|end *(required)*|end_date_filter *(YYYY-MM-DD)*|


##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
{
  "available": true,
  "base_price": 0.0,
  "discount_value": 0.0,
  "discount_price": 0.0,
  "total_price": 0.0,
  "total_price_fc": 0.0,
  "currency_change": 1.0
}
```
___


## Guest endpoints
### /guest
##### Description:
This endpoint returns all existing guests of a reservation from a given reservation id as url parameter.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
| Key | Value |
|-----|-------|
|reservation *(required)*|reservation_id *(integer)*|

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
[
  {
    "id": 0,
    "guest_name": "Example name",
    "guest_surname": "Example surname",
    "guest_date_birth": "1970-01-01",
    "guest_date_idcard": "1970-01-01",
    "guest_country": "Example country",
    "guest_idcard": "Example idcard",
    "guest_emailaddress": "example@example.com",
    "guest_telephone": "+00 000 000 000",
    "guest_mobile": "+00 000 000 000",
    "guest_address": "Example address",
    "guest_city": "Example city",
    "guest_postcode": "000000",
    "is_main_guest": true,
    "reservation_id": 0
  }
]
```
___

### /guest/`id`
##### Description:
This endpoint individually returns a guest.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
{
  "id": 0,
  "guest_name": "Example name",
  "guest_surname": "Example surname",
  "guest_date_birth": "1970-01-01",
  "guest_date_idcard": "1970-01-01",
  "guest_country": "Example country",
  "guest_idcard": "Example idcard",
  "guest_emailaddress": "example@example.com",
  "guest_telephone": "+00 000 000 000",
  "guest_mobile": "+00 000 000 000",
  "guest_address": "Example address",
  "guest_city": "Example city",
  "guest_postcode": "000000",
  "is_main_guest": true,
  "reservation_id": 0
}
```
___


## Salerule endpoints
### /salerule
##### Description:
This endpoint returns an array of all configured salerules

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
[
  {
    "id": 0,
    "name": "Example name",
    "description": "Example description"
  }
]
```
___

### /salerule/`id`
##### Description:
This endpoint returns individually each salerule specified in the url with the id.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
{
  "id": 0,
  "name": "Example name",
  "description": "Example description"
}
```
___

### /salerule/season
##### Description:
This endpoint returns all existing seasons of a salerule from a given salerule id as url parameter.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
| Key | Value |
|-----|-------|
|salerule *(required)*|salerule_id *(integer)*|

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
[
  {
    "id": 0,
    "name": "Example name",
    "start_valid_date": "0000-00-00",
    "end_valid_date": "0000-00-00",
    "can_start_on_monday": false,
    "can_start_on_tuesday": false,
    "can_start_on_wednesday": false,
    "can_start_on_thursday": false,
    "can_start_on_friday": false,
    "can_start_on_saturday": true,
    "can_start_on_sunday": false,
    "can_end_on_monday": false,
    "can_end_on_tuesday": false,
    "can_end_on_wednesday": false,
    "can_end_on_thursday": false,
    "can_end_on_friday": false,
    "can_end_on_saturday": true,
    "can_end_on_sunday": false,
    "min_nights": 7,
    "requested_min_nights": 7,
    "salerule_id": 0
  }
]
```
___

### /salerule/season/`id`
##### Description:
This endpoint individually returns a salerule's season.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
*none*

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
{
  "id": 0,
  "name": "Example name",
  "start_valid_date": "0000-00-00",
  "end_valid_date": "0000-00-00",
  "can_start_on_monday": false,
  "can_start_on_tuesday": false,
  "can_start_on_wednesday": false,
  "can_start_on_thursday": false,
  "can_start_on_friday": false,
  "can_start_on_saturday": true,
  "can_start_on_sunday": false,
  "can_end_on_monday": false,
  "can_end_on_tuesday": false,
  "can_end_on_wednesday": false,
  "can_end_on_thursday": false,
  "can_end_on_friday": false,
  "can_end_on_saturday": true,
  "can_end_on_sunday": false,
  "min_nights": 7,
  "requested_min_nights": 7,
  "salerule_id": 0
}
```
___


## Relation endpoints
### /salerule-from-villa
##### Description:
This endpoint is responsible for returning all the salerules that are associated with a specific villa.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
| Key | Value |
|-----|-------|
|villa *(required)*|villa_id *(integer)*|

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
[
  {
    "id": 0,
    "name": "Example salerule name",
    "description": "Example salerule description"
  }
]
```
___

### /villa-from-salerule
##### Description:
This endpoint is responsible for returning all the villas that are associated with a specific salerule.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
| Key | Value |
|-----|-------|
|salerule *(required)*|salerule_id *(integer)*|

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
[
  {
    "id": 0,
    "active": true,
    "name": "Example villa name",
    "short_description": "Example villa short description...",
    "sleeps": 4,
    "rooms": 2,
    "bathrooms": 1,
    "toilets": 0,
    "location": "Example location",
    "villa_contract_type": "comisionista",
    "min_price": 0.0
  }
]
```
___

### /villa-service-from-reservation
##### Description:
This endpoint is responsible for returning all the villa services that are associated with a specific reservation.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
| Key | Value |
|-----|-------|
|reservation *(required)*|reservation_id *(integer)*|

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
[
  {
    "id": 0,
    "name": "Example villa service name",
    "description": "Example villa service description",
    "active": true,
    "price": 0.0,
    "type_of_service": "daily"
  }
]
```
___

### /villa-from-maintenance
##### Description:
This endpoint is responsible for returning all villas that are associated with a specific maintenance service.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
| Key | Value |
|-----|-------|
|maintenance *(required)*|maintenance_id *(integer)*|

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
[
  {
    "id": 0,
    "active": true,
    "name": "Example villa name",
    "short_description": "Example villa short description...",
    "sleeps": 4,
    "rooms": 2,
    "bathrooms": 1,
    "toilets": 0,
    "location": "Example location",
    "villa_contract_type": "comisionista",
    "min_price": 0.0
  }
]
```
___

### /maintenance-from-villa
##### Description:
This endpoint is responsible for returning all maintenance services that are associated with a specific villa.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
| Key | Value |
|-----|-------|
|villa *(required)*|villa_id *(integer)*|

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
[
  {
    "id": 1,
    "name": "Jardín",
    "code": "J",
    "description": "Mantenimiento del Jardín"
  }
]
```
___

### /villa-from-villa-feature
##### Description:
This endpoint is responsible for returning all villas that are associated with a specific villa feature.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
| Key | Value |
|-----|-------|
|feature *(required)*|feature_id *(integer)*|

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
[
  {
    "id": 0,
    "active": true,
    "name": "Example villa name",
    "short_description": "Example villa short description...",
    "sleeps": 4,
    "rooms": 2,
    "bathrooms": 1,
    "toilets": 0,
    "location": "Example location",
    "villa_contract_type": "comisionista",
    "min_price": 0.0
  }
]
```
___

### /villa-feature-from-villa
##### Description:
This endpoint is responsible for returning all villa features that are associated with a specific villa.

##### Method:
> GET

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
| Key | Value |
|-----|-------|
|villa *(required)*|villa_id *(integer)*|

##### Request body:
*none*

---

##### Response code: 
200

##### Response body:
```json
[
  {
    "id": 0,
    "name": "Example name of a villa feature",
    "description": "Example description "
  }
]
```
___

### /villa-service-to-reservation-binder
##### Description:
This endpoint aims to link villa services to reservations with the http POST method, edit them with PUT or unlink them with DELETE. These services increase the price of the reservation.

##### Method:
> POST

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
| Key | Value |
|-----|-------|

##### Request body:
```json
{}
```

---

##### Response code: 
200

##### Response body:
```json
{}
```

##### Method:
> PUT

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
| Key | Value |
|-----|-------|


##### Request body:
```json
{}
```
---

##### Response code: 
201

##### Response body:
```json
{}
```

##### Method:
> DELETE

##### Headers:
| Key | Value |
|-----|-------|
|Authorization|example_token|

##### URL Params:
| Key | Value |
|-----|-------|


##### Request body:
*none*

---

##### Response code: 
201

##### Response body:
```json
{}
```
___

