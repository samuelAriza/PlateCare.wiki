# 1. Introduction
## 1.1. Purpose
Reduce food waste by connecting consumers with chain restaurants that offer surplus food at low prices. If these foods are not sold, they will be donated to foundations to support those most in need.
## 1.2. Scope
**Access module:**  
Allows new users to create an account and verifies the credentials entered by the user (email and password) to grant account access.

**Inventory module:**  
Enables adding, editing, or deleting products from the inventory, including details such as name, category, total quantity, and sale price.

**Sales module:**  
Allows products to be listed by specifying the name, category, surplus quantity, listing price, availability time, and type (donation or sale).

**Analysis module:**  
Collects and analyzes data from the Inventory and Sales modules to present charts that help restaurant chains prevent food waste.

**Persistence module:**  
Manages data storage, including the creation, updating, and deletion of records.
## 1.3. Product Overview
### 1.3.1. Product perspective
**a) System Interfaces:**    
PantryPal consists of five modules: Access, Inventory, Sales, Analysis, and Persistence. Inventory, Sales, and Analysis each correspond to a Django application, while Access and Persistence operate across all three.

**b) User Interfaces:**
* **Restaurant Chains:** Can access the Access, Inventory, Sales, and Analysis modules via a web interface. In the Access module, they need to register and log in; in the Inventory module, they can add, edit, or delete products; in the Sales module, they can list products; and in the Analysis module, they can view charts.
* **Foundations:** Can access the Access and Sales modules via a web interface. In the Access module, they need to register and log in, and in the Sales module, they can view products and add those products to the cart at no cost.
* **Consumers:** Access the Sales module via a web interface, where they can view products and add them to the cart.

**c) Hardware Interfaces:**    
No specific hardware interfaces are required, as the application runs on a web server and is accessed through web browsers.

**d) Software Interfaces:**    
Internal Django APIs, Django ORM for interacting with the database (SQLite), and the OpenAI API for simulating data.

**e) Communication Interfaces:**    
Uses the HTTPS protocol to ensure secure communication between the web server (where Django is deployed) and user browsers.

**f) Memory:**    
The Sales module requires approximately 2 GB of RAM on the server to handle up to 1,000 simultaneous orders, depending on the configuration of the Django server.

**g) Operations:**    
In the Access module, users register and log in; in the Inventory module, they add, edit, or delete products; in the Sales module, they list products; in the Analysis module, they view charts; and in the Persistence module, they manage data storage.

**h) Site Adaptation Requirements:**    
Given that the primary purpose of the project is academic, besides configuring dependencies using a virtual environment, no additional specific configurations are required for deploying the web application.
### 1.3.2. Product functions
* Create account and verify credentials.
* Add, edit, or delete products in the inventory.
* Publish products.
* Collect and analyze data from the Inventory and Sales modules.
* Manage data storage, including creating, updating, and deleting records.
### 1.3.3. User characteristics
The three types of users, including restaurant chain administrators, foundation administrators, and consumers (both young and adults from the city aged 16 to 50), have:

* **Educational Level:** Secondary or higher education.
* **Experience:** Most have a high familiarity with using web applications.
* **Technical Knowledge:** The level of technical knowledge varies, although most users are familiar with how marketplace platforms work.
* **Disabilities:** The only disability that could impede the use of the web application is visual impairment. Currently, we do not have the necessary tools to adequately adapt the functionality to this condition.
### 1.3.4. Limitations:
**Regulatory policies:**
* must comply with local regulations related to food donation, food safety, and e-commerce.

**Hardware limitations:**
* The application must be optimized to function efficiently on servers with minimal specifications to ensure good performance and acceptable response times even in environments with limited resources.

**Audit functions:** 
* The application must include an audit system that records all sales and donation transactions, ensuring that data can be reviewed to comply with transparency and social responsibility policies.

**Control functions:** 
* PantryPal must implement strict access controls, allowing only authorized chain restaurant administrators to modify prices, quantities, and donation options.

