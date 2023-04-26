# Smart Cart - Sprint 1 Elaboration Model

Sprint 1 of the Smart Cart project involves implementing walking directions for a single grocery store. This implementation will provide a minimally viable product (MVP), allowing us to explore the basic application development that will be used for the rest of the project. This page presents the Elaboration Model for the sprint.

## Requirements

### Backlog

| Label | User Story
| - | -
| Date Completeness | As an _Admin_ I want to ensure the data for each store is complete enough to allow for functional shopping lists and walking directions.
| Walking Directions | As a _Shopper_ I want to be able to access the quickest route through the store to get my products in a time-efficient manner.

## Use Case Model

![sprint 1 use case model](https://github.com/DUCS-SE/GroceryStoreMapping/blob/71bf29f5b814443ce01aba4fa83f7f442d9c5dd6/wiki/sprint_1/use_case.png)

## Actor Details

| Actor | Description
| - | -
| Shopper | Uses the software to create shopping lists and shop at stores with walking directions.
| Admin | Verifies the accuracy of store data and approves new stores.

## Requirements Analysis

### Get Walking Directions Story

_For sprint 1, we will use only store data from a single store. Obtaining data from multiple stores will be completed in later sprints._

![sprint 1 sequence diagram](https://github.com/DUCS-SE/GroceryStoreMapping/blob/71bf29f5b814443ce01aba4fa83f7f442d9c5dd6/wiki/sprint_1/elaboration/sequence.png)

## Design

### Elaboration Class Diagram

![sprint 1 elaboration class diagram](https://github.com/DUCS-SE/GroceryStoreMapping/blob/71bf29f5b814443ce01aba4fa83f7f442d9c5dd6/wiki/sprint_1/elaboration/class.png)

### Elaboration Architecture

![sprint 1 elaboration architecture](https://github.com/DUCS-SE/GroceryStoreMapping/blob/71bf29f5b814443ce01aba4fa83f7f442d9c5dd6/wiki/sprint_1/elaboration/architecture.png)

## Sprint 1 Acceptance Plan
### Functionality Tested
_Walking Directions Use Case_

After the completion of Sprint 1 the following functionality of the Walking Directions use case will be implemented:

* The store product and location data of one store will be implemented.
* The shopping list screen will be implemented with one predetermined list of products.
* The walking directions for the shopping list will be displayed.
* The shopper will be able to check off products while shopping.
* The app will run on the latest versions of Android and iOS.

### Testing Methodology
An alpha test will be conducted by the developers to verify that each of the functionalities listed are implemented. Most of the functionalities can be verified by visual inspection. The user's location should be accurately shown while walking through the store.
