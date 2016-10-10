## code snippet

```java
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.LOLLIPOP) {
    settings.setMixedContentMode(MIXED_CONTENT_ALWAYS_ALLOW);
}
```

### references

* <http://stackoverflow.com/a/32409651/2343088>

* <https://developer.android.com/about/versions/android-5.0-changes.html#BehaviorWebView>