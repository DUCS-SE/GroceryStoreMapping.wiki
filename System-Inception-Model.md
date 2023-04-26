# Grocery Store Mapping - System Inception Model
The System Inception Model gives an overview of the "Grocery Store Map App" which is a mobile app that will allow users to input their grocery lists either all at once or over time, just like a regular list. It will then allow you to pick a store of your choosing and plot out a map to give you the most time efficient course for getting all your items in a timely fashion. The model displays initial requirements, risk analysis, technology plan, security assessment, and architecture for the system. 

## Requirements Model
### Product Users
| User | Description |
| ---- | ----------- |
| Shopper | Uses the software to create shopping lists and shop at stores with walking directions. |
| Verified Shopper | Contributes to the accuracy of store data. |
| Admin | Verifies the accuracy of store data and approves new stores. |

### Backlog
| Label | User Story |
| ----- | ---------- |
| Shopping List | As a _Shopper_ I want to be able to make a shopping list to make it easier to keep track of items as I check what I need. |
| Check Off Items | As a _Shopper_ I want to be able to check off items as I shop to make it easier to track them. |
| Store Favorites List | As a _Shopper_ I want to be able to make a favorites list to easily access my stores. |
| Walking Directions | As a _Shopper_ I want to be able to access the quickest route through the store to get my products in a time-efficient manner. |
| Ease of Use | As a _Shopper_ I want to be able to use the app effectively without focusing on the app itself, but the functionality it provides. |
| Shopper Location Accuracy | As a _Shopper_ I want to the walking directions to show my location accurately enough to show the correct shopping aisle that I am on. |
| Shopper Data Privacy | As a _Shopper_ I want my shopping list and location data to be inaccessible to others. |
| Edit Product Locations | As a _Verified Shopper_ I want to be able to verify or change product locations to keep store data up-to-date. |
| Approve Product Locations| As a _Admin_ I want to be able to approve the product location changes made by _Verified Shoppers_. |
| Approve Stores | As a _Admin_ I want to be able to approve new stores to be added to the database. |
| Data Completeness | As an _Admin_ I want to ensure the data for each store is complete enough to allow for functional shopping lists and walking directions. |
| Prevent Unverified Data Changing | As an _Admin_ I want to ensure that only _Admins_ and _Verified Shoppers_ have the ability to change store data. |

### Use Case Diagram
This diagram provides an overview of the Smart Cart requirements model. Functional requirements are represented using a white background, non-functional requirements are represented using a purple background, and security requirements are represented using a golden background.

![Use Case Diagram](https://github.com/DUCS-SE/GroceryStoreMapping/blob/71bf29f5b814443ce01aba4fa83f7f442d9c5dd6/wiki/system_inception_model/use_case.png)


### Technology Plan
| Technology | Experience Rating
| - | -
| **App Technologies**
| iOS | None
| Android | None
| React Native | Small Scale
| **Map Technologies**
| Google Maps | None
| OpenStreetMap | None
| **Software Development Technologies**
| JavaScript | Moderate
| HTML | Moderate
| CSS | Moderate
| jQuery | Tutorial
| **Server Technologies**
| Node.js | Small Scale
| MySQL | Tutorial

#### Experience Rating Scale
| Rating Value | Description
| - | -
| None | No experience using the technology.
| Tutorial | Have worked through tutorials on the technology or have used the technology in a class.
| Small Scale | Have completed a project for a class using the technology or completed a small program on your own to learn the technology.
| Moderate | Have used the technology in more that one class or have used in some job.

### Risk Analysis
#### Technical Risk Severity
| ID | Technical Risk | Bus-Mkt | Bus-Usrs | Bus-Rev |
|:-- | -------------- |:-------:|:--------:|:-------:|
| Tech-R-1 | Limited experience in developing mobile apps. | - | H | M |
| Tech-R-2 | No experience retrieving or generating in-store maps. | - | H | L |
| Tech-R-3 | No experience retrieving GPS location of user. | - | H | L |
| Tech-R-4 | Limited experience with development tools such as Git, Markdown, and code editors. | M | H | M |
| Tech-R-5 | Limited time to work on the project due to schedules. | M | - | - |
| Tech-R-6 | Initial collection of store data is costly. | H | H | M |
| Tech-R-7 | No experience with pathfinding algorithms. | - | H | L |

#### Business Goals
| ID | Business Goal |
|:-- | ------------- |
| Bus-Mkt | Create a market for grocery store mapping software. |
| Bus-Usrs | Engage the shoppers in more efficient grocery store trips to create demand for the app. |
| Bus-Rev | Generate revenue by selling grocery store product data collected by shoppers and the business to other organizations. |

#### Risk Mitigation Plan
| ID | Technical Risk | Mitigation |
|:-- |:-------------- |:---------- |
| Tech-R-1 | Limited experience in developing mobile apps. | Schedule for and work through online tutorials. |
| Tech-R-2 | No experience retrieving or generating in-store maps. | Schedule for and work through online tutorials. |
| Tech-R-3 | No experience retrieving GPS location of user. | Schedule for and work through online tutorials. |
| Tech-R-4 | Limited experience with development tools such as Git, Markdown, and code editors. | Schedule time in the schedule to learn these tools using tutorials found online. |
| Tech-R-5 | Limited time to work on the project due to schedules. | Explicitly use a calendar to plan daily schedules. Allocate specific time periods to work on the project. |
| Tech-R-6 | Initial collection of store data is costly. | Utilize crowdsourcing and investors to lower the cost. |
| Tech-R-7 | No experience with pathfinding algorithms. | Schedule for and work through online tutorials. |

### Effort Estimate
#### Nominal Effort Calculation

Screen/Report | Complexity | Obj Points | Notes
-- |:--:|:--:| --
View Shopping Lists | 1 | 1 | Simple   list of shopping list objects.
View Stores | 1 | 1 | Simple   list of local stores.
Start Shopping Trip | 3 | 3 | Includes pathfinding, product list, and   checking items off.
***Subscreens*** |   |   |  
Create Shopping List | 1 | 1 | Simple   data entry screen.
Edit Shopping List | 1 | 1 | Simple   data update screen.
View Shopping List | 1 | 1 | Simple   data view screen.
Add Store | 2 | 2 | Add   store from list of local stores or by searching.
View Store | 1 | 1 | Simple   data view screen.
Search Products | 2 | 2 | Search   available products from a store.
*Screen Total* |   | *13* | Total object points for the screens.
***3GL Modules*** |   |   |  
Server Modules | 2 | 20 | Data   handling completed on the server.
Positioning API | 1 | 10 | Module   to retrieve accurate location data of the shopper.
Pathfinding | 4 | 40 | Module   to calculate the most efficient walking path of a shopping trip.
Product Data | 4 | 40 | Module   to handle store product data.
3GL Total |   | 110 | Total object points for the 3GL Modules.
**Total Object Points** |   | **123** | Total Object Points for the Project.

#### Effort Estimate

Assumptions

* Productivity (PROD)
    + PROD estimate is nominal (13)
    + Justification: experience with some technologies in the technology plan
* No code reuse is anticipated so Adjusted Effort = Nominal Effort(NOP) = 123 object points
* Effort Estimate in person months (PM)
    + Effort(PM) = 123/13 = 9.5 person months
* Effort in Calendar Schedule
    + Project Member @ 5 hours per week
    + 60 hours (15x4) per month on the project
    + 3.17 months - (20 hours/person month x 9.5 person month)/ 60 hours/month

### Initial Architecture