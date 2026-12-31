![MyAnimeList Companion feed and anime details on two iPhones](docs/iphone-hero.png)

# MyAnimeList Companion

A lightweight Flutter companion app for MyAnimeList (MAL) that provides fast access to essential anime information through a clean, minimal interface. The app combines core MAL content with Firebase-powered community features for anime fans to interact and share.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![iOS](https://img.shields.io/badge/iOS-000000?style=for-the-badge&logo=ios&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)

## ✨ Features

### 🎬 Core Anime Information
- View essential anime details: title, synopsis, ratings, and key metadata
- Optimized to surface only the most relevant information for quick browsing
- Clean presentation without unnecessary clutter

### 🔗 MyAnimeList Integration
- Direct links to official MyAnimeList pages for each anime
- Seamless navigation to MAL for more in-depth details

### 👥 Community Interaction (Firebase)
- Dedicated community page powered by Firebase
- Share anime-related images and opinions
- Post favorite anime with direct links
- Community posts connect to anime detail pages for smooth navigation

### 🎨 Streamlined UI
- Clean, minimalistic design focused on usability
- Reduced visual clutter for better readability and performance
- Consistent experience across iOS and Android

## 📸 Screenshots

### Authentication
| Login Screen |
|--------------|
| <img src="https://github.com/user-attachments/assets/a35621b2-4ab1-42f2-9cad-9df097285436" width="300"> |

### Anime Browsing
| Anime Feed | Anime Search |
|------------|--------------|
| <img src="https://github.com/user-attachments/assets/02580120-0278-4b55-985d-5b3b7d67a184" width="250"> | <img src="https://github.com/user-attachments/assets/6592e2d1-8fef-431f-87b0-1b76c151aaa3" width="250"> |

### Anime Details
| Anime Details Page | Anime Details Page |
|-------------------|-------------------|
| <img src="https://github.com/user-attachments/assets/873a24be-8c49-4335-a5ee-da8b7c823dc8" width="250"> | <img src="https://github.com/user-attachments/assets/1b6a1dba-273b-404c-bac7-e2f2d4b4f7ce" width="250"> |

### Character Information
| Character Screen |
|------------------|
| <img src="https://github.com/user-attachments/assets/1ddf6bb9-5f36-4037-8819-092dd5012338" width="250"> |

### Community Features
| Community Feed | Create Post |
|----------------|-------------|
| <img src="https://github.com/user-attachments/assets/37cf2e3a-23a0-47da-aa1e-bc936f98a4ca" width="250"> | <img src="https://github.com/user-attachments/assets/bf0b0c34-62f7-46e2-b167-908cd9c89570" width="250"> |

### Profile & Web Integration
| Profile Screen | Web Screen |
|----------------|------------|
| <img src="https://github.com/user-attachments/assets/4e7a382c-9039-4262-8a1c-3207c2cb3588" width="250"> | <img src="https://github.com/user-attachments/assets/bcd9fe61-eaa7-4eea-8ed9-1eb170945e9d" width="250"> |

## 🛠️ Tech Stack

- **Framework**: Flutter
- **Backend & Community**: Firebase
- **Platforms**: iOS & Android
- **External Service**: MyAnimeList (via web links)
- **State Management**: Provider/Riverpod
- **Networking**: Dio/HTTP package
- **Image Handling**: Cached Network Image

## 🎯 Purpose

This project serves as a showcase of:
- **Cross-platform development** using Flutter
- **UI/UX simplification** for content-heavy applications
- **Firebase integration** for real-time community features
- **Clean architecture** and maintainable code structure
- **API integration** with external services
- **Responsive design** across multiple device sizes

## 🚀 Getting Started

*Note: This is a showcase project. For a production version, the following setup would be required:*

1. **Clone the repository**
   ```bash
   git clone https://github.com/Amr3006/Mal_App.git
   cd Mal_App
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Configure Firebase**
   - Create a Firebase project
   - Add iOS and Android apps to your Firebase project
   - Download configuration files and add to the project

4. **Run the app**
   ```bash
   flutter run
   ```

## 📄 License

This project is intended for showcase and educational purposes. MyAnimeList is a trademark of MyAnimeList, LLC. This application is not officially affiliated with or endorsed by MyAnimeList.
