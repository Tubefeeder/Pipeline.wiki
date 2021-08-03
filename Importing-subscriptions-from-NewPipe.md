It is possible to import subscriptions from a newpipe backup, you'll need sqlite3 installed:

You need to run this command where your newpipe backup is, on your laptop if you want:

```
$ sqlite3 newpipe.db <<< "SELECT url FROM subscriptions" > newpipe.txt
```

then, if needed, copy `newpipe.txt` to your device where Tubefeeder is installed and run:

```
$ cat newpipe.txt | grep /channel/ | cut -d/ -f5 | sed 's/^\|$/"/g' >> ~/.local/share/tubefeeder/subscriptions.db
```

(If the last command whines about `~/.local/share/tubefeeder/` not existing, it is because you never started Tubefeeder, start it once so it can create the hierarchy and the file, then run the command, and restart Tubefeeder)