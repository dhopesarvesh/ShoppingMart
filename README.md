Shopping Cart System

Project Description

The Shopping Cart System is a simple e-commerce application that allows users to browse products, add them to a cart, and simulate a checkout process. 
The backend provides API endpoints for fetching product data and submitting orders, while the frontend displays products in a grid, manages cart state, and calculates the total price. 
Bonus features include updating item quantities and persisting the cart using localStorage for a seamless user experience.

Core Features

Backend:

API endpoint that returns a hardcoded JSON list of products (id, name, price, imageUrl).

API endpoint that accepts a list of product IDs and quantities, logs the order, and returns a success message.

Frontend:

Fetch and display products in a grid layout.

"Add to Cart" button for each product.

Manage the cart state on the client side.

Cart view (modal or separate page) showing items, quantities, and total price.

"Checkout" button to send cart data to the backend endpoint.

Bonus Features:

Update item quantities in the cart.

Persist cart contents using localStorage.

How to Run the Project
1. Obtain the Project

Extract the Shopping Cart folder or clone the project from the provided Git repository.

2. Start the Servers

Frontend:

Open the frontend code in Visual Studio Code.

Install the Live Server extension.

Open the frontend folder in VS Code and start the server by clicking Go Live. (Note: Do not use the default file-system server URL.)

Open a browser and navigate to:

http://localhost:5500/products.html


Backend:

Ensure that IntelliJ IDEA is installed.

Import the Backend folder into IntelliJ IDEA.

Start the backend server. The API will be accessible at:

http://localhost:8080/products
