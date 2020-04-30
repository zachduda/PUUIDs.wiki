## Handshake
PUUIDs uses a "handshake" from your plugin to confirm that you are reading/writing as your plugin, and not accidentally writing or reading over another plugins data. If you choose to not use the handshake, you will not be able to write any data in PUUIDs. Here's what the handshake looks like:
```java
public void onEnable() {
    // This if statement ensures we don't try to connect if PUUIDs is disabled.
    if(getServer().getPluginManager().isPluginEnabled("PUUIDs") {

         PUUIDs.connect(this, APIVersion.V3);

                  // APIVersion should always be the highest number available.
                  // This ensures compatibility between your plugin & PUUIDs
                  // If this number is not the latest, your plugin may not run.
    }
}
```
The connect statement also returns a `boolean`. This will return `true` if the plugin was able to connect, and `false` if it wasn't able to connect. The only reason `.connect` would ever return false is if it is called outside of the startup `onEnable()` task, your APIVersion is too low, or if a plugin is already connected with the same name as yours. 