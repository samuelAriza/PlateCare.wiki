# 1. Architecture & Data
## 1.1. Deployment Diagram
Same diagram as deliverable 2.

## 1.2. Component Diagram
![component drawio (1)](https://github.com/user-attachments/assets/f9d835c5-ec70-42c7-becf-6d8db86796b4)
Changes made to the system's main functions will be highlighted, emphasizing the most relevant updates and additions across different modules. These changes include the replacement of existing functions with new implementations or names and the incorporation of new functions.
### 1.2.1 inventory_module (Inventory Module)
This module manages the lifecycle of products within the system, allowing users to create, edit, view, delete, and publish products. It handles the available products and enables custom users to manage product publications.

The following functions were added:
- add_product_function
- add_product_view
- Search_products_suggestions
- edit_product_add_product
- show_add_product

### 1.2.2 analysis_module (Analysis Module)
This module provides analysis and graphical visualizations of published products. It also generates custom charts that users can download or view on the platform. It depends on the inventory module to retrieve products in stock and on the sales module to access published products in order to generate useful reports for users.

- display_custom_charts was replaced by customize_chart.

### 1.2.3 sales_module (Sales Module)
This module handles the sales of published products, allowing users to add products to a shopping cart, generate purchase orders, and view or edit products in the cart. It includes a subcomponent called Shopping cart, which manages the products added for purchase.

- generate_order was replaced by buy_order.
- view_products was replaced by show_shopping_cart.
- edit_products was replaced by update_product_quantity.
- show_orders was added.

### 1.2.4 access_module (Access Module)
This module manages user access to the system, allowing new users to register and existing users to authenticate (sign in). It relies on custom users to control access to the system and manage interactions with other modules.

- register was replaced by sign_up.
- login_view was added.

## 1.3. Data Model 
![DatabaseDiagram (3)](https://github.com/user-attachments/assets/52b33337-45bc-4c00-abb0-64acd1b179bd)

In the data model, the Cart_product table was modified, the Order table was added, and three tables were removed: Purchase, Cart_Product_Shopping_Cart, and Shopping_Cart.

# 2. Corporate Image  
## 2.1 Logo
![logo](https://github.com/user-attachments/assets/0253feb2-6aeb-45a3-91b8-a7d883c23786)
## 2.2 Slogan
From the table to the world: PlateCare reduces, shares, and transforms.
## 2.3 Color palette
![paleta_de_colores](https://github.com/user-attachments/assets/a56905f7-ac80-49e1-bc5e-95161b5e726e)  
## 2.4 Integration of corporate image in the application web
![Captura de pantalla 2024-10-16 223712](https://github.com/user-attachments/assets/79dbce87-862e-4774-8fc6-6530804f9006)    
![Captura de pantalla 2024-10-16 223823](https://github.com/user-attachments/assets/f603aa1b-781c-43fa-872c-d5d04999ea39)
![Captura de pantalla 2024-10-16 223942](https://github.com/user-attachments/assets/918cdb1f-71c4-47ee-a5e1-475397c1b915)
![Captura de pantalla 2024-10-16 223934](https://github.com/user-attachments/assets/49a44692-4cf1-4858-9f33-5a473af40ea7)


# 3. Repository
https://github.com/samuelAriza/PantryPal

# 4. Video
https://eafit-my.sharepoint.com/:v:/g/personal/vbenitezz_eafit_edu_co/EUHklD0GS2lHnc_2eg_gwLYBovaysgJDzUcH7_PxoRNA4w?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=cttvdR

