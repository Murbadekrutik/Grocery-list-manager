# Grocery List Manager

A simple frontend CRUD (Create, Read, Update, Delete) application built using React to manage grocery items.

This project was developed as part of an internship mini task to understand frontend development concepts, state management, and data persistence without using a backend.

---

## Features

- Add grocery items with ID, Name, Quantity, Price, Image URL, and Category  
- View all grocery items in a table format  
- Edit existing items without affecting others  
- Delete items with confirmation popup  
- Store data using browser localStorage  
- Basic form validation for all input fields  
- Ensure unique IDs (deleted IDs are not reused)  
- Category selection using dropdown (Perishable / Non-Perishable)  
- View item details in a popup with image  

---

## Data Types

- **ID**: Integer (unique, cannot be reused after deletion)  
- **Name**: String (required, unique)  
- **Quantity**: Integer (positive number)  
- **Price**: Float  
- **Image URL**: String  
- **Category**: Perishable or Non-Perishable  

---

## Installation

1. Make sure Node.js is installed (version 14 or above)

2. Navigate to the project directory:
```bash
cd grocery-app
```

3. Install dependencies:
```bash
npm install
```

4. Start the development server:
```bash
npm start
```

5. Open your browser and visit:
```
http://localhost:3000
```

## Project Structure

```
grocery-app/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── GroceryListApp.js      
│   │   ├── Header.js               
│   │   ├── ItemForm.js             
│   │   ├── ItemList.js             
│   │   ├── ViewItemModal.js       
│   │   ├── DeleteConfirmModal.js  
│   │   └── Notification.js        
│   ├── styles/
│   │   ├── GroceryListApp.css
│   │   ├── Header.css
│   │   ├── ItemForm.css
│   │   ├── ItemList.css
│   │   ├── ViewItemModal.css
│   │   ├── DeleteConfirmModal.css
│   │   └── Notification.css
│   ├── App.js
│   ├── App.css
│   ├── index.js
│   └── index.css
├── package.json
└── README.md
```

## Usage

### Adding an Item
1. Fill in all required fields (ID, Name, Quantity, Price, Image URL)
2. Select category from dropdown (Perishable or Non-Perishable)
3. Click "Add Item" button

### Viewing Item Details
- Click on any row in the table to see full item details with image

### Editing an Item
1. Click the blue edit button on any item
2. Modify the fields (ID cannot be changed)
3. Click "Update Item" to save changes

### Deleting an Item
1. Click the red delete button on any item
2. Confirm deletion in the popup
3. The item will be removed and its ID cannot be reused

## Validation Rules

- ID must be a unique integer
- Deleted IDs cannot be reused
- Name must be unique and not empty
- Quantity must be a positive integer
- Price must be a positive decimal number
- All fields are required

## Technologies Used

-React (Frontend)
-CSS (Styling)
-Browser localStorage (Data persistence)

## Browser Support

Works on all modern browsers including:
- Chrome
- Firefox
- Safari
- Edge

## License

This project is created for educational purposes.