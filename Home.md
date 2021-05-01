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
If you need set some attributes for you block or block child, use **'attributes'** property in _detailBlock_ or _listItem_ :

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
**listItem.htmlCreator** is property, which has some function. The function will be work for every item in _**data**_ . It always must return a string with HTML. 

But **detailBlock.htmlCreator** will be used for creating main block. The block can have different stucture, but it must have the **tag** with id="${listId}#. And result of **createList()** will be append to this **tag**

## htmlGenerators 

File htmlGenerators.js has basic html generators, which we can use for different _**data**_


# Render _detailBlocks_
Ok, we have array with a lot of objects. And now we must convert this simple objects data to HTML.

File _code.js_ has basic functions:  **createList()**, **createBlock()**

## createList()

```
const createList = ({tag: tagName, classList, attributes, data, htmlCreator}) => {
    return data.map((item) => {
        const tag = document.createElement(tagName);
        tag.classList.add(...classList || '');
        attributes && attributes.forEach(a => tag.setAttribute(a.attr, a.value))
        tag.innerHTML = htmlCreator(item);
        return tag;
    })
};
```
This function is used for getting array with Node`s objects

**Parameters for createList()** : _tag_ , _classList_ , _attributes_ , _data_ , _htmlCreator _
Oh, is it not at **listItem** ?). Yes, it`s data we alredy have, cool.

 
**createBlock()**

```
const createBlock = (blockData) => {
    const block = document.createElement(blockData.tag);
    block.classList.add(...blockData.tagClasses);
    blockData.attributes && blockData.attributes.forEach(a => block.setAttribute(a.attr, a.value))
    block.innerHTML = blockData.htmlCreator(blockData)
    return block;
};
```
We use it for creating father block for our children list.

**Result**

For result we just need mapping the ' **detailBlocks** ' and create 'main block' with **'createBlock()'** for current object, add result of createBlock() to document element, with id = **'fatherId'** , create list with all children and add everyone to 'main block' element, which has id = **listId**

```
detailBlocks.forEach(block => {
    //створили блок
    const createdBlock = createBlock(block.detailBlock)
    //додали блок на сторінку
    add(block.fatherId, createdBlock);
    //додали блоку всі його дочірні елементи
    createList(block.detailBlock.listItem).map(item => add(block.detailBlock.listId, item))
})
```



