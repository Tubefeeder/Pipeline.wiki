The subscription process in currently in a very work-in-progress state.
To subscribe to a channel, do the following:

* Launch the application at least one time and close it afterwards
* A file should have been created in `$XDG_DATA_HOME/tubefeeder` (usually `~/.local/share/tubefeeder`) named `subscriptions.db`.
The file should look like this in the beginning:

```
key str "channel_id"
```

* Modify the file to look like this:

```
key str "channel_id"
"channel_id1"
"channel_id2"
"channel_id3"
```

To get the channel-id of your favorite content creators use [this answer](https://stackoverflow.com/a/16326307) on Stackoverflow