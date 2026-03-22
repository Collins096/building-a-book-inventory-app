# Book Inventory Project

This project is a simple **Book Inventory table** built using **HTML and CSS**.  
It demonstrates structured tables, styling with classes, and a visual rating system.

## Features

- Table with columns: **Title, Author, Category, Status, Rate**  
- Status options for each book:
  - `Read`
  - `To Read`
  - `In Progress`
- Visual rating system using spans with linear gradients:
  - 1 dot for "one" rating
  - 2 dots for "two" rating
  - 3 dots for "three" rating
- Rows styled differently using attribute selectors (`read`, `to-read`, `in-progress`)  
- Accessible elements with `sr-only` classes for screen readers

## HTML Structure

- Each row in the table body has a class: `read`, `to-read`, or `in-progress`  
- Status and Rate columns use **nested `<span>` elements** for styling  
- Rating dots are dynamically filled using CSS selectors like `:first-of-type` and `:nth-of-type(-n+2)`

## How to Use

1. Open `index.html` in a browser.  
2. View the table and see how status and rating are displayed.  
3. Customize books by editing table rows and adjusting classes.  

## CSS Highlights

- Attribute selectors for different row classes (`read`, `to-read`, `in-progress`)  
- Linear gradients for visual rating dots  
- Inline-block spans for proper alignment  
- Fully responsive table with fixed width columns for consistency  

## Author

**Collins Mwangi**  
- Email: mwangicollins071@gmail.com  
