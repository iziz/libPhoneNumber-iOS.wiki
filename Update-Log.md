## [0.8.7]
 * Dynamic framework target and [Carthage](https://github.com/Carthage/Carthage) support (by marmelroy)
 * Fixing potential build error and module map warnings in Swift projects (by kylejm)
 * Fixed build on watchOS 2 (by AriX)
 * Added support for getting the supported regions by libPhoneNumber-iOS (by TiagoVeloso)

## [0.8.6]
 * Update metadata from libphonenumber-66b388c
 * Add method "getSupportedRegions"
 * Remove static regular expression variables.

## [0.8.5]
 * Add isSuccessfulFormatting for "NBAsYouTypeFormatter"
 * UnitTest code only work for Testing target.
 * Update "NBAsYouTypeFormatter" from libphonenumber's changes.
 * Remove deprecation mark for sharedInstance.
 * Update metadata from libphonenumber-7.0.5

## [0.8.4]
 * Fix metadata concurrency issue. 

## [0.8.3]
 * Update metadata from libPhoneNumber (2014-02-21)
 * Static variable initialization and check its accessibility.

## [0.8.2]
 * Add deprecated method for backward compatibly.
 
## [0.8.1]
 * NBMetadataHelper has one NBPhoneMetadata instance for cache.
 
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