# DHP-Diagnostic Services Use Cases with run-time JSONs

The intent of the document is to define diagnostic domain workflows mapped to the DHP ptotocol. Detailing below the example use cases with run-time JSONs.

## Discovery Flows

The following use case examples showcase the discovery of diagnostic services (Laboratory & Imaging both).
The Search JSONs are sent from the End User Application (EUA) using the /search API, while the on_search JSON are the callback responses (async) from the Health Service Provider Application (HSPA).

The use cases are defined with single parameter as well as, multi-parameter in use case examples below.  Incase of multi-parameter, use cases can be developed by combining the necessary parameters together and sending them in a single search call.

The HSPA will consider all valid parameters that it receives and will send back a catalog of services related to the search query.

### ***Search Use Cases***

#### 1. Search by Diagnostic Facility Name

  User logs into an EUA and searches for a diagnostic facility by its name.
  
  ##### Request Body :
  
  ```json
{
   "context": {
       "domain": "dhp:diagnostics",
       "country": "IND",
       "city": "std:080",
       "action": "search",
       "core_version": "0.7.1",
       "bap_id": "exampleapp.io",
       "bap_uri": "https://api.exampleapp.io/dhp/v0/",
       "message_id": "5ac3dd78-829e-4c7d-9139-a15adbb582cc",
       "timestamp": "2021-03-23T10:00:40.065Z"
   },
   "message": {
       "intent": {
           "provider": {
               "descriptor": {
                   "name": "Niddhi Diagnostics"
               }
           }
       }
   }
}
```
#### 2. Search by Diagnostic Facility ID
  User logs into an EUA and searches for a diagnostic facility by its unique facility ID.
  
  ```json
{
   "context": {
       "domain": "dhp:diagnostics",
       "country": "IND",
       "city": "std:080",
       "action": "search",
       "core_version": "0.7.1",
       "bap_id": "exampleapp.io",
       "bap_uri": "https://api.exampleapp.io/dhp/v0/",
       "message_id": "5ac3dd78-829e-4c7d-9139-a15adbb582cc",
       "timestamp": "2021-03-23T10:00:40.065Z"
   },
   "message": {
       "intent": {
           "provider": {
               "id": "2ac3dd78-829e-6c7d-9139-a15adbb582cc"
           }
       }
   }
}
```

  <code> *Comment: Provider Id has been used for denoting Facility Id* </code>

#### 3. Search by Diagnostic Facility Category (Lab/Imaging) 
  User logs into an EUA and searches for the diagnostic facility based on facility category. 

 ```json
{
   "context":{
      "domain":"dhp:diagnostics",
      "country":"IND",
      "city":"std:080",
      "action":"search",
      "core_version":"0.7.1",
      "bap_id":"exampleapp.io",
      "bap_uri":"https://api.exampleapp.io/dhp/v0/",
      "message_id":"5ac3dd78-829e-4c7d-9139-a15adbb582cc",
      "timestamp":"2021-03-23T10:00:40.065Z"
   },
   "message":{
      "intent":{
         "provider":{
            "categories":[
               {
                  "descriptor":{
                     "name":"Lab"
                  }
               },
               {
                  "descriptor":{
                     "name":"Imaging"
                  }
               }
            ]
         }
      }
   }
}
```
<code> *Comment: Diagnostic services can either be laboratory services (such as bacteriology, virology, hematology, parasitology, immunology, etc.) or Imaging Services ( e.g. MRI , CT Scan , X - Ray , etc.).* </code>

#### 4. Search by City 
User logs into an EUA and searches for diagnostic services in a city.


 ```json
{
   "context":{
      "domain":"dhp:diagnostics",
      "country":"IND",
      "city":"std:080",
      "action":"search",
      "core_version":"0.7.1",
      "bap_id":"exampleapp.io",
      "bap_uri":"https://api.exampleapp.io/dhp/v0/",
      "message_id":"5ac3dd78-829e-4c7d-9139-a15adbb582cc",
      "timestamp":"2021-03-23T10:00:40.065Z"
   }
}
```
<code> *Comment: The search for services in a city can be performed by sending the context body with the city value set to a particular city. No further message body needs to be sent. Based on this search query, the gateway will broadcast this search to all HSPAs in the city.* </code>

#### 5. Search by Diagnostic Test Name
User logs into an EUA and searches for diagnostic services based on diagnostic test name. 


 ```json
{
   "context": {
       "domain": "dhp:diagnostics",
       "country": "IND",
       "city": "std:080",
       "action": "search",
       "core_version": "0.7.1",
       "bap_id": "exampleapp.io",
       "bap_uri": "https://api.exampleapp.io/dhp/v0/",
       "message_id": "5ac3dd78-829e-4c7d-9139-a15adbb582cc",
       "timestamp": "2021-03-23T10:00:40.065Z"
   },
   "message": {
       "intent": {
           "item": {
               "descriptor": {
                   "name": "Blood Sugar Level"
               }
           }
       }
   }
}
```

#### 6. Search by Diagnostic Test Code 
User logs into an EUA and searches for diagnostic services based on diagnostic test code. 


 ```json
{
   "context": {
       "domain": "dhp:diagnostics",
       "country": "IND",
       "city": "std:080",
       "action": "search",
       "core_version": "0.7.1",
       "bap_id": "exampleapp.io",
       "bap_uri": "https://api.exampleapp.io/dhp/v0/",
       "message_id": "5ac3dd78-829e-4c7d-9139-a15adbb582cc",
       "timestamp": "2021-03-23T10:00:40.065Z"
   },
   "message": {
       "intent": {
           "item": {
              "descriptor": {
                   "code": "76629-5"
               }
           }
       }
   }
}
```
<code> *Comment: In this example LIONC code for Blood Sugar Level is used </code>

#### 7. Search by Diagnostic Facility Rating
 User logs into an EUA and searches for a diagnostic facility by its rating.
  
  ```json
{
   "context": {
       "domain": "dhp:diagnostics",
       "country": "IND",
       "city": "std:080",
       "action": "search",
       "core_version": "0.7.1",
       "bap_id": "exampleapp.io",
       "bap_uri": "https://api.exampleapp.io/dhp/v0/",
       "message_id": "5ac3dd78-829e-4c7d-9139-a15adbb582cc",
       "timestamp": "2021-03-23T10:00:40.065Z"
   },
   "message": {
       "intent": {
           "provider": {
                "rating" : 4
           }
       }
   }
}
```
#### 8. Search Diagnostic Test by passing multiple-parameters
User logs into the EUA and searches for the diagnostic service by passing more than one parameter for example, 
- The user can also select whether the user wants the specimen sample for lab test be collected by an agent At-Home. 
- The user can also search for nearby diagnostics services.

#### 8.1. Search by Lab Sample Collection: Walk-In, At-Home Collection
User logs into the EUA and selects whether the specimen sample collection would be At-Home Collection by the Agent or Walk-In.

##### AT-HOME-TEST
Request Body:
 ```json
{
   "context":{
      "domain":"dhp:diagnostics",
      "country":"IND",
      "city":"std:080",
      "action":"search",
      "core_version":"0.7.1",
      "bap_id":"exampleapp.io",
      "bap_uri":"https://api.exampleapp.io/dhp/v0/",
      "message_id":"5ac3dd78-829e-4c7d-9139-a15adbb582cc",
      "timestamp":"2021-03-23T10:00:40.065Z"
   },
   "message":{
      "intent":{
         "item":{
            "descriptor":{
               "name":"Blood Sugar Level"
            }
         },
         "fulfillment":{
             "type":"AT-HOME-TEST"
         }
      }
   }
}
```

