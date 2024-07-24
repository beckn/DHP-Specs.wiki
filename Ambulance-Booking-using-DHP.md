Booking an ambulance is an important and a very fundamental use-case in healthcare. It can be easily enabled through the DHP specs as follows.

## Discovery Flows

### Searching for BPPs that offer ambulance service providers on a DHP-enabled network (search)
```
{
    "context": {
	"domain": "<category code for ambulance services>",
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

### Searching for ambulance services that can do an emergency pickup from a specific location (search)

```
{
    "context": {
	"domain": "<category code for ambulance services>",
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
### Searching for ambulance services that can do a pickup from a specific location and drop to a specific healthcare facility (search)

```
{
    "context": {
	"domain": "<category code for ambulance services>",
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
                        "full" : "No 234, Main Street, 25th Cross, 7th Main, Banglore, 560068"
                    }
                }
            },
            "end" : {
                "location" : {
                    "gps" : "22.1432, 77.456879",
                    "address" : {
                        "full" : "Example Hospitals, 47, Frazer Town, 15th Cross, 18th Main, Banglore, 560012"
                    }
                }
            }
        }
    }
}
```

### Publishing a catalog of Ambulance Services upon receiving a search intent (on_search)

```
{
    "context": {
        "domain": "<category code for ambulance services>",
        "country": "IND",
        "city": "std:080",
        "action": "on_search",
        "core_version": "0.9.3",
        "message_id": "4c156682-a1d5-4f83-a154-b3e56006e778",
        "timestamp": "2021-03-23T10:00:40.065Z"
    },
    "message": {
        "catalog": {
            "bpp/descriptor": {
                "name": "Example Hospitals"
            },
            "bpp/providers": [
                {
                    "id": "1",
                    "descriptor": {
                        "name": "Example Hospitals Ambulance Services"
                    },
                    "locations": [
                        {
                            "id": "amb-1",
                            "gps": "11.263658,77.848587"
                        },
                        {
                            "id": "amb-2",
                            "gps": "11.764321,77.395874"
                        },
                        {
                            "id": "amb-3",
                            "gps": "11.968768,77.573790"
                        }
                    ],
                    "items": [
                        {
                            "descriptor": {
                                "name": "Emergency Pickup Service"
                            },
                            "price": {
                                "currency": "INR",
                                "value": "400"
                            },
                            "fulfillment_id": "1"
                        },
                        {
                            "descriptor": {
                                "name": "Hospital Drop Service"
                            },
                            "fulfillment_id": "2"
                        }
                    ],
                    "fulfillments": [
                        {
                            "id": "1",
                            "type": "EMERGENCY-PICKUP",
                            "start": {
                                "location": {
                                    "gps": "22.938749, 77.987293",
                                    "address": {
                                        "full": "No 7, Buck Street, 22nd Cross, 7th Avenue, Banglore, 560068"
                                    }
                                }
                            },
                            "end": {
                                "location": {
                                    "gps": "11.263658,77.848587",
                                    "address": {
                                        "full": "Example Hospitals, 34, Frazer Town, 14th Cross, 18th Main, Banglore, 560012"
                                    }
                                }
                            }
                        },
                        {
                            "id": "2",
                            "type": "HOSPITAL-DROP",
                            "start": {
                                "location": {
                                    "gps": "22.938749, 77.987293",
                                    "address": {
                                        "full": "No 7, Buck Street, 22nd Cross, 7th Avenue, Banglore, 560068"
                                    }
                                }
                            }
                        }
                    ],
                    "payments": [
                        {
                            "type": "ON-ORDER"
                        },
                        {
                            "type": "ON-FULFILLMENT"
                        }
                    ]
                }
            ]
        }
    }
}
```

## Booking Flows

### Selecting the desired service (hospital drop) - (select)

```
{
    "context": {
        "domain": "<category code for ambulance services>",
        "country": "IND",
        "city": "std:080",
        "action": "select",
        "core_version": "0.9.3",
        "bap_id": "https://example-bap.com/",
        "bap_uri": "https://api.example-bap.com/dhp/v0/",
        "bpp_id": "https://ambulance-bpp.com/",
        "bpp_uri": "https://api.ambulance-bpp.com/dhp/v0/",
        "message_id": "5ac3dd78-829e-4c7d-9139-a15adbb582cc",
        "timestamp": "2021-03-23T10:00:40.065Z"
    },
    "message": {
        "order": {
            "provider": {
                "id" : "1",
                "descriptor": {
                    "name": "Example Hospitals Ambulance Services"
                }
            },
            "items": [
                {
                    "id" : "2",
                    "descriptor": {
                        "name": "Hospital Drop Service"
                        
                    },
                    "fulfillment_id" : "2"
                }
            ],
            "fulfillment": {
                "id" : "2",
                "type": "HOSPITAL-DROP",
                "start": {
                    "location": {
                        "gps": "22.938749, 77.9872932",
                        "address": {
                            "full": "No 7, Buck Street, 22nd Cross, 7th Main, Banglore, 560068"
                        }
                    }
                },
                "end": {
                    "location": {
                        "id": "<health facility code>",
                        "gps": "22.124362, 77.989879",
                        "address": {
                            "full": "Example Hospitals, 34, Frazer Town, 14th Cross, 18th Main, Banglore, 560012"
                        }
                    }
                }
            }
        }
    }
}
```

## Fulfillment Flows

### Sending Ambulance Ride Status update to Patient

```
{
    "context": {
        "domain": "dhp:ambulance",
        "country": "IND",
        "city": "std:080",
        "action": "on_status",
        "core_version": "0.9.3",
        "bap_id": "https://example-bap.com/",
        "bap_uri": "https://api.example-bap.com/dhp/v0/",
        "bpp_id": "https://ambulance-bpp.com/",
        "bpp_uri": "https://api.ambulance-bpp.com/dhp/v0/",
        "message_id": "5ac3dd78-829e-4c7d-9139-a15adbb582cc",
        "timestamp": "2021-03-23T10:00:40.065Z"
    },
    "message": {
        "order": {
            "id" : "<ORDER_ID>",
            "state" : "ACTIVE",
            "provider": {
                "id" : "1",
                "descriptor": {
                    "name": "Example Hospitals Ambulance Services"
                }
            },
            "items": [
                {
                    "id" : "2",
                    "descriptor": {
                        "name": "Hospital Drop Service"
                        
                    },
                    "fulfillment_id" : "2"
                }
            ],
            "fulfillment": {
                "id" : "2",
                "type": "HF-DROP",
                "start": {
                    "location": {
                        "gps": "22.938749, 77.9872932",
                        "address": {
                            "full": "No 7, Buck Street, 22nd Cross, 7th Main, Banglore, 560068"
                        }
                    }
                },
                "end": {
                    "location": {
                        "id": "<health facility code>",
                        "gps": "22.124362, 77.989879",
                        "address": {
                            "full": "Example Hospitals, 34, Frazer Town, 14th Cross, 18th Main, Banglore, 560012"
                        }
                    }
                },
                "state" : {
                    "descriptor" : {
                        "code" : "<FULFILLMENT STATUS CODES>"
                    }
                },
                "customer" : {
                    "name" : "Jane Doe"
                },
                "person" : {
                    "name" : "John Doe",
                    "phone" : "+91-9999999999"
                }
            }
        }
    }
}
```

## Post-fulfillment Flows

[TODO]

