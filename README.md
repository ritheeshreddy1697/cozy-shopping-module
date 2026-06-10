# Cozy Shopping Module

This repository contains the shopping modules (both Frontend and Server components) extracted from the Gozy Mobile Expo codebase.

## Repository Structure

### Frontend (Expo / React Native)
- `Frontend/app/shopping.tsx` - Main Shopping Home/Listing page
- `Frontend/app/shopping-checkout.tsx` - Shopping Checkout page
- `Frontend/app/shopping-tracking.tsx` - Live Order Tracking page
- `Frontend/app/product-detail.tsx` - Product Details page
- `Frontend/app/cart.tsx` - Unified Shopping & Food Cart page
- `Frontend/app/wishlist.tsx` - Saved items Wishlist page
- `Frontend/src/lib/commerce-data.ts` - Mock data for products and categories

### Server (Node.js / Express)
- `Server/src/routes/shopping.routes.js` - Route definitions for `/shopping` endpoints
- `Server/src/routes/orders.routes.js` - Unified order endpoints including `/shopping` checkout
- `Server/src/controllers/orders.controller.js` - Order controller handling shopping checkout/tracking
- `Server/src/controllers/modules.controller.js` - Module controller returning product mock lists
