# Biker Buddy App

Welcome to Biker Buddy, an app designed for the biking community!

## Project Setup

This project is built using React Native. Follow these steps to get it running on your local machine.

### Prerequisites

Before you begin, ensure you have the following installed:

*   Node.js (LTS version recommended)
*   npm or yarn
*   React Native CLI (globally: `npm install -g react-native-cli` or `yarn global add react-native-cli`)
*   JDK (Java Development Kit) for Android development
*   Android Studio with Android SDK and emulator (for Android development)
*   Xcode (for iOS development, macOS only)

### Installation

1.  **Clone the repository (if applicable) or create a new project:**
    bash
    git clone <repository-url>
    cd bikerbuddy
    # Or, if starting fresh:
    # npx react-native init BikerBuddy --template react-native-template-typescript # (for TypeScript)
    # cd BikerBuddy
    

2.  **Install dependencies:**
    bash
    npm install
    # or
    yarn install
    

### Running the App

#### On Android

1.  Start the Metro Bundler:
    bash
    npm start
    # or
    yarn start
    
2.  In a new terminal, run the Android app (ensure an Android emulator is running or a device is connected):
    bash
    npm run android
    # or
    yarn android
    

#### On iOS (macOS only)

1.  Install CocoaPods dependencies (if not already done):
    bash
    cd ios && pod install && cd ..
    
2.  Start the Metro Bundler:
    bash
    npm start
    # or
    yarn start
    
3.  In a new terminal, run the iOS app (ensure an iOS simulator is running or a device is connected):
    bash
    npm run ios
    # or
    yarn ios
    

## Project Structure

-   `App.js`: The main component of your application.
-   `index.js`: The entry point for React Native.
-   `package.json`: Manages project dependencies and scripts.
-   `app.json`: Configuration for the React Native app.

## Features (To be developed)

*   User registration and profiles
*   Ride planning and tracking
*   Group rides and social features
*   Bike maintenance logs
*   Nearby services (repair shops, gear stores)

## Contributing

Feel free to contribute to the development of Biker Buddy! Please refer to our contributing guidelines (to be added).

## License

This project is licensed under the MIT License - see the `LICENSE` file for details (to be added).
