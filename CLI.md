#CLI

###Command-Line Interface

Currently the CLI takes a path and an optional data value:

`node db dir.file.item 42`

Which will create ./dir/file.json if necessary.  Then, it will populate that JSON with a property of 'item' with a value of 42.