##### WALK-IN
Request Body:
 ```json
{
   "context":{
      "domain":"dhp:diagnostics",
      "country":"IND",
      "city":"std:080",
      "action":"search",
      "core_version":"0.7.1",
      "bap_id":"exampleapp.io",
      "bap_uri":"https://api.exampleapp.io/dhp/v0/",
      "message_id":"5ac3dd78-829e-4c7d-9139-a15adbb582cc",
      "timestamp":"2021-03-23T10:00:40.065Z"
   },
   "message":{
      "intent":{
         "item":{
            "descriptor":{
               "name":"Blood Sugar Level"
            }
         },
            "fulfillment":{
                "type":"WALK-IN"
            }
         }
      }
}
```
#### 8.2. Search for Nearby Diagnostic Services
User logs into the EUA and searches for diagnostic services in his/her/their vicinity.

Request Body:
 ```json
{
   "context":{
      "domain":"dhp:diagnostics",
      "country":"IND",
      "city":"std:080",
      "action":"search",
      "core_version":"0.7.1",
      "bap_id":"exampleapp.io",
      "bap_uri":"https://api.exampleapp.io/dhp/v0/",
      "message_id":"5ac3dd78-829e-4c7d-9139-a15adbb582cc",
      "timestamp":"2021-03-23T10:00:40.065Z"
   },
   "message":{
      "intent":{
         "item":{
            "descriptor":{
               "name":"Blood Sugar Level"
            }
         },
   "fulfillment":{
      "end":{
         "location":{
            "gps":"12.4535445,77.9283792"
         }
      }
   }
 }
}
}
```

### On_Search Responses

#### 1. On_Search Response when an agent is assigned for at-home lab sample collection.
Let us consider a search query, where the user logs into the EUA and searches for a diagnostice service from a specific diagnostic facility and whether the user wants the specimen sample to be collected by the agent from home.  The response to this query will be sent via on_search and will contain all tests related to the diagnostic search made and whether the sample can be collected from the users home by an agent. 


 ```json
{
   "context":{
      "domain": "dhp:diagnostics",
      "country":"IND",
      "city":"std:080",
      "action":"on_search",
      "core_version": "0.7.1",
      "bap_id": "exampleapp.io/",
      "bap_uri": "https://api.exampleapp.io/dhp/v0/",
      "bpp_id": "examplehspa.io",
      "bpp_uri": "https://api.examplehspa.io/dhp/v0/",
      "message_id": "85a422c4-2867-4d72-b5f5-d31588e2f7c5",
      "timestamp": "2021-03-23T10:00:40.065Z"
   },
   "message":{
      "catalog":{
         "descriptor":{
            "name":"Example HSPA"
         },
         "providers":[
            {
               "id":"289edce4-d002-4962-b311-4c025e22b4f6",
               "descriptor":{
                  "name":"Niddhi Diagnostics Jayanagar"
               },
               "locations":[
                  {
                     "id":"niddhi-jaynagar",
                     "gps":"22.343434,77.4534353",
                     "address":{
                        "full":"Niddhi Diagnostics, Jayanagar, Bangalore, 560063"
                     }
                  }
               ]
            }
         ],
         "categories":[
            {
               "id":"lab",
               "descriptor":{
                  "name":"Lab"
               }
            }
         ],
         "items":[
            {
               "id":"1",
               "descriptor":{
                  "name":"HbA1c Test",
                  "code":"<code>"
               },
               "category_id":"lab",
               "fulfillment_id":"1",
               "price":{
                  "currency":"INR",
                  "value":"1000"
               },
               "quantity":{
                  "available":"1"
               }
            },
            {
               "id":"2",
               "descriptor":{
                  "name":"Fasting Blood Sugar Test",
                  "code":"<code>"
               },
               "category_id":"lab",
               "fulfillment_id":"1",
               "price":{
                  "currency":"INR",
                  "value":"1000"
               },
               "quantity":{
                  "available":"1"
               }
            },
            {
               "id":"3",
               "descriptor":{
                  "name":"Glucose Tolerance Test",
                  "code":"<code>"
               },
               "category_id":"lab",
               "fulfillment_id":"1",
               "price":{
                  "currency":"INR",
                  "value":"1400"
               },
               "quantity":{
                  "available":"1"
               }
            }
         ],
       "fulfillments":[
            {
               "id":"1",
               "type":"AT-HOME-TEST",
               "agent":{
                  "id":"6486",
                  "name":"Prashanth",
                  "gender":"male",
                  "image":"https://image/of/person.png"
               },
               "start":{
                  "time":{
                     "timestamp":"2022-04-20T08:00:00Z+5:30"
                  }
               },
               "end":{
                  "time":{
                     "timestamp":"2022-04-20T09:00:00Z+5:30"
                  }
               }
            },
            {
               "id":"2",
               "type":"AT-HOME-TEST",
               "agent":{
                  "id":"uhi://hpr?id=6486",
                  "name":"Shruthi",
                  "gender":"Female",
                  "image":"https://image/of/person.png"
               },
               "start":{
                  "time":{
                     "timestamp":"2022-04-20T08:00:00Z+5:30"
                  }
               },
               "end":{
                  "time":{
                     "timestamp":"2022-04-20T18:00:00Z+5:30"
                  }
               }
            }
         ]
      }
   }
}

```
#### 2. On_Search Response for a walk-in diagnostic service when an agent is not assigned any form of at-home lab sample collection

Response Body:
 ```json
{
   "context":{
      "domain": "dhp:diagnostics",
      "country":"IND",
      "city":"std:080",
      "action":"on_search",
      "core_version": "0.7.1",
      "bap_id": "exampleapp.io/",
      "bap_uri": "https://api.exampleapp.io/dhp/v0/",
      "bpp_id": "examplehspa.io",
      "bpp_uri": "https://api.examplehspa.io/dhp/v0/",
      "message_id": "85a422c4-2867-4d72-b5f5-d31588e2f7c5",
      "timestamp": "2021-03-23T10:00:40.065Z"
   },
   "message":{
      "catalog":{
         "descriptor":{
            "name":"Example HSPA"
         },
         "providers":[
            {
               "id":"289edce4-d002-4962-b311-4c025e22b4f6",
               "descriptor":{
                  "name":"Niddhi Diagnostics Jayanagar"
               },
               "locations":[
                  {
                     "id":"niddhi-jaynagar",
                     "gps":"22.343434,77.4534353",
                     "address":{
                        "full":"Niddhi Diagnostics, Jayanagar, Bangalore, 560063"
                     }
                  }
               ]
            }
         ],
         "categories":[
            {
               "id":"lab",
               "descriptor":{
                  "name":"Lab"
               }
            }
         ],
         "items":[
            {
               "id":"1",
               "descriptor":{
                  "name":"A1c Test",
                  "code":"<code>"
               },
               "category_id":"lab",
               "fulfillment_id":"1",
               "price":{
                  "currency":"INR",
                  "value":"1000"
               },
               "quantity":{
                  "available":"1"
               }
            },
            {
               "id":"2",
               "descriptor":{
                  "name":"Fasting Blood Sugar Test",
                  "code":"<code>"
               },
               "category_id":"lab",
               "fulfillment_id":"1",
               "price":{
                  "currency":"INR",
                  "value":"1000"
               },
               "quantity":{
                  "available":"1"
               }
            },
            {
               "id":"3",
               "descriptor":{
                  "name":"Glucose Tolerance Test",
                  "code":"<code>"
               },
               "category_id":"lab",
               "fulfillment_id":"1",
               "price":{
                  "currency":"INR",
                  "value":"1400"
               },
               "quantity":{
                  "available":"1"
               }
            }
         ],
         "fulfillments":[
            {
               "id":"1",
               "type":"WALK-IN",
               "start":{
                  "time":{
                     "timestamp":"2022-04-20T08:00:00Z+5:30"
                  }
               },
               "end":{
                  "time":{
                     "timestamp":"2022-04-20T09:00:00Z+5:30"
                  }
               }
            }
         ]
      }
   }
}
```
## Order Flows
Once the user is aware of the diagnostic services available, he/she/they can build an order for one or more services using the following APIs.

