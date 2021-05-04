# API Routes

- ## Cart
    - `/carts`
      - **POST** create a new cart
    -  `/cart/:id`
       -  **GET** all items in a cart
       - **PATCH** item in the cart(qty)
       -  **DELETE** item in the cart

 - ## Products
     - `/products`
       - **GET** a list of products
       - **POST** create a new product
    - `/products/:id`
        - **GET** a single product
        - **PATCH** an item listing
        - **DELETE** a listing
    -`/products/:id/reviews`
        - **GET** all reviews on a product by its id
        - **DELETE** a review
    - `/products/:id/photos`
        - **GET** all photos
    - `/products/:id/photos/:id`
        - **DELETE** a photo

- ##  Orders
    - `/orders`
        - **POST** create new order
    - `/orders/users/:id`
        - **GET** all orders by a user
    - `/orders/stores/:id`
        - **GET** all orders by a store

- ## Search
    - `/search/productName`
      - **GET** a single product based on the name of the product you search
    - `/search/tag`
      -  **GET** a list of items associated with that tag name


- ## Store
  - `/stores/`
    - **GET** all stores
  - `/stores/:id`
    - **GET** a single store
  - `/stores/:id/products`
    - **GET** all products in a single store

- ## Users
   - `/users`
     - **POST** create a new user
   - `/users/:id`
     - **GET** user profile
     - **PATCH** user information
     - **DELETE**a user
   - `/users/:id/favorites`
     - **GET** all favorited products by user id
   - `/users/:id/favorites/:id`
     - **DELETE** a favorited product by user id
