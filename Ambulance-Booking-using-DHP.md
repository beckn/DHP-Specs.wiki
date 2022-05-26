Booking an ambulance is an important and a very fundamental use-case in healthcare. It can be easily enabled through the DHP specs as follows.

## Discovery Flows

### Searching for BPPs that offer ambulance service providers on a DHP-enabled network
```
{
    "context": {
	"domain": "dhp:ambulance",
	"country": "IND",
	"city": "std:080",
	"action": "search",
	"core_version": "0.9.3",
	"bap_id": "https://example-bap.com/",
	"bap_uri": "https://api.example-bap.com/dhp/v0/",
	"message_id": "5ac3dd78-829e-4c7d-9139-a15adbb582cc",
	"timestamp": "2021-03-23T10:00:40.065Z"
    }
}
```

### Searching for ambulance services that can do an emergency pickup from a specific location

```
{
    "context": {
	"domain": "dhp:ambulance",
	"country": "IND",
	"city": "std:080",
	"action": "search",
	"core_version": "0.9.3",
	"bap_id": "https://example-bap.com/",
	"bap_uri": "https://api.example-bap.com/dhp/v0/",
	"message_id": "5ac3dd78-829e-4c7d-9139-a15adbb582cc",
	"timestamp": "2021-03-23T10:00:40.065Z"
    },
    "message" : {
        "fulfillment" : {
            "type" : "EMERGENCY-PICKUP",
            "start" : {
                "location" : {
                    "gps" : "22.938749, 77.9872932",
                    "address" : {
                        "full" : "No 7, Buck Street, 22nd Cross, 7th Avenue, Banglore, 560068"
                    }
                }
            }
        }
    }
}
```
### Searching for ambulance services that can do a pickup from a specific location and drop to a specific healthcare facility

```
{
    "context": {
	"domain": "dhp:ambulance",
	"country": "IND",
	"city": "std:080",
	"action": "search",
	"core_version": "0.9.3",
	"bap_id": "https://example-bap.com/",
	"bap_uri": "https://api.example-bap.com/dhp/v0/",
	"message_id": "5ac3dd78-829e-4c7d-9139-a15adbb582cc",
	"timestamp": "2021-03-23T10:00:40.065Z"
    },
    "message" : {
        "fulfillment" : {
            "type" : "HOSPITAL-DROP",
            "start" : {
                "location" : {
                    "gps" : "22.938749, 77.9872932",
                    "address" : {
                        "full" : "No 7, Buck Street, 22nd Cross, 7th Main, Banglore, 560068"
                    }
                }
            },
            "end" : {
                "location" : {
                    "id" : "<health facility code>",
                    "gps" : "22.124362, 77.989879",
                    "address" : {
                        "full" : "Max Hospitals, 23, Frazer Town, 12th Cross, 16th Main, Banglore, 560012"
                    }
                }
            }
        }
    }
}
```

## Booking Flows

## Fulfillment Flows

## Post-fulfillment Flows

### search

```yaml
post:
  tags:
    - DHP Provider Platform
    - DHP Gateway (DG)
  description: Search for services by intent
  requestBody:
    description: DHP-Consumer Platform searches for healthcare services/product
    content:
      context:
        domain: 'nic2008:86909'
        country: IND
        city: 'std:080'
        action: search
        core_version: 0.9.3
        message_id: 8ad631e4-01e7-44e1-a999-db41ef0ae4f6
        timestamp: '2021-11-23T10:00:40.065Z'
      message:
        intent:
          fulfillment:
            type: EMERGENCY-PICKUP
            start:
              location:
                gps: '12.4535445,77.9283792'

```

### on_search

