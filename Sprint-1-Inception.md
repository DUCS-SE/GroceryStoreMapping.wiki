# Smart Cart - Sprint 1 Elaboration Model

Sprint 1 of the Smart Cart project involves implementing walking directions for a single grocery store. This implementation will provide a minimally viable product (MVP), allowing us to explore the basic application development that will be used for the rest of the project. This page presents the Inception Model for the sprint.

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

## Abuse Cases

| Label | Abuse Case Story
| - | -
| Web Server Attack | As a _Server Hacker_ I want to exploit a vulnerability in SmartCart to launch an attack on the back end of the app |
| Insecure Design | As a _Hacker_ I want to check for insecure design such as no limit on the number of requests for walking directions in an attempt to crash the server |
| MySQL Injection Attack | As an _Injection Hacker_ I want to use input forms to inject scripts in the database | |
| Vulnerable & Outdated Components | As a _Hacker_ I want to find and exploit outdated components in React Native that have compromised security  |

## Technology Plan

The technology plan for the sprint indicates the technologies that will be employed in the sprint.

| Technology | Experience Rating
| - | -
| **Phone App Technologies**
| React Native | Small Scale |
| **Map Technologies**
| Google Maps | Small Scale |
| Apple Maps | Small Scale |
| **Application & Web Development**
| Javascript | Moderate |
| MySQL Database Manager | Small Scale |
| Pathfinding Algorithms / Programs | None |

## Risk Analysis

| Risk | Mitigation
| - | -
| Limited experience developing mobile apps | Schedule for and work through tutorials |
| Initial collection of data is costly | Utilize crowdsourcing and investors to lower the cost |
| No experience in pathfinding algorithms | Schedule for and work through tutorials and/ or bring in outside help |

## Architecture

![architecture](https://github.com/DUCS-SE/GroceryStoreMapping/blob/71bf29f5b814443ce01aba4fa83f7f442d9c5dd6/wiki/sprint_1/inception/architecture.png)