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
and continues to until the initial character has a matching ending character. The string is the sequence of characters between these quotes. An instance of the starting character preceded by `\` is interpreted as just an instance
of the starting character and is not the matching ending character.  Following the matching ending character is one or more `string modifier` letters: `g`, `i`, and `r`.   The presence of a `g` or `i` effects the interpretation of the string as a regular expression. The presence of the `r` indicate this is a `raw string`. 

The second form of string consists of a multi-line string. This string is initiated by the character sequence `<<`. This string is followed by an identifier which may optionally be enclosed in single or double quotes. If it is enclosed in quotes then it may be followed by the string modifiers. The string begins after the next newline and continues until a newline is immediately followed by the same identifier. For example

    foo = << "END"r
    line 1
    line 2
    END

This create a raw string consisting of the string `"line1\nline2"` where `\n` indicate the newline character.

For strings that are not marked as raw, the following character sequences are interpreted as specific non-printing characters in the same manner as `C++`  

    \\      \
    \a \A   alert bell
    \b \B   backspace
    \f \F   form feed
    \n \N   newline
    \r \R   carriage return
    \t \T   tab 
    \v \V   vertical tab

# Expressions