### Select
Request Body:
``` json
{
  "context": {
     "domain": "dhp:diagnostics",
      "country":"IND",
      "city":"std:080",
      "action":"select",
      "core_version": "0.7.1",
      "bap_id": "exampleapp.io/",
      "bap_uri": "https://api.exampleapp.io/dhp/v0/",
      "bpp_id": "examplehspa.io",
      "bpp_uri": "https://api.examplehspa.io/dhp/v0/",
      "message_id": "85a422c4-2867-4d72-b5f5-d31588e2f7c5",
      "timestamp": "2021-03-23T10:00:40.065Z"
  },
  "message": {
    "order": {
     "provider": {
        "id": "289edce4-d002-4962-b311-4c025e22b4f6"
      },
      "items": [
        {
          "id": "2",
          "fulfillment_id": "2"
        }
      ]
    }
  }
}
```

#### Add/Remove offer in cart
User logs into the EUA and adds/remove offer in cart

Request Body:
``` json
	{
		"context": {
			"domain": "dhp:diagnostics",
			"country": "IND",
			"city": "std:080",
			"action": "select",
			"core_version": "0.7.1",
			"bap_id": "exampleapp.io/",
			"bap_uri": "https://api.exampleapp.io/dhp/v0/",
			"bpp_id": "examplehspa.io",
			"bpp_uri": "https://api.examplehspa.io/dhp/v0/",
			"message_id": "85a422c4-2867-4d72-b5f5-d31588e2f7c5",
			"timestamp": "2021-03-23T10:00:40.065Z"
		},
		"message": {
			"order": {
				"provider": {
					"id": "289edce4-d002-4962-b311-4c025e22b4f6"
				},
				"offers": [{
					"id": "offer_1"
				}]
			}
		}
	}

```

### On_Select
#### On_Select: Receive a quote for the diagnostic service selected from the catalogue. 
- For At-Home sample collection.

Response Body:

 ```json
{
"context": {
     "domain": "dhp:diagnostics",
     "country":"IND",
     "city":"std:080",
     "action":"on_select",
     "core_version": "0.7.1",
     "bap_id": "exampleapp.io/",
     "bap_uri": "https://api.exampleapp.io/dhp/v0/",
     "bpp_id": "examplehspa.io",
     "bpp_uri": "https://api.examplehspa.io/dhp/v0/",
     "message_id": "85a422c4-2867-4d72-b5f5-d31588e2f7c5",
     "timestamp": "2021-03-23T10:00:40.065Z"
   },
   "message": {
   	"order": {
   		"descriptor": {
   			"name": "Example HSPA"
   		},
   		"provider": {
   			"id": "289edce4-d002-4962-b311-4c025e22b4f6",
   			"descriptor": {
   				"name": "Niddhi Diagnostics Jayanagar"
   			},
   			"locations": [{
   				"id": "niddhi-jaynagar",
   				"gps": "22.343434,77.4534353",
   				"address": {
   					"full": "Niddhi Diagnostics, Jayanagar, Bangalore, 560063"
   				}
   			}]
   		},
   		"categories": [{
   			"id": "lab",
   			"descriptor": {
   				"name": "Lab"
   			}
   		}],
   		"items": [{
   			"id": "2",
   			"descriptor": {
   				"name": "Fasting Blood Sugar Test",
   				"code": "<code>"
   			},
   			"category_id": "lab",
   			"fulfillment_id": "2",
   			"price": {
   				"currency": "INR",
   				"value": "1000"
   			},
   			"quantity": {
   				"available": "1"
   			}
   		}],
   		"fulfillments": [{
   			"id": "2",
   			"type": "AT-HOME-TEST",
   			"agent": {
   				"id": "uhi://hpr?id=6486",
   				"name": "Shruthi",
   				"gender": "Female",
   				"image": "https://image/of/person.png"
   			},
   			"start": {
   				"time": {
   					"timestamp": "2022-04-20T08:00:00Z+5:30"
   				}
   			},
   			"end": {
   				"time": {
   					"timestamp": "2022-04-20T18:00:00Z+5:30"
   				}
   			}
   		}],
   		"quote": {
   			"price": {
   				"value": "1500",
   				"currency": "INR"
   			},
   			"breakup": [{
   					"title": "Fasting Blood Sugar Test",
   					"price": {
   						"value": "1000",
   						"currency": "INR"
   					}
   				},
   				{
   					"title": "CGST @ 5%",
   					"price": {
   						"value": "50",
   						"currency": "INR"
   					}
   				},
   				{
   					"title": "SGST @ 5%",
   					"price": {
   						"value": "50",
   						"currency": "INR"
   					}
   				},
   				{
   					"title": "At-HOME Test Fee",
   					"price": {
   						"value": "400",
   						"currency": "INR"
   					}
   				}
   			]
   		}
   	}
   }
}
```

#### On_Select: Receive a quote for the diagnostic service selected from the catalogue. 
- For a Walk-In diagnostic service.

Response Body:
``` json
{
	"context": {
		    "domain": "dhp:diagnostics",
                    "country":"IND",
                    "city":"std:080",
                    "action":"on_select",
                    "core_version": "0.7.1",
                    "bap_id": "exampleapp.io/",
                    "bap_uri": "https://api.exampleapp.io/dhp/v0/",
                    "bpp_id": "examplehspa.io",
                    "bpp_uri": "https://api.examplehspa.io/dhp/v0/",
                    "message_id": "85a422c4-2867-4d72-b5f5-d31588e2f7c5",
                    "timestamp": "2021-03-23T10:00:40.065Z"
	},
	"message": {
		"order": {
			"descriptor": {
				"name": "Example HSPA"
			},
			"provider": {
				"id": "289edce4-d002-4962-b311-4c025e22b4f6",
				"descriptor": {
					"name": "Niddhi Diagnostics Jayanagar"
				},
				"locations": [{
					"id": "niddhi-jaynagar",
					"gps": "22.343434,77.4534353",
					"address": {
						"full": "Niddhi Diagnotics, Jayanagar, Bangalore, 560063"
					}
				}]
			},
			"categories": [{
				"id": "lab",
				"descriptor": {
					"name": "Lab"
				}
			}],
			"items": [{
				"id": "2",
				"descriptor": {
					"name": "Fasting Blood Sugar Test",
					"code": "<code>"
				},
				"category_id": "lab",
				"fulfillment_id": "1",
				"price": {
					"currency": "INR",
					"value": "1000"
				},
				"quantity": {
					"available": "1"
				}
			}],
			"fulfillments": [{
				"id": "1",
				"type": "WALK-IN",
				"start": {
					"time": {
						"timestamp": "2022-04-20T08:00:00Z+5:30"
					}
				},
				"end": {
					"time": {
						"timestamp": "2022-04-20T18:00:00Z+5:30"
					}
				}
			}],
			"quote": {
				"price": {
					"value": "1100",
					"currency": "INR"
				},
				"breakup": [{
						"title": "Fasting Blood Sugar Test",
						"price": {
							"value": "1000",
							"currency": "INR"
						}
					},
					{
						"title": "CGST @ 5%",
						"price": {
							"value": "50",
							"currency": "INR"
						}
					},
					{
						"title": "SGST @ 5%",
						"price": {
							"value": "50",
							"currency": "INR"
						}
					}
				]
			}
		}
	}
}
```
### Init 
#### Book diagnostic appointment with patient details & billing details for WALK-IN where user location information is not required.

The user accepts the quote and initialises the order by providing patient/customer and billing details.

Request Body: 