**Criticality of the application:**
* PantryPal is essential for reducing food waste in chain restaurants; any service interruption could result in lost opportunities to sell or donate food.

**Physical/mental considerations:** 
* The PantryPal interface must be accessible, with an intuitive design that facilitates use by employees with varying levels of technological skill

## 1.4. Definitions:
**Total Quantity:** It is the initial quantity of products entered into the inventory.    
**Excess Quantity:** Products that were not sold and will be published through our web application.    
**Selling Price:** It is the regular price at which the restaurant chain sells its products.    
**Publication Price:** It is the price at which the restaurant chain will sell its products through our website.    
**Waste:** waste materials that are no longer needed and are thrown away.    
**Food:** ​things that people or animals eat.    
**Chain restaurants:** a place where you can buy and eat a meal.    
**Waste Management:** is the process of preventing food surplus and, if surplus occurs, selling or donating it.    
**Economic Losses:** refer to the reduction in financial value or revenue resulting from inefficiencies, waste, or adverse events in a business or economic system.    
**Expiration Date:** refers to the date after which a product is considered no longer safe to use or consume.    
**Daily Production:** refers to the amount of goods or products manufactured or prepared each day.    

# 2. References:
* https://community.listopro.com/flask-vs-django/#:~:text=Desventajas%20de%20Django&text=Toda%20la%20flexibilidad%20y%20capacidad,autenticaci%C3%B3n%20de%20usuarios%20y%20seguridad.    
* https://openwebinars.net/blog/empezando-hacer-queries-con-django/    
* https://www.oxfordlearnersdictionaries.com/spellcheck/english/?q=Excess+feed    

# 3. Specific requirements
## 3.1. External interfaces
**Modules**

**1.**    
**Name of Item:** User Account Management Interface  
**Description of Purpose:** 
Allows users to create a new account or log in to an existing account using their email and password.

**Source of Input:**
- **For Account Creation:** Users provide their name, email, user type (consumer, foundation admin, or chain restaurant admin), NIT, description, and password.
- **For Login:** Users provide their email and password.

**Destination of Output:**
- **For Account Creation:** The system creates a new user record in the database and sends a confirmation email.
- **For Login:** The system authenticates the user and grants access to their account if the credentials are correct.

**Valid Range, Accuracy, and/or Tolerance:**
- **For Account Creation:** Email addresses must be valid and unique within the system. Passwords must meet complexity requirements.
- **For Login:** Email addresses and passwords must match the records in the database.

**Units of Measure:**
- **For Account Creation:** Email (string), password (hashed string).
- **For Login:** Email (string), password (hashed string).

**Timing:**
- **For Account Creation:** The registration process should be completed within 3 minutes.
- **For Login:** Authentication should be completed within 1 second.

**Relationships to Other Inputs/Outputs:**
- **For Account Creation:** The email input is validated against the database to ensure it is not already registered.
- **For Login:** The system checks the entered credentials against stored user records.

**Screen Formats/Organization:**
- **For Account Creation:** Registration form with fields for name, email, and password.
- **For Login:** Login form with fields for email and password.

**Window Formats/Organization:**
- **For Account Creation:** Confirmation pop-up and redirect to the login page after successful registration.
- **For Login:** Redirect to the user's dashboard or home page upon successful login.

**Data Formats:**
- **For Account Creation:** User data is stored as a record in the database.
- **For Login:** Session tokens or cookies are used to maintain authenticated sessions.

**Command Formats:**
- **For Account Creation:** System executes "Create Account" command.
- **For Login:** System executes "Authenticate User" command.

**End Messages:**
- **For Account Creation:** "Account successfully created" or "Email already in use."
- **For Login:** "Login successful" or "Invalid email or password."

**2.**    
**Name of Item:** Product Management Interface  
**Description of Purpose:**  
Allows admins to add, edit, or delete products in the inventory, including name, category, quantity, and sale price.

**Source of Input:**  
Admin inputs product details via a form.

**Destination of Output:**  
The product details are stored or updated in the database.

**Valid Range, Accuracy, and/or Tolerance:**  
Quantity must be a non-negative integer; price must be a positive decimal value.

