# 🚗 AutoTrade - Premium Vehicle Marketplace (DSA Project)

A feature-rich vehicle marketplace that leverages **Data Structures and Algorithms (DSA)** to provide a "Nearby Vehicles" experience. This project uses **Linked Lists** and **Binary Search Trees (BST)** to efficiently calculate and sort vehicles by distance from the user's geolocation.

## 🧠 DSA Concepts Implemented
This project was built to demonstrate practical, real-world applications of DSA:
- **Linked List:** Used to dynamically store and manage the collection of nearby vehicles and their calculated distances.
- **Binary Search Tree (BST):** Vehicles from the Linked List are inserted into a BST using distance as the key. An **In-Order Traversal** is then used to retrieve and display the vehicles perfectly sorted from nearest to farthest.
- **Haversine Formula:** Implemented in JavaScript to calculate the exact geographical distance (in km) between the user's coordinates and the vehicle's coordinates.
- **Debouncing:** Applied to the location search input to optimize API calls and prevent rate-limiting from the OpenStreetMap Nominatim API.

## ✨ Key Features
- **Nearby Vehicles Algorithm:** Finds all vehicles within a 20km radius and sorts them by proximity using BST.
- **Location Autocomplete & Geocoding:** Integrates the OpenStreetMap Nominatim API to allow users to search for any location in Pakistan and automatically fetch its coordinates.
- **Marketplace Functionality:** Browse, search, and filter premium cars and bikes.
- **Publish & Manage Ads:** Users can publish new vehicle listings with auto-detected geolocation or manual entry, and delete their own posts.
- **Responsive Dark UI:** Modern, glassmorphism-inspired dark theme built with CSS Variables, Grid, and Flexbox.

## 🛠️ Tech Stack
- **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+ Classes)
- **External APIs:** OpenStreetMap Nominatim (Geocoding & Reverse Geocoding)
- **Algorithms:** Haversine Formula, BST In-Order Traversal, Linked List Append/Traversal

## 🚀 How to Run
1. Clone this repository to your local machine.
2. Open the `index.html` file in any modern web browser.
3. *Tip: Allow location access when prompted to test the "Nearby Vehicles" BST sorting feature!*

## 🔑 Demo Accounts
- **Username:** `Armaghan` or `Roman`
- **Password:** *(Any password works for demo purposes)*

## 👤 Author
**Muhammad Armaghan Khan**  
Software Engineering Student | Bahria University  
- 🌐 GitHub: [@armaghanworks](https://github.com/armaghanworks)