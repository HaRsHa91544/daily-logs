# Today, I discovered two behaviours in the product management app.

## 1. When 2 users update same fields of product at a time - Last request fields are finalized. It is not a problem.
## 2. When 2 users update different fields of product at the same time - Conflicts may arise due to entire product updation. - It is a problem.

## Why problem 2 arised: I'm updating the entire product using PUT request to the server.

## Solution: I should update the product only with changed fields not entire product using PATCH request.