**Units of Measure:**  
Product name (string), quantity (integer), price (decimal).

**Timing:**  
Adding or updating a product should take no more than 1 minute.

**Relationships to Other Inputs/Outputs:**  
Product data is referenced by the Sales and Analysis modules.

**Screen Formats/Organization:**  
A form or table view for adding and managing products.

**Window Formats/Organization:**  
Confirmation dialog after adding or editing a product.

**Data Formats:**  
Product data is stored as a record in the database.

**Command Formats:**  
System processes "Add Product," "Edit Product," or "Delete Product" commands.

**End Messages:**  
"Product successfully added," "Product updated," or "Product deleted."

**3.**    
**Name of Item:** Product Listing Interface  
**Description of Purpose:**  
Allows admins to list products for sale or donation, specifying quantity, listing price, availability time, and type.

**Source of Input:**  
Admin selects a product from inventory and specifies listing details.

**Destination of Output:**  
The product is published for consumers and foundations to view. Consumers can see and purchase only sale-type products, while foundations can view and reserve donation-type products by specifying the quantity.

**Valid Range, Accuracy, and/or Tolerance:**  
Quantity must be less than or equal to the total quantity in inventory.

**Units of Measure:**  
Quantity (integer), price (decimal), availability time (timestamp).

**Timing:**  
Listing a product should be completed within 2 minutes.

**Relationships to Other Inputs/Outputs:**  
Listed products are displayed in the consumer and foundations interface and analyzed in the Analysis module.

**Screen Formats/Organization:**  
Listing form with fields for quantity, price, and availability.

**Window Formats/Organization:**  
Confirmation dialog upon successful listing.

**Data Formats:**  
Listing data is stored as a record in the database.

**Command Formats:**  
System processes "List Product" or "Update Listing" commands.

**End Messages:**  
"Product successfully listed" or "Error in listing product."

**4.**    
**Name of Item:** Data Visualization Interface  
**Description of Purpose:**  
Displays charts and reports generated from inventory and sales data to help reduce food waste.

**Source of Input:**  
Data from the Inventory and Sales modules is processed for visualization.

**Destination of Output:**  
Charts are displayed on the admin's dashboard.

**Valid Range, Accuracy, and/or Tolerance:**  
Data must accurately reflect the inventory and sales records.

**Units of Measure:**  
Quantities (integer), sales figures (decimal), percentages (decimal).

**Timing:**  
Charts should be generated and displayed within 10 seconds.

**Relationships to Other Inputs/Outputs:**  
Data is sourced from inventory and sales records.

**Screen Formats/Organization:**  
Dashboard with selectable chart types (e.g., bar, pie).

**Window Formats/Organization:**  
Chart viewing window with options to filter or download data.

**Data Formats:**  
Charts are generated as visual objects (e.g., PNG).

**Command Formats:**  
System processes "Generate Chart" or "Filter Data" commands.

**End Messages:**  
"Chart generated successfully" or "No data available."

**5. Persistence Module**    
**Name of Item:** Data Management Interface  
**Description of Purpose:**  
Manages storage and retrieval of records, including creation, updating, and deletion of data.

**Source of Input:**  
Data is inputted through various modules (Access, Inventory, Sales).

**Destination of Output:**  
Data is stored in the system's database.

**Valid Range, Accuracy, and/or Tolerance:**  
All data must conform to the schema; no data loss or corruption is tolerated.

**Units of Measure:**  
Record types (e.g., User, Product, Listing).

**Timing:**  
Data retrieval or storage operations should be completed within 5 seconds.

**Relationships to Other Inputs/Outputs:**  
Interacts with all other modules for data management.

**Screen Formats/Organization:**  
Backend data management tools (not user-facing).

**Window Formats/Organization:**  
Database management interface for admin use.

**Data Formats:**  
Data stored in relational tables or as JSON objects.

**Command Formats:**  
System executes CRUD (Create, Read, Update, Delete) operations.

**End Messages:**  
"Data saved successfully," "Record updated," or "Error in data operation."

