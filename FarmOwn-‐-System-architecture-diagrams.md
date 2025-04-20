# C4 Level 1: Context Diagram

* +----------------+                  +--------------------+
* |     Users      |  ←→ Mobile App ←→|   Firebase Backend  |
* | (Farmers, etc.)|                  | (Auth, Firestore)   |
* +----------------+                  +--------------------+

* Explanation:

Users interact with the mobile app
The mobile app connects to Firebase to authenticate users, retrieve plant guides, and access marketplace data

# C4 Level 2: Container Diagram

* +--------------------------------------------------------------+
* |                    Mobile App (Expo + TypeScript)            |
* |--------------------------------------------------------------|
* | - Pages (app/home, cart, order, product, signup, profile)    |
* | - UI logic in components/                                    |
* | - Shared state via Context.tsx                               |
* | - Firebase access (assumed to be in services or inside pages)|
* +--------------------------------------------------------------+

*           |             |              |
*           v             v              v

* +----------------+ +----------------+ +----------------+
* | Firebase Auth  | |  Firestore DB  | | Firebase Storage|
* +----------------+ +----------------+ +----------------+

#  C4 Level 3: Component Diagram


* App/
* ├── home/                  → Home page 
* ├── cart/                  → Cart system for marketplace
* ├── order/                 → Order
* ├── product/
* │   ├── details/           → View product details
* │   ├── organic/           → Organic seed/product listings
* │   └── tools/             → Tools and equipment section
* ├── profile/
* │   └── editprofile/       → User profile editing
* ├── signup/                → New user registration
* ├── swl/
* │   └── instructions/      → Plant growing steps & guides
* ├── Context.tsx            → Shared app state (Auth, Cart, etc.)
* ├── _layout.tsx            → Page layout and routing

# C4 Level 4: Code (File Structure Snapshot)

* /app
*   ├── cart/
*   ├── home/
*   ├── order/
*   ├── product/
*   │   ├── details/
*   │   ├── organic/
*   │   └── tools/
*   ├── profile/
*   │   └── editprofile/
*   ├── signup/
*   ├── swl/
*   │   └── instructions/
*   ├── Context.tsx         # Shared state logic
*   ├── _layout.tsx         # Global layout and navigation
*   └── index.tsx           # Root app entry
* /assets/                  # Images and icons
* /components/              # Reusable UI components

# Summary 

* C1 - Context	---Mobile App + Firebase
* C2 - Containers ---	App (frontend), Firebase (backend)
* C3 - Components ---	Screens grouped by feature (home, product, cart)
* C4 - Code ---	Modular file/folder architecture with context + layout


