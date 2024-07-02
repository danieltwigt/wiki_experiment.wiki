Welcome to the wiki_experiment wiki!

This is an experiment to see how the GitHub wiki works, and what type of features are included.

Now lets try included an image:

![Test linking to image in GitHub repo](https://github.com/danieltwigt/wiki_experiment/blob/main/ICARUS_cleanroom.jpg)

Tests with image alignment (embedding html in markdown):

<img style="float: right;" src="https://github.com/danieltwigt/wiki_experiment/blob/main/ICARUS_cleanroom.jpg">

<img style="display: block; margin: auto;" src="https://github.com/danieltwigt/wiki_experiment/blob/main/ICARUS_cleanroom.jpg"/>

Can't seem to influence background color, as this follows browser setting (dark or light). Can't define separate css in GitHub wiki (can overrule with extensions, but that is not really of use to us).

***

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

|**Information A**|**Information B**|
|:---:|:---:|
| Text1 <br/> Text2 | ![stats-one](https://github-readme-stats.vercel.app/api?... |
| Text3 <br/> Text4 | ![stats-two](https://github-readme-stats.vercel.app/api?... |

| <div style="width:590px">property</div> | description                           |
| --------------------------------------- | ------------------------------------- |
| `border-bottom-right-radius`            | Defines the shape of the bottom-right |

<style>
table {
    border-collapse: collapse;
}
table, th, td {
   border: none;
}
blockquote {
    border-left: none;
    padding-left: 10px;
}
</style>

| Column One    | Column Two    |                                                                                                                                                   
| ---           | ---           |                                                                                                                                                   
| data cell one | data cell two | 