## 3.2. Functions
**[RF-1]**
The analytics module could provide the restaurant chain admin with the ability to download the charts.

**[RF-2]**
After publishing products, the sales module shall provide the restaurant chain admin with the ability to delete the published products.

**[RF-3]**
After adding products, the inventory module shall provide the restaurant chain admin with the ability to delete products from the inventory.

**[RF-4]**
After adding products, the sales module shall provide the consumer with the ability to delete products from the shopping cart.

**[RF-5]**
After registering, the system shall provide the user with the ability to log in to their specific account.

**[RF-6]**
The system shall provide the user with the ability to register a new account only if they do not have one.

**[RF-7]**
After logging in, the analytics module could provide the restaurant chain admin with the ability to see the selected chart (pie or bar) and variables.

**[RF-8]**
After logging in, the analytics module shall provide the restaurant chain admin with the ability to see a chart showing the quantity of products sold in each category.

**[RF-9]**
After logging in, the analytics module shall provide the restaurant chain admin with the ability to see a chart showing the percentage of products sold, donated, and wasted from the products added to the inventory module.

**[RF-10]**
After logging in, the sales module shall provide the foundation with the ability to add the products to the shopping cart by specifying the required quantity.

**[RF-11]**
The sales module shall provide the consumer with the ability to add products to the shopping cart by specifying the required quantity.

**[RF-12]**
The sales module shall provide the foundation’s admin with the ability to see only donation-type products.

**[RF-13]**
The sales module shall provide the consumer with the ability to see only sale-type products, along with the available quantity, price, and availability time.

**[RF-14]**
The sales module shall provide the restaurant chain admin with the ability to publish the products by specifying the quantity, publication price, availability time, and type (donation or sale).

**[RF-15]**
After logging in, the inventory module shall provide the restaurant chain admin with the ability to add the products to the inventory by specifying the category, quantity, and price.


## 3.3. Usability requirements
**[UR-1]**
 95% of admins should successfully publish products with all required details (including quantity, publication price, availability time, and type) without assistance, within 3 minutes, regardless of their experience level. Additionally, 95% of admins should report satisfaction with the product publishing functionality, as specified in [RF-14].
 
**[UR-2]**
95% of admins should add products to the inventory by specifying the category, quantity, and price within 3 minutes without requiring assistance. Furthermore, 90% of admins should express satisfaction with this functionality, as outlined in [RF-15].

**[UR-3]**
98% of consumers should be able to view only sale-type products, including available quantity, price, and availability time, within 1 minute. Additionally, 95% of consumers should report satisfaction with this functionality, as described in [RF-13].

**[UR-4]**
98% of foundation admins should be able to accurately view only donation-type products within 1 minute, with 95% expressing satisfaction with this functionality, as outlined in [RF-12].

**[UR-5]**
98% of consumers should accurately add products to the shopping cart by specifying the required quantity within 1 minute, without requiring assistance. Additionally, 80% of consumers should be satisfied with this functionality, as detailed in [RF-11].

**[UR-6]**
98% of foundation admins should accurately add products to the shopping cart by specifying the required quantity within 1 minute, without requiring assistance. Furthermore, 80% of foundation admins should report satisfaction with this functionality, as specified in [RF-10].

**[UR-7]** 
98% of restaurant chain admins should be able to view the selected chart (whether pie or bar) along with the relevant variables within 3 minutes, without requiring assistance. Additionally, 90% of admins should express satisfaction with this feature, as described in [RF-7].


## 3.4. Performance requirements

**[PR-1]**
The system shall support up to 500 concurrent users accessing the sales module without degradation in performance during peak hours.

**[PR-2]**
The analytics module must be able to handle up to 500 simultaneous requests for generating charts (e.g., pie or bar) without exceeding a response time of 10 seconds per request.

**[PR-3]**
The inventory module shall manage and process up to 1000 product entries, each containing details like category, quantity, and price, without exceeding a 10-second response time for any operation.

**[PR-4]**
The response time for querying the database to display sale-type products in the sales module should not exceed 1 second under normal workload and 3 seconds under peak workload conditions.

**[PR-5]**
The system shall maintain an uptime of 90% during normal operational hours, with no more than 1 hour of unplanned downtime per month.**


## 3.5. Logical database requirements:    
**DB-01** - The web application shall allow to chain restaurant to login into their account with his email and password    
* **Types of Information Used:** Email, password    
* **Frequency of Use:** The password will only be used once at the time of login; while, the email will be available as part of the restaurant information.    
* **Access Capabilities:** The restaurant will obtain full access to its information, as well as the ability to update it.    
* **Data entities and Relationships:** chain restaurant (entity)    
* **Integrity constraints:** Every chain restaurant registered shall have a unique email in order to avoid duplicate information.    
* **Data retention requirements:** The information shall remain in the database at least until the account has been eliminated.

**DB-02** - The web application shall allow to the chain restaurant administrator to add (inventory), publish (sales module), update or delete food in the inventory or sales module.    
* **Types of Information Used:** Food name, quantity, price, expiration date, category, type (Donation or sale) in case of publishing the food.    
* **Frequency of Use:** The information is required every time that the administrator wants to add, update, or delete a food in these modules.    
* **Access Capabilities:** The administrator can manage the chain restaurant inventory as well as the sales module.        
* **Data entities and Relationships:** The chain restaurant administrator is related to the inventory and sales module, as well as these are related to the food.       
* **Integrity constraints:** The food cannot be published without information.    
* **Data retention requirements:** The inventory information will remain indefinitely at least that the administrator delete the food, while the sales module information will be retained for about 3 months in order to create the graphs.    

**DB-03** - The web application shall allow customers to see the sales module where they can buy the published food.    
* **Types of Information Used:** Food name, price, category, expiration date, quantity, customer name, payment information.    
* **Frequency of Use:** This information is used during about one hour, once a day before the chain restaurant close.    
* **Access Capabilities:** The customer can only view and buy the published food in the sales module, but cannot edit or delete the food information.    
* **Data entities and Relationships:** The customer is related to the sales module, which is also related to the food, and the customer is connected to the chain restaurant through the sales module.    
* **Integrity constraints:** The customer can only see the information about the food whose type is "sale" without the complete payment information, he cannot buy the food
* **Data retention requirements:** The information will remain for about 3 months in order to create graphs.

**DB-04** - The database shall store the required information for the implementation of the analytics graphs.    
* **Types of Information Used:** Amount of food sold, amount of food left over, amount of food produced    
* **Frequency of Use:** Every time the administrator wants to see the restaurant's statistics.    
* **Access Capabilities:** Only the administrator can see the graphics.
* **Data entities and Relationships:** This analytics module is related to the sales and inventory modules.
* **Integrity constraints:** Without a selected variable, the web application cannot create the graph.
* **Data retention requirements:** This information will remain in the database for about 3 months.

**DB-05** - The database shall store the information about the food which is sold     
* **Types of Information Used:** food name, price, date, quantity, category.    
* **Frequency of Use:** Everytime when a food is sold.    
* **Access Capabilities:** Only the administrator can see what food is sold
* **Data entities and Relationships:** Its related with the sales module and the administrator.
* **Integrity constraints:** This information can only be stored automatically when the payment is already complete.
* **Data retention requirements:** The information will remain for about 3 months in order to create graphs.

## 3.6. Design constraints:
**must be developed using the technologies and tools provided by Django. This implies that:**
* The application must follow Django's Model-Template-View (MTV) pattern. Database interactions must be conducted through Django's ORM, HTML generation must use Django's template system.

**Lack of information to feed the database. This implies that:**
* We need to generate some data using AI to perform tests on the web application. Improving this process will enhance the testing.

**Lack of time and experience. This implies that:**
* There is a need to quickly adapt to new job methodologies to develop a functional web application within a short timeframe. This constraint may affect the quality of the design and implementation of the application.

# 4. Video
[Video - Deliverable 1](https://youtu.be/nZUYKU_Vtlo "Video - Deliverable 1")
