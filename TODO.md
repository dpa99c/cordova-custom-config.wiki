**v2 [IN PROGRESS] **

- Complete rewrite of the plugin to support adding/removing/merging/replacing preferences and config-file elements by specifying operation mode (add/remove/replace/merge)
- Remove redundant backup/restore behaviour

Future:

* Support additional Android platform config files (e.g. strings.xml)
* Expose more functionality from the [xcode](https://www.npmjs.com/package/xcode) module to allow adding frameworks/source files/header files/resource files/scripts, etc.

Done:
* <s>Enable specification of arbitrary attributes in the Android manifest by using xpaths in the preference name</s>
* <s>Support custom config settings for XCode project files `project.pbxproj` e.g. ENABLE_BITCODE=NO</s> **Done in v1.0.1**
* <s>Make custom config changes reversible so custom changes can be undone without removing/re-adding platform</s> **Done in v1.1.0**