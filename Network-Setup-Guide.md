# Network Infrastructure Setup
## Registry Setup
The Registry Infrastructure layer consists of a network of open registries that store detailed information about every network participant. Any receiver of an API request must authenticate the sender by looking up the network registry and verify the signature of the sender through the sender’s public key. 
A reference implementation of the registry can be found [here](https://github.com/venkatramanm/beckn-portal/tree/new-idea). This will expose the application on port 3000 and the registry url will be `/subscribers/`
## Gateway Setup
Between BAPs and BPPs are the Beckn Gateways, which form the routing infrastructure of the Transaction layer. BGs are extremely lean and stateless routing servers. The purpose of this infrastructure is to route requests from the BAP to the BPPs, and from the BPPs back to the BAP. The BG takes a request from the BAP, determines to which BPPs the message needs to forwarded and multicasts the message to them.

The purpose of a BG is to allow all BPPs on the Beckn network to have a fair chance to be discovered by any BAP. The BG broadcast the search request to all listed and active BPPs on the network registry, which ensures fair and equal access to any participant. 

A reference implementation of the registry can be found [here](https://github.com/venkatramanm/beckn-portal/tree/new-idea). This will expose the application on port 3000 and the gateway url will be `/bg/`
# Network Participant Setup
## Healthcare BAP Setup
## Ambulance BPP Setup
## Consultation BPP Setup
# Network Participant Registration
## Adding Healthcare BAP to Registry
## Adding Ambulance BPP to Registry
## Adding Consultation BPP to Registry
## Adding Gateway to Registry
# Testing Ambulance Booking Flow
# Testing Consultation Booking Flow