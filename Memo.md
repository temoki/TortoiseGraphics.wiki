## How to update cocoapods repo

```
# development
pod lib lint --verbose TortoiseGraphics.podspec

# management
pod spec lint --verbose TortoiseGraphics.podspec

# publication
pod push trunk --verbose TortoiseGraphics.podspec
```
