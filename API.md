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

# Routes
## Products
| Type | URL | Summary | Parameters
| ------------- |:-------------:| -----:| -----:|
| GET | https://rocky-shore-99218.herokuapp.com/products | get a paginated, optionally sorted, list of product summaries | `page` - Current page to view. `max` - Max results per page. `sort` - A key to sort by (must be a key that exists in the results). `asc` - sort ascending |
| GET | https://rocky-shore-99218.herokuapp.com/categories | get a paginated list of categories | `page` - Current page to view. `max` - Max results per page. |
| GET | https://rocky-shore-99218.herokuapp.com/manufacturers | get a paginated list of manufacturers | `page` - Current page to view. `max` - Max results per page. |
| GET | https://rocky-shore-99218.herokuapp.com/products/(id) | Get full details for product with id `(id)` |
| GET | https://rocky-shore-99218.herokuapp.com/categories/(id) | Get full details for category with id `(id)`  |
| GET | https://rocky-shore-99218.herokuapp.com/manufacturers/(id) | Get full details for manufacturer with id `(id)`  |