``` json
{
	"context": {
		"domain": "dhp:diagnostics",
		"country": "IND",
		"city": "std:080",
		"action": "init",
		"core_version": "0.7.1",
		"bap_id": "exampleapp.io/",
		"bap_uri": "https://api.exampleapp.io/dhp/v0/",
		"bpp_id": "examplehspa.io",
		"bpp_uri": "https://api.examplehspa.io/dhp/v0/",
		"message_id": "85a422c4-2867-4d72-b5f5-d31588e2f7c5",
		"timestamp": "2021-03-23T10:00:40.065Z"
	},
	"message": {
		"order": {
			"provider": {
				"id": "289edce4-d002-4962-b311-4c025e22b4f6"
			},
			"items": [{
				"id": "2",
				"fulfillment_id": "2"
			}],


			"billing": {
				"name": "Ankita Dev",
				"address": {
					"door": "123A",
					"name": "Datya Apartments",
					"locality": "Jayanagar",
					"city": "bangalore",
					"state": "Karnataka",
					"country": "India",
					"area_code": "560036"
				},
				"email": "billed@example.com",
				"phone": "+919876543210",
				"fulfillment": {
					"customer": {
						"id": "61-8787-9274-4422",
						"cred": "example@ndhm"
					}
				}
			}

		}
	}


}
```


#### Book diagnostic appointment with patient, location & billing details for AT-HOME where user location information is required.

Request Body:
``` json
{
	"context": {
		"domain": "dhp:diagnostics",
		"country": "IND",
		"city": "std:080",
		"action": "init",
		"core_version": "0.7.1",
		"bap_id": "exampleapp.io/",
		"bap_uri": "https://api.exampleapp.io/dhp/v0/",
		"bpp_id": "examplehspa.io",
		"bpp_uri": "https://api.examplehspa.io/dhp/v0/",
		"message_id": "85a422c4-2867-4d72-b5f5-d31588e2f7c5",
		"timestamp": "2021-03-23T10:00:40.065Z"
	},
	"message": {
		"order": {
			"provider": {
				"id": "289edce4-d002-4962-b311-4c025e22b4f6"
			},
			"items": [{
				"id": "2",
				"fulfillment_id": "2"
			}],


			"billing": {
				"name": "Ankita Dev",
				"address": {
					"door": "123A",
					"name": "Datya Apartments",
					"locality": "Jayanagar",
					"city": "bangalore",
					"state": "Karnataka",
					"country": "India",
					"area_code": "560036"
				},
				"email": "billed@example.com",
				"phone": "+919876543210",
				"fulfillment": {
				    "id": "2",
					"type": "AT-HOME",
					"tracking": false,
					"customer": {
						"id": "61-8787-9274-4422",
						"cred": "example@ndhm"
					},
					"start": {
						"location": {
							"id": "niddhi-diagnostic",
							"descriptor": {
								"name": "Niddhi Diagnostic Jainagar"
							},
							"gps": "12.9349377,77.6055586"
						},
						"time": {
							"range": {
								"start": "2021-06-18T07:09:30.000Z",
								"end": "2021-06-18T07:10:30.000Z"
							}
						}

					},
					"end": {
						"location": {
							"gps": "12.914028, 77.638698",
							"address": {
								"door": "21A",
								"name": "ABC Apartments",
								"locality": "HSR Layout",
								"city": "Bengaluru",
								"state": "Karnataka",
								"country": "India",
								"area_code": "560102"
							}
						},
						"time": {
							"range": {
								"start": "2021-06-18T07:11:36.212Z",
								"end": "2021-06-18T07:12:36.212Z"
							}
						}

					}
				}
			}

		}
	}

}
```
### On_Init 
#### Send payment & order terms for booking the diagnostic service using online payment method.

Response Body:

``` json
{
	"context": {
		"domain": "dhp:diagnostics",
		"country": "IND",
		"city": "std:080",
		"action": "on_init",
		"core_version": "0.7.1",
		"bap_id": "exampleapp.io/",
		"bap_uri": "https://api.exampleapp.io/dhp/v0/",
		"bpp_id": "examplehspa.io",
		"bpp_uri": "https://api.examplehspa.io/dhp/v0/",
		"message_id": "85a422c4-2867-4d72-b5f5-d31588e2f7c5",
		"timestamp": "2021-03-23T10:00:40.065Z"
	},
	"message": {
		"order": {
			"id": "e0e0363d-78ed-4532-a641-6a5a8942bea9",
			"state": "INVOICED",
			"descriptor": {
				"name": "Example HSPA"
			},
			"provider": {
				"id": "289edce4-d002-4962-b311-4c025e22b4f6",
				"descriptor": {
					"name": "Niddhi Diagnostics Jayanagar"
				},
				"locations": [{
					"id": "niddhi-jaynagar",
					"gps": "22.343434,77.4534353",
					"address": {
						"full": "Niddhi Diagnostics, Jayanagar, Bangalore, 560063"
					}
				}]
			},
			"categories": [{
				"id": "lab",
				"descriptor": {
					"name": "Lab"
				}
			}],
			"items": [{
				"id": "2",
				"descriptor": {
					"name": "Fasting Blood Sugar Test",
					"code": "<code>"
				},
				"category_id": "lab",
				"fulfillment_id": "2",
				"price": {
					"currency": "INR",
					"value": "1000"
				},
				"quantity": {
					"available": "1"
				}
			}],
			"fulfillments": [{
				"id": "2",
				"type": "AT-HOME-TEST",
				"tracking": false,
				"agent": {
					"id": "uhi://hpr?id=6486",
					"name": "Shruthi",
					"gender": "Female",
					"image": "https://image/of/person.png"
				},
				"start": {
					"location": {
						"id": "niddhi-diagnostic",
						"descriptor": {
							"name": "Niddhi Diagnostic Jainagar"
						},
						"gps": "12.9349377,77.6055586"
					},
					"time": {
						"timestamp": "2022-04-20T08:00:00Z+5:30"
					}
				},
				"end": {
					"location": {
						"gps": "12.914028, 77.638698",
						"address": {
							"door": "21A",
							"name": "ABC Apartments",
							"locality": "HSR Layout",
							"city": "Bengaluru",
							"state": "Karnataka",
							"country": "India",
							"area_code": "560102"
						}
					},
					"time": {
						"timestamp": "2022-04-20T18:00:00Z+5:30"
					}
				},
				"customer": {
					"id": "61-8787-9274-4422",
					"cred": "example@ndhm"
				},
				"contact": {
					"email": "billed@example.com",
					"phone": "+919876543210"

				}

			}],
			"quote": {
				"price": {
					"value": "1500",
					"currency": "INR"
				},
				"breakup": [{
						"title": "Fasting Blood Sugar Test",
						"price": {
							"value": "1000",
							"currency": "INR"
						}
					},
					{
						"title": "CGST @ 5%",
						"price": {
							"value": "50",
							"currency": "INR"
						}
					},
					{
						"title": "SGST @ 5%",
						"price": {
							"value": "50",
							"currency": "INR"
						}
					},
					{
						"title": "At-HOME Test Fee",
						"price": {
							"value": "400",
							"currency": "INR"
						}
					}
				],
				"billing": {
					"name": "Ankita Dev",
					"address": {
						"door": "123A",
						"name": "Datya Apartments",
						"locality": "Jayanagar",
						"city": "bangalore",
						"state": "Karnataka",
						"country": "India",
						"area_code": "560036"
					},
					"email": "billed@example.com",
					"phone": "+919876543210"
				},
				"payment": {
					"uri": "https://api.bpp.com/pay?amt=INR:1500&txn_id=ksh87yriuro34iyr3p4&mode=upi&vpa=bpp@upi",
					"tl_method": "http/get",
					"params": {
						"transaction_id": "ksh87yriuro34iyr3p4",
						"amount": "1500",
						"mode": "upi",
						"vpa": "bpp@upi"
					},
					"type": "ON-ORDER",
					"status": "PENDING"
				}
			}
		}
	}
}
```
#### Send payment & order terms for the diagnostic service(Cash On Fulfillment)

