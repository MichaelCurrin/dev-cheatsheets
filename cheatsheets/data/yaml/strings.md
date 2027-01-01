# Strings


## Scalar

A scalar could by another type but only string is covered here.

### Quotes

Double quotes are recommended - some formatters will convert single quotes to double quotes.

```yaml
my_string: "Hello, world!"
```

Quotes are optional, even for strings with spaces. 

```yaml
my_string: Hello, world!
my_string: Hello "world"
```

Quotes are useful when you have special characters you want to escape. 

For example, a value starting or ending with an asterisk, like a cron schedule below.

```yaml
my_string: "* 0 * * *"
```

Quotes can also prevent a value from being cast to another type.

```yaml
my_string: "True"
my_string: "123"
```

### Escaping quotes

Escape double quotes with any of:

```yaml
my_string: Hello "world"
my_string: 'Hello "world"'
my_string: "Hello \"world\""
```

Escape single quotes with any of:

```yaml
my_string: Hello 'world'
my_string: "Hello 'world'"
my_string: 'Hello ''world'''
```

Inside single quotes, repeat the quote. A backslash does not escape it there.

### Scalar limitations

You cannot use a colon as you'll get an error.

```yaml
# Error!
my_string: abc : def
```

A hash will be interpreted as a comment.
      
```yaml
my_string: abc # def
```

If you want to use those characters literally, escape them with quotes.

```yaml
my_string: "abc : def"
my_string: "abc # def"
```

Don't use a backlash to escape - this doesn't solve the error for the colon and ends up as a literal backslash for a comment.

Or use [Block scalars](#block-scalars) as below, so the characters all become literal characters.

### Newlines

A newline character works differently depending quoting.

Here with quotes it gets interpreted, as in other languages.

- YAML:
    ```yaml
    my_string: "Abc\ndef"
    ```
- Result:
    ```
    Abc
    def
    ```
    
Without quotes it appears literally.

- YAML:
    ```yaml
    my_string: Abc\ndef
    ```
- Result:
    ```
    Abc\ndef
    ```

You can use implicit newlines in your scalar. But I would recommend against this - rather use [Block scalars](#block-scalars).

```yaml
# Unquoted

my_string: Abc
  def

quotes_escaped: See
  quotes used "here" without escaping
  
newline_escaped: See
  the newline \n doesn't do anything and is literal.
  
# Quoted

my_string: "Abc
  def"
  
quotes_escaped: "See
  some \"escaped quotes\" here." 
  
newline_escaped: "See
  a literal newline here as \\n"
```


## Block scalars

A block scalar is a variation of a string. 

As an advantage over a plain scalar string, the value gets escaped, so you can use quotes and symbols easily without having to escape them.

They are especially useful for multi-line strings, but also work fine for single-line strings.

The value starts on its own line. 

All lines of the value must be indented - usually by 2 spaces, but this is inferred so you can actually indent by another count. The indentation gets removed in the result.

### Basic examples

Single line:

- YAML:
    ```yaml
    my_string: |
      My single line string value.
    ```
- Result:
    ```
    My single line string value.
    ```

Using special characters:

- YAML:
    ```yaml
    my_string: |
      abc : def
      ghi # jkl
    ```
- Result:
    ```
    abc : def
    ghi # jkl
    ```

Multi-line:

- YAML:
    ```yaml
    my_string: |
      My multi-line string value
      continues to another line.
    ```
- Result:
    ```
    My multi-line string value
    continues to another line.
    ```

### Modifiers

There are a few characters to modify how a block scalar is handled. See sections below. 

Or see [yaml-multiline.info](https://yaml-multiline.info/) for more info and an updating demo.

Or paste your YAML in this [YAML formatter](https://aarrange.com/yaml-formatter) and open the JSON tab to see the string with its newlines as `\n`.

Quick reference:

- Block Scalar Style
    - _Replace_ newlines with spaces (folded)
    - _Keep_ newlines (literal)
- Block Chomping
    - _Single_ newline at end (clip)
    - _No_ newline at end (strip)
    - _All_ newlines from end (keep)
 
See formatting examples below.

#### Block style

Change newline behavior.

##### Literal newlines

Use a pipe (`|`) to interpret newlines literally.

- YAML
    ```yaml
    my_string: |
      Several lines of text,
      with some "quotes" of various 'types',
      and also a blank line:
      
      plus another line at the end.
    ```
- Result
    ```
    Several lines of text,
    with some "quotes" of various 'types',
    and also a blank line:
    
    plus another line at the end.
    ```

##### Fold newlines

Use an arrow (`>`) to **fold newlines** throughout the string, so they become spaces. This is only **within a paragraph**, so lines between paragraphs are preserved.

To force a newline, use an empty line i.e. two newlines.

- YAML
    ```yaml
    my_string: >
      Several lines of text,
      with some "quotes" of various 'types',
      and also a blank line:
      
      plus another line at the end.
    ```
- Result
    ```
    Several lines of text, with some "quotes" of various 'types', and also a blank line:
    plus another line at the end.
    ```

#### Block chomping

Change what happens to a newline at the **end** of the whole string. Shown using results as JSON here for clarity, as it includes newlines explicitly.

You can use literal or folded block style here.

##### Clip

This is the default. It keeps a _single_ newline at the end, removing any extras.

This can give unexpected results though, such as if you are inserting a word into a sentence with templating and it has a newline in it (less important in HTML, unless you also replace newlines with `br` tags).

- YAML
    ```yaml
    my_string: |
      My text
    ```
- JSON result
    ```json
    "My text\n"
    ```
    
##### Strip

Remove _all_ newlines, using a minus sign (`-`).

- YAML
    ```yaml
    my_string: |-
      My text
    ```
- JSON result
    ```json
    "My text"
    ```

##### Keep

Keep _all_ newlines. Use a plus sign (`+`).

- YAML
    ```yaml
    my_string: |+
      My text
      
      
    ```
- JSON result
    ```json
    "My text\n\n\n"
    ```
