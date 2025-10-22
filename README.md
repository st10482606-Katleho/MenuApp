Project Overview: 
The Chef Menu Management App is a mobile application built with React Native + TypeScript using Expo.
It allows chefs to easily view, manage, and organize their daily or weekly menus — including starters, mains, desserts, sides, and drinks.

The app provides a simple and interactive interface for both chefs and clients to explore dishes with images and prices, manage items, and navigate between menu categories.


Purpose & Features:
The app is designed for private chefs or catering professionals who need an efficient way to manage and present their menus digitally.
It replaces traditional handwritten menus with a modern, responsive mobile solution.
Key Features:
View Menu by Category – Starters, Mains, Desserts, Sides, and Drinks
Menu Images – Each dish displays a photo for better presentation
Menu Management – Add, edit, or delete dishes (Chef only)
Filter Menu Items – Easily search or filter dishes by name or price range
Smooth Navigation – Move between screens using a simple navigation stack
Profile Access – Button to return to profile/home view
Responsive Design – Fully scrollable layout for all device sizes

Design Overview:
Main Screens:

Home Screen: Displays all dish categories with images and names.
Filter Screen: Allows filtering or searching dishes by type.
Menu Management Screen: Lets chefs add, edit, or remove menu items.

Navigation & Flow:
User Flow:

Home - Filter Screen – To browse filtered or searched menu items.
Home - Menu Management – For chefs to manage menu data.
Any Screen - Profile/Home – Using the navigation button.

Dependencies for Navigation:
@react-navigation/native  
@react-navigation/native-stack  
react-native-screens  
react-native-safe-area-context

Technologies & Dependencies:
Category	Tools Used
Framework-React Native + TypeScript
Runtime -	Expo
Navigation	- @react-navigation/native, @react-navigation/native-stack
Storage (optional)	- @react-native-async-storage/async-storage
UI Components	- react-native, react-native-safe-area-context, react-native-screens
Styling	- StyleSheet, custom stylesheets
Icons & Media	- expo-vector-icons
Image Handling	- Local assets (starters1.jpg, mains1.jpg, desserts1.jpg, sides1.jpg, drinks1.jpg, specials1.jpg)

Folder Structure:
MAS1512POE/
└── MenuApp/
    └── src/
        ├── assets/
        │   ├── starters1.jpg
        │   ├── mains1.jpg
        │   ├── desserts1.jpg
        │   ├── sides1.jpg
        │   ├── drinks1.jpg
        │   └── specials1.jpg
        ├── screens/
        │   ├── HomeScreen.tsx
        │   ├── FilterScreen.tsx
        │   └── MenuManagementScreen.tsx
        ├── AppNavigator.tsx
        ├── App.tsx
        └── styles.ts (optional stylesheet)

Screenshots & Video Demonstration:
Home Screen	- Displays menu categories and images
Filter Screen	- Allows users to search and filter dishes
Menu Management	- Add, edit, or remove menu items
Navigation	- Smooth transitions between screens

YouTube link: https://youtu.be/zPylHo9xFR0

Development Process & CHANGELOG:

2025-10-15	Project setup	Created Expo + React Native structure
2025-10-16	Added navigation	Installed and configured navigation stack
2025-10-18	Implemented HomeScreen	Added categories and menu images
2025-10-19	Created FilterScreen	Added filtering logic
2025-10-20	Added MenuManagement	Added CRUD (add/delete/edit) logic
2025-10-21	Fixed asset errors	Organized assets and imports
2025-10-22	Styling & final testing	Added scroll, navigation button, and improved layout

Challenges, Learnings & Reflections:

Challenges:
Red screen (asset loading and path errors)
Managing imports between src and root folders
Linking images correctly for both Expo and local assets
Getting navigation stack working correctly

Learnings:
How to use React Navigation for multi-screen apps
Structuring a React Native project properly
Managing images and assets in Expo
Debugging common Metro bundler errors

Reflection:
This project taught me the importance of planning file structure, using consistent naming conventions, and testing after every major update.
I now feel confident building React Native apps independently.

References:
Expo Documentation: https://docs.expo.dev
React Navigation Docs: https://reactnavigation.org
React Native Docs: https://reactnative.dev
YouTube Tutorials: Traversy Media, Programming with Mosh
ChatGPT (OpenAI) – For debugging and explaining code structure

Disclosure of AI Usage:
Debugging navigation and asset errors

Final Notes:
This project demonstrates a working React Native application using TypeScript and Expo for mobile app scripting.
It covers UI design, navigation, and state management with proper documentation and structure.
