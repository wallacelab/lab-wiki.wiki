All about maintaing the Wallace Lab Wiki.



# Title
Short description.

## Table of Contents
* Topic1
    * Subtopic
* Topic2
    * Subtopic

***     # Horizontal line (alternative: ---). Use these before each topic header.
## Topic1
Short description.
### Subtopic
    * Bullet point
    * Bullet point
    * [Hyperlink text](URL) — more information. # This is how to insert a hyperlink. You can use them in any level of header/text.

***
## Topic2
Short description.
### Subtopic
    * Bullet point
    ![Image Alt Text](images/Your_Image.png)     # This line shows how to insert an image.


***
## Collapsible sections
Use a collapsible section to hide long content (extra detail, long code blocks, troubleshooting steps) until the reader clicks the title. GitHub wikis support this through the HTML `<details>` and `<summary>` tags.

### Basic format
The text in `<summary>` is the clickable title. Everything after it, up to `</details>`, is the hidden body.

```
<details>
<summary>Title of section</summary>

Main body of section. It can be several paragraphs, lists, images, or code blocks.

Second paragraph.

</details>
```

Which renders as:

<details>
<summary>Title of section</summary>

Main body of section. It can be several paragraphs, lists, images, or code blocks.

Second paragraph.

</details>

### Tips
* **Leave a blank line** after `</summary>` and before `</details>`. Without them, the markdown inside the section (bullets, bold, links, code blocks) won't render.
* Put the title as plain text or simple formatting in `<summary>`, such as `<summary><b>Title</b></summary>`. Markdown headers (`##`) don't work inside `<summary>`.
* To have the section **start expanded**, use `<details open>`.
* Markdown works inside the body, including bullets, links, images, and fenced code blocks.
* You can nest one `<details>` inside another, but don't go more than one level deep.
* Collapsed text can't be found with the page's browser search until it's expanded, so don't hide essential instructions in one.
* Don't put a collapsible section inside a table cell, since it renders poorly.
***
# Other Resources
* [Complete list of markdown-friendly for Github](https://gist.github.com/rxaviers/7360908)
* [Guide to collaboration best practices on Github](https://info201.github.io/git-collaboration.html)
* [List of Emjoi for Github](https://gist.github.com/rxaviers/7360908) (Easy to copy-paste into documents)