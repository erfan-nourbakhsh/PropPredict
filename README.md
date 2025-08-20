<div align="center">

<img src="assets/images/fig1.png" alt="PropPredict Logo" width="400"/>

# 🏠 PropPredict: Smart Real Estate Price Prediction Platform

</div>

<div align="center">

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev)
[![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

*Fast, Free, and Accurate - Predict your property's value in major cities worldwide*

</div>

## 🎯 About

**PropPredict** is an innovative Flutter-based mobile application that leverages machine learning to provide instant real estate price predictions across major metropolitan areas. Built as a WebView wrapper around a sophisticated web platform, it delivers the power of advanced analytics directly to your Android device.

### ✨ Key Features

- 🚀 **Instant Predictions** - Get property price estimates in seconds
- 🌍 **Global Markets** - Specialized for international real estate markets
- 📱 **Mobile-First** - Optimized Android experience
- 🆓 **Completely Free** - No hidden costs or premium tiers
- 🎨 **Beautiful UI** - Custom splash screen with loading animations
- 🔄 **Real-time Data** - Always up-to-date market insights

## 🏗️ Architecture

PropPredict is built using the **hybrid app architecture** pattern:

- **Frontend**: Flutter framework with WebView integration
- **Backend**: Web-based ML platform (erfan-nourbakhsh.ir)
- **Platform**: Cross-platform with Android optimization
- **Navigation**: Seamless back button handling and URL management

## 🚀 Getting Started

### Prerequisites

- Flutter SDK (>=2.18.2 <3.0.0)
- Android Studio / VS Code with Flutter extensions
- Android device or emulator (API level 21+)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/erfan-nourbakhsh/PropPredict.git
   cd PropPredict
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Generate launcher icons**
   ```bash
   flutter pub run flutter_launcher_icons:main
   ```

4. **Run the application**
   ```bash
   flutter run
   ```

## 📱 Screenshots & Demo

The app features a sophisticated loading screen with custom branding before seamlessly transitioning to the main prediction interface.

### Loading Experience
- Custom background imagery
- Branded logo and name display
- Smooth progress indicator
- Automatic transition to web interface

## 🛠️ Technical Stack

| Component | Technology |
|-----------|------------|
| **Framework** | Flutter |
| **Language** | Dart |
| **Web Integration** | WebView Flutter |
| **UI Components** | Material Design |
| **Icons** | Flutter Launcher Icons |
| **Platform** | Android (Primary) |

## 📦 Dependencies

```yaml
dependencies:
  flutter: sdk
  cupertino_icons: ^1.0.2
  webview_flutter: ^4.0.2
  flutter_launcher_icons: ^0.11.0

dev_dependencies:
  flutter_test: sdk
  flutter_lints: ^2.0.0
```

## 🎨 Customization

### App Icon & Branding
- **Icon Path**: `assets/images/logo.png`
- **Background**: `assets/images/background_image.jpg`
- **App Name Display**: `assets/images/name.png`
- **Secondary Icon**: `assets/images/icon.png`

### Theme Customization
The app uses a blue-based Material Design theme with custom accent colors:
- **Primary Color**: Blue Material Swatch
- **Progress Indicator**: Custom red (#D03859)
- **Background**: Image-based with overlay support

## 🔧 Configuration

### WebView Settings
- **JavaScript**: Enabled (unrestricted mode)
- **Navigation**: Restricted to erfan-nourbakhsh.ir domain
- **Back Button**: Hardware back button support
- **Loading**: Progress-based transition

### Android Manifest
- **Package**: `com.erfan_nourbakhsh.pishkhooneh`
- **Permissions**: Internet access
- **Theme**: Custom launch theme with proper transitions

## 🧪 Testing

Run the test suite to ensure everything works correctly:

```bash
flutter test
```

The project includes widget tests for core functionality verification.

## 📈 Performance Optimization

- **Lazy Loading**: WebView content loads only when needed
- **Asset Optimization**: Compressed images and efficient resource usage
- **Memory Management**: Proper WebView lifecycle handling
- **Smooth Transitions**: Hardware-accelerated animations

## 🤝 Contributing

We welcome contributions to PropPredict! Here's how you can help:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** your changes (`git commit -m 'Add some AmazingFeature'`)
4. **Push** to the branch (`git push origin feature/AmazingFeature`)
5. **Open** a Pull Request

### Development Guidelines
- Follow Flutter/Dart style guidelines
- Add tests for new features
- Update documentation as needed
- Ensure Android compatibility

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📧 Contact

- 👤 Author: Erfan Nourbakhsh
- 🌐 Project Link: https://github.com/erfan-nourbakhsh/PropPredict
- 📝 Issues: Report bugs or request features
- 💼 LinkedIn: [erfan-nourbakhsh](https://www.linkedin.com/in/erfan-nourbakhsh-221540197/)

## 🙏 Acknowledgments

- Flutter team for the amazing framework
- WebView Flutter plugin contributors
- Global real estate data providers
- Material Design community

## 📞 Support

If you encounter any issues or have questions:

1. Check the [Issues](https://github.com/erfan-nourbakhsh/PropPredict/issues) page
2. Create a new issue with detailed information
3. Contact the development team

---

<p align="center">
  <strong>Made with ❤️ for the global real estate community</strong>
</p>
