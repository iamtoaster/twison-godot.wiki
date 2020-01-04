As you may have noticed, `parse_file(...)` function accepts a `FuncRef` as non required parameter. This function decides what to do with passage links found in the text. (those: `[[Link name->Link link]]`).

By default, if no custom filter is provided, it will use the built-in `link_filter_erase`, which will simply delete them from text. There is also `link_filter_bbcode` provided with the script, which will convert them to bbcode urls.

How do I create one myself, you ask? It is simple. 

Link filter is a function that accepts a RegExMatch, which contains the entire link as a whole match, and said link without square brackets in capture group 1. It returns a `String`, with which the link will be replaced. For example, `link_filter_erase` always returns empty string, while `link_filter_bbcode` returns same link but in bbcode url format. Take a look at them in a script to get a better understanding.

To ease parsing the string and separating label name and linked passage name, this script provides `identify_link(link: String)` function. It returns a `Dictionary` with 2 keys: `"name"` with displayed name and `"link"` with name of the linked passage.