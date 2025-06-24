# Heading 1 is done like this: `# Heading 1`
## Heading 2 is done like this: `## Heading 2`
### Heading 3 is done like this: `### Heading 3`

***
**Bold is done like this: `**Bold**`**
**Press CTRL+B to activate Bold.**  
_Italic can be done in these 2 ways:_
* `_Like this_`
* `**Or like this**`

_Press CTRL+I to activate Italic._  
~Strikethrough is done like this: `~Strikethrough~`~  
**You can put _italic_ in bold**, and _you can put **bold** in italic_.  
***Bold+Italic can be done in these 3 ways:***
* `**_Like this_**`
* `_**Like this**_`
* `***Or like this***`

<sub>Subscript is done like this: `<sub>Subscript</sub>`</sub>  
<sup>Superscript is done like this: `<sup>Superscript</sup>`</sup>  
<ins>Underline is done like this: `<ins>Underline</ins>`</ins>  
<ins>Please note that you CANNOT put underline inside of Bold+Italic!</ins>  

***
>Quoted text is done like this: `>Quote`>  
`Quoted code is done like this:` \`Quote\`  
`Encoded colour can be done in these 3 ways:`
* ##RRGGBB
* rgb(R,G,B)
* hsl(H,S,L)  
`Please note that you must always add this symbol in front of the encoded colour and behind the encoded colour to make sure it's valid:` \`  

***
[Links are done like this:](https://github.com/MissingPro/.github/wiki/Markdown-Tutorial#heading-3-is-done-like-this--heading-3) `[Link text](URL)`
# [Any headings you put will have a little link icon. Click on the icon to get a link that redirects to that heading!](https://github.com/MissingPro/.github/wiki/Markdown-Tutorial#any-headings-you-put-will-have-a-little-link-icon-click-on-the-icon-to-get-a-link-that-redirects-to-that-heading)
[Note that links within text will, by default, have an underline...](https://github.com/MissingPro/.github/wiki/Markdown-Tutorial#any-headings-you-put-will-have-a-little-link-icon-click-on-the-icon-to-get-a-link-that-redirects-to-that-heading)
## [...but links in headings won't!](https://github.com/MissingPro/.github/wiki/Markdown-Tutorial#but-links-in-headings-wont)
[Also, a link doesn't JUST have to redirect to somewhere on the internet.](https://example.com)  
[It can also easily redirect to a file in the repo! Like this: `\profile\README.md`](https://github.com/MissingPro/.github/blob/main/profile/README.md)  
[You can even theoretically set up those little link icons to anywhere in your page via the a-name system! Like this: `<a name="anchor5">`. Please note that it doesn't work :(](https://github.com/MissingPro/.github/blob/main/profile/README.md)  

***
Line breaks can be done in 3 ways:
* Double-spaces at the end of the 1st line
* \ at the end of the 1st line
* `<br/>` at the end of the 1st line

***
![The YouTube logo.](https://www.youtube.com/s/desktop/7c4c8f55/img/logos/favicon_144x144.png)  
Images can be done in 2 ways:
* `![Alt Text](Image Link or Image Location in the Repo)`
* `Or with the HTML <picture> element.`

***
Bullet lists can be done in 3 ways:
* `* Like this`
* `- Like this`
* `+ Or like this`
60. Ordered lists can be done like this: `X. Ordered list`. Replace X with the number of your choice.  
61. You can even do nested lists:  
`62. Let's go`  
`    -nested`  
`     -lists!`  
- [ ] Explain task lists

Task lists are done like this: `- [?] Task`. Replace the ? with a space or an X.
- [X] Explain task lists

***
"At"ing people and teams is done like this: `@torvalds`  
Wikis do not support Footnotes, but other pages do!  
To make a footnote, you would do this:  
`Text that has a footnote[^1].`  
`[^1]About this footnote`  
Then, it would render like this:  
Text that has a footnote<sup>[1]</sup> `_⬅This would be blue_`.

***
***`END OF PAGE`***

***
<sub>1.</sub> `_⬅This would be the text colour in dark mode and gray in light mode._` <sub>About this footnote</sub>  

***
> [!NOTE]
The Note alert is done like this: `> [!NOTE]`  

> [!TIP]
The Tip alert is done like this: `> [!TIP]`  

> [!IMPORTANT]
The Important alert is done like this: `> [!IMPORTANT]`  

> [!WARNING]
The Warning alert is done like this: `> [!WARNING]`  

> [!CAUTION]
The Caution alert is done like this: `> [!CAUTION]`

***
Comments are done like this: `<!-- Comment -->`  
Removing Markdown formatting is done by using a Backslash.
Just pop it in right behind any character that would cause Markdown effects to be rendered and GitHub will ignore it!