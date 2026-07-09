# Smart Shopping List with Price Search

## Overview

A feature-rich shopping list application with price search capabilities. This web-based tool helps you organize your shopping items, track quantities, manage categories, and quickly search for prices from major South African retailers. The application includes dark mode, favorites management, and export functionality.

## Live Demo

https://akiramaharaj.github.io/smart-shopping-list/ 

## Features

- Add items with quantity, category, and optional notes
- Price tracking with per-item cost management
- Quick price search on major South African retailers (Takealot, Makro, Checkers, Pick n Pay)
- Mark items as bought/unbought
- Favorites system for frequently purchased items
- Dark mode toggle with persistent preference
- Real-time summary statistics (total items, remaining, bought, total cost)
- Export shopping list to CSV format
- Export shopping list to PDF format
- Responsive design for mobile and desktop
- Local storage persistence

## Technologies Used

- HTML5, CSS3, and JavaScript
- Font Awesome - Icons and UI elements
- Inter Font - Typography
- jsPDF & jsPDF AutoTable - PDF generation
- Web Storage API (localStorage) - Data persistence
- GitHub Pages - Hosting platform

## How It Works

1. **Add Items**: Users add items with name, quantity, category, and optional notes
2. **Price Management**: Each item can have a price assigned, and the total cost updates automatically
3. **Price Search**: Quick links to search for item prices on major South African retailers
4. **List Management**: Items can be marked as bought, deleted, or added to favorites
5. **Favorites**: Frequently purchased items can be stored separately for quick addition to the shopping list
6. **Export**: Shopping lists can be exported as CSV or PDF for printing or sharing
7. **Data Persistence**: All data is automatically saved in the browser's localStorage

## Installation and Setup

1. Clone or download this repository
2. Open `index.html` in a modern web browser
3. No server required - runs entirely in the browser
4. Start adding items to your shopping list

## Usage Guide

### Adding Items

1. Enter the item name in the "Item Name" field
2. Specify quantity (default: 1)
3. Select a category from the dropdown
4. Add an optional note (e.g., brand, size, preferences)
5. Click "Add Item" or press Enter

### Managing Prices

1. Each item has a price input field
2. Enter the price and click the "Save" button next to it
3. The total cost updates automatically
4. Saved prices are displayed below the input field

### Price Search

Quickly search for item prices on major South African retailers:

- **Takealot**: South Africa's largest online retailer
- **Makro**: Wholesale and retail store
- **Checkers**: Major supermarket chain
- **Pick n Pay**: Popular supermarket chain

Click any retailer button to open a new tab with the search results for that item.

### List Management

- **Mark as Bought**: Click the check button to mark an item as purchased
- **Unmark**: Click the undo button to mark as not bought
- **Delete**: Click the trash button to remove an item
- **Add to Favorites**: Click the star button to save an item to favorites

### Favorites System

1. Switch to the "Favorites" tab to view saved items
2. Add items to favorites from the shopping list using the star button
3. Quick add favorite items back to your shopping list with the "Add" button
4. Remove items from favorites using the trash button

### Export Options

- **Export to CSV**: Download your shopping list as a CSV file (compatible with Excel and other spreadsheet applications)
- **Export to PDF**: Download a formatted PDF with summary statistics and item details

### Dark Mode

- Click the "Toggle Theme" button to switch between light and dark modes
- Theme preference is saved in localStorage

## Understanding the Interface

### Header

- **Title**: "Smart Shopping List" with shopping cart icon
- **Toggle Theme**: Switch between light and dark modes
- **Clear All**: Remove all items from the shopping list (with confirmation)

### Tabs

- **Shopping List**: Main view for managing current shopping items
- **Favorites**: View and manage frequently purchased items

### Shopping List Tab

- **Add Form**: Input fields for new items
- **Summary Cards**:
  - Total Items: Sum of all item quantities
  - Remaining: Items not yet marked as bought
  - Bought: Items marked as purchased
  - Total Cost: Sum of all item prices multiplied by quantities

- **Item Cards**: Each item displays:
  - Item name (bold)
  - Quantity and category
  - Optional note
  - Price input and save button
  - Saved price display
  - Price search buttons for major retailers
  - Action buttons (favorite, bought/unbought, delete)

### Favorites Tab

- Displays saved favorite items
- Each favorite shows name, category, and optional note
- Action buttons: Add to list, Remove from favorites

## Technical Details

### Data Structure

Shopping List Item:
{
    name: string,
    quantity: number,
    category: string,
    note: string,
    bought: boolean,
    price: number | null
}

Favorite Item:
{
    name: string,
    category: string,
    note: string
}

### Data Persistence

- Shopping list stored in localStorage under key 'shoppingList'
- Favorites stored in localStorage under key 'favorites'
- Theme preference stored in localStorage under key 'theme'
- Data persists between browser sessions

### Pricing Features

- Individual item pricing with per-unit cost
- Automatic total cost calculation
- Price validation for positive numbers
- Price search integration with major South African retailers

### Export Functionality

CSV Export:
- Includes headers: Name, Quantity, Category, Note, Price, Bought
- Proper CSV formatting with quotes
- Filename: shopping_list.csv

PDF Export:
- Professional document layout
- Summary statistics at top
- Grid-style table with all items
- Auto-generated date in filename
- Filename: shopping_list_YYYY-MM-DD.pdf

## Limitations

- Requires a modern browser with localStorage support
- Price search opens retailer websites (user must manually find the price)
- No cloud synchronization (data is local to browser)
- PDF export requires jsPDF library (loaded from CDN)
- No multi-user support
- Internet connection required for price search links

## Browser Compatibility

- Google Chrome (recommended)
- Mozilla Firefox
- Microsoft Edge
- Safari
- Opera

## Future Improvements

- Cloud sync across devices
- Barcode scanning for quick item entry
- Budget tracking and spending limits
- Shopping history and analytics
- Shareable shopping lists
- Mobile app version
- Integration with more retailers
- Automatic price comparison between retailers
- Voice input for hands-free list management
- Recipe integration (add ingredients to list)

## License

This project is open source and available under the MIT License.

## Credits

- Icons by Font Awesome (https://fontawesome.com)
- PDF generation by jsPDF (https://github.com/parallax/jsPDF)
- Font by Inter (https://fonts.google.com/specimen/Inter)

## Support

For issues or questions, please open an issue in this repository.
