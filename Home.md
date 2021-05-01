## Resume

Project works with framework **"base.css"** `<link rel="stylesheet" href="https://volodymyrkushnir.com/assets/stylesheets/base.css">`

### About JS Framework, written by me)

File _data.js_ has all data about blocks witch will be rendered on page.
Main array is **detailBlocks** . Every object in _detailBlocks_ has some information about future block: 

The properties like 'fatherId', 'detailBlock', 'detailBlock.tag', 
'detailBlock.listId', 'htmlCreator', 'detailBlock.listItem' and all 'listItem' children are **required** !!

``` 
{
   fatherId: 'timelineRecent',
   detailBlock: {
       blockId: 1,
       tag: 'li',
       tagClasses: [],
       title: 'RECENT',

       listId: 'recentItems',
       listItem: {
           tag: 'li',
           classList: [],
           data: recentHistory,
           htmlCreator: htmlEventItem
       },

       htmlCreator: htmlRecentBlock,
    },
}



```
If you need set some attributes for you block or block child, use **'attributes'** property in _detailBlock_ :

```
...
  detailBlock: {
     ...
      attributes: [
         {attr:"style", value: "height:170px"},
         {attr:"id", value: "hi"}
      ],
      ...
  }
...
```
# Render _detailBlocks_
Ok, we have array with a lot of objects. And now we must cnvert simple object data to something HTML
File _code.js_ has basic functions:  **createList()**, **createBlock()**

### createList()

This function is used for getting array with Node`s objects

**Parameters for createList()** : _tag_ , _classList_ , _attributes_ , _data_ , _htmlCreator _