Response Body:

``` json
{
	"context": {
		"domain": "dhp:diagnostics",
		"country": "IND",
		"city": "std:080",
		"action": "on_init",
		"core_version": "0.7.1",
		"bap_id": "exampleapp.io/",
		"bap_uri": "https://api.exampleapp.io/dhp/v0/",
		"bpp_id": "examplehspa.io",
		"bpp_uri": "https://api.examplehspa.io/dhp/v0/",
		"message_id": "85a422c4-2867-4d72-b5f5-d31588e2f7c5",
		"timestamp": "2021-03-23T10:00:40.065Z"
	},
	"message": {
		"order": {
			"id": "e0e0363d-78ed-4532-a641-6a5a8942bea9",
			"provider": {
				"id": "289edce4-d002-4962-b311-4c025e22b4f6",
				"descriptor": {
					"name": "Niddhi Diagnostics Jayanagar"
				},
				"locations": [{
					"id": "niddhi-jaynagar",
					"gps": "22.343434,77.4534353",
					"address": {
						"full": "Niddhi Diagnostics, Jayanagar, Bangalore, 560063"
					}
				}]
			},
			"categories": [{
				"id": "lab",
				"descriptor": {
					"name": "Lab"
				}
			}],
			"items": [{
				"id": "2",
				"descriptor": {
					"name": "Fasting Blood Sugar Test",
					"code": "<code>"
				},
				"category_id": "lab",
				"fulfillment_id": "2",
				"price": {
					"currency": "INR",
					"value": "1000"
				},
				"quantity": {
					"available": "1"
				}
			}],
			"fulfillments": [{
				"id": "2",
				"type": "AT-HOME-TEST",
				"tracking": false,
				"agent": {
					"id": "uhi://hpr?id=6486",
					"name": "Shruthi",
					"gender": "Female",
					"image": "https://image/of/person.png"
				},
				"start": {
					"location": {
						"id": "niddhi-diagnostic",
						"descriptor": {
							"name": "Niddhi Diagnostic Jainagar"
						},
						"gps": "12.9349377,77.6055586"
					},
					"time": {
						"timestamp": "2022-04-20T08:00:00Z+5:30"
					}
				},
				"end": {
					"location": {
						"gps": "12.914028, 77.638698",
						"address": {
							"door": "21A",
							"name": "ABC Apartments",
							"locality": "HSR Layout",
							"city": "Bengaluru",
							"state": "Karnataka",
							"country": "India",
							"area_code": "560102"
						}
					},
					"time": {
						"timestamp": "2022-04-20T18:00:00Z+5:30"
					}
				},
				"customer": {
					"id": "61-8787-9274-4422",
					"cred": "example@ndhm"
				},
				"contact": {
					"email": "billed@example.com",
					"phone": "+919876543210"

				}

			}],
			"quote": {
				"price": {
					"value": "1500",
					"currency": "INR"
				},
				"breakup": [{
						"title": "Fasting Blood Sugar Test",
						"price": {
							"value": "1000",
							"currency": "INR"
						}
					},
					{
						"title": "CGST @ 5%",
						"price": {
							"value": "50",
							"currency": "INR"
						}
					},
					{
						"title": "SGST @ 5%",
						"price": {
							"value": "50",
							"currency": "INR"
						}
					},
					{
						"title": "At-HOME Test Fee",
						"price": {
							"value": "400",
							"currency": "INR"
						}
					}
				],
				"billing": {
					"name": "Ankita Dev",
					"address": {
						"door": "123A",
						"name": "Datya Apartments",
						"locality": "Jayanagar",
						"city": "bangalore",
						"state": "Karnataka",
						"country": "India",
						"area_code": "560036"
					},
					"email": "billed@example.com",
					"phone": "+919876543210"
				},
				"payment": {
					"type": "ON-FULFILLMENT",
					"params": {
						"amount": "1500",
						"currency": "INR"
					},
					"status": "NOT-PAID"
				}
			}
		}
	}
}
```

### Confirm 
#### Confirm the diagnostic test with the provided order & payment terms
User accepts the payment and related terms and confirms the order through the EUA.

Request Body:
``` json
{
	"context": {
		"domain": "dhp:diagnostics",
		"country": "IND",
		"city": "std:080",
		"action": "confirm",
		"core_version": "0.7.1",
		"bap_id": "exampleapp.io/",
		"bap_uri": "https://api.exampleapp.io/dhp/v0/",
		"bpp_id": "examplehspa.io",
		"bpp_uri": "https://api.examplehspa.io/dhp/v0/",
		"message_id": "85a422c4-2867-4d72-b5f5-d31588e2f7c5",
		"timestamp": "2021-03-23T10:00:40.065Z"
	},
	"message": {
		"order": {
			"id": "e0e0363d-78ed-4532-a641-6a5a8942bea9",
			"provider": {
				"id": "289edce4-d002-4962-b311-4c025e22b4f6"
			},

			"items": [{
				"id": "2",
				"descriptor": {
					"name": "Fasting Blood Sugar Test",
					"code": "<code>"
				},
				"fulfillment_id": "2",
				"price": {
					"currency": "INR",
					"value": "1000"
				},
				"quantity": {
					"available": "1"
				}
			}],

			"quote": {
				"price": {
					"value": "1500",
					"currency": "INR"
				},
				"breakup": [{
						"title": "Fasting Blood Sugar Test",
						"price": {
							"value": "1000",
							"currency": "INR"
						}
					},
					{
						"title": "CGST @ 5%",
						"price": {
							"value": "50",
							"currency": "INR"
						}
					},
					{
						"title": "SGST @ 5%",
						"price": {
							"value": "50",
							"currency": "INR"
						}
					},
					{
						"title": "At-HOME Test Fee",
						"price": {
							"value": "400",
							"currency": "INR"
						}
					}
				],
				"billing": {
					"name": "Ankita Dev",
					"address": {
						"door": "123A",
						"name": "Datya Apartments",
						"locality": "Jayanagar",
						"city": "bangalore",
						"state": "Karnataka",
						"country": "India",
						"area_code": "560036"
					},
					"email": "billed@example.com",
					"phone": "+919876543210"
				},
				"payment": {
					"type": "ON-FULFILLMENT",
					"params": {
						"amount": "1500",
						"currency": "INR"
					},
					"status": "NOT-PAID"
				}
			}
		}
	}
}
```

### On_Confirm 
#### Confirmation of diagnostice service order

The HSPA confirms the diagnostic service order and creates an order ID.

Response Body:

