## [0.8.0] 
 * Remove singleton methods.
    Use
```    
[[NBPhoneNumberUtil alloc] init];
```
instead of
```
    + (NBPhoneNumberUtil*)sharedInstance;
    + (NBPhoneNumberUtil*)sharedInstanceForTest;
    + (NBPhoneNumberUtil*)sharedInstanceWithBundle:(NSBundle *)bundle;
    + (NBPhoneNumberUtil*)sharedInstanceForTestWithBundle:(NSBundle *)bundle;
    - (instancetype)initWithBundle:(NSBundle *)bundle metaData:(NSString *)metaData;
```

 * Remove plist metadata files.
 * Add Metadata classes.