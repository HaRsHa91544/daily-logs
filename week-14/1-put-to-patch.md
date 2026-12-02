# Today, I solved the problem which is found at yesterday's discovery.

## Problem: When 2 users update different fields of product at the same time - Conflicts may arise due to entire product updation.

## On backend side the implementation of update product route is to allow one or more fields to update which is acceptable.

## But on the client side the implementation is sending the entire product even if only some fields are changed to update it.

## I solved this problem by only extracting updated fields and only sending them to backend.

## Here is the PROOF OF BUILD:
<a href="https://github.com/HaRsHa91544/product-management-app/commit/ca6868da1ebe23cb84e1fcaf246570b019147b2b">Click to open the commit</a>