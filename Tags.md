When parsing a file, by default, the script will compile tag database, with all tags and passages tagged with them.

Using them is pretty straightforward. There are only 2 functions for doing that: `get_all_tags()` and `get_passages_tagged_with(tag: String)`. 

The first function will return an Array with all tags in `String` format. You can then use `get_passages_tagged_with` function to get a list of passages that are tagged with the tag you are interested in. Additionally, if tag database is enabled, you can just access tag_db directly. The database itself is a dictionary with tag names as keys, and Arrays of passages with those tags as values.