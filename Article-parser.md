### What do we have?
Initially we have API response for "[Feed](http://media6.yburlan.ru:8888/feed?from=10)" or "[LibrarySubCategory](http://media6.yburlan.ru:8888/librarySubCategoryArticles/1?from=10)" screen. Their structure is the same. I renamed "lenta" to the "feed" for better understanding.

`[`\
&ensp;&ensp;`{`\
    &ensp;&ensp;&ensp;`"title": "Декабризм. Великая пустота сюжета. Часть 1",`\
    &ensp;&ensp;&ensp;`"categoryTitle": "Системные заметки",`\
    &ensp;&ensp;&ensp;`"subCategoryTitle": "Исторические заметки",`\
    &ensp;&ensp;&ensp;`"date": "28 Ноября 2011",`\
    &ensp;&ensp;&ensp;`"pictureUrl": "sites/default/files/dekabristy-1-preview-small.jpg",`\
    &ensp;&ensp;&ensp;`"url": "https://www.yburlan.ru/biblioteka/dekabrizm-velikaja-pustota-sjuzheta-chast-i",`\
    &ensp;&ensp;&ensp;`"node": 7114`\
  &ensp;&ensp;`},`\
  &ensp;&ensp;`{`\
    &ensp;&ensp;&ensp;`...`\
  &ensp;&ensp;`}`\
`]`

`pictureUrl` - full picture url will be `https://www.yburlan.ru/` + `pictureUrl`

This data used for drawing "Feed" or "LibrarySubCategory" screens.

