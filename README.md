# ShopLedger

ShopLedger is a simple inventory and billing application built to manage daily business work in one place.
It helps small shops handle sales, purchases, stock, and basic reports without using notebooks or Excel.

The app is designed to reduce manual work, avoid mistakes, and save time every day.
It works smoothly on mobile, tablet, and desktop.

## What this app solves

- Stock quantity updates automatically
- Sales and purchases are never missed
- GST calculation is handled by the app
- Customer details are saved and reused
- Business numbers are visible anytime

## Main menus and purpose

Dashboard
- Shows today’s sales and monthly totals
- Highlights low-stock items clearly

Sales
- Create a bill when a customer buys items
- Price and GST are filled automatically
- Bill can be printed or saved as PDF

Purchase
- Enter new stock when items are bought
- Stock quantity increases automatically

Stock Adjustment
- Fix stock when items are damaged or corrected
- Reason is mandatory for clarity

Products
- Store product name, price, unit, and GST
- Used during billing and stock tracking

Customers
- Store customer name and mobile number
- Customer is added automatically during billing

Suppliers
- Store supplier details
- Used during purchase entry

Reports
- View daily and monthly sales
- Check stock status easily

Settings (Admin)
- Turn GST ON or OFF
- Control basic billing behaviour

Bill Preview / PDF
- View bill before printing
- Download bill if printer is not available

## App workflow

Start of the day
- Open Dashboard
- Check sales summary and low stock

When a customer buys something
- Open Sales
- Select customer or add new customer
- Add products
- Save bill

When new stock arrives
- Open Purchase
- Enter supplier and items
- Save purchase

If stock needs correction
- Open Stock Adjustment
- Enter quantity and reason
- Save adjustment

End of the day
- Open Reports
- Check sales and stock summary

## Tech stack and concepts

Frontend
- React
- Material UI
- Mobile-first responsive design

Backend
- Node.js
- Express.js
- REST APIs

Database
- MongoDB Atlas
- Mongoose

Business logic
- Sales reduce stock
- Purchases increase stock
- Stock adjustment logic
- GST ON / OFF logic
- Customer auto-creation

## Project status

In progress
