# The Architecture of Ornis

Ornis will have a multilayer architecture.

## A Three-layer Architecture

![three-layer-architecture](https://user-images.githubusercontent.com/107263089/197194002-cd466244-7c87-4458-8e8e-7048c5d5d5c2.jpg)

### Presentation Layer

The presentation layer is the **user interface**. It displays information to the user and collects information from the user.

### Logic Layer

Also known as the application layer or the middle layer, the logic layer controls the service's functionalities. It deals with logical decisions, evaluations and calculations.
This is where **data is processed.**

### Data Layer

The data layer is where **information is stored and retrieved**.

## A Single Page Application

Ornis is a SPA. 

It means it has only one HTML file (which will hold the app skeleton), components, and a routing system. It allows the separation of concerns, the externalization of static messages, and string interpolation.
I chose the SPA format for Ornis because it corresponds better to the users' needs. Indeed, the users will want the page to load rapidly and to access easily to the different features. On the developers' end, the SPA format has the advantage of being simple to maintain.