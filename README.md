# Warehouse Shipment Summary

This small project runs a Python program in your web browser. It reads `orders.csv` and shows shipped revenue by warehouse, pending orders, and cancelled orders. You can also download the generated `summary.txt` file.

## How to open it

1. Keep all five project files together in the same folder.
2. Publish the folder with GitHub Pages by following `PUBLISHING.md`.
3. Open the GitHub Pages link.
4. Wait for Python to load, then select **Run the summary**.
5. Select **Download summary.txt** to save the result.

For local testing, open the folder through a local web server rather than opening `index.html` directly. For example, run `python -m http.server` in the project folder and visit `http://localhost:8000`.

## How to change the order data

Open `orders.csv` in a text editor or spreadsheet. Keep the column headings:

`order_id,warehouse,item,quantity,unit_price,status`

Add, edit, or remove order rows. Use `Shipped`, `Pending`, or `Cancelled` for the status. Save the file, refresh the page, and run the summary again.
