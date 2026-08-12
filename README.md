# One App (Agent App) 📱

A modern, cross-platform mobile application built with **React Native** and **Expo**. Riva provides a seamless user experience for browsing stores, ordering food & products, transport services, tracking orders in real-time, managing carts, and receiving live notifications.

---

## ✨ Features

- 🏪 **Store & Product Exploration**: Browse categories, store types, featured stores, and detailed product catalogs with customizable options & attributes.
- 🛒 **Cart & Group Ordering**: Manage shopping cart items, calculate dynamic prices/discounts, and support group order creation.
- 📍 **Location & Google Maps Integration**: Interactive maps, address management, place selection, and route visualization.
- 🚴 **Real-time Order Tracking**: Track delivery and order status in real time powered by `socket.io-client`.
- 🌐 **Multi-Language Support (i18n)**: Fully internationalized supporting **English** and **Arabic (RTL layout support)**.
- 🔐 **User Authentication & Profile**: Secure sign-in, account creation, profile updates, and secure storage with `expo-secure-store`.
- 🔔 **Push Notifications**: Live updates and push notifications via `expo-notifications`.
- 🎨 **Modern Design & Dark Mode**: Dynamic UI styled with **NativeWind** (Tailwind CSS) and responsive components.

---

## 🛠️ Tech Stack & Dependencies

- **Core Framework**: [React Native 0.81](https://reactnative.dev/) & [Expo SDK 54](https://expo.dev/)
- **Routing**: [Expo Router v6](https://docs.expo.dev/router/introduction/) (File-based navigation)
- **Styling**: [NativeWind v4](https://www.nativewind.dev/) (Tailwind CSS v3)
- **State Management**: [Redux Toolkit](https://redux-toolkit.js.org/), Redux Persist, and [TanStack React Query v5](https://tanstack.com/query/latest)
- **Networking**: [Axios](https://axios-http.com/) & [Socket.io Client](https://socket.io/)
- **Maps & Geolocation**: `react-native-maps`, `expo-location`, `@googlemaps/google-maps-services-js`
- **Localization**: `i18next` & `react-i18next`
- **Storage & Security**: `expo-secure-store`, `@react-native-async-storage/async-storage`
- **Icons & Typography**: `@expo/vector-icons`, `lucide-react-native`, `@expo-google-fonts`

---

## 📁 Project Structure

```text
├── app/                      # Expo Router screens and tab navigations
│   ├── (tabs)/               # Bottom tab screens (Home, Stores, Cart, Account, Search, Offers)
│   ├── auth/                 # Sign in, Sign up, and Password reset screens
│   ├── categories/           # Category specific screens
│   ├── featured-stores/      # Featured stores listing
│   ├── order-track/          # Real-time order tracking screens
│   └── _layout.tsx           # Main root navigation layout
├── components/               # UI components categorized by screen and shared usage
│   ├── screens/              # Screen-specific modular components
│   ├── shared/               # Reusable shared components across pages
│   └── ui/                   # Core primitive UI components (Button, Input, Modal, Skeleton)
├── constants/                # Colors, configurations, and global constants
├── context/                  # React Contexts (Auth, Theme, Network, Place, Update)
├── helper/                   # Helper functions (price calculation, store status)
├── hooks/                    # Custom React hooks (Auth, Stores, Addresses, Place, Notifications)
├── i18n/                     # Localization setup and JSON translation dictionaries (EN, AR)
├── providers/                # Combined app providers
├── redux/                    # Redux store, custom hooks, and slices (Cart, Wishlist)
├── app.json                  # Expo project configuration
├── global.css                # Global CSS imports for NativeWind
├── tailwind.config.js        # Tailwind CSS configuration
└── tsconfig.json             # TypeScript configuration
```

---

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed on your development machine:
- **Node.js**: `v18.x` or higher
- **npm** or **yarn** / **pnpm**
- **Expo Go** app on your iOS/Android device OR **Android Studio** / **Xcode** for emulators.

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/mohamed-esmail-mostafa/one-app-user-version.git
   cd one-app-user-version
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Start the Expo development server**:
   ```bash
   npx expo start
   ```

---

## 📱 Running the Application

| Platform | Command | Description |
| :--- | :--- | :--- |
| **Expo Dev Server** | `npm start` or `npx expo start` | Launches interactive CLI to scan QR code with Expo Go |
| **Android** | `npm run android` | Runs app on attached Android device or running emulator |
| **iOS** | `npm run ios` | Runs app on iOS Simulator (macOS required) |
| **Web** | `npm run web` | Launches web preview in default browser |
| **Linter** | `npm run lint` | Runs ESLint check across project files |

---

## 🌍 Internationalization (i18n)

Riva supports multi-language capabilities out of the box. Translation files are located under:
- English: `i18n/locales/en.json`
- Arabic: `i18n/locales/ar.json`

The layout automatically adjusts for Right-to-Left (RTL) text flow when Arabic is selected.

---

## 📄 License

This project is proprietary and confidential. All rights reserved.
