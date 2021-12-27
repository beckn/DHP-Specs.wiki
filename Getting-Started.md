# Introduction
This document provides instructions to get started with DHP specs for various healthcare scenarios. The idea of the document is to provide the reader enough examples so that setting up applications using DHP specs becomes easy. We'll try to cover as many different use-cases as possible in this document, however this is not an exhaustive set and the expectation is that one can extrapolate and enable many more healthcare use-cases using the DHP specs. 


# Use-case I: Enabling Ambulance Booking using DHP
Booking an ambulance is an important and a very fundamental use-case in healthcare. It can be easily enabled through the DHP specs as follows.


## Flow Diagrams

### Search for an ambulance
This comprises of the search and on_search API and is broken down into two steps as follows:

![](https://drive.google.com/uc?export=view&id=13BphaCymfEJk_8x74154Q6ZvOOByDWxq)

![](https://drive.google.com/uc?export=view&id=1IpdQ23u-Qp2llS3yZNDMWES1SY54IJ-f)

### Booking an Ambulance
This comprises of three steps

#### Selection of Ambulance
![](https://drive.google.com/uc?export=view&id=151lwPOaEw4uaJbsFSwQhHwyXM_ghxjHP)

The on_select API returns the quotation of the catalogue entries, i.e., Ambulance + any other products/services that the user has selected.

#### Initialization of Order for Booking the Ambulance
![](https://drive.google.com/uc?export=view&id=13iOChNb0Pi3WZYLhRlBrQeopFOliD2Ip)

The terms for placing the orders are returned here once the order is initialized.

#### Confirmation of Order
![](https://drive.google.com/uc?export=view&id=1UFr5UjFbqFztzE6Qo7WRLbFl4NuQRLVy)

The user confirms the booking of the Ambulance by agreeing to the terms mentioned in the previous step.

### Tracking the Status of the Ambulance
![](https://drive.google.com/uc?export=view&id=1fYDpcN9SqWYW3p5JvBn8QaD-1u2PqOM7)

The user can track the status of the Ambulance by using the status API.


![](https://drive.google.com/uc?export=view&id=1I-rJIny9HGqa0PqCAxGuUM2HaBwawgtP)

Optionally, if there is a tracking link provided by the provider then the user can track the exact location using the track API.

## Sample API Request & Response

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
        ./dhp.dhp_version: 0.7.1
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

# Use-case II: Enabling Physical Consult using DHP
Enabling booking doctor slots is an important functionality of any Healthcare system and it forms one of the core use-case that DHP enables as follows.

## Flow Diagrams

### Search for an doctor
This comprises of the search and on_search API and is broken down into two steps as follows:

![](https://drive.google.com/uc?export=view&id=1lYT1DgpOeLUU15cVMCDyOXRl1kctZIdl)

![](https://drive.google.com/uc?export=view&id=1CszeruG_7GfP2YNmoyTeKO14tTCl3dUT)

### Booking a Doctor's slot
This comprises of three steps

#### Selection of the doctor to receive consultation price
![](https://drive.google.com/uc?export=view&id=1GTGsm9nreAhFLx-3byaYLzc1ch1XHvgJ)

The on_select API returns the quotation of the catalogue entries, i.e., Consultation + any other products/services that the user has selected.

#### Initialization of Order for Booking the Doctor's Slot
![](https://drive.google.com/uc?export=view&id=1uB2x_vxQviVF3E_wm37ilJV36HO1i7SM)

The terms for placing the orders are returned here once the order is initialized.

#### Confirmation of Order
![](https://drive.google.com/uc?export=view&id=17I9nu_56NAHcXvVl2Am9cLlSxnXqOZWp)

The user confirms the booking of the Doctor's appointment by agreeing to the terms mentioned in the previous step.

### Tracking the Status of the Appointment Fulfillment
![](https://drive.google.com/uc?export=view&id=1b5r824ju-wyNGNYAW_VdAPx1mfG2n2-i)

The user can track the status of the appointment by using the status API.


## Sample API Request & Response

### search
Search for a cardiologist with 5+ years of experience and who can speak Kannada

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
        ./dhp.dhp_version: 0.7.1
        message_id: 8ad631e4-01e7-44e1-a999-db41ef0ae4f6
        timestamp: '2021-11-23T10:00:40.065Z'
      message:
       intent:
      category:
       descriptor:
        code: CARDIOLOGY
      fulfillment:
       person:
        tags:
          ./dhp-0_7_1.exp: gt 5Y
          ./dhp-0_7_1.lang: kan               

```

### on_search
 Catalog of Doctors with their availability schedule for Consultation:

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
        domain: nic2004:85110
        country: IND
        city: std:080
        action: on_search
        core_version: 0.7.1
        message_id: 85a422c4-2867-4d72-b5f5-d31588e2f7c5
        timestamp: '2021-03-23T10:00:40.065Z'
      message:
        catalog:
          descriptor:
            name: Practo
          providers:
            - id: 289edce4-d002-4962-b311-4c025e22b4f6
              descriptor:
                name: MAX Hospitals
              categories:
                - id: '1'
                  descriptor:
                    name: OPD
                - id: '2'
                  descriptor:
                    name: Diagnostics
                - id: '3'
                  descriptor:
                    name: Emergency
              fulfillments:
                - id: '1'
                  type: IN_PERSON_CONSULT
                  person:
                    id: '1'
                    name: Dr Asthana
                    gender: male
                    image: https://image/of/person.png
                    cred: uhiId:237402938409485039850935
                  start:
                    time:
                      timestamp: T10:00Z
                  end:
                    time:
                      timestamp: T10:15Z
                - id: '2'
                  type: IN_PERSON_CONSULT
                  person:
                    id: '1'
                    name: Dr Asthana
                    gender: male
                    image: https://image/of/person.png
                    cred: uhiId:237402938409485039850935
                  start:
                    time:
                      timestamp: T10:15Z
                  end:
                    time:
                      timestamp: T10:30Z
                - id: '3'
                  type: IN_PERSON_CONSULT
                  person:
                    id: '1'
                    name: Dr Bhargava
                    gender: female
                    image: https://image/of/person.png
                    cred: uhiId:237402938409485039850935
                  start:
                    time:
                      timestamp: T10:00Z
                  end:
                    time:
                      timestamp: T10:15Z
                - id: '4'
                  type: IN_PERSON_CONSULT
                  person:
                    id: '1'
                    name: Dr Bhargava
                    gender: female
                    image: https://image/of/person.png
                    cred: uhiId:237402938409485039850935
                  start:
                    time:
                      timestamp: T10:15Z
                  end:
                    time:
                      timestamp: T10:30Z
              items:
                - id: '1'
                  descriptor:
                    name: Consultation
                  category_id: '1'
                  fulfillment_id: '1'
                - id: '1'
                  descriptor:
                    name: Consultation
                  category_id: '1'
                  fulfillment_id: '2'
                - id: '1'
                  descriptor:
                    name: Consultation
                  category_id: '1'
                  fulfillment_id: '3'
                - id: '1'
                  descriptor:
                    name: Consultation
                  category_id: '1'
                  fulfillment_id: '4'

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
        domain: nic2004:85110
        country: IND
        city: std:080
        action: select
        core_version: 0.7.1
        message_id: 85a422c4-2867-4d72-b5f5-d31588e2f7c5
        timestamp: '2021-03-23T10:00:40.065Z'
      message:
        order:
          provider:
            id: '1'
          items:
            - id: '1'
              fulfillment_id: '2'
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
        domain: nic2004:85110
        country: IND
        city: std:080
        action: select
        core_version: 0.7.1
        message_id: 85a422c4-2867-4d72-b5f5-d31588e2f7c5
        timestamp: '2021-03-23T10:00:40.065Z'
      message:
        order:
          provider:
            id: '1'
            descriptor:
              name: MAX Hospitals
          items:
            - id: '1'
              descriptor:
                name: Consultation
              fulfillment_id: '2'
              provider_id: '1'
          fulfillment:
            id: '2'
            type: IN_PERSON_CONSULT
            person:
              id: '1'
              name: Dr Asthana
              gender: male
              image: https://image/of/doctor.png
              cred: uhiId:237402938409485039850935
            time:
              range:
                start: T10:15Z
                end: T10:30Z
          quote:
            price:
              currency: INR
              value: '110'
              breakup:
                - ./dhp-0_7_1.consultation: '100'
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
        domain: nic2004:85110
        country: IND
        city: std:080
        action: init
        core_version: 0.7.1
        message_id: 85a422c4-2867-4d72-b5f5-d31588e2f7c5
        timestamp: '2021-03-23T10:00:40.065Z'
      message:
        order:
          provider:
            id: '1'
          items:
            - id: '1'
              fulfillment_id: '2'
          billing:
            name: John Doe
            address:
              door: '12'
              building: Salarpuria Greenage
              street: No 7, Hosur Road
              area_code: '560068'
            email: john.doe@example.com
            phone: +91-9999999999
          fulfillment:
            customer:
              id: 61-8787-9274-4422
              cred: example@ndhm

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
        domain: nic2004:85110
        country: IND
        city: std:080
        action: on_init
        core_version: 0.7.1
        message_id: 85a422c4-2867-4d72-b5f5-d31588e2f7c5
        timestamp: '2021-03-23T10:00:40.065Z'
      message:
        order:
          id: '26492'
          state : "PROVISIONALLY_BOOKED"
          provider:
            id: '1'
            descriptor:
              name: MAX Hospitals
          items:
            - id: '1'
              descriptor:
                name: Consultation
              fulfillment_id: '2'
              provider_id: '1'
          billing:
            name: John Doe
            address:
              door: '12'
              building: Salarpuria Greenage
              street: No 7, Hosur Road
              area_code: '560068'
            email: john.doe@example.com
            phone: +91-9999999999
          fulfillment:
            id: '2'
            type: IN_PERSON_CONSULT
            person:
              id: '1'
              name: Dr Asthana
              gender: male
              image: https://image/of/person.png
              cred: smc:13-50839
            time:
              range:
                start: T10:15Z
                end: T10:30Z
            customer:
              id: 61-8787-9274-4422
              cred: example@ndhm
          quote:
            price:
              currency: INR
              value: '120'
              breakup:
                - ./dhp-0_7_1.consultation: '100'
                - ./dhp-0_7_1.phr_handling_fees: '10'
                - ./ind-gstin.cgst: '5'
                - ./ind-gstin.sgst: '5'
          payment:
            uri: payto://ban/98273982749428?amount=INR:110&ifsc=SBIN0000575&message=hello
            type: ON-ORDER
            status: PENDING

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
          fulfillment:
            id: '2'
            type: IN_PERSON_CONSULT
            person:
              id: '1'
              name: Dr Asthana
              gender: male
              image: https://image/of/person.png
              cred: smc:13-50839
           
            time:
              range:
                start: T10:15Z
                end: T10:30Z
            customer:
              ./nha.health_id: 61-8787-9274-4422
              ./nha.phr_address: example@ndhm
           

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
        domain: nic2004:85110
        country: IND
        city: std:080
        action: on_init
        core_version: 0.7.1
        transaction_id: 8ad631e4-01e7-44e1-a999-db41ef0ae4f6
        message_id: 85a422c4-2867-4d72-b5f5-d31588e2f7c5
        timestamp: '2021-03-23T10:00:40.065Z'
      message:
        order:
          id: '26492'
          provider:
            id: '1'
            descriptor:
              name: MAX Hospitals
          state: PROVISIONALLY_BOOKED
          items:
            - id: '1'
              descriptor:
                name: Consultation
              fulfillment_id: '2'
              provider_id: '1'
          billing:
            name: John Doe
            address:
              door: '12'
              building: Salarpuria Greenage
              street: No 7, Hosur Road
              area_code: '560068'
            email: john.doe@example.com
            phone: +91-9999999999
          fulfillment:
            id: '2'
            type: IN_PERSON_CONSULT
            person:
              id: '1'
              name: Dr Asthana
              gender: male
              image: https://image/of/person.png
              cred: smc:13-50839
            time:
              range:
                start: T10:15Z
                end: T10:30Z
            customer:
              ./nha.health_id: 61-8787-9274-4422
              ./nha.phr_address: example@ndhm
          quote:
            price:
              currency: INR
              value: '120'
              breakup:
                - ./dhp-0_7_1.consultation: '100'
                - ./dhp-0_7_1.phr_handling_fees: '10'
                - ./ind-gstin.cgst: '5'
                - ./ind-gstin.sgst: '5'
          payment:
            uri: payto://ban/98273982749428?amount=INR:110&ifsc=SBIN0000575&message=hello
            type: ON-ORDER
            status: PAID
     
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
        domain: nic2004:85110
        country: IND
        city: std:080
        action: on_status
        core_version: 0.7.1
        transaction_id: 8ad631e4-01e7-44e1-a999-db41ef0ae4f6
        message_id: 85a422c4-2867-4d72-b5f5-d31588e2f7c5
        timestamp: '2021-03-23T10:00:40.065Z'
      message:
        order:
          id: '26492'
          provider:
            id: '1'
            descriptor:
              name: MAX Hospitals
          state: PROVISIONALLY_BOOKED
          items:
            - id: '1'
              descriptor:
                name: Consultation
              fulfillment_id: '2'
              provider_id: '1'
          billing:
            name: John Doe
            address:
              door: '12'
              building: Salarpuria Greenage
              street: No 7, Hosur Road
              area_code: '560068'
            email: john.doe@example.com
            phone: +91-9999999999
          fulfillment:
            id: '2'
            type: IN_PERSON_CONSULT
            person:
              id: '1'
              name: Dr Asthana
              gender: male
              image: https://image/of/person.png
              cred: smc:13-50839
            state:
              descriptor:
                code: AWAITING_CONSULTATION
            time:
              range:
                start: T10:15Z
                end: T10:30Z
            customer:
              ./dhp-0_7_1.health_id: 61-8787-9274-4422
              ./dhp-0_7_1.phr_address: example@ndhm
            tags:
              ./dhp-0_7_1.teleconf_url: https://us06web.zoom.us/j/82071160538
          quote:
            price:
              currency: INR
              value: '120'
              breakup:
                - ./dhp-0_7_1.consultation: '100'
                - ./dhp-0_7_1.phr_handling_fees: '10'
                - ./ind-gstin.cgst: '5'
                - ./ind-gstin.sgst: '5'
          payment:
            uri: payto://ban/98273982749428?amount=INR:110&ifsc=SBIN0000575&message=hello
            type: ON-ORDER
            status: PAID

```
# Use-case III: Enabling Telemedicine using DHP [TBD]