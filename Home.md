# Introduction
Welcome to the home page of the Decentralized Health Protocol (DHP) Open API Specifications. This page serves as the primary documentation of the DHP specs, high level architecture and other details.

 
# Network Architecture
The purpose of the DHP APIs is to enable interoperability between Healthcare provider (doctors, paramedical, health facilities, etc.) and Healthcare consumers. The idea is to enable various use-cases in the healthcare domain, be it telemedicine, hospital discovery, or ambulance service. The driving philosophy is to empower the providers and the consumers by providing them with DHP-enabled applications that can converse with each other regardless of the provider of the application. 

While the focus of this project is to bring forth interoperability by standardising the provider-consumer interfaces, we have envisioned a layered architecture of a DHP-enabled ecosystem that sets out to tie multiple layers together to bring to life the aforementioned use-cases.

![Screenshot from 2022-05-05 15-46-36](https://user-images.githubusercontent.com/52468749/166904250-9ffe6abe-cf31-4057-94ea-fec1c72b56e3.png)


The details of the layers is as follows:

## Layer 1: Blueprint

This layer consists of design principles, mission objectives, and outcome definitions. This is usually a concept note published by the network orchestrator, typically a public authority or a consortium. This document defines the scope of outcomes and the real-world problems that the subsequent network infrastructure can help solve. 

## Layer 2: Low-level Transaction Specification

This layer consists of the low-level transaction specification that allows interoperable provider, consumer interactions. This is the Decentralized health protocol. 

## Layer 3: Spec Adoption Strategy, Sandbox Network and Ecosystem Enablement

This layer consists of playbooks, templates, mission charters, community call calendars, and implementation guides designed to help interested participants adopt and implement the specification, test their implementations, get certified and ultimately form a network of interoperable systems. This layer also applies additional constraints on DHP that are specific to the use cases supported by the network.

## Layer 4: Core Mandatory Network Infrastructure and Subsystems

This layer consist of the core digital infrastructure required to execute trusted transactions between healthcare provider platforms and healthcare consumer platforms. This will contain run-time implementations of Gateway, Network Registry, Online Dispute Resolution infrastructure, Rating and Reputation ledgers etc. This is typically maintained by the network custodian / maintainer / facilitator organization. 

## Layer 5: Common (optional) systems and value added services

This layer can consist of all optional value-added services and functional registries like health record document stores, payment and settlement infrastructure, public registries for health professionals and facilities, cross-platform identity systems, insurance services etc that can be accessed by any network participants to improve the reliability and overall experience of transacting on an 

## Layer 6: Platforms, Solutions and Applications

This the layer where all the healthcare consumer platforms, healthcare provider platforms exist. Applications on these layers implement the DHP Specification adapted for a specific set of use cases on a network. These applications consume the services offered by the lower layers and provide a rich, integrated experience to the end-user. Applications can range from simple websites, to mobile apps, all the way to Health-as-a-service platforms. 


# Design Principles [TBD]

# Acknowledgments
The DHP specs are adaptations of [Beckn protocol](https://becknprotocol.io/). 