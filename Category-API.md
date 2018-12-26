# Category API

This page contains information on how to use the Category API

## Getting all categories

- Route: **/categories/**

- Method: **GET**

- Required parameters / body: **no**

- Example:
	- Request:
		- **GET** at `http://localhost:8000/categories/`
	- Response:
```json
[
	{
		"name": "Burgers",
		"image": "https://some-images.com/burgers.png"
	},
	{
		"name": "Soups",
		"image": "https://some-images.com/soup.png"
	},
]
```

## Getting a certain category + Its products

- Route: **/categories/:categoryId**

- Method: **GET**

- Required parameters / body: **yes**
	- Parameters: categoryId - specifies which category to get

- Example
	- Request:
		- **GET** at `http://localhost:8000/categories/2`

	- Response:
```json
{
	"name": "Burgers",
	"image": "https://some-images.com/burgers.png",
	"products": [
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
		},
	]
}
```



