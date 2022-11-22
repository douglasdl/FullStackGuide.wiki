# Mobile

## Create Expo App
```sh
npx create-expo-app mobile
```

## Add Typescript
Create the Typescript configuration file:
```sh
touch tsconfig.json
```

Rename the App.js file to App.tsx:
```sh
mv App.js App.tsx
```

Start the project to automatically install the Typescript dependencies (typescript, @types/react, @types/react-native):
```sh
npx expo start
```

## Web Compatibility Dependencies
```sh
npx expo install react-dom react-native-web @expo/webpack-config
```

## Expo Dependencies
```sh
npx expo install expo-font @expo-google-fonts/roboto
npx expo install react-native-svg
npx expo install react-native-screens 
npx expo install react-native-safe-area-context
npx expo install @react-native-async-storage/async-storage
npx expo install expo-screen-orientation
```

## Dependencies
```sh
npm i styled-components
npm i react-native-responsive-fontsize
npm i react-router-dom
npm i @react-navigation/native
npm i @react-navigation/native-stack
npm i phosphor-react-native
```

Development Dependencies
```sh
npm i @types/styled-components-react-native -D
```


## Folders Structure
src

## Expo Build
* assets
  * adaptive-icon.png
  * icon.png
  * favicon.png
  * splash.png

app.json
```sh
{
  "expo": {
    "name": "Name",
    "slug": "Name",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/icon.png",
    "userInterfaceStyle": "light",
    "splash": {
      "image": "./assets/splash.png",
      "resizeMode": "contain",
      "backgroundColor": "#121214"
    },
    "updates": {
      "fallbackToCacheTimeout": 0
    },
    "assetBundlePatterns": [
      "**/*"
    ],
    "ios": {
      "supportsTablet": true,
      "bundleIdentifier": "com.domain.name",
      "buildNumber": "1.0.0"
    },
    "android": {
      "adaptiveIcon": {
        "foregroundImage": "./assets/adaptive-icon.png",
        "backgroundColor": "#121214"
      },
      "package": "com.domain.name",
      "versionCode": 1
    },
    "web": {
      "favicon": "./assets/favicon.png"
    },
    "extra": {
      "eas": {
        "projectId": ""
      }
    }
  },
  "react-native-google-mobile-ads": {
    "android_app_id": "ca-app-pub-xxxxxxxxxxxxxxxx~xxxxxxxxxx",
    "ios_app_id": "ca-app-pub-xxxxxxxxxxxxxxxx/xxxxxxxxxx"
  }
}

```


## Expo Build (iOS)


## Expo Build (Android) 