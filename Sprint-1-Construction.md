# Smart Cart - Sprint 1 Construction Model
Sprint 1 of the Smart Cart project involves implementing walking directions for a single grocery store. This implementation will provide a minimally viable product (MVP), allowing us to explore the basic application development that will be used for the rest of the project. This page presents the Construction Model for the sprint.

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

## Walking Directions Construction Scenario
![sprint 1 construction sequence](https://github.com/DUCS-SE/GroceryStoreMapping/blob/71bf29f5b814443ce01aba4fa83f7f442d9c5dd6/wiki/sprint_1/construction/sequence.png)

## Design
### Class Design (Bridge Structural Design, Façade Structural Design)
![sprint 1 construction class](https://github.com/DUCS-SE/GroceryStoreMapping/blob/7d73c6f1ce03fc25c25c7d1b3268cb1fb56a096d/wiki/sprint_1/construction/class.png)

## User Interface Design
![sprint 1 construction ui shopping list](https://github.com/DUCS-SE/GroceryStoreMapping/blob/1f9d3aef8aa3d08b1d88701e046f67a3b1ce5802/wiki/sprint_1/construction/ui_shopping_list.png)

![sprint 1 construction ui walking directions](https://github.com/DUCS-SE/GroceryStoreMapping/blob/1f9d3aef8aa3d08b1d88701e046f67a3b1ce5802/wiki/sprint_1/construction/ui_walking_directions.png)

## Data Design
The data for a single store and shopping list will be stored directly on the Smart Cart server. In later sprints, this data will be stored on the server in a MySQL database.

![sprint 1 construction data](https://github.com/DUCS-SE/GroceryStoreMapping/blob/1f9d3aef8aa3d08b1d88701e046f67a3b1ce5802/wiki/sprint_1/construction/data.png)

## Component and Deployment Design (Decomposition)
![sprint 1 construction decomposition](https://github.com/DUCS-SE/GroceryStoreMapping/blob/1f9d3aef8aa3d08b1d88701e046f67a3b1ce5802/wiki/sprint_1/construction/decomposition.png)

## Test Planning
### Unit Test Plan
| ID | Name | Description
| - | - | -
| UT-1 | Path and Trip Products | The list of products in a path should be the same list as the linked trip.
| UT-2 | Product Subset | The product list of a trip should be a subset of the products in the linked store.
| UT-3 | Trip and Map Store | The `getStore` method of a trip and the `getStore` method of the map returned by the `getMap` method of a trip should point to the same store.
| UT-4 | Shopper Location Bounds | The location data of a shopper during a trip should always fall within the bounds of the store's map data.
| UT-5 | Product Location Bounds | The location data of a product should always fall within the bounds of its store's map data.
| UT-6 | Product Price | The price of a product should always be positive.
| UT-7 | Check Off Products | The functionality of checking off items should be tested by comparing it to a manually defined scenario.
| UT-8 | Pathfinding | The pathfinding algorithm used for walking directions should be tested by comparing it to a manually defined scenario.

### Integration Test Plan
| ID | Objective | Description | Expected Result
| - | - | - | -
| IT-1 | Check the component link between the Smart Cart app and trips. | Connect the app to trips based on shopping lists. | Shopping lists should be able to create a trip.
| IT-2 | Check the component link between trips and paths. | Connect trips to a path using the pathfinding algorithm. | Trips should have a path associated with it.
| IT-3 | Check the component link between trips and products. | Connect trips to a list of products from the shopping list. | Trips should contain a list of products.
| IT-4 | Check the component link between trips and stores. | Connect trips to the store that contains the shopping list products. | Trips should be associated with a store.
| IT-5 | Check the component link between stores and products. | Connect stores to a list of products they have. | Stores should have a list of products that can be purchased.
| IT-6 | Check the component link between stores and maps. | Connect stores to the map data they are associated with. | Stores should have map data associated with them.
| IT-7 | Check the API link between the client and the Google Maps API. | Obtain shopper location data. | The client should update the shopper's location during a shopping trip.
| IT-8 | Check the API link between the client and the Smart Cart service API. | Obtain store, product, and trip data. | The client should be able to get accurate store product and map information.
| IT-9 | Check the UI link between the shopping list and the trip page. | Start a shopping trip from the shopping list page. | Clicking on the start trip button on the shopping list page should lead to the shopping trip page.

### Acceptance Test Plan
#### Functionality Tested
_Walking Directions Use Case_

Sprint 1 should include the following functionality of the Walking Directions use case:

* The store product and location data of one store should be stored on the Smart Cart server.
* The shopping list screen should appear on the app with one predetermined list of products.
* The walking directions for the shopping list should be displayed when starting a trip.
* The shopper should be able to successfully check off products while shopping.
* The app should run on the latest versions of Android and iOS.

#### Testing Methodology
An alpha test will be conducted by the developers to verify that each of the functionalities listed are implemented. Most of the functionalities can be verified by visual inspection. The user's location should be accurately shown while walking through the store.
