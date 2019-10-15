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
    ]
}
```
## Response Properties
| Property      | Type          | Summary  |
| ------------- |:-------------:| -----:|
| `is_success`    | boolean       | `true` if the request was successful, otherwise `false` |
| `message`      | string      | A status message for the response, if there's an error, could be the error message |
| `contents` | array     | An array with the results of the call. The array can contain 1 or many JSON objects |