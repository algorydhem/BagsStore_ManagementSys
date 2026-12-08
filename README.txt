RIWAAJ BAGS & ACCESSORIES - Men’s Bags & Laptop Bags

From the project folder, start a local server with `python -m http.server 8000` (or use the VS Code Live Server extension), then visit `http://localhost:8000`. Serving from one local origin lets the storefront and separate admin pages share browser storage. Tailwind, Chart.js, Lucide, Google Fonts, and product photography load from CDNs, so an internet connection is needed. Product photos use curated Unsplash photography and require an internet connection.

Storefront routes: #home, #collections, #shop, #wish, #cart, #checkout, #about, and #contact. The responsive navbar includes product search, collection links, live wishlist/cart counts, and a direct Admin login link.

Admin files: admin/login.html and admin/dashboard.html. The dashboard includes grouped Overview, POS, Products, Variants, Categories, Brands, Orders, Customers, Suppliers, Purchases, Inventory, Adjustments, Sales, Returns, Exchanges, Refunds, Invoices, Payments, Expenses, Coupons, Promotions, Wishlist, Reviews, Reports, Profit & Loss, Staff, Notifications, Website Content, Store Settings, Backup, Profile, and Analytics sections. POS and purchase workflows update shared order/product stock records; other management lists are saved in the mc_business browser storage record. Login with username admin and password Maison@123. The Demo Login button opens the dashboard directly. Add dashboard sections through the sidebar; search works within the active section.

This is frontend-only demo authentication, not secure production authentication. Login flags and store records are stored in this browser using LocalStorage/SessionStorage. Do not use real credentials or private customer data. Logout clears both demo sign-in flags.

Product, cart, wishlist, order, inventory, settings, categories, and activity data use the same browser storage as the storefront. Changes made in the dashboard are reflected in the shop when it is refreshed. Product images/logo images are stored locally in the browser; use small images to stay within browser storage limits.

WhatsApp: configure the international-format number in Admin > Settings. Until configured, WhatsApp buttons show setup guidance; contact/order actions are demo interactions. Contact forms do not deliver messages, payments are simulated, and orders remain local to the browser. Connect a backend before using this as a live shop.

Catalog focus: men’s bags and laptop bags only. Storefront and admin share an 18-category catalog and versioned LocalStorage migration. Product photography uses Unsplash image URLs; images need an internet connection.