```yaml
post:
  tags:
    - DHP Consumer Platform
    - DHP Gateway (DG)
  description: Send catalog
  requestBody:
    description: Sends catalog of healthcare services & products as a response to /search
    content:
      context:
        domain: 'nic2008:86909'
        country: IND
        city: 'std:080'
        action: on_search
        core_version: 0.9.3
        ./dhp.dhp_version: 0.7.1
        message_id: 8ad631e4-01e7-44e1-a999-db41ef0ae4f6
        timestamp: '2021-11-23T10:00:40.065Z'
      message:
        catalog:
          descriptor:
            name: Emergency Ambulance
          categories:
            descriptor:
              name: Emergency Ambulance
          fulfillments:
            - id: '1'
              type: AMBULANCE
              provider_id: '1'
              start:
                time:
                  timestamp: 'T10:00Z'
              end:
                time:
                  timestamp: 'T10:15Z'
              tracking: true
            - id: '2'
              type: AMBULANCE
              provider_id: '2'
              start:
                time:
                  timestamp: 'T10:00Z'
              end:
                time:
                  timestamp: 'T10:15Z'
              tracking: true
          payments:
            - id: '1'
              uri: >-
payto://ban/98273982749428?amount=INR:110&ifsc=SBIN0000575&message=hello
              type: POST-FULFILLMENT
              status: PENDING
            - id: '2'
              uri: >-
payto://ban/98273982749428?amount=INR:110&ifsc=SBIN0000575&message=hello
              type: POST-FULFILLMENT
              status: PENDING
          providers:
            - id: '1'
              descriptor:
                name: Max Hospitals
            - id: '2'
              descriptor:
                name: Help Now
          exp: '2021-11-23T10:00:40.065Z'

```

### select
```yaml
post:
  tags:
    - DHP Provider Platform
  description: Select items from the catalog and build your order
  requestBody:
    description: Selection of various products/services as part of order
    content:
      context:
        domain: 'nic2008:86909'
        country: IND
        city: 'std:080'
        action: select
        core_version: 0.9.3
        ./dhp.dhp_version: 0.7.1
        message_id: 8ad631e4-01e7-44e1-a999-db41ef0ae4f6
        timestamp: '2021-11-23T10:00:40.065Z'
      message:
        order:
          provider:
            id: '1'
          items:
            - id: '1'
              quantity: 1
              fulfillment_id: '1'
```

### on_select

```yaml
post:
  tags:
    - DHP Consumer Platform
  description: Send draft order object with quoted price for selected items
  requestBody:
    description: Draft order object with price quotation
    content:
      context:
        domain: 'nic2008:86909'
        country: IND
        city: 'std:080'
        action: on_select
        core_version: 0.9.3
        ./dhp.dhp_version: 0.7.1
        message_id: 8ad631e4-01e7-44e1-a999-db41ef0ae4f6
        timestamp: '2021-11-23T10:00:40.065Z'
      message:
        order:
          provider:
            id: '1'
          items:
            - id: '1'
              quantity: 1
              fulfillment_id: '1'
          quote:
            price:
              currency: INR
              value: '110'
              breakup:
                - ./dhp-0_7_1.ambulance: '100'
                - ./dhp-0_7_1.cgst: '5'
                - ./dhp-0_7_1.sgst: '5'

```

### init

```yaml
post:
  tags:
    - DHP Provider Platform
  description: Initialize an order by providing billing and/or shipping details
  requestBody:
    description: Initialization of the order once quote is agreed
    content:
      context:
        domain: 'nic2008:86909'
        country: IND
        city: 'std:080'
        action: init
        core_version: 0.9.3
        ./dhp.dhp_version: 0.7.1
        message_id: 8ad631e4-01e7-44e1-a999-db41ef0ae4f6
        timestamp: '2021-11-23T10:00:40.065Z'
      message:
        order:
          provider:
            id: '1'
          items:
            - id: '1'
              quantity: 1
              fulfillment_id: '1'
          fulfillment:
            type: EMERGENCY-PICKUP
            start:
              location:
                gps: '12.4535445,77.9283792'
          quote:
            price:
              currency: INR
              value: '110'
              breakup:
                - ./dhp-0_7_1.ambulance: '100'
                - ./dhp-0_7_1.cgst: '5'
                - ./dhp-0_7_1.sgst: '5'

```

### on_init