``` json
{
	"context": {
		"domain": "dhp:diagnostics",
		"country": "IND",
		"city": "std:080",
		"action": "on_confirm",
		"core_version": "0.7.1",
		"bap_id": "exampleapp.io/",
		"bap_uri": "https://api.exampleapp.io/dhp/v0/",
		"bpp_id": "examplehspa.io",
		"bpp_uri": "https://api.examplehspa.io/dhp/v0/",
		"message_id": "85a422c4-2867-4d72-b5f5-d31588e2f7c5",
		"timestamp": "2021-03-23T10:00:40.065Z"
	},
	"message": {
		"order": {
			"id": "e0e0363d-78ed-4532-a641-6a5a8942bea9",
			"state": "BOOKED",
			"provider": {
				"id": "289edce4-d002-4962-b311-4c025e22b4f6",
				"descriptor": {
					"name": "Niddhi Diagnostics Jayanagar"
				},
				"locations": [{
					"id": "niddhi-jaynagar",
					"gps": "22.343434,77.4534353",
					"address": {
						"full": "Niddhi Diagnostics, Jayanagar, Bangalore, 560063"
					}
				}]
			},
			"categories": [{
				"id": "lab",
				"descriptor": {
					"name": "Lab"
				}
			}],
			"items": [{
				"id": "2",
				"descriptor": {
					"name": "Fasting Blood Sugar Test",
					"code": "<code>"
				},
				"category_id": "lab",
				"fulfillment_id": "2",
				"price": {
					"currency": "INR",
					"value": "1000"
				},
				"quantity": {
					"available": "1"
				}
			}],
			"fulfillments": [{
				"id": "2",
				"type": "AT-HOME-TEST",
				"tracking": false,
				"agent": {
					"id": "uhi://hpr?id=6486",
					"name": "Shruthi",
					"gender": "Female",
					"image": "https://image/of/person.png"
				},
				"start": {
					"location": {
						"id": "niddhi-diagnostic",
						"descriptor": {
							"name": "Niddhi Diagnostic Jainagar"
						},
						"gps": "12.9349377,77.6055586"
					},
					"time": {
						"timestamp": "2022-04-20T08:00:00Z+5:30"
					}
				},
				"end": {
					"location": {
						"gps": "12.914028, 77.638698",
						"address": {
							"door": "21A",
							"name": "ABC Apartments",
							"locality": "HSR Layout",
							"city": "Bengaluru",
							"state": "Karnataka",
							"country": "India",
							"area_code": "560102"
						}
					},
					"time": {
						"timestamp": "2022-04-20T18:00:00Z+5:30"
					}
				},
				"customer": {
					"id": "61-8787-9274-4422",
					"cred": "example@ndhm"
				},
				"contact": {
					"email": "billed@example.com",
					"phone": "+919876543210"

				}

			}],
			"quote": {
				"price": {
					"value": "1500",
					"currency": "INR"
				},
				"breakup": [{
						"title": "Fasting Blood Sugar Test",
						"price": {
							"value": "1000",
							"currency": "INR"
						}
					},
					{
						"title": "CGST @ 5%",
						"price": {
							"value": "50",
							"currency": "INR"
						}
					},
					{
						"title": "SGST @ 5%",
						"price": {
							"value": "50",
							"currency": "INR"
						}
					},
					{
						"title": "At-HOME Test Fee",
						"price": {
							"value": "400",
							"currency": "INR"
						}
					}
				],
				"billing": {
					"name": "Ankita Dev",
					"address": {
						"door": "123A",
						"name": "Datya Apartments",
						"locality": "Jayanagar",
						"city": "bangalore",
						"state": "Karnataka",
						"country": "India",
						"area_code": "560036"
					},
					"email": "billed@example.com",
					"phone": "+919876543210"
				},
				"payment": {
					"type": "ON-FULFILLMENT",
					"params": {
						"amount": "1500",
						"currency": "INR"
					},
					"status": "NOT-PAID"
				}
			}
		}
	}
}
```

### Status
User logs into the EUA to view the status of the order.

Request Body:
``` json
{
	"context": {
		"domain": "dhp:diagnostics",
		"country": "IND",
		"city": "std:080",
		"action": "status",
		"core_version": "0.7.1",
		"bap_id": "exampleapp.io/",
		"bap_uri": "https://api.exampleapp.io/dhp/v0/",
		"bpp_id": "examplehspa.io",
		"bpp_uri": "https://api.examplehspa.io/dhp/v0/",
		"message_id": "85a422c4-2867-4d72-b5f5-d31588e2f7c5",
		"timestamp": "2021-03-23T10:00:40.065Z"
	},
	"message": {
		"order": {
			"id": "e0e0363d-78ed-4532-a641-6a5a8942bea9",
			"provider": {
				"id": "289edce4-d002-4962-b311-4c025e22b4f6"
			}
		}
	}
}


``` 
### On_Status
The HSPA returns the status of the order.
Response Body:

``` json
{
	"context": {
		"domain": "dhp:diagnostics",
		"country": "IND",
		"city": "std:080",
		"action": "on_status",
		"core_version": "0.7.1",
		"bap_id": "exampleapp.io/",
		"bap_uri": "https://api.exampleapp.io/dhp/v0/",
		"bpp_id": "examplehspa.io",
		"bpp_uri": "https://api.examplehspa.io/dhp/v0/",
		"message_id": "85a422c4-2867-4d72-b5f5-d31588e2f7c5",
		"timestamp": "2021-03-23T10:00:40.065Z"
	},
	"message": {
		"order": {
			"id": "e0e0363d-78ed-4532-a641-6a5a8942bea9",
			"state": "BOOKED",
			"provider":{
				"id": "289edce4-d002-4962-b311-4c025e22b4f6",
				"descriptor": {
					"name": "Niddhi Diagnostics Jayanagar"
				},
				"locations": [{
					"id": "niddhi-jaynagar",
					"gps": "22.343434,77.4534353",
					"address": {
						"full": "Niddhi Diagnostics, Jayanagar, Bangalore, 560063"
					}
				}]
			},
			"categories": [{
				"id": "lab",
				"descriptor": {
					"name": "Lab"
				}
			}],
			"items": [{
				"id": "2",
				"descriptor": {
					"name": "Fasting Blood Sugar Test",
					"code": "<code>"
				},
				"category_id": "lab",
				"fulfillment_id": "2",
				"price": {
					"currency": "INR",
					"value": "1000"
				},
				"quantity": {
					"available": "1"
				}
			}],
			"fulfillments": [{
				"id": "2",
				"type": "AT-HOME-TEST",
				"tracking": false,
				"agent": {
					"id": "uhi://hpr?id=6486",
					"name": "Shruthi",
					"gender": "Female",
					"image": "https://image/of/person.png"
				},
				"start": {
					"location": {
						"id": "niddhi-diagnostic",
						"descriptor": {
							"name": "Niddhi Diagnostic Jainagar"
						},
						"gps": "12.9349377,77.6055586"
					},
					"time": {
						"timestamp": "2022-04-20T08:00:00Z+5:30"
					}
				},
				"end": {
					"location": {
						"gps": "12.914028, 77.638698",
						"address": {
							"door": "21A",
							"name": "ABC Apartments",
							"locality": "HSR Layout",
							"city": "Bengaluru",
							"state": "Karnataka",
							"country": "India",
							"area_code": "560102"
						}
					},
					"time": {
						"timestamp": "2022-04-20T18:00:00Z+5:30"
					}
				},
				"customer": {
					"id": "61-8787-9274-4422",
					"cred": "example@ndhm"
				},
				"contact": {
					"email": "billed@example.com",
					"phone": "+919876543210"

				}

			}],
			"quote": {
				"price": {
					"value": "1500",
					"currency": "INR"
				},
				"breakup": [{
						"title": "Fasting Blood Sugar Test",
						"price": {
							"value": "1000",
							"currency": "INR"
						}
					},
					{
						"title": "CGST @ 5%",
						"price": {
							"value": "50",
							"currency": "INR"
						}
					},
					{
						"title": "SGST @ 5%",
						"price": {
							"value": "50",
							"currency": "INR"
						}
					},
					{
						"title": "At-HOME Test Fee",
						"price": {
							"value": "400",
							"currency": "INR"
						}
					}
				],
				"billing": {
					"name": "Ankita Dev",
					"address": {
						"door": "123A",
						"name": "Datya Apartments",
						"locality": "Jayanagar",
						"city": "bangalore",
						"state": "Karnataka",
						"country": "India",
						"area_code": "560036"
					},
					"email": "billed@example.com",
					"phone": "+919876543210"
				},
				"payment": {
					"type": "ON-FULFILLMENT",
					"params": {
						"amount": "1500",
						"currency": "INR"
					},
					"status": "NOT-PAID"
				}
			}
		}
	}
}
```
### Rating 
#### Rating Diagnostic Service Provider
User can rate the diagnostic service provider using EUA.

