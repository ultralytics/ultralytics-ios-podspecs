<a href="https://www.ultralytics.com"><img src="https://raw.githubusercontent.com/ultralytics/assets/main/logo/Ultralytics_Logotype_Original.svg" width="320" alt="Ultralytics logo"></a>

# 🍎 Ultralytics iOS Pods

Welcome to Ultralytics iOS Podspecs! Whether you're an iOS developer looking to integrate advanced [Machine Learning](https://en.wikipedia.org/wiki/Machine_learning) models into your application, or you're curious about how to get started with [AI on mobile devices](https://developer.apple.com/machine-learning/), you're in the right place. This README guides you through installing and using the Ultralytics library in your iOS project using [CocoaPods](https://cocoapods.org/). Let's enhance your application with the power of AI! 🚀

[![Ultralytics Actions](https://github.com/ultralytics/ultralytics-ios-podspecs/actions/workflows/format.yml/badge.svg)](https://github.com/ultralytics/ultralytics-ios-podspecs/actions/workflows/format.yml)
[![Ultralytics Discord](https://img.shields.io/discord/1089800235347353640?logo=discord&logoColor=white&label=Discord&color=blue)](https://discord.com/invite/ultralytics)
[![Ultralytics Forums](https://img.shields.io/discourse/users?server=https%3A%2F%2Fcommunity.ultralytics.com&logo=discourse&label=Forums&color=blue)](https://community.ultralytics.com)
[![Ultralytics Reddit](https://img.shields.io/reddit/subreddit-subscribers/ultralytics?style=flat&logo=reddit&logoColor=white&label=Reddit&color=blue)](https://www.reddit.com/r/ultralytics/)

## 🚦 Getting Started

To begin, you'll need to have CocoaPods installed on your machine. CocoaPods is a dependency manager for [Swift](https://www.swift.org/) and [Objective-C](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/ProgrammingWithObjectiveC/Introduction/Introduction.html) Cocoa projects. It hosts over 109 thousand libraries and is used in over 3 million apps. If you haven't installed CocoaPods yet, visit the official [Getting Started guide](https://guides.cocoapods.org/using/getting-started.html) and follow the instructions there.

Once CocoaPods is installed, you can proceed with adding Ultralytics to your project by following these steps:

### 🛠️ Installation Steps

1.  Navigate to the root directory of your iOS project in your [terminal](https://en.wikipedia.org/wiki/Terminal_emulator).
2.  Run the command `pod init`. This creates a new file named `Podfile` in your project directory.

```bash
pod init
```

3.  Open your `Podfile` in a text editor, and add the following line to include the Ultralytics pod:

```ruby
pod 'Ultralytics'
```

4.  Save your `Podfile` and close the text editor.
5.  Back in the terminal, execute the command `pod install` to install the Ultralytics pod into your project.

```bash
pod install
```

6.  **Troubleshooting**: If you encounter an error stating that the pod can't be found, you might need to update your local copy of the CocoaPods Specs repository. Run the following command:

```bash
pod repo update
```

Then, try `pod install` again.

7.  After a successful installation, CocoaPods generates a `.xcworkspace` file for your project. Open this workspace file in [Xcode](https://developer.apple.com/xcode/) to continue development.

```bash
open YourProjectName.xcworkspace
```

### ✨ Using Ultralytics in Your Project

Integrating Ultralytics into your [codebase](https://en.wikipedia.org/wiki/Codebase) is as simple as importing the library where you need it:

```swift
import Ultralytics
```

Now, you're ready to leverage the ML capabilities provided by Ultralytics in your [iOS application](https://developer.apple.com/)!

## 🧠 Understanding the Pod

The `Ultralytics` pod vends the prebuilt `Ultralytics.xcframework`, a client for computer vision models hosted on the [Ultralytics Platform](https://platform.ultralytics.com) (formerly Ultralytics HUB). It is not an on-device inference engine.

To run [YOLO models](https://docs.ultralytics.com/models) directly on device with Core ML — [object detection](https://docs.ultralytics.com/tasks/detect), segmentation, [classification](https://docs.ultralytics.com/tasks/classify), pose, and OBB — use the `UltralyticsYOLO` pod from [ultralytics/yolo-ios-app](https://github.com/ultralytics/yolo-ios-app) instead:

```ruby
pod 'UltralyticsYOLO'
```

Consider exploring the [Ultralytics documentation](https://docs.ultralytics.com) for comprehensive insights into the various models, their functionalities, and how best to apply them to your specific use cases.

## 💡 Contribute

We welcome contributions from the community! Whether you're fixing bugs, adding new features, or improving documentation, your input is invaluable. Take a look at our [Contributing Guide](https://docs.ultralytics.com/help/contributing) to get started. Also, we'd love to hear about your experience with Ultralytics products. Please consider filling out our [Survey](https://www.ultralytics.com/survey?utm_source=github&utm_medium=social&utm_campaign=Survey). A huge 🙏 and thank you to all of our contributors!

[![Ultralytics open-source contributors](https://raw.githubusercontent.com/ultralytics/assets/main/im/image-contributors.png)](https://github.com/ultralytics/ultralytics-ios-podspecs/graphs/contributors)

## 📄 License

Ultralytics offers two licensing options to accommodate diverse needs:

- **AGPL-3.0 License**: Ideal for students, researchers, and enthusiasts passionate about open collaboration and knowledge sharing. This [OSI-approved](https://opensource.org/license/agpl-3.0) open-source license promotes transparency and community involvement. See the [LICENSE](https://github.com/ultralytics/ultralytics-ios-podspecs/blob/main/LICENSE) file for details.
- **Enterprise License**: Designed for commercial applications, this license permits the seamless integration of Ultralytics software and AI models into commercial products and services, bypassing the copyleft requirements of AGPL-3.0. For commercial use cases, please inquire about an [Ultralytics Enterprise License](https://www.ultralytics.com/license).

Note that `Ultralytics.podspec` declares the distributed `Ultralytics.xcframework` binary as commercial software, so review [Ultralytics Licensing](https://www.ultralytics.com/license) before shipping an app that includes the pod.

## 📮 Contact

For bug reports, feature requests, and contributions, please visit [GitHub Issues](https://github.com/ultralytics/ultralytics-ios-podspecs/issues). For questions, discussions, and community support, join our [Discord](https://discord.com/invite/ultralytics)!

<br>
<div align="center">
  <a href="https://github.com/ultralytics"><img src="https://github.com/ultralytics/assets/raw/main/social/logo-social-github.png" width="3%" alt="Ultralytics GitHub"></a>
  <img src="https://github.com/ultralytics/assets/raw/main/social/logo-transparent.png" width="3%" alt="space">
  <a href="https://www.linkedin.com/company/ultralytics/"><img src="https://github.com/ultralytics/assets/raw/main/social/logo-social-linkedin.png" width="3%" alt="Ultralytics LinkedIn"></a>
  <img src="https://github.com/ultralytics/assets/raw/main/social/logo-transparent.png" width="3%" alt="space">
  <a href="https://twitter.com/ultralytics"><img src="https://github.com/ultralytics/assets/raw/main/social/logo-social-twitter.png" width="3%" alt="Ultralytics Twitter"></a>
  <img src="https://github.com/ultralytics/assets/raw/main/social/logo-transparent.png" width="3%" alt="space">
  <a href="https://youtube.com/ultralytics"><img src="https://github.com/ultralytics/assets/raw/main/social/logo-social-youtube.png" width="3%" alt="Ultralytics YouTube"></a>
  <img src="https://github.com/ultralytics/assets/raw/main/social/logo-transparent.png" width="3%" alt="space">
  <a href="https://www.tiktok.com/@ultralytics"><img src="https://github.com/ultralytics/assets/raw/main/social/logo-social-tiktok.png" width="3%" alt="Ultralytics TikTok"></a>
  <img src="https://github.com/ultralytics/assets/raw/main/social/logo-transparent.png" width="3%" alt="space">
  <a href="https://ultralytics.com/bilibili"><img src="https://github.com/ultralytics/assets/raw/main/social/logo-social-bilibili.png" width="3%" alt="Ultralytics BiliBili"></a>
  <img src="https://github.com/ultralytics/assets/raw/main/social/logo-transparent.png" width="3%" alt="space">
  <a href="https://discord.com/invite/ultralytics"><img src="https://github.com/ultralytics/assets/raw/main/social/logo-social-discord.png" width="3%" alt="Ultralytics Discord"></a>
</div>
