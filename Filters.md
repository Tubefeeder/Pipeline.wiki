Filters are used for filtering out videos of your feed.
If a video matches any of the filters, it will not show in your feed.
A video matches the filter if the title contains the character-sequence of the title filter and the 
creator contains the character-sequence of the creator filter.
The filter can contain any regular expression, so you can make your filter as complex as you want.

# Adding filters: 

## New way
Just go to the `Filters` tab , click the `+`-button and enter the information and confirm.

## Old way

The creation of filters is still in very early progess.
To create new filters, to the following:

* Open and close the application once.
* Find the file `~/.local/share/tubefeeder/filters.db`. It should look like this before editing:

```
str "title_filter",str "channel_filter"
```

* Edit the file to look like this:

```
str "title_filter",str "channel_filter"
"title1","creator1"
"title2","creator2"
```

* Now any videos from `creator1` containing `title1` in the title or any videos from `creator2` containing `title2` in tht title will be filtered out from your feed.
