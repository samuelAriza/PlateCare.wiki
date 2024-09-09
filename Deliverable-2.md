# 1. Architecture & Data
## 1.1. Deployment Diagram
![class-diagram (2)](https://github.com/user-attachments/assets/51900e89-ce82-43f6-ac52-e0fac080e932)
## 1.2. Component Diagram 
![Copy of ComponentDiagram (2)](https://github.com/user-attachments/assets/5d7d9b9a-d1af-41cb-9948-2f3766b2c7fb)
### 1.2.1 inventory_module (Inventory Module)
This module manages the lifecycle of products within the system, allowing users to create, edit, view, delete, and publish products. It handles the available products and enables custom users to manage product publications.

Main Functions:
- Create products
- Edit products
- View products
- Delete products
- Publish products
- Delete published products

### 1.2.2 analysis_module (Analysis Module)

This module provides analysis and graphical visualizations of published products. It also generates custom charts that users can download or view on the platform. It depends on the inventory module to retrieve products in stock and on the sales module to access published products in order to generate useful reports for users.

Main Functions:
- Download charts
- Display custom charts
- Display general analysis charts

### 1.2.3 sales_module (Sales Module)

This module handles the sales of published products, allowing users to add products to a shopping cart, generate purchase orders, and view or edit products in the cart. It includes a subcomponent called Shopping cart, which manages the products added for purchase.

Main Functions:
- Add products
- Delete products
- Generate orders
- View products
- Edit products in the shopping cart

### 1.2.4 access_module (Access Module)

This module manages user access to the system, allowing new users to register and existing users to authenticate (sign in). It relies on custom users to control access to the system and manage interactions with other modules.

Main Functions:
- User registration
- User authentication (sign in)

### 1.2.5 Dependency Descriptions:

- Product: This is the main entity managed by the inventory module. It is also required by the analysis module to generate reports and visualizations.
- Published_Product: This entity represents the products that have been published from the inventory module. These products can be analyzed in the analysis module and sold through the sales module.
- Order: This is an entity generated within the sales module when a user completes a purchase of a published product.
- Custom_User: This entity is created within the access module and contains the relevant information about the registered users. It is required by the inventory module, analysis module, and sales module to control access to various views in the application.


## 1.3. Data Model    
![DatabaseDiagram (2)](https://github.com/user-attachments/assets/50556bb1-4f12-4d63-804b-1bd1f1949a9f)
# 2. Mockups    
## Log in
![log in](https://github.com/user-attachments/assets/33b476ab-b016-4d3a-bfc8-2d02b62b6966)    
## Sign up    
![Sign up](https://github.com/user-attachments/assets/fd43eab0-3741-4a6e-8bc2-16039ed9edc6)

## Home (Customers can only see the products on sale, and foundations can only see the donated ones).
![home](https://github.com/user-attachments/assets/50e54556-cca2-498b-acdd-1e55ca3b6d41)



## Add productos into the shopping cart
![Add to cart](https://github.com/user-attachments/assets/a9ed0b21-56ac-43e9-b450-f49062c04aa9)

## Shopping cart view   
![shopping cart](https://github.com/user-attachments/assets/17106ef6-93d8-4236-9db2-9eac05d3d4d6)

## Generated Order

![Order](https://github.com/user-attachments/assets/0908a492-9004-44db-8fc2-acbd6507202a)

## Restaurant chain home (Can edit or delete published products)    
![Edit or delete published product](https://github.com/user-attachments/assets/9c9f1fbc-bf8a-4498-a098-3b433aa7e670)

## Inventory (The first step is to create the products that they sell).    
![create product](https://github.com/user-attachments/assets/2410a8d3-238b-4a40-9206-4913330dfef2)

## Inventory (After creating the products, they add them to the inventory with the quantity produced that day).     
![add product](https://github.com/user-attachments/assets/7740e49f-7612-4ac5-a6d4-cc0562bab908)

## Analysis    
![Analysis](https://github.com/user-attachments/assets/e8827945-2e38-41b0-ace7-06bf38403573)


# 3. Repository
https://github.com/samuelAriza/PantryPal

# 4. Video
https://eafit-my.sharepoint.com/:v:/g/personal/saarizag_eafit_edu_co/EYDds3YHGa9Ih4ZsNFnbDGQB0QS3Go8Mn5dufXs9knv4rQ?e=DdffYa&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D






