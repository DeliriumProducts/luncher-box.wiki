# Product API

This page contains information on how to use the Product API

## Getting all products

- Route: **/products/**

- Method: **GET**

- Required parameters / body: **no**

- Requires authorization: **no**

- Example:
	- Request:
		- **GET** at `http://localhost:8000/products/`
	- Response:
	```json
	[
			{
				"name": "Hamburger",
				"description": "Tasty hamburger with 100% real meat!",
				"image": "https://some-images.com/hamburger.png",
				"price": 4.99
			},
			{
				"name": "Cheeseburger",
				"description": "Tasty Cheeseburger with 100% real cheese!",
				"image": "https://some-images.com/cheeseburger.png",
				"price": 8.99
			}
	]
	```

## Getting a certain product

- Route: **/products/:productId**

- Method: **GET**

- Required parameters / body: **yes**
	- Parameter: productId - specifies which product to get

- Requires authorization: **no**

- Example:
	- Request:
		- **GET** at `http://localhost:8000/products/2`
		
	- Response:
	```json
	{
		"name": "Hamburger",
		"description": "Tasty hamburger with 100% real meat!",
		"image": "https://some-images.com/hamburger.png",
		"price": 4.99
	}
	```


## Creating a product

- Route: **/products/**

- Method: **POST**

- Required parameters / body: **yes**
	- Body:
		- Name (String)
		- Description (String)
		- Image (URL)
		- Categories (Array of category Ids)

- Requires authorization: **yes**

- Example:
	- Request:
		- **POST** at `http://localhost:8000/products/`
		- Body:
	```json
	{
		"name": "Hamburger",
		"description": "Tasty hamburger with 100% real meat!",
		"image": "https://some-images.com/hamburger.png",
		"price": 4.99,
		"categories": [
			{
				"id": 1
			},
			{
				"id": 2
			}
		]
	}
	```

	- Response:

	```json
	"New product created!"
	```

## Editing a category

- Route: **/categories/:categoryId**

- Method: **PUT**

- Required parameters / body: **yes**
	- Parameter: categoryId - specifies which category to edit
	- Body:
		- Name of category (String)
		- Image of category (URL)

- Requires authorization: **yes**

- Example:
	- Request:
		- **PUT** at `http://localhost:8000/categories/2`
		- Body:
	```json
	{
		"name": "New burgers",
		"image": "https://some-images.com/new-burgers.png",
	}
	```

	- Response:

	```json
	"Category updated!"
	```

## Deleting a category

- Route: **/categories/:categoryId**

- Method: **DELETE**

- Required parameters / body: **yes**
	- Parameter: categoryId - specifies which category to delete

- Requires authorization: **yes**

- Notes: Will only delete the products if they don't belong to any other category

- Example:
	- Request:
		- **DELETE** at `http://localhost:8000/categories/2`

	- Response:

	```json
	"Category deleted!"
	```
