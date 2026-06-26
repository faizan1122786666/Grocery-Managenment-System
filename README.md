# Grocery Management System

## Description

Grocery Management System is a console-based C++ application developed using Object-Oriented Programming concepts. The system allows users to select grocery items from different categories, add items to a cart, remove items, check their total bill, receive a discount on eligible purchases, and save the final purchase summary in a text file.

This project demonstrates the use of classes, inheritance, vectors, file handling, constructors, and basic cart management logic in C++.

## Features

- User name and budget input
- Grocery categories:
  - Vegetables
  - Fruits
  - Bakery
- Add items to cart
- Remove items from cart
- Quantity and inventory management
- Budget warning system
- 15% discount on purchases over $30
- Purchase summary saved in `purchase_summary.txt`
- Console-based menu system

## OOP Concepts Used

- Classes and Objects
- Inheritance
- Encapsulation
- Constructors
- Vectors
- File Handling

## Classes

### Product
Stores basic product details such as item name and price.

### Item
Inherits from Product and adds item quantity.

### Cart
Handles cart operations such as adding items, removing items, displaying selected items, and calculating total cost.

### Shop
Manages grocery categories, inventory, shopping flow, budget checking, and cart interaction.

## How to Run

### Step 1: Rename the file

```bash
mv "Grocery Management System.cpp.txt" GroceryManagementSystem.cpp