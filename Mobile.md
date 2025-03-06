# Mobile

## Choose the technology

### Native
#### iOS
  - Objective-C
  - Swift
#### Android
  - Java
  - Kotlin

### Cross-Platform
- [React Native](https://reactnative.dev/)
- [Flutter](https://flutter.dev/)
- [Lynx](https://lynxjs.org/)
- [Ionic](https://ionicframework.com/)
- [Kotlin Multiplatform](https://kotlinlang.org/docs/multiplatform.html)
- [.NET MAUI](https://dotnet.microsoft.com/en-us/apps/maui)
- [NativeScript](https://nativescript.org/)


## Create Expo App with Native Base
```sh
expo init mobile --template @native-base/expo-template-typescript
```

## Create Expo App
```sh
npx create-expo-app mobile
```
or
```sh
npx create-expo-app mobile --template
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

## Use alias for the folders path
Install the [babel-plugin-module-resolver](https://github.com/tleunen/babel-plugin-module-resolver/blob/master/DOCS.md) development dependency:
```sh
npm install --save-dev babel-plugin-module-resolver
```

Edit the file babel.config.js to the the plugins after the (presets: ['babel-preset-expo'], line):
```js
plugins: [
	[
		'module-resolver',
		{
		root: ['./src'],
		alias: {
			'@dtos': './src/dtos',
			'@assets': './src/assets',
			'@components': './src/components',
			'@screens': './src/screens',
			'@storage': './src/storage',
			'@utils': './src/utils',
			'@services': './src/services',
			'@hooks': './src/hooks',
			'@contexts': './src/contexts',
			'@routes': './src/routes'
		}
		},
	],
],
```

Update the tsconfig.json to be like this:
```json
{
  "extends": "expo/tsconfig.base",
  "compilerOptions": {
		"strict": true,
		"baseUrl": "./",
		"paths": {
			"@dtos/*": [
				"src/dtos/*"
			],
			"@assets/*": [
				"./src/assets/*"
			],
			"@components/*": [
				"./src/components/*"
			],
			"@screens/*": [
				"./src/screens/*"
			],
			"@storage/*": [
				"./src/storage/*"
			],
			"@utils/*": [
				"./src/utils/*"
			],
			"@services/*": [
				"./src/services/*"
			],
			"@hooks/*": [
				"./src/hooks/*"
			],
			"@contexts/*": [
				"./src/contexts/*"
			],
			"@routes/*": [
				"./src/routes/*"
			]
		}
	}
}
```

## Expo Dependencies
```sh
npx expo install expo-font @expo-google-fonts/roboto
npx expo install react-native-svg
npx expo install react-native-svg@12.1.1
npx expo install react-native-screens 
npx expo install react-native-safe-area-context
npx expo install react-native-safe-area-context@3.3.2
npx expo install @react-native-async-storage/async-storage
npx expo install expo-image-picker
npx expo install expo-file-system
```

## Dependencies
```sh
npm i nativewind
npm i styled-components
npm i native-base
npm i react-native-responsive-fontsize
npm i @react-navigation/native
npm i @react-navigation/native-stack
npm i @react-navigation/bottom-tabs
npm i react-hook-form
npm i @hookform/resolvers yup
npm i axios
```

Development Dependencies
```sh
npm i tailwindcss -D
npm i @types/styled-components-react-native -D
npm i babel-plugin-module-resolver -D
npm i react-native-svg-transformer -D
```

Create the file metro.config.js as follows:
```js
const { getDefaultConfig } = require("expo/metro-config");

module.exports = (() => {
  const config = getDefaultConfig(__dirname);

  const { transformer, resolver } = config;

  config.transformer = {
    ...transformer,
    babelTransformerPath: require.resolve("react-native-svg-transformer"),
  };
  config.resolver = {
    ...resolver,
    assetExts: resolver.assetExts.filter((ext) => ext !== "svg"),
    sourceExts: [...resolver.sourceExts, "svg"],
  };

  return config;
})();
```

Setup Tailwind CSS:
```sh
npx tailwindcss init
```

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

Install the dependencies:
```sh
npm i
```

## Expo Build (Android) 