Request Body:
``` json

{
	"context": {
		"domain": "dhp:diagnostics",
		"country": "IND",
		"city": "std:080",
		"action": "rating",
		"core_version": "0.7.1",
		"bap_id": "exampleapp.io/",
		"bap_uri": "https://api.exampleapp.io/dhp/v0/",
		"bpp_id": "examplehspa.io",
		"bpp_uri": "https://api.examplehspa.io/dhp/v0/",
		"message_id": "85a422c4-2867-4d72-b5f5-d31588e2f7c5",
		"timestamp": "2021-03-23T10:00:40.065Z"
	},
	"message": {
		"rating_category": "provider",
		"value": 5,
		"provider": {
			"id": "289edce4-d002-4962-b311-4c025e22b4f6"
		}
	}
}
```

### On_Rating Acknowledgement returned by HSPA

Response Body:

``` json

{
	"context": {
		"domain": "dhp:diagnostics",
		"country": "IND",
		"city": "std:080",
		"action": "on_rating",
		"core_version": "0.7.1",
		"bap_id": "exampleapp.io/",
		"bap_uri": "https://api.exampleapp.io/dhp/v0/",
		"bpp_id": "examplehspa.io",
		"bpp_uri": "https://api.examplehspa.io/dhp/v0/",
		"message_id": "85a422c4-2867-4d72-b5f5-d31588e2f7c5",
		"timestamp": "2021-03-23T10:00:40.065Z"
	},
       "message": {
        "rating_ack": true
    }
}

```
### Cancel
#### Cancellation of Order
User logs into the EUA to Cancel order using order ID.

Request Body:

``` json

{
	"context": {
		"domain": "dhp:diagnostics",
		"country": "IND",
		"city": "std:080",
		"action": "cancel",
		"core_version": "0.7.1",
		"bap_id": "exampleapp.io/",
		"bap_uri": "https://api.exampleapp.io/dhp/v0/",
		"bpp_id": "examplehspa.io",
		"bpp_uri": "https://api.examplehspa.io/dhp/v0/",
		"message_id": "85a422c4-2867-4d72-b5f5-d31588e2f7c5",
		"timestamp": "2021-03-23T10:00:40.065Z"
	},
	"message": {
		"order": {
			"id": "e0e0363d-78ed-4532-a641-6a5a8942bea9",
			"provider": {
				"id": "289edce4-d002-4962-b311-4c025e22b4f6"
			}
		}
	}
}
```
#### Cancellation with Reason
User logs into the EUA to cancel order with reason.

Request Body:
``` json

{
	"context": {
		"domain": "dhp:diagnostics",
		"country": "IND",
		"city": "std:080",
		"action": "cancel",
		"core_version": "0.7.1",
		"bap_id": "exampleapp.io/",
		"bap_uri": "https://api.exampleapp.io/dhp/v0/",
		"bpp_id": "examplehspa.io",
		"bpp_uri": "https://api.examplehspa.io/dhp/v0/",
		"message_id": "85a422c4-2867-4d72-b5f5-d31588e2f7c5",
		"timestamp": "2021-03-23T10:00:40.065Z"
	},
	"message": {
		"cancellation_reason_id": "reason_3",
		"order": {
			"id": "e0e0363d-78ed-4532-a641-6a5a8942bea9",
			"provider": {
				"id": "289edce4-d002-4962-b311-4c025e22b4f6"
			}
		}
	}
}

```
### On_Cancel
HSPA returns cancelled order information.

Response Body:

``` json

{
	"context": {
		"domain": "dhp:diagnostics",
		"country": "IND",
		"city": "std:080",
		"action": "on_cancel",
		"core_version": "0.7.1",
		"bap_id": "exampleapp.io/",
		"bap_uri": "https://api.exampleapp.io/dhp/v0/",
		"bpp_id": "examplehspa.io",
		"bpp_uri": "https://api.examplehspa.io/dhp/v0/",
		"message_id": "85a422c4-2867-4d72-b5f5-d31588e2f7c5",
		"timestamp": "2021-03-23T10:00:40.065Z"
	},
	"message": {
		"order": {
			"id": "e0e0363d-78ed-4532-a641-6a5a8942bea9",
			"state": "CANCELLED",
			"provider": {
				"id": "289edce4-d002-4962-b311-4c025e22b4f6",
				"descriptor": {
					"name": "Niddhi Diagnostics Jayanagar"
				},
				"locations": [{
					"id": "niddhi-jaynagar",
					"gps": "22.343434,77.4534353",
					"address": {
						"full": "Niddhi Diagnostics, Jayanagar, Bangalore, 560063"
					}
				}]
			},
			"categories": [{
				"id": "lab",
				"descriptor": {
					"name": "Lab"
				}
			}],
			"items": [{
				"id": "2",
				"descriptor": {
					"name": "Fasting Blood Sugar Test",
					"code": "<code>"
				},
				"category_id": "lab",
				"fulfillment_id": "2",
				"price": {
					"currency": "INR",
					"value": "1000"
				},
				"quantity": {
					"available": "1"
				}
			}],
			"fulfillments": [{
				"id": "2",
				"type": "AT-HOME-TEST",
				"tracking": false,
				"agent": {
					"id": "uhi://hpr?id=6486",
					"name": "Shruthi",
					"gender": "Female",
					"image": "https://image/of/person.png"
				},
				"start": {
					"location": {
						"id": "niddhi-diagnostic",
						"descriptor": {
							"name": "Niddhi Diagnostic Jainagar"
						},
						"gps": "12.9349377,77.6055586"
					},
					"time": {
						"timestamp": "2022-04-20T08:00:00Z+5:30"
					}
				},
				"end": {
					"location": {
						"gps": "12.914028, 77.638698",
						"address": {
							"door": "21A",
							"name": "ABC Apartments",
							"locality": "HSR Layout",
							"city": "Bengaluru",
							"state": "Karnataka",
							"country": "India",
							"area_code": "560102"
						}
					},
					"time": {
						"timestamp": "2022-04-20T18:00:00Z+5:30"
					}
				},
				"customer": {
					"id": "61-8787-9274-4422",
					"cred": "example@ndhm"
				},
				"contact": {
					"email": "billed@example.com",
					"phone": "+919876543210"

				}

			}],
			"quote": {
				"price": {
					"value": "1500",
					"currency": "INR"
				},
				"breakup": [{
						"title": "Fasting Blood Sugar Test",
						"price": {
							"value": "1000",
							"currency": "INR"
						}
					},
					{
						"title": "CGST @ 5%",
						"price": {
							"value": "50",
							"currency": "INR"
						}
					},
					{
						"title": "SGST @ 5%",
						"price": {
							"value": "50",
							"currency": "INR"
						}
					},
					{
						"title": "At-HOME Test Fee",
						"price": {
							"value": "400",
							"currency": "INR"
						}
					}
				],
				"billing": {
					"name": "Ankita Dev",
					"address": {
						"door": "123A",
						"name": "Datya Apartments",
						"locality": "Jayanagar",
						"city": "bangalore",
						"state": "Karnataka",
						"country": "India",
						"area_code": "560036"
					},
					"email": "billed@example.com",
					"phone": "+919876543210"
				},
				"payment": {
					"type": "ON-FULFILLMENT",
					"params": {
						"amount": "1500",
						"currency": "INR"
					},
					"status": "NOT-PAID"
				}
			}
		}
	}
}

```
### Update (reschedule after confirmed booking)
User logs into the EUA and reschedules the diagnostic service (order).