```yaml
post:
  tags:
    - DHP Consumer Platform
  description: Send order object with payment details updated
  requestBody:
    description: TBD
    content:
      context:
        domain: 'nic2008:86909'
        country: IND
        city: 'std:080'
        action: on_init
        core_version: 0.9.3
        ./dhp.dhp_version: 0.7.1
        message_id: 8ad631e4-01e7-44e1-a999-db41ef0ae4f6
        timestamp: '2021-11-23T10:00:40.065Z'
      message:
        order:
          id: '1'
          provider:
            id: '1'
          state: PROVISIONALLY_BOOKED
          items:
            - id: '1'
              quantity: 1
          fulfillment:
            type: EMERGENCY-PICKUP
            start:
              location:
                gps: '12.4535445,77.9283792'
          quote:
            price:
              currency: INR
              value: '110'
              breakup:
                - ./dhp-0_7_1.ambulance: '100'
                - ./dhp-0_7_1.cgst: '5'
                - ./dhp-0_7_1.sgst: '5'
          payment:
            params:
               amount: '110'
               currency: INR
            type: ON-ORDER

```

### confirm

```yaml
post:
  tags:
    - DHP Provider Platform
  description: Confirms the order by agreeing to the fulfillment terms
  requestBody:
    description: Confirmation of the order once fulfillment terms are agreed
    content:
      context:
        domain: 'nic2008:86909'
        country: IND
        city: 'std:080'
        action: confirm
        core_version: 0.9.3
        ./dhp.dhp_version: 0.7.1
        message_id: 8ad631e4-01e7-44e1-a999-db41ef0ae4f6
        timestamp: '2021-11-23T10:00:40.065Z'
      message:
        order:
          provider:
            id: '1'
          state: PROVISIONALLY_BOOKED
          items:
            - id: '1'
              quantity: 1
              fulfillment_id: '1'
          fulfilment:
            type: EMERGENCY-PICKUP
            start:
              location:
                gps: '12.4535445,77.9283792'

```

### on_confirm

```yaml
post:
  tags:
    - DHP Consumer Platform
  description: Send active order object
  requestBody:
    description: Final active order
    content:
      context:
        domain: 'nic2008:86909'
        country: IND
        city: 'std:080'
        action: on_confirm
        core_version: 0.9.3
        ./dhp.dhp_version: 0.7.1
        message_id: 8ad631e4-01e7-44e1-a999-db41ef0ae4f6
        timestamp: '2021-11-23T10:00:40.065Z'
      message:
        order:
          id: '1'
          provider:
            id: '1'
          state: ON_THE_WAY
          items:
            id: '1'
            quantity: 1
          fulfilment:
            type: EMERGENCY-PICKUP
            start:
              location:
                gps: '12.4535445,77.9283792'
     
```

### status
```yaml
post:
  tags:
    - DHP Provider Platform
  description: Fetch the latest order object
  requestBody:
    description: Fetch the fulfilment status of the order
    content:
      context:
        domain: 'nic2008:86909'
        country: IND
        city: 'std:080'
        action: status
        core_version: 0.9.3
        ./dhp.dhp_version: 0.7.1
        message_id: 8ad631e4-01e7-44e1-a999-db41ef0ae4f6
        timestamp: '2021-11-23T10:00:40.065Z'
      message:
        order_id: '1'

```
### on_status

```yaml
post:
  tags:
    - DHP Consumer Platform
  description: Fetch the status of a Service
  requestBody:
    description: Describes the fulfillment status of the order
    content:
      context:
        domain: 'nic2008:86909'
        country: IND
        city: 'std:080'
        action: on_status
        core_version: 0.9.3
        ./dhp.dhp_version: 0.7.1
        message_id: 8ad631e4-01e7-44e1-a999-db41ef0ae4f6
        timestamp: '2021-11-23T10:00:40.065Z'
      message:
        order:
          id: '1'
          provider:
            id: '1'
          state: ON_THE_WAY
          items:
            id: '1'
            quantity: 1
          fulfillment:
            type: EMERGENCY-PICKUP
            start:
              location:
                gps: '12.4535445,77.9283792'


```

### track [TBD]

### on_track [TBD]


## Gateway Setup [TBD]