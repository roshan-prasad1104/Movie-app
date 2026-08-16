# Movie App 🎬

A React Native mobile application for browsing and discovering movies using the OMDB API. Built with Expo, featuring user authentication, movie search, and detailed movie information.

## Features ✨

- **User Authentication**: Sign up and log in to your account
- **Movie Search**: Search for movies by title in real-time
- **Movie Details**: View comprehensive information about movies including:
  - Plot and synopsis
  - Rating and reviews
  - Cast information
  - Release date and runtime
  - Poster images
- **Cross-Platform Support**: Works on iOS, Android, and Web
- **Responsive UI**: Optimized for different screen sizes
- **Search History**: Initial load displays popular Marvel movies

## Tech Stack 🛠️

- **Framework**: React Native with Expo
- **Navigation**: React Navigation (Stack Navigator)
- **State Management**: React Hooks (useState, useEffect)
- **API**: OMDB API for movie data
- **Authentication**: Custom auth service with secure storage
- **Styling**: React Native StyleSheet
- **Icons**: Expo Vector Icons (Ionicons)

## Project Structure 📁

```
movie/
├── App.js                    # Main app entry point with navigation
├── index.js                  # App initialization
├── app.json                  # Expo configuration
├── eas.json                  # EAS build configuration
├── package.json              # Dependencies and scripts
├── assets/                   # App icons and splash screens
├── src/
│   ├── api/
│   │   └── omdb.js          # OMDB API integration
│   ├── components/
│   │   ├── MovieCard.js     # Reusable movie card component
│   │   └── SearchBar.js     # Search input component
│   ├── screens/
│   │   ├── LoginScreen.js   # User login screen
│   │   └── SignupScreen.js  # User registration screen
│   └── services/
│       └── auth.js          # Authentication logic
└── README.md                 # This file
```

## Installation 📦

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn
- Expo CLI (optional, but recommended)

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/roshan-prasad1104/Movie-app.git
   cd Movie-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Start the development server**
   ```bash
   npm start
   # or
   yarn start
   ```

## Running the App 🚀

### Using Expo Go (Easiest)
```bash
npm start
```
- Scan the QR code with your phone using:
  - **iOS**: Camera app or Expo Go app
  - **Android**: Expo Go app

### Android Emulator
```bash
npm run android
```

### iOS Simulator (macOS only)
```bash
npm run ios
```

### Web Browser
```bash
npm run web
```

## Dependencies 📚

### Core Libraries
- `react@19.1.0` - React library
- `react-native@0.81.5` - React Native framework
- `expo@~54.0.33` - Expo framework

### Navigation
- `@react-navigation/native@^7.1.28` - Core navigation
- `@react-navigation/stack@^7.7.2` - Stack navigator

### UI & Icons
- `@expo/vector-icons@^15.0.3` - Icon library
- `react-native-safe-area-context@~5.6.0` - Safe area handling
- `react-native-screens@~4.16.0` - Native screens
- `react-native-gesture-handler@~2.28.0` - Gesture handling

### API & Data
- `axios@^1.13.5` - HTTP client for API calls

### Storage & Security
- `expo-secure-store@~15.0.8` - Secure credential storage
- `expo-constants@~18.0.13` - App constants
- `expo-linking@~8.0.11` - Deep linking support
- `expo-font@~14.0.11` - Custom fonts
- `expo-status-bar@~3.0.9` - Status bar styling
- `expo-dev-client@~6.0.20` - Development client

## API Configuration 🔑

The app uses the OMDB API for movie data. The API key is configured in `src/api/omdb.js`:

```javascript
const API_KEY = '497b9768';
const BASE_URL = 'https://www.omdbapi.com/';
```

**To use your own API key:**
1. Get a free API key from [OMDB API](http://www.omdbapi.com/apikey.aspx)
2. Replace the `API_KEY` in `src/api/omdb.js`

## Authentication Flow 🔐

The app uses secure storage to manage user credentials:

1. **Sign Up**: Create a new account with email and password
2. **Log In**: Authenticate existing users
3. **Secure Storage**: Credentials stored securely using `expo-secure-store`
4. **Log Out**: Clear session and return to login screen

## Usage Guide 👤

### First Time Users
1. Launch the app
2. Create an account on the Sign Up screen
3. Log in with your credentials
4. You'll see the Home screen with popular Marvel movies

### Searching for Movies
1. Use the search bar at the top
2. Type a movie title (e.g., "Inception", "Avatar")
3. Results appear in real-time
4. Tap a movie card to view full details

### Viewing Movie Details
1. Tap any movie card to open the details modal
2. View comprehensive information about the movie
3. Scroll through additional details
4. Tap the close button to return to search results

## Building for Production 🏗️

### Android APK/AAB
```bash
npx eas build --platform android
```

### iOS IPA
```bash
npx eas build --platform ios
```

### Web Build
```bash
npx expo export --platform web
```

See [EAS documentation](https://docs.expo.dev/eas/) for detailed build instructions.

## Troubleshooting 🐛

### App won't start
```bash
# Clear cache and reinstall dependencies
rm -rf node_modules package-lock.json
npm install
npm start
```

### API errors
- Verify your OMDB API key is valid
- Check your internet connection
- Ensure the API rate limit hasn't been exceeded

### Authentication issues
- Clear app data and cache
- Re-authenticate with fresh credentials
- Check `expo-secure-store` is properly installed

### iOS specific issues
```bash
cd ios
pod install
cd ..
npm start
```

## Contributing 🤝

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License 📄

This project is open source and available under the MIT License.

## Contact 📧

**Roshan Prasad**
- GitHub: [@roshan-prasad1104](https://github.com/roshan-prasad1104)
- Email: roshan.prasad1104@gmail.com

## Resources 📖

- [Expo Documentation](https://docs.expo.dev/)
- [React Native Documentation](https://reactnative.dev/)
- [OMDB API Documentation](http://www.omdbapi.com/)
- [React Navigation Guide](https://reactnavigation.org/docs/getting-started)

---

**Enjoy discovering your favorite movies! 🍿**
