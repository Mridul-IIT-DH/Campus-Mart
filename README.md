# CampusMart

## Project Overview
CampusMart is an exclusive online marketplace designed specifically for the IIT community. This platform facilitates the buying, selling, and exchanging of goods among IITians, creating a safe and efficient environment for transactions. The aim to streamline the process of connecting buyers and sellers, making it easier for students to find what they need at affordable prices.

## Features
* **User Authentication:** Secure user registration and login.
* **Product Listings:** Create, view, update, and delete product listings.
* **Wishlist:** Add and remove items from a personal wishlist.
* **Real-time Messaging:** Communicate with other users to negotiate and arrange transactions.
* **User Ratings:** Rate and review other users to build trust within the community.
* **Transaction History:** Keep track of all your purchases and sales.
* **Categorized Browsing:** Browse products by category.

## Technologies Used
- **Backend**: Python, Flask
- **Database**: MySQL
- **Frontend**: HTML, CSS, JavaScript
- **API**: RESTful APIs for seamless communication between the frontend and backend
- **Design Tools**: Figma for prototyping and design
- **Version Control**: GitHub for version management and collaboration

## API Endpoints
Here are the main API endpoints available:

*   **Authentication:**
    *   `POST /register`: Register a new user.
    *   `POST /login`: Log in a user.

*   **Users:**
    *   `GET /users`: Get a list of all users.
    *   `GET /users/<user_id>`: Get a specific user's details.

*   **Products:**
    *   `GET /products`: Get all product listings.
    *   `GET /products/<product_id>`: Get details for a specific product.
    *   `POST /add_listing`: Add a new product listing.
    *   `PUT /product/<product_id>`: Update a product listing.
    *   `DELETE /product/<product_id>`: Delete a product listing.

*   **Wishlist:**
    *   `GET /wishlist/<user_id>`: Get a user's wishlist.
    *   `POST /wishlist`: Add a product to the wishlist.
    *   `DELETE /wishlist/<listing_id>`: Remove a product from the wishlist.

*   **Messaging:**
    *   `GET /messages/<user_id>`: Get all messages for a user.
    *   `POST /message`: Send a message to another user.

## Setup and Installation
1.  **Clone the repository:**
    ```bash
    git clone https://github.com/Kapil-IITDh/CampusMart
    ```
2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
3.  **Set up the database:**
    *   Make sure you have MySQL installed and running.
    *   Create a database named `CampusMart`.
    *   Execute the SQL script in `Database/Database_Creation.sql` to create the tables.
4.  **Run the application:**
    ```bash
    python Code/API/app.py
    ```

## Database Schema
The database consists of the following tables:

*   **Users:** `userID`, `name`, `email`, `department`, `userType`, `phoneNumber`, `passwordHash`
*   **Categories:** `categoryID`, `name`
*   **Listings:** `listingID`, `userID`, `title`, `description`, `selling_price`, `new_item_price`, `categoryID`, `grade`, `isActive`
*   **ListingImages:** `imageID`, `listingID`, `imgURL`
*   **Messages:** `messageID`, `senderID`, `receiverID`, `content`
*   **Ratings:** `ratingID`, `listingID`, `userID`, `ratingValue`
*   **Transactions:** `transactionID`, `buyerID`, `sellerID`, `listingID`
*   **Wishlists:** `wishlistID`, `userID`, `listingID`