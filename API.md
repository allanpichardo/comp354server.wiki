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

## Adding New Users
| Type | URL | Summary |
| ------------- |:-------------:| -----:|
|POST | https://rocky-shore-99218.herokuapp.com/users | Create New User |

| Form Field | Example | Summary |
| ------------- |:-------------:| -----:|
|`password` | password123 |The user's password. A string with min length 8.|
|`repeat_password` | password123 |The user's password written exactly the same |
|`firstName`|Anne-Lauré|The user's first name. A required string that must match the following pattern(/^[A-zÀ-ú\-]{2,30}$/). All accented characters and the dash `"-"` are accepted. |
|`lastName`|Mills|The user's last name. A required string that must match the following pattern(/^[A-zÀ-ú\-]{2,30}$/). All accented characters and the dash `"-"` are accepted. |
|`primaryAddress`|5573 av Wellsworth|Required: The user's primary address.|
|`alternateAddress`|421 Main Hospital PO Box 22|Not Required: The user's alternate address.|
|`email`|sarahm@gmail.com|The user's email. This will also function as their username. A valid email ending in either ".com" or ".net".|
|`imageUrl`|(must be an image file) |The user's profile pic image|