# Introduction
This document provides instructions to get started with DHP specs for various healthcare scenarios. The idea of the document is to provide the reader enough examples so that setting up applications using DHP specs becomes easy. We'll try to cover as many different use-cases as possible in this document, however this is not an exhaustive set and the expectation is that one can extrapolate and enable many more healthcare use-cases using the DHP specs. 


# [Use-case I]: Enabling Ambulance Booking using DHP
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

## Gateway Setup

# [Use-case II]: Enabling Physical Consult using DHP [TBD]

# [Use-case III]: Enabling Telemedicine using DHP [TBD]