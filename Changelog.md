# Changelog

## v1.0.22

- Started work on more bullets
- Increased hit accuracy
- Improved physical material recognition
- Added support for Linux and Mac

**Bugfixes**
  - Fixed issue where hits wouldn't be detected properly if using UE 5.2
  - Fixed crash caused by empty query params
  - Fixed crash that occurred when "onInjure" delegates were broadcast

**QOL**
  - Removed unnecessary serialization for various structs so that assets won't break if the struct is altered in future versions
  - Allowed for "Flesh" and "Bone" component/actor tags to be used so that you don't need to implement IGameplayTagAssetInterface everywhere