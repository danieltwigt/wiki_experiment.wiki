Welcome to the wiki_experiment wiki!

This is an experiment to see how the GitHub wiki works, and what type of features are included.

Now lets try included an image:

![Test linking to image in GitHub repo](https://github.com/danieltwigt/wiki_experiment/blob/main/ICARUS_cleanroom.jpg)

Tests with image alignment (embedding html in markdown):

<img style="float: right" width="150" height="100" src="https://github.com/danieltwigt/wiki_experiment/blob/main/ICARUS_cleanroom_small.jpg">
<img style="float:right; padding:16px opacity: 0.5;" src="https://github.com/danieltwigt/wiki_experiment/blob/main/ICARUS_cleanroom_small.jpg">


Can't seem to influence background color, as this follows browser setting (dark or light). Can't define separate css in GitHub wiki (can overrule with extensions, but that is not really of use to us).

***

Trying some smaller fonts:

<span style="font-size:0.5em;">Text goes here</span>
<p style="font-size: 16px;">Your content here</p>
<span style="color:green;font-weight:700;font-size:20px">
  markdown color font styles
</span>

<div style="color:green">
    Markdown inline css styles
</div>

None of it seems to work.

Lets try adding text in multiple columns (trying several options). Columns as such don't seem to exist in Markdown, adding as a table.

<table border="0">
 <tr>
    <td><b style="font-size:30px">Title</b></td>
    <td><b style="font-size:30px">Title 2</b></td>
 </tr>
 <tr>
    <td>Lorem ipsum ...</td>
    <td>Lorem ipsum ...</td>
 </tr>
</table>

Can at least hack table width with empty image:

<table border="0">
 <tr>
    <td><b style="font-size:30px">Title</b></td>
    <td><b style="font-size:30px">Title 2</b></td>
 </tr>
 <tr>
    <td><img width="441" height="1">Lorem ipsum ...</td>
    <td>Lorem ipsum ...</td>
 </tr>
</table>

| <div style="width:590px">property</div> | description                           |
| --------------------------------------- | ------------------------------------- |
| `border-bottom-right-radius`            | Defines the shape of the bottom-right |

<table border="0" style="border-collapse: collapse; border: none;">
 <tr style="border: none;">
    <td align="center" style="border: none;"><img src="https://github.com/danieltwigt/wiki_experiment/blob/main/ICARUS_cleanroom_small.jpg"></td>
    <td><b style="font-size:30px">Title 2</b></td>
 </tr>
 <tr>
    <td><img width="441" height="1">Lorem ipsum ...</td>
    <td>Lorem ipsum ...</td>
 </tr>
</table>

Doesn't seem a way to hide table lines in GitHub wiki