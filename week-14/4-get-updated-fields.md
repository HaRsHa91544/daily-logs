# Problem: If an user submit a non changed product to update then the app is allowing to send request with empty fields.

## Product Actions Update Product Hook:
### 1. It calls `getUpdatedFields() utility function` which returns updated fields only without sending the entire product to update as a backend request.
### 2. Even if no fields are changed it returns the product object with id.
### 3. And API request is sent even if no fields are changed.

## How I solved it?
### 1. I changed the `getUpdatedFields() utility function` to return the updated fields object only when the product is changed.
### 2. If the product is unchanged then it returns null.
### 3. And product actions hook throws the error.
### 4. Product Form shows the error.

## Test Case:
### 1. Change and update the product.
### 2. Don't change but try to update the product.
