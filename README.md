<h1 align="center">
  <img src="https://img.shields.io/badge/Objective--C-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Objective-C"/>
  <img src="https://img.shields.io/badge/iOS-000000?style=for-the-badge&logo=apple&logoColor=white" alt="iOS"/>
  <img src="https://img.shields.io/badge/Xcode-147EFB?style=for-the-badge&logo=xcode&logoColor=white" alt="Xcode"/>
  <br>
  <br>
  <code><strong>iOS_Book_Projects</strong></code>
</h1>

<p align="center">
  <img src="https://img.shields.io/github/license/BitWise-0x/iOS_Book_Projects?style=flat-square&color=blue" alt="License"/>
  <img src="https://img.shields.io/github/last-commit/BitWise-0x/iOS_Book_Projects?style=flat-square&color=green" alt="Last Commit"/>
  <img src="https://img.shields.io/badge/language-Objective--C-000000?style=flat-square&logo=apple&logoColor=white" alt="Objective-C"/>
</p>

<p align="center">
  Challenge projects from <em>iOS Programming: The Big Nerd Ranch Guide</em> (4th Edition).<br>
  Objective-C exercises covering views, view controllers, table views, navigation, the camera, and touch events.
</p>

---

## About

This repository contains solutions to the end-of-chapter challenges from the Big Nerd Ranch *iOS Programming* 4th Edition. Each folder is a self-contained Xcode project named after its app. The HomeOwner challenge folders end in their chapter number.

<br>

## Structure

```
iOS_Book_Projects/
├── 00-_book Resources/                               Icons and images from the book
├── iOS_Quiz/                                         First iOS application
├── iOS_Views_and_the_View_Hierarchy-Hipnosister/     Custom views and drawing
├── iOS_Views_Pinch_to_Zoom_SILVER_Challenge/         Scroll view zooming
├── iOS_View_Controllers-HypnoNerd/                   Tab bar, view controllers, local notifications
├── iOS_HomeOwner_App/                                Table views and navigation
├── iOS_HomeOwner_App_*_CHAP8/ ... _CHAP11/           HomeOwner challenges, chapters 8 to 11
├── iOS_TouchEvents_TouchTracker/                     Touch events and gesture recognizers
├── iOS_TouchEvents_TouchTracker_wCircle_Support/     TouchTracker with circle drawing
└── xcode6-project-templates-master.zip               Xcode 6 project templates
```

<br>

## Requirements

<table>
<tr>
<td width="50%" valign="top">

### Toolchain

<img src="https://img.shields.io/badge/Xcode-147EFB?style=flat-square&logo=xcode&logoColor=white" alt="Xcode"/>
<img src="https://img.shields.io/badge/iOS-8-000000?style=flat-square&logo=apple&logoColor=white" alt="iOS 8"/>
<img src="https://img.shields.io/badge/Objective--C-000000?style=flat-square&logo=apple&logoColor=white" alt="Objective-C"/>

- **Xcode** 27 on macOS 26.6 or later
- **iOS** 15.0 or later deployment target (the projects are set to 8.1 to 8.3)
- **Objective-C**

</td>
<td width="50%" valign="top">

### Running a Project

```bash
# Open in Xcode
open iOS_Quiz/iOS_Quiz.xcodeproj
```

Set **iOS Deployment Target** to 15.0 in the build settings, select a simulator or connected device in the Xcode toolbar, then press **Run** (`Cmd+R`).

</td>
</tr>
</table>

`iOS_HomeOwner_App` and the chapter 10 HomeOwner challenge do not compile with Xcode 27. The first has syntax errors in `ZGCImageStore.m`, and the second uses `UISearchDisplayController`, which is unavailable from iOS 13.

<br>

## License

MIT License — see [LICENSE](LICENSE) for details.

<br>

---

<p align="center">
  <sub>A <a href="https://bitwise0x.com"><b>BitWise</b></a> product</sub>
</p>
