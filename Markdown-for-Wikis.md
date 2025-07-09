<h2 align="center">Objective: To show formatting examples & tips with Markdown.</h>

***
done by
```
<h2 align="center">Objective: To show formatting examples & tips with Markdown.</h>

***
```

### Table of Contents
- [Big header](#big-header)
  - [Small header](#custom-tag)

```
### Table of Contents
- [Big header](#big-header)
  - [Small header](#custom-tag)
```
^^ two spaces

# Big header
You can **bold**, _italicize_, ***both***, `code`, ~~strikethrough~~, <sub>subscript</sub>, <sup>superscript</sup>, and [hyperlink](https://google.com).

```
# Big header
You can **bold**, _italicize_, ***both***, `code`, ~~strikethrough~~, <sub>subscript</sub>, <sup>superscript</sup>, and [hyperlink](https://google.com).
```

```python
You can also format a block of code!
It comes with a copy button on the right.
And if you specify the language, syntax highlighting, too!
For example, 
for n in range(len(my_list)): print(n)
is a line of Python
```

```
```python
You can also format a block of code!
It comes with a copy button on the right.
And if you specify the language, syntax highlighting, too!
For example, 
for n in range(len(my_list)): print(n)
is a line of Python
 ```
```

## <a name="custom-tag">Well this isn't what the table of contents says the header would be</a>
(This is linked to by the "Small header" above)
```
## <a name="custom-tag">Well this isn't what the table of contents says the header would be</a>
(This is linked to by the "Small header" above)
```
> You can also use block-quotes.

```
> You can also use block-quotes.
```

# Understanding the table of contents
The easiest way to make a link to a header within your page is to automatically let Markdown define out your tag.
> A `tag` is a lowercase-only, custom key with no spaces.

If you choose this route, _your tag will be the same as the content of the line you link to, with invalid characters replaced by a `-` or deleted._\
**For example,** the tag for the line
> I'm so cool

would be `im-so-cool`. Notice how the spaces (` `) were replaced with hyphens (`-`), and the apostrophe (`'`) was deleted.

A quick way to check what your tag would be is to write the header and then `Preview` it. So I could write\
`# I'm so cool`\
and in the `Preview` pane, after hovering my mouse on the text, it would have a link to the left of it, like this:\
![im-so-cool](https://github.com/VTAstrobotics/PHOENIX/assets/11083499/a59d5123-a286-4943-8307-71d3a2a5c0d8)
# I'm so cool
By hovering over that link, at the bottom of your window, you will see the tag at the end of the URL:
![image](https://github.com/VTAstrobotics/PHOENIX/assets/11083499/5bc9a243-feab-4677-9188-0e07caaf70f1)\
The part after the `#` is your tag! (`im-so-cool`)

<details>
  <summary>HEADER</summary>

EXCESS TEXT / DETAILS GO HERE. You can use Markdown here too.
</details>

```
<details>
  <summary>HEADER</summary>

EXCESS TEXT / DETAILS GO HERE. You can use Markdown here too.
</details>

```
Please note the empty lines after the `</summary>` and `</details>` closing tags.


<details>
<summary>Example image below</summary>

![image-alt-text](https://drive.google.com/uc?export=view&id=1VP57u6UEHSano3c133HUwfTiMbs--qQ8)

`<details>`\
`<summary>Example image below</summary>`\
` `\
`![image-alt-text](https://drive.google.com/uc?export=view&id=1VP57u6UEHSano3c133HUwfTiMbs--qQ8)`\
`</details>`\
` `
</details>

Emojis: :robot:

```
Emojis: :robot:
```

You can find a complete list [here](https://gist.github.com/rxaviers/7360908).