![Feed screen](https://github.com/griand/endpoint/blob/master/feed_.png)

### How to drawing article screen?
Next, using value of "url" field from API we should parsing html code for extracting article content. For parsing html code from yburlan.ru site I use [https://jsoup.org/](https://jsoup.org/) library. I get full DOM tree as result of parsing. I recommend you using the same tool, for example [Parsing tools](https://stackoverflow.com/questions/31080818/what-is-the-best-practice-to-parse-html-in-swift/31081271).

The content of the article we need is in the div with `id="node-XXX"`, where XXX is the value of "node" field from API response.

Historically it so happened that we have two types of articles on the site - old and new. The difference is content of old articles has been wrapped by `<div class="content-holder">...</div>`. See examples below.

***

> This is **old** type of article [https://www.yburlan.ru/biblioteka/chto-takoe-ljubov](https://www.yburlan.ru/biblioteka/chto-takoe-ljubov)

`<html>`\
`...`\
&ensp;&ensp;`<div id="node-279" class="node node-full content-block">`\
&ensp;&ensp;&ensp;&ensp;`<div class="content-holder">`\
&ensp;&ensp;&ensp;&ensp; content we need\
&ensp;&ensp;&ensp;&ensp;`</div>`\
&ensp;&ensp;`</div>`\
`...`\
`</html>`


> This is **new** type of article [https://www.yburlan.ru/biblioteka/zvukovoi-vektor](https://www.yburlan.ru/biblioteka/zvukovoi-vektor)

`<html>`\
`...`\
&ensp;&ensp;`<div id="node-12" class="node node-full content-block">`\
&ensp;&ensp;&ensp;&ensp; content we need\
&ensp;&ensp;`</div>`\
`...`\
`</html>`


In this way, for getting root element I use next code:

`Element rootElement;`\
`Elements contentHolderElements = document.getElementsByClass("content-holder");`\
`if (null == contentHolderElements || contentHolderElements.isEmpty()) {`\
&ensp;&ensp;&ensp;&ensp;`rootElement = document.getElementById("node-" + node);`\
`} else {`\
&ensp;&ensp;&ensp;&ensp;`rootElement = contentHolderElements.get(0);`\
`}`

Next we should move on the DOM tree of the `rootElement` and create corresponding UI element depending on the tag names or class name.

Tags and class name we should handling:
* Class [`info-line`](https://github.com/griand/endpoint/wiki/Article-parser#info-line-class-original-article)
* Tag [`ul`](https://github.com/griand/endpoint/wiki/Article-parser#tag-ul-original-article) - for creating paragraph or marked list UI element
* Tag [`table`](https://github.com/griand/endpoint/wiki/Article-parser#tag-table-original-article) - for creating key-value list
* Tag [`p`](https://github.com/griand/endpoint/wiki/Article-parser#tag-p-original-article) - for creating paragraph UI element
* Tag [`h2`](https://github.com/griand/endpoint/wiki/Article-parser#tag-h2-or-class-typeh2-original-article) or class `typeh2` - for creating paragraph title UI element
* Class [`quote`](https://github.com/griand/endpoint/wiki/Article-parser#class-quote-original-article) for creating quoted text with red lines
* Class [`picture`](https://github.com/griand/endpoint/wiki/Article-parser#class-picture-original-article) or `rtecenter` or `rtejustify` - for creating article picture
* Class [`note-articles`](https://github.com/griand/endpoint/wiki/Article-parser#class-note-articles-original-article) - for creating UI element with article author info
* Class [`iframe`](https://github.com/griand/endpoint/wiki/Article-parser#class-iframe-original-article) - for creating video player UI element

Full java code of drawing article you can see in the [ArticleFragment.java](https://gist.github.com/griand/6f5726499d986c9fa645b618778448b9) file.

### [`Read more`](https://github.com/griand/endpoint/wiki/Article-parser#read-more-ui-element-1) UI element
In the end of each article we should place 'Read more' article list. Because html code not contains data we need for creating this UI element, we should get this additional data from API:
> GET http://media6.yburlan.ru:8888/readMore/{node}

{node} - it is `node` id of the current article.

In the response we will get JSON with data for 3 articles. Structure of this JSON is the same as JSON for `/feed` request. By clicking on 'read more item' we should open new article screen.

### [`Article view settings`](https://github.com/griand/endpoint/wiki/Article-parser#article-view-settings-1)
We should give to user possibility to select font size and corresponding UI elements indentation. In ArticleFragment.java you can see 3 predefined profiles in `articleTextViewProfiles` variable which used for article drawing.

### Graphic resources
You can [download](https://github.com/griand/endpoint/blob/master/drawable.zip) graphic resources which used in android application.

***
### info-line class. [Original article](https://www.yburlan.ru/biblioteka/zvukovoi-vektor) 

> Tag `div` with class name `info-line` is present in every article and contains data about **comments** and **views** count. Example below.

`...`\
`<span class="info-line">`\
&ensp;&ensp;&ensp;&ensp;`<span class="comment">283</span>`\
&ensp;&ensp;&ensp;&ensp;`<span style="cursor:pointer;" class="review" title="Просмотров:759220">759220</span>`\
&ensp;&ensp;&ensp;&ensp;`<span class="date">28 Ноября 2011 в 01:55</span>`\
`</span>`\
`...`

![Article header](https://github.com/griand/endpoint/blob/master/article_header.png)

### Tag `ul`. [Original article](https://www.yburlan.ru/biblioteka/zvukovoi-vektor)
![ul](https://github.com/griand/endpoint/blob/master/marked_list.png)

### Tag `table`. [Original article](https://www.yburlan.ru/biblioteka/zvukovoi-vektor)
You can asked me - what about table with more than 2 columns? Yet I have not seen such tables in our library.

![table](https://github.com/griand/endpoint/blob/master/table.png)

### Tag `p`. [Original article](https://www.yburlan.ru/biblioteka/zvukovoi-vektor)
![p](https://github.com/griand/endpoint/blob/master/paragraph.png)

### Tag `h2` or class `typeh2`. [Original article](https://www.yburlan.ru/biblioteka/zvukovoi-vektor)
![typeh2](https://github.com/griand/endpoint/blob/master/marked_list.png)

### Class `quote`. [Original article](https://www.yburlan.ru/biblioteka/zvukovoi-vektor)
![quote](https://github.com/griand/endpoint/blob/master/qoute.png)

### Class `picture`. [Original article](https://www.yburlan.ru/biblioteka/zvukovoi-vektor)
![picture](https://github.com/griand/endpoint/blob/master/picture.png)

### Class `note-articles`. [Original article](https://www.yburlan.ru/biblioteka/zvukovoi-vektor)
We should place standard text in the footer of each article before information about author - "`Статья написана по материалам тренинга Системно-векторной психологии`". It means "`The article is written on the basis of the System-Vector Psychology training`".

![note-articles](https://github.com/griand/endpoint/blob/master/note-articles.png)

### Class `iframe`. [Original article](https://www.yburlan.ru/biblioteka/obuchenie-detej-so-zvukovym-vektorom-shkolnaja-programma-protiv-junyh-geniev)
![iframe](https://github.com/griand/endpoint/blob/master/iframe.png)

### Read more UI element
![Read more](https://github.com/griand/endpoint/blob/master/read_more.png)

### Article view settings
![Read more](https://github.com/griand/endpoint/blob/master/profile_selector.png)