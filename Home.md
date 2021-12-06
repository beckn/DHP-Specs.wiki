# Introduction
Welcome to the home page of the Decentralized Health Protocol (DHP) Open API Specifications. This page serves as the primary documentation of the DHP specs, high level architecture and other details.

 
# Network Architecture
The purpose of the DHP APIs is to enable interoperability between Healthcare provider (doctors, paramedical, health facilities, etc.) and Healthcare consumer. The idea is to enable various use-cases in the healthcare domain, be it telemedicine, hospital discovery, or ambulance service. The driving philosophy is to empower the providers and the consumers by providing them with DHP compliant applications that can converse with each other regardless of the provider of the application. 

While the focus of this project is to bring forth interoperability by standardising the provider-consumer interfaces, we have envisioned a layered architecture that sets out to tie multiple layers together to bring to life the aforementioned use-cases.

![DHP Network Architecture](https://drive.google.com/uc?export=view&id=17PnMwZW1CS1Zo6ITGzzbHQL_BqT2YH9M)

The details of the layers is as follows:

## Layer I: Building Blocks
This layer consists of the underlying building blocks that are essential for the healthcare ecosystem to come to life. These consists of registries of healthcare facilities, healthcare professionals, etc. as well as key components like payments and health data exchange providers that are integral to any healthcare related transactions.

## Layer II: Interoperability Layer via. DHP Spec
This the primary area of focus for this project and is the transport layer between the Healthcare provider and consumers enabling interoperability between the two. This layer consist of API specifications for both the consumers & provider. It leverages the underlying layer by generalising the objects that carries information between the provider & consumer and vice-versa.

## Layer III: Backend Modules/Microservices
This layer is the actual backend microservices that implements the API specifications detailed in Layer II. The microservices can have additional APIs/functionality on top of the Layer II interoperability specs to bring forth innovation in the healthcare ecosystem.

## Layer IV: Experience Layer
This layer is the user facing layer and form the UI/UX for the end-user.

# Design Principles [TBD]

# Acknowledgments
The DHP specs are extended from the [Beckn protocol](https://becknprotocol.io/). 