Request Body:
``` json
{
	"context": {
		"domain": "dhp:diagnostics",
		"country": "IND",
		"city": "std:080",
		"action": "update",
		"core_version": "0.7.1",
		"bap_id": "exampleapp.io/",
		"bap_uri": "https://api.exampleapp.io/dhp/v0/",
		"bpp_id": "examplehspa.io",
		"bpp_uri": "https://api.examplehspa.io/dhp/v0/",
		"message_id": "85a422c4-2867-4d72-b5f5-d31588e2f7c5",
		"timestamp": "2021-03-23T10:00:40.065Z"
	},
	"message": {
		"update_target": "fulfillments",
		"order": {
			"id": "e0e0363d-78ed-4532-a641-6a5a8942bea9",
			"descriptor": {
				"name": "Example HSPA"
			},
			"provider": {
				"id": "289edce4-d002-4962-b311-4c025e22b4f6"
			},

			"items": [{
				"id": "2",
				"descriptor": {
					"name": "Fasting Blood Sugar Test",
					"code": "<code>"
				},
				"category_id": "lab",
				"fulfillment_id": "2",
				"price": {
					"currency": "INR",
					"value": "1000"
				},
				"quantity": {
					"available": "1"
				}
			}],
			"fulfillments": [{
				"id": "2",
				"type": "AT-HOME-TEST",
				"tracking": false,
				"agent": {
					"id": "uhi://hpr?id=6486",
					"name": "Shruthi",
					"gender": "Female",
					"image": "https://image/of/person.png"
				},
				"start": {
					"location": {
						"id": "niddhi-diagnostic",
						"descriptor": {
							"name": "Niddhi Diagnostic Jainagar"
						},
						"gps": "12.9349377,77.6055586"
					},
					"time": {
						"timestamp": "2022-04-20T08:00:00Z+5:30"
					}
				},
				"end": {
					"location": {
						"gps": "12.914028, 77.638698",
						"address": {
							"door": "21A",
							"name": "ABC Apartments",
							"locality": "HSR Layout",
							"city": "Bengaluru",
							"state": "Karnataka",
							"country": "India",
							"area_code": "560102"
						}
					},
					"time": {
						"timestamp": "2022-04-20T18:00:00Z+5:30"
					}
				},
				"customer": {
					"id": "61-8787-9274-4422",
					"cred": "example@ndhm"
				},
				"contact": {
					"email": "billed@example.com",
					"phone": "+919876543210"

				}

			}],
			"quote": {
				"price": {
					"value": "1500",
					"currency": "INR"
				},
				"breakup": [{
						"title": "Fasting Blood Sugar Test",
						"price": {
							"value": "1000",
							"currency": "INR"
						}
					},
					{
						"title": "CGST @ 5%",
						"price": {
							"value": "50",
							"currency": "INR"
						}
					},
					{
						"title": "SGST @ 5%",
						"price": {
							"value": "50",
							"currency": "INR"
						}
					},
					{
						"title": "At-HOME Test Fee",
						"price": {
							"value": "400",
							"currency": "INR"
						}
					}
				],
				"billing": {
					"name": "Ankita Dev",
					"address": {
						"door": "123A",
						"name": "Datya Apartments",
						"locality": "Jayanagar",
						"city": "bangalore",
						"state": "Karnataka",
						"country": "India",
						"area_code": "560036"
					},
					"email": "billed@example.com",
					"phone": "+919876543210"
				},
				"payment": {
					"uri": "https://api.bpp.com/pay?amt=INR:1500&txn_id=ksh87yriuro34iyr3p4&mode=upi&vpa=bpp@upi",
					"tl_method": "http/get",
					"params": {
						"transaction_id": "ksh87yriuro34iyr3p4",
						"amount": "1500",
						"mode": "upi",
						"vpa": "bpp@upi"
					},
					"type": "ON-ORDER",
					"status": "PENDING"
				}
			}
		}
	}
}
``` 
### On_Update 
Response Body:
``` json

{
	"context": {
		"domain": "dhp:diagnostics",
		"country": "IND",
		"city": "std:080",
		"action": "on_update",
		"core_version": "0.7.1",
		"bap_id": "exampleapp.io/",
		"bap_uri": "https://api.exampleapp.io/dhp/v0/",
		"bpp_id": "examplehspa.io",
		"bpp_uri": "https://api.examplehspa.io/dhp/v0/",
		"message_id": "85a422c4-2867-4d72-b5f5-d31588e2f7c5",
		"timestamp": "2021-03-23T10:00:40.065Z"
	},
	"message": {
		"order": {
			"id": "e0e0363d-78ed-4532-a641-6a5a8942bea9",
			"state": "UPDATED",
			"provider": {
				"id": "289edce4-d002-4962-b311-4c025e22b4f6",
				"descriptor": {
					"name": "Niddhi Diagnostics Jayanagar"
				},
				"locations": [{
					"id": "niddhi-jaynagar",
					"gps": "22.343434,77.4534353",
					"address": {
						"full": "Niddhi Diagnostics, Jayanagar, Bangalore, 560063"
					}
				}]
			},
			"categories": [{
				"id": "lab",
				"descriptor": {
					"name": "Lab"
				}
			}],
			"items": [{
				"id": "2",
				"descriptor": {
					"name": "Fasting Blood Sugar Test",
					"code": "<code>"
				},
				"category_id": "lab",
				"fulfillment_id": "2",
				"price": {
					"currency": "INR",
					"value": "1000"
				},
				"quantity": {
					"available": "1"
				}
			}],
	"fulfillments": [{
				"id": "2",
				"type": "AT-HOME-TEST",
				"tracking": false,
				"agent": {
					"id": "uhi://hpr?id=6486",
					"name": "Shruthi",
					"gender": "Female",
					"image": "https://image/of/person.png"
				},
				"start": {
					"location": {
						"id": "niddhi-diagnostic",
						"descriptor": {
							"name": "Niddhi Diagnostic Jainagar"
						},
						"gps": "12.9349377,77.6055586"
					},
					"time": {
						"timestamp": "2022-04-20T08:00:00Z+5:30"
					}
				},
				"end": {
					"location": {
						"gps": "12.914028, 77.638698",
						"address": {
							"door": "21A",
							"name": "ABC Apartments",
							"locality": "HSR Layout",
							"city": "Bengaluru",
							"state": "Karnataka",
							"country": "India",
							"area_code": "560102"
						}
					},
					"time": {
						"timestamp": "2022-04-20T18:00:00Z+5:30"
					}
				},
				"customer": {
					"id": "61-8787-9274-4422",
					"cred": "example@ndhm"
				},
				"contact": {
					"email": "billed@example.com",
					"phone": "+919876543210"

				}

			}],
			"quote": {
				"price": {
					"value": "1500",
					"currency": "INR"
				},
				"breakup": [{
						"title": "Fasting Blood Sugar Test",
						"price": {
							"value": "1000",
							"currency": "INR"
						}
					},
					{
						"title": "CGST @ 5%",
						"price": {
							"value": "50",
							"currency": "INR"
						}
					},
					{
						"title": "SGST @ 5%",
						"price": {
							"value": "50",
							"currency": "INR"
						}
					},
					{
						"title": "At-HOME Test Fee",
						"price": {
							"value": "400",
							"currency": "INR"
						}
					}
				],
				"billing": {
					"name": "Ankita Dev",
					"address": {
						"door": "123A",
						"name": "Datya Apartments",
						"locality": "Jayanagar",
						"city": "bangalore",
						"state": "Karnataka",
						"country": "India",
						"area_code": "560036"
					},
					"email": "billed@example.com",
					"phone": "+919876543210"
				},
				"payment": {
					"type": "ON-FULFILLMENT",
					"params": {
						"amount": "1500",
						"currency": "INR"
					},
					"status": "NOT-PAID"
				}
			}
		}
	}
}
```