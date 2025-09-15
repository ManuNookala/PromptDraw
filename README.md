# PromptDraw  
A SwiftUI app that helps users generate creative drawing prompts, save their artwork, and share memories with friends.  
**Built solo using SwiftUI.**

---

## 📱 Screens & Demo  
<p align="center">
  <img src="screenshots/generate.png" width="200" />
  <img src="screenshots/memories.png" width="200" />
  <img src="screenshots/share.png" width="200" />
</p>

**Walkthrough:**  
1. Open the app  
2. Generate a drawing prompt  
3. Save your drawing to memories  
4. Share with friends  

---

## ✨ Features  
- Generate random or category-based drawing prompts  
- Save drawings with custom names and tags  
- Browse a grid of past drawing memories  
- View full details of a drawing (prompt, date, tags)  
- Share drawings via the iOS share sheet  
- Manage friends and send invitations tied to prompts  

---

## 🛠 Skills Demonstrated  
- Implemented **MVVM architecture** with SwiftUI ViewModels  
- Built **reusable SwiftUI components** (cards, detail views, popups)  
- Integrated **PhotosPicker** to import and manage images  
- Developed **persistence layer** with a custom storage service  
- Created **dynamic lists and grids** with `LazyVGrid` and `List`  
- Implemented **navigation flows** with `NavigationView` and sheets  
- Added **context menus and alerts** for user actions (e.g., delete)  
- Managed **state and bindings** with `@State`, `@Binding`, and `@ObservedObject`  

---

## 🔧 Tech Stack  
- **Language:** Swift 5.x  
- **Frameworks:** SwiftUI, UIKit (for share sheet), Combine  
- **IDE:** Xcode 15.x  
- **Target:** iOS 17+  
- **Swift Packages:**  
  - None required (fully built with system frameworks)  

---

## ⚡ Setup (Run in 2 Minutes)  
1. Clone the repo:  
   ```bash
   git clone https://github.com/yourusername/PromptDraw.git
   cd PromptDraw
   ```
2. Open PromptDraw.xcodeproj in Xcode
3. Select an iOS Simulator or your device
4. Press Run ▶

---

## 🚀 Future Improvements  
- Add a custom drawing canvas for creating art directly in-app  
- Support iCloud sync for drawings and friends  
- Add tags filtering and search in Memories view  
- Extend social features (shared galleries, multiplayer challenges)  

---

## 🙌 Credits & Inspiration  
- Built using [CodeDreams](https://codedreams.app/)  
- Icons from SF Symbols  
- References from Apple Developer SwiftUI documentation  

---

## 📄 License & Contact  
**License:** MIT  

**Author:** Manu Nookala 
- [LinkedIn](https://www.linkedin.com/in/manohar-nookala)  
- n.manohar2006@gmail.com  
