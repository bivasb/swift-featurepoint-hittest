# Swift Feature Point Hit Test

**Explore feature point hit testing in a compact iOS sample.**

For iOS and spatial computing developers.

An iOS Swift sample project for exploring feature point hit testing.

## How it works

```mermaid
flowchart TD
    A[Camera and tracking] --> B[AR feature points]
    C[Screen selection] --> D[Feature point hit test]
    B --> D
    D --> E{Hit found?}
    E -->|Yes| F[Inspect result in sample]
    E -->|No| G[Continue tracking]
```

## 🚀 Open the sample

```sh
git clone https://github.com/bivasb/swift-featurepoint-hittest.git
cd swift-featurepoint-hittest
open TestAssignment2.xcodeproj
```

Use a Mac with Xcode. Select the application target, configure your signing team, and inspect deployment targets and permissions before running on a compatible device.

## 🧩 Project map

| Path | Purpose |
| --- | --- |
| `TestAssignment2.xcodeproj/` | Xcode configuration |
| `TestAssignment2/` | Application source and resources |

This is a historical sample. Current Xcode versions may require project or signing updates. Keep signing certificates, provisioning profiles, and private account details out of commits.

## License

Original code is provided under the [MIT license](LICENSE). Third-party components and media retain their own licenses and rights.

---

[More engineering projects](https://github.com/bivasb)
