# The normal way

Just go to the subscriptions tab, click the `+`-icon and type in the desired channel name and click the confirm-button.
Note that the channel name does not have to match the shown name on the channels page.
Note that this may also not work for channels having special characters in their name.

# Old way (usefull for mass subscription)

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

to get the channel id of a youtube channel, look at [this](https://stackoverflow.com/a/16326307) answer on Stackoverflow.

