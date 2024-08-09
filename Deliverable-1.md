### 1. Introduction
### 1.1. Purpose
Reduce food waste by connecting consumers with chain restaurants that offer surplus food at low prices. If these foods are not sold, they will be donated to foundations to support those most in need.
### 1.2. Scope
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
### 1.3. Product Overview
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

### 1.4. Definitions:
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

### 2. References:
* https://community.listopro.com/flask-vs-django/#:~:text=Desventajas%20de%20Django&text=Toda%20la%20flexibilidad%20y%20capacidad,autenticaci%C3%B3n%20de%20usuarios%20y%20seguridad.    
* https://openwebinars.net/blog/empezando-hacer-queries-con-django/    
* https://www.oxfordlearnersdictionaries.com/spellcheck/english/?q=Excess+feed    

### 3. Specific requirements
### 3.1. External interfaces
### 3.2. Functions
### 3.3. Usability requirements
### 3.4. Performance requirements
### 3.5. Logical database requirements:    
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

### 3.6. Design constraints:
**must be developed using the technologies and tools provided by Django. This implies that:**
* The application must follow Django's Model-Template-View (MTV) pattern. Database interactions must be conducted through Django's ORM, HTML generation must use Django's template system.

**Lack of information to feed the database. This implies that:**
* We need to generate some data using AI to perform tests on the web application. Improving this process will enhance the testing.

**Lack of time and experience. This implies that:**
* There is a need to quickly adapt to new job methodologies to develop a functional web application within a short timeframe. This constraint may affect the quality of the design and implementation of the application.

### 4. Video
### 5. Project management
