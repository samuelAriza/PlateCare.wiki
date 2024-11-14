# 1. Project requirements
| Requirement identifier | Requirement | Developed (Yes / No) |
|-----------|-----------|-----------|
| [RF-1] | (Sprint 3: Download graphs) The analytics module could provide the restaurant chain admin with the ability to download the charts. | Yes |
| [RF-2] | (Sprint 4: Remove published products) After publishing products, the sales module shall provide the restaurant chain admin with the ability to delete the published products. | Yes |
| [RF-3] | (Sprint 2: Remove products from inventory) After adding products, the inventory module shall provide the restaurant chain admin with the ability to delete products from the inventory. | Yes |
| [RF-4] | (Sprint 3: Remove products from cart) After adding products, the sales module shall provide the consumer with the ability to delete products from the shopping cart. | Yes |
| [RF-5] | (Sprint 2: Log in) After registering, the system shall provide the user with the ability to log in to their specific account. | Yes |
| [RF-6] | (Sprint 2: Register) The system shall provide the user with the ability to register a new account only if they do not have one. | Yes |
| [RF-7] | (Sprint 3: Customize graphs) After logging in, the analytics module could provide the restaurant chain admin with the ability to see the selected chart (pie or bar) and variables. | Yes |
| [RF-8] | (Sprint 4: View graph by category) After logging in, the analytics module shall provide the restaurant chain admin with the ability to see a chart showing the quantity of products sold in each category. | Yes |
| [RF-9] | (Sprint 3: View published products graph) After logging in, the analytics module shall provide the restaurant chain admin with the ability to see a chart showing the percentage of products sold, donated, and wasted from the products added to the inventory module. | Yes |
| [RF-10] | (Sprint 2: Add products to cart (foundation)) After logging in, the sales module shall provide the foundation with the ability to add the products to the shopping cart by specifying the required quantity. | Yes |
| [RF-11] | (Sprint 2: Add products to cart (consumer)) The sales module shall provide the consumer with the ability to add products to the shopping cart by specifying the required quantity. | Yes |
| [RF-12] | (Sprint 2: View products (foundation)) The sales module shall provide the foundation’s admin with the ability to see only donation-type products. | Yes |
| [RF-13] | (Sprint 1: View products (consumer)) The sales module shall provide the consumer with the ability to see only sale-type products, along with the available quantity, price, and availability time. | Yes |
| [RF-14] | (Sprint 1: Publish products) The sales module shall provide the restaurant chain admin with the ability to publish the products by specifying the quantity, publication price, availability time, and type (donation or sale). | Yes |
| [RF-15] | (Sprint 1: Add products to inventory) After logging in, the inventory module shall provide the restaurant chain admin with the ability to add the products to the inventory by specifying the category, quantity, and price. | Yes |
| [RF-16] | (Sprint 3: Complete purchase) After adding products to the shopping cart, the sales module shall provide the consumer and the foundation with the option to complete their purchase. | Yes |
| [RF-17] | (Sprint 4: Add the restaurant branches) After registering a restaurant chain, the access module shall provide the administrator with the option to add the branches. | Yes |

# 2. Infographic
![PlateCare](https://github.com/user-attachments/assets/9992542b-5236-4ea4-8447-585dde94b8a6)

# 3. System design
## 3.1. Deployment View
![class-diagram (2)](https://github.com/user-attachments/assets/51900e89-ce82-43f6-ac52-e0fac080e932)

## 3.2. Implementation View
![Untitled Diagram drawio (2)](https://github.com/user-attachments/assets/0fd2f95a-f4b9-4c51-932e-e3afc0d68dea)

Changes made to the system's main functions will be highlighted, emphasizing the most relevant updates and additions across different modules. These changes include the replacement of existing functions with new implementations or names and the incorporation of new functions.

### 3.1.1 inventory_module (Inventory Module)
This module manages the lifecycle of products within the system, allowing users to create, edit, view, delete, and publish products. It handles the available products and enables custom users to manage product publications.

- home_restaurant_chain was added

### 3.1.2 analysis_module (Analysis Module)
This module provides analysis and graphical visualizations of published products. It also generates custom charts that users can download or view on the platform. It depends on the inventory module to retrieve products in stock and on the sales module to access published products in order to generate useful reports for users.

- download_chart was deleted

### 3.1.3 sales_module (Sales Module)
This module handles the sales of published products, allowing users to add products to a shopping cart, generate purchase orders, and view or edit products in the cart. It includes a subcomponent called Shopping cart, which manages the products added for purchase.

- show_order_detail was added


### 3.1.4 access_module (Access Module)
This module manages user access to the system, allowing new users to register and existing users to authenticate (sign in). It relies on custom users to control access to the system and manage interactions with other modules.

The following functions were added:

- select_view
- create_branch

### 3.1.5 Note
The following was added:
The inventory_module provides Wasted_Product to the analysis_module and sale_module components, which depend on it for their operation.


## 3.3. Data Model
![DatabaseDiagram (4)](https://github.com/user-attachments/assets/967209c0-143e-4f43-9bf6-0cdb33d38e01)

# 4. Usability analysis
| Comment / Observation| Possible improvement action| Improvement implementation (Yes / No) |
|-----------|-----------|-----------|
| The logo appears to be interactive, showing the option to be clicked; however, when I click on it, no action occurs. | In the sections of the pages where no action is required when clicking the logo, the <a> tag will be removed, leaving only the <img> tag. | Yes. |    
| I would like to have a section where the restaurants that have sold the most products at reduced prices or have made donations can be displayed. | Add a carousel banner that displays the restaurants with the highest sales or donations, with an option to click and navigate to the products offered by these restaurants. | No|    
| I would like to have the option to set the web application to a specific language. | Add a dropdown button in the navigation bar that provides the option to choose from multiple languages to translate the page. | No. |
| I would like additional information about the function of each button or section to appear when hovering over certain buttons. | Use Bootstrap's tooltip feature to display additional information about the button's functionality when hovering over it. | Yes. |
| I would like additional information about the purpose of each section to be displayed when entering them. | Add text boxes specifying the purpose or functionality of the section the user is currently in. | No. |
| I would like the text on the home banner to stand out more, as the white font on a light background is not easily visible. | Darken the background and add shadow to the text to make it stand out more and improve readability. | No. |
# 5. Future work
In the future development of the web application, the following functionalities could be implemented:

- **Comprehensive payment system:** Integrate a payment system that includes gateways like PSE, ensuring secure and fast transactions.
- **Customer management as registered users:** Create customer profiles to record personalized information on their purchases, donations, and acquired products, allowing for a detailed and individualized history.
- **Mystery package system:** Offer mystery product packages, optimizing product distribution without relying on individual customer preferences.
- **Order pickup map:** Include a map that makes it easier for customers to locate and pick up their orders conveniently.
- **Notification system:** Implement alerts to notify customers when a restaurant offers specific food items, keeping them informed in real time.
- Provide the chain restaurant administrator with the ability to edit published products.

# 6. Repository
https://github.com/samuelAriza/PantryPal
# 7. Video
https://eafit-my.sharepoint.com/:v:/g/personal/saarizag_eafit_edu_co/EU6sOHNxgUdJqlB0HswMjYgBy9G5amCKC2J5BwwhZdUTxw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=T5OMdJ
