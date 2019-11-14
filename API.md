> #### Quick Links:
> 1. [Product Routes](https://github.com/allanpichardo/comp354server/wiki/API#product-routes "Product Routes")
> 2. [User Routes](https://github.com/allanpichardo/comp354server/wiki/API#user-routes "User Routes")
> 3. [Shopping Cart Routes](https://github.com/allanpichardo/comp354server/wiki/API#cart-routes "Shopping Cart Routes")
> 4. [Order Routes](https://github.com/allanpichardo/comp354server/wiki/API#order-routes "Order Routes")

# Base URL
https://rocky-shore-99218.herokuapp.com/

# API Response
Every call responds with a JSON payload in the following format:
```JavaScript
{
    is_success: true,
    message: "This was a good call!",
    contents: [
        {
            id: 22,
            you: 'get',
            the: 'point'
        }
    ],
    pages: 1
}
```
## Response Properties
| Property      | Type          | Summary  |
| ------------- |:-------------:| -----:|
| `is_success`    | boolean       | `true` if the request was successful, otherwise `false` |
| `message`      | string      | A status message for the response, if there's an error, could be the error message |
| `contents` | array     | An array with the results of the call. The array can contain 1 or many JSON objects |
| `pages` | integer     | The max number of pages for pagination |

# Product Routes
## Retrieving Products
| Type | URL | Summary | Parameters
| ------------- |:-------------:| -----:| -----:|
| GET | https://rocky-shore-99218.herokuapp.com/products | get a paginated, optionally sorted, list of product summaries | `page` - Current page to view. `max` - Max results per page. `sort` - A key to sort by (must be a key that exists in the results). `asc` - sort ascending |
| GET | https://rocky-shore-99218.herokuapp.com/categories | get a paginated list of categories | `page` - Current page to view. `max` - Max results per page. |
| GET | https://rocky-shore-99218.herokuapp.com/manufacturers | get a paginated list of manufacturers | `page` - Current page to view. `max` - Max results per page. |
| GET | https://rocky-shore-99218.herokuapp.com/products/(id) | Get full details for product with id `(id)` |
| GET | https://rocky-shore-99218.herokuapp.com/categories/(id) | Get full details for category with id `(id)`  |
| GET | https://rocky-shore-99218.herokuapp.com/manufacturers/(id) | Get full details for manufacturer with id `(id)`  |
## Adding New Products
| Type | URL | Summary |
| ------------- |:-------------:| -----:|
|POST | https://rocky-shore-99218.herokuapp.com/products/| Create New Product |

| Form Field | Example | Summary |
| ------------- |:-------------:| -----:|
|`name` | NES Classid Edition |The title of the listing|
|`price`|100.99|The price of the item|
|`quantity`|1|The initial quantity|
|`description`|This is the notorious NES classic edition. It's been hacked with 500 ROMS added. Comes with only one controller.|A long description of the listing|
|`sellerId`|1|The user ID of the seller|
|`manufacturer`|Nintendo|The name of the manufacturer|
|`category`|Video games|The primary category of the product|
|`image1`|required: (must be an image file) |Image #1|
|`image2`|optional: image file|Image #2|
|`image3`|optional: image file|Image #3|
|`image4`|optional: image file|Image #4|
### Example Response:
```JavaScript
{
    "is_success": true,
    "message": "New product added",
    "contents": [
        {
            "id": 17,
            "name": "NES Classid Edition",
            "price": 100.99,
            "quantity": 1,
            "sellerId": 1,
            "manufacturerId": 2,
            "description": "This is the notorious NES classic edition. It's been hacked with 500 ROMS added. Comes with only one controller.",
            "created": "2019-10-20T20:51:42.000Z",
            "categories": [
                {
                    "id": 2,
                    "name": "Video games",
                    "created": "2019-10-20T20:39:56.000Z"
                }
            ],
            "manufacturer": {
                "id": 2,
                "name": "Nintendo",
                "created": "2019-10-20T20:17:28.000Z"
            },
            "images": [
                {
                    "id": 10,
                    "productId": 17,
                    "url": "http://localhost:3040/684b966ac84054bf72ca6dbf243f823c1571604702660.jpeg",
                    "created": "2019-10-20T20:51:43.000Z"
                },
                {
                    "id": 11,
                    "productId": 17,
                    "url": "http://localhost:3040/263943b573df33199bb6aa77c01aea3a1571604702663.jpeg",
                    "created": "2019-10-20T20:51:43.000Z"
                }
            ]
        }
    ],
    "pages": 1
}
```
# User Routes
## Retrieving and Deleting Users
| Type | URL | Summary | 
| ------------- |:-------------:| -----:| 
| GET | https://rocky-shore-99218.herokuapp.com/users | get all currently registered users on the site | 
| GET | https://rocky-shore-99218.herokuapp.com/users/{id} | get a specific user with id `{id}` | 
| DELETE | https://rocky-shore-99218.herokuapp.com/users/{id} | removes the user with id `{id}` from the user database |  

## Updating Users
| Type | URL | Summary | Form Field
| ------------- |:------------:| -----:| ------:|
|PUT | https://rocky-shore-99218.herokuapp.com/users/{id}/profileImage | Update a User's **ProfileImage** with `{id}` | `image` - must be an image file. The user's new profile pic |
|PUT | https://rocky-shore-99218.herokuapp.com/users/{id}/details | Update a User's **Details** with `{id}`| `firstName`, `lastName`, `primaryAddress`, `alternateAddress`. User can submit any combination. Subject to the same rules as a POST request.|
|PUT | https://rocky-shore-99218.herokuapp.com/users/{id}/password | Update a User's **Password** with `{id}` | `currentPassword` - the user's current password. `newPassword` - the user's desired new password.|

## Adding New Users
| Type | URL | Summary 
| ------------- |:-------------:| -----:| 
|POST | https://rocky-shore-99218.herokuapp.com/users | Create New User |

| Form Field | Example | Summary |
| ------------- |:-------------:| -----:|
|`password` | password123 |The user's password. A string with min length 8.|
|`repeat_password` | password123 |The user's password written exactly the same |
|`firstName`|Anne-Lauré|The user's first name. A required string that must match the following pattern(/^[A-zÀ-ú\-]{2,30}$/). All accented characters and the dash `"-"` are accepted. |
|`lastName`|Mills|The user's last name. A required string that must match the following pattern(/^[A-zÀ-ú\-]{2,30}$/). All accented characters and the dash `"-"` are accepted. |
|`primaryAddress`|5573 av Wellsworth, Montreal, Canada|Required: The user's primary address.|
|`alternateAddress`|421 Main Hospital PO Box 22, Montreal, Canada|Not Required: The user's alternate address.|
|`email`|annelaure_mills@gmail.com|The user's email. This will also function as their username. The email **must be unique**. A valid email ending in either ".com" or ".net".|
|`image`|`profilepic.png` (must be an image file) |The user's profile pic image|

### Example Response
```JavaScript
{
    "is_success": true,
    "message": "User created",
    "contents": [
        {
            "id": 59,
            "password": "password123",
            "firstName": "Anne-Lauré",
            "lastName": "Mills",
            "primaryAddress": "5573 av Wellsworth, Montreal, Canada",
            "alternateAddress": "421 Main Hospital PO Box 22, Montreal, Canada",
            "imageUrl": "http://localhost:3040/profiles/ce445438a549abb1d4efb9826f149c791572524870030.png",
            "email": "annelaure_mills@gmail.com",
            "created": "2019-10-31T12:27:50.000Z"
        }
    ],
    "pages": 1
}
```
# Cart Routes
## Retrieving, Deleting, and Adding to a User's Shopping Cart
| Type | URL | Summary | Form Field |
| ------------- |:-------------:| -----:| -----:|
| GET | https://rocky-shore-99218.herokuapp.com/users/{id}/cart | get all items and their quantities currently placed in the user's shopping cart with userId `{id}`  | |
| DELETE | https://rocky-shore-99218.herokuapp.com/users/{id}/cart | remove an item or items from a user's shopping cart with userId `{id}`| `productId` - The product with the productId that the user wishes to remove. `quantity` - the number of items of the aforementioned product to be removed | 
| POST | https://rocky-shore-99218.herokuapp.com/users/{id}/cart | add an item or items to a user's shopping cart with userId `{id}`| `productId` - The product with the productId that the user wishes to add. `quantity` - the number of items of the aforementioned product to be added|

| Form Field | Example | Summary |
| ------------- |:-------------:| -----:|
|`productId` | 19|The unique product's id. An integer.|
|`quantity` | 3|The user's desired quantity to be added to the cart. Must be less or equal to the quantity value in the product table. An integer. |

### Example `GET` Route Call
**Route Address:** `https://rocky-shore-99218.herokuapp.com/users/2/cart`

Response:
```JavaScript
{
    "is_success": true,
    "message": "Got shopping cart items",
    "contents": [
        {
            "id": 1,
            "userId": 2,
            "productId": 1,
            "quantity": 1,
            "created": "2019-10-25T14:07:38.000Z"
        },
        {
            "id": 4,
            "userId": 2,
            "productId": 3,
            "quantity": 1,
            "created": "2019-10-29T23:39:35.000Z"
        }
    ],
    "pages": 1
}
```

### Example `POST` Route Call
| Route Address | Body |
| ------------- |:-------------:|
| `https://rocky-shore-99218.herokuapp.com/users/4/cart` | `{"productId": "19","quantity": "3"}`|

#### _Failed_ Example Response (Requested quantity > Product Quantity)
Returns an up-to-date description of the product that was attempted to add to cart:
```JavaScript
{
    "is_success": false,
    "message": "Check product \"quantity\": The quantity you have asked for (3) is greater than the product stock (1)",
    "contents": [
        {
            "id": 19,
            "name": "NES Classic Edition",
            "price": 100.99,
            "quantity": 1,
            "sellerId": 1,
            "manufacturerId": 2,
            "description": "This is the notorious NES classic edition. It's been hacked with 500 ROMS added. Comes with only one controller.",
            "created": "2019-10-20T21:12:12.000Z"
        }
    ],
    "pages": 1
}
```
#### _Succeeded_ Example Response (Requested quantity <= Product Quantity)
Returns a snapshot of the item and it's current **total** quantity placed in the user's cart. In this example, user with userId 4 already had 1 product with productId 19 in the cart -- after adding another, "quantity" was updated to 2:
```JavaScript
{
    "is_success": true,
    "message": "Item with productId 19 and quantity 1 added to cart",
    "contents": [
        {
            "id": 9,
            "userId": 4,
            "productId": 19,
            "quantity": 2,
            "created": "2019-10-31T19:58:36.000Z"
        }
    ],
    "pages": 1
}
```

# Order Routes
## Getting a User's order history
| Type | URL | Summary |
| ------------- |:-------------:| -----:|
| GET | https://rocky-shore-99218.herokuapp.com/users/{id}/orders | get entire history of user's orders with userId `{id}`  | 

## Posting a new order
| Type | URL | Summary | Form Field |
| ------------- |:-------------:| -----:| -----:|
| POST | https://rocky-shore-99218.herokuapp.com/users/{id}/orders | process the contents of a user's cart with userId `{id}` | `shippingAddress` - the user's choice between their _primaryAddress_ or _alternateAddress_ |

#### Clarification:
The POST Route looks at every item that user with userId `{id}` has in their cart, and attempts to add each to the database table _Orders_. If successful, this signifies that the item has been purchased. 

**Notice**: processing a user's cart orders changes other tables in the database: the items in _ShoppingCart_ are deleted, and the `quantity` in _Products_ is deducted.

### Example `POST` Route Call
| Route Address | Body |
| ------------- |:-------------:|
| `https://rocky-shore-99218.herokuapp.com/users/2/orders` | `{ "shippingAddress": "412 InAndOut Road" }`|
```JavaScript
{
    "is_success": true,
    "message": "order placed",
    "contents": [
        {
            "id": 71,
            "buyerId": 2,
            "sellerId": 130,
            "productId": 36,
            "shippingAddress": "412 InAndOut Road",
            "quantity": 3,
            "totalCost": 60,
            "delivered": 0,
            "created": "2019-11-07T17:04:05.000Z"
        },
        {
            "id": 72,
            "buyerId": 2,
            "sellerId": 1,
            "productId": 1,
            "shippingAddress": "412 InAndOut Road",
            "quantity": 1,
            "totalCost": 749.99,
            "delivered": 0,
            "created": "2019-11-07T17:04:05.000Z"
        }
    ],
    "pages": 1
}
```