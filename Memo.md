## How to update cocoapods repo

```
# development
pod lib lint --verbose TortoiseGraphics.podspec

# management
pod spec lint --verbose TortoiseGraphics.podspec

# publication
pod trunk push --verbose TortoiseGraphics.podspec
```

### referemces

* http://qiita.com/taji-taji/items/e23373f9b8124de728a2
