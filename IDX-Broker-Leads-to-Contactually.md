Using the Contactually API docs found here: http://developers.contactually.com/docs/

POST call is made to pass lead information. This is formatted into json.

API response is 201 for the creation of a lead. I expected 200. Keep that in mind for any error handling you might create for this call.

Remember that both IDX Broker and Contactually have API rate limits. Take those limits and any other applications using the two APIs into consideration.