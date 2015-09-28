Features to add to the plugin:

* <s>Support custom config settings for XCode project files `project.pbxproj` e.g. ENABLE_BITCODE=NO</s> **Done in v1.01**
* Make custom config changes reversible - currently cannot undo custom changes without removing/re-adding platform
    * Extend after_prepare hook to make a backup copy of original config files on first run
    * Create before_prepare hook to overwrite current platform config files with backed up originals so any cordova changes get applied during prepare
    * Create before_plugin_rm hook to restore original config files befre removing plugin