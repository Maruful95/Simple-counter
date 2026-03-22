# Simple Counter

A minimal, elegant tap counter Android app built with Android Studio using a WebView to render a custom HTML/CSS/JS interface.

## Features

- Tap anywhere on the screen to increase the count
- Reset button to reset back to zero
- Tick marks that fill up every 10 counts
- Ripple effect on each tap
- Clean black & yellow design

## Live Demo

[https://mmit9495.github.io/Simple-counter/](https://mmit9495.github.io/Simple-counter/)

## Built With

- HTML / CSS / JavaScript — for the UI
- Android Studio — for APK packaging
- WebView — to render the HTML inside the Android app
- GitHub Pages — for hosting the web version

## Project Structure

```
Simple-counter/
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── assets/
│   │       │   └── index.html        
│   │       ├── java/com/mmit/simplecounter/
│   │       │   └── MainActivity.java 
│   │       ├── res/
│   │       │   └── layout/
│   │       │       └── activity_main.xml
│   │       └── AndroidManifest.xml
├── icon.png                          
└── README.md                        
```

## How to Build

1. Clone this repo
2. Open the project in **Android Studio**
3. Let Gradle sync finish
4. Click **Build → Build Bundle(s) / APK(s) → Build APK(s)**
5. Find the APK at `app/build/outputs/apk/debug/app-debug.apk`

## How to Install on Android

1. Transfer `app-debug.apk` to your Android phone
2. Open the file on your phone
3. Enable **Install from unknown sources** if prompted
4. Tap **Install** and then **Open**

## How to Use

- **Tap anywhere** on the screen to increment the counter
- Press the **Reset** button at the bottom to reset to zero

## License

This project is open source and free to use.

---

*Built with Android Studio & a little bit of web magic* 
