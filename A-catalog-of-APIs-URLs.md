### APIs
  every microservisce provide certain services that can be accessed using API calling, and they used JSON  format data for both request parameters and response.
  
  
  *Catalog APIs*
  
  | URI  | Method | Description |
| ------------- | ------------- | ------------- |
| /query/topic/<topic>  | GET  | query all the books with the specified <topic>, returns JSON object represinting matching books information.  |
| /query/itemNumber/<itemNumber>  | GET  | query the book with the specified <itemNumber>, returns a JSON object represinting the book if the book. |
| /update/<itemNumber>  | PATCH  | change quantity or price or both for the specified book, new quantity or new price or both should be sent through request body in JSON format.  |