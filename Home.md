## 🛠 설계

![image](https://user-images.githubusercontent.com/15073405/155554043-9cb53261-c5af-4233-af97-cd8d105653c2.png)

## 🗂 프로젝트 구조 (폴더 구조)

```markdown
- Application
  - App Delegate
  - Scene Delegate
- Modules
  - Common
  - Domain 1
    - View/
    - ViewController
    - ViewModel.swift
  - Domain 2
- Model
  - Server
  - Database
- Network
- Repository
- Utility
  - Extension
- Resource
- Tests
```

## 🎨 (간략한) 화면 설계

![image](https://user-images.githubusercontent.com/15073405/155553921-aeafe20a-2fec-4d7f-99d5-6c58b4bdc9ff.png)

## 🖥 기술 스택

* iOS Deployment Target: 14.0
* Xcode Version: 13.1
* Architecture: MVVM
* Asynchronous Programming: RxSwift
* UI: UIKit, Code based, SnapKit, Then, Charts
* Network: Alamofire, URLSession(Web Socket)
* Code Convention: SwiftLint
* Database: Realm
* Dependency Manager: Cocoapods