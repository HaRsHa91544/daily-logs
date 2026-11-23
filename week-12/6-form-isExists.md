# On 21/11/26, I removed isExists field in the entire product management application.

## Why I removed?

### It is actually used to determine wheather Product Form and actions should use update product related things or add product things.

### It adds an another layer of source of truth. We can use ID field to determine the above thing.

### So, I removed it.

## Here is the PROOF OF BUILD:
<a href="https://github.com/HaRsHa91544/product-management-app/commit/f14eafc56cf62f14691b8ef76770e176ae321159">Click to open the commit</a>