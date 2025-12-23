# FoodExpress - Food Delivery App

A modern, responsive food delivery application built with React.js that mimics real-world food delivery platforms like Uber Eats, DoorDash, and Grubhub.

## Features

### 🏠 Home Page
- Hero section with search functionality
- Browse restaurants by categories (Pizza, Burgers, Sushi, etc.)
- Restaurant grid with ratings, delivery time, and fees
- Responsive design for all devices

### 🍕 Restaurant Pages
- Detailed restaurant information
- Complete menu with food items
- Add items to cart functionality
- High-quality food images

### 🛒 Shopping Cart
- View all selected items
- Adjust quantities or remove items
- Real-time price calculations
- Delivery fee calculation
- Clear cart option

### 💳 Checkout Process
- Customer information form
- Delivery address input
- Payment method selection (Card/Cash)
- Order summary with totals
- Order confirmation

### 🎨 Modern UI/UX
- Clean, professional design
- Smooth animations and transitions
- Mobile-responsive layout
- Intuitive navigation
- Real food imagery from Unsplash

## Tech Stack

- **React 18** - Modern React with hooks
- **React Router** - Client-side routing
- **Context API** - State management for cart
- **CSS3** - Custom styling with Flexbox/Grid
- **Responsive Design** - Mobile-first approach

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm start
```

3. Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

### Available Scripts

- `npm start` - Runs the app in development mode
- `npm build` - Builds the app for production
- `npm test` - Launches the test runner
- `npm eject` - Ejects from Create React App

## Project Structure

```
src/
├── App.js              # Main app component with routing
├── CartContext.js      # Cart state management
├── data.js            # Mock restaurant and menu data
├── Header.js          # Navigation header
├── Home.js            # Home page with restaurants
├── Restaurant.js      # Individual restaurant page
├── Cart.js            # Shopping cart page
├── Checkout.js        # Checkout and order form
├── App.css            # Main styles
├── index.css          # Global styles
└── index.js           # App entry point
```

## Key Components

### CartContext
- Manages cart state using React's useReducer
- Provides cart operations (add, remove, update, clear)
- Calculates totals and item counts

### Restaurant Data
- Mock data for 6 different restaurants
- Various cuisines (Italian, American, Japanese, Mexican, Indian, Chinese)
- Menu items with descriptions, prices, and images

### Responsive Design
- Mobile-first CSS approach
- Flexible grid layouts
- Touch-friendly interface
- Optimized for all screen sizes

## Features in Detail

### Search & Filter
- Search restaurants by name or cuisine
- Filter by food categories
- Real-time results

### Cart Management
- Persistent cart state across pages
- Quantity controls with +/- buttons
- Remove individual items
- Clear entire cart
- Live total calculations

### Order Process
- Comprehensive checkout form
- Form validation
- Multiple payment options
- Order confirmation

## Customization

### Adding New Restaurants
Edit `data.js` to add new restaurants:

```javascript
{
  id: 7,
  name: "New Restaurant",
  image: "image-url",
  rating: 4.5,
  deliveryTime: "25-35 min",
  deliveryFee: 2.99,
  cuisine: "Cuisine Type",
  description: "Restaurant description"
}
```

### Adding Menu Items
Add items to the `menuItems` object in `data.js`:

```javascript
menuItems[restaurantId] = [
  {
    id: 401,
    name: "New Dish",
    description: "Dish description",
    price: 12.99,
    image: "image-url",
    category: "Category"
  }
];
```

### Styling
- Modify `App.css` for component styles
- Update CSS variables for theme colors
- Add new animations and transitions

## Production Deployment

1. Build the project:
```bash
npm run build
```

2. Deploy the `build` folder to your hosting service
3. Configure routing for single-page application

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is open source and available under the MIT License.

## Future Enhancements

- User authentication and profiles
- Real-time order tracking
- Restaurant dashboard
- Payment gateway integration
- Push notifications
- Favorites and order history
- Reviews and ratings system
- Multi-language support