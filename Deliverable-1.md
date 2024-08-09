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
### 3.5. Logical database requirements
**Types of Information Used by Various Functions:** 
* **Food Information:** Name, type, expiration date, quantity, and price.
* **Chain Restaurant Information:** Address, name, NIT, description.
* **Inventory:** amount of food produced, amount of food left over.
* **Sales:** amount of food published.
* **Customer Information:** Names.
* **Foundation Information:** Names.
* **Purchase Information:** Date, name of the food, price, company from which the food came, and payment details.
* **Donation Information:** Date, company from which the donation came, and the name of the foundation receiving the donation.    
**Frequency of Use:**
* **Chain Restaurant Details:** Provided once. 
* **Inventory:** Food production is updated daily.
* **Sales:** sales are updated daily.
* **Customer and Foundation Information:** Provided once.
* **Purchase Information:** Used once at the moment of purchase confirmation.
* **Donation Information:** Used once at the moment of donation confirmation.

**Accessing Capabilities:**
* **Chain Restaurant Administrators:** Can access and update food information in the inventory or in the sales.
* **Customers:** Can view and purchase food in the sales.
* **Foundations:** Can view available products for donation and request quantities.

**Data Entities and Their Relationships:**
* **Chain Restaurants:** Related to food types they produce, customer purchases, the inventory in which they store the food and the salew where they published the food to sell.
* **Customers:** Related to food types they buy and chain restaurants through their purchases.
* **Foundations:** Related to chain restaurants through donations received.

**Integrity Constraints:**
* **Food Items:** Must include quantity, price, name, type, category, and expiration date. Cannot be published or added without this information.
* **Chain Restaurants:** Must provide NIT, name, email, and address for registration.
* **Foundations:** Must provide name and address for registration.

### 3.6. Design constraints:
**must be developed using the technologies and tools provided by Django. This implies that:**
* The application must follow Django's Model-Template-View (MTV) pattern. Database interactions must be conducted through Django's ORM, HTML generation must use Django's template system.

**Lack of information to feed the database. This implies that:**
* We need to generate some data using AI to perform tests on the web application. Improving this process will enhance the testing.

**Lack of time and experience. This implies that:**
* There is a need to quickly adapt to new job methodologies to develop a functional web application within a short timeframe. This constraint may affect the quality of the design and implementation of the application.

### 4. Video
### 5. Project management
