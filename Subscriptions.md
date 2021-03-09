# Getting the channel id of a content creator
To get the channel id of your favorite content creators use [this answer](https://stackoverflow.com/a/16326307) on Stackoverflow.
Subscribing by the channel id is only temporary and will probably change in the future.

# New way (usefull for a few subscriptions)

Just go to the subscriptions tab, click the `+`-icon and type in the desired channel id and click the confirm-button.
If you don't want to type the entire id, you can also use the cliboard over ssh.
Do the following:

* Install [wl-clipboard](https://github.com/bugaevc/wl-clipboard) on your Pinephone.
* Copy the channel id from your desktop to your Pinephone clipboard using `echo "channel_id" | ssh user@ip wl-copy -n` replacing `channel_id` with the channel id and `user@ip` with the user and ip address of your Pinephone. Type in the password of the Pinephone if promped.
* Go into the app, into the subscriptions tab, click the `+`-icon, paste the id by clicking on the cursor and clicking the clipboard icon and confirm.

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

