## How to update cocoapods repo

```
# development
pod lib lint --verbose TortoiseGraphics.podspec

# management
pod spec lint --verbose TortoiseGraphics.podspec

# publication
pod trunk push --verbose TortoiseGraphics.podspec
```

### On error

If following error is occurred, execute `pod trunk register {email address}`.
```
[!] Authentication token is invalid or unverified. Either verify it with the email that was sent or register a new session.
```

### References

* http://qiita.com/taji-taji/items/e23373f9b8124de728a2