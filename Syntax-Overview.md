# Lexical Elements

`rsed` scripts are ASCII text files and generally are structured as a sequence of commands, one per line. 

A  `#` not inside a string denotes the start of a comment which continues to the end of the line. These characters are ignored. An empty line with only white-space characters is also ignored.

An `&` not inside a string suppresses the following newline to allow a single statement to span multiple lines.

An `identifier` is a sequence of upper and lower case letters, numbers or an underscores (`_`) which does not begin with a number.  An identifier preceded by a dollar sign (`$`) is a `variable`. The following identifiers are reserved and have syntactic meaning.

    all      and       close     columns   copy
    else     end       error      for
    foreach  if        in         input
    match    not       or         output   past
    print    replace   required	  skip
    split    style     then       to       with

A `number` is a sequence of digits.A number preceded by a dollar sign is a `dynamic variable`.

The following sequences are interpreted as `operators`:

    +    -   *   /  =~  =   ,
    ==   !=  <> <   <=  >=  >
    (    )   $(

There are two forms of `string` constant. The inline string constant beings with a single (`'`) or double quote (`"`)
and continues to a 

