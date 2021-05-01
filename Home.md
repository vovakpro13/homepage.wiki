### Resume

Project works with framework **"base.css"** `<link rel="stylesheet" href="https://volodymyrkushnir.com/assets/stylesheets/base.css">`

### About JS Framework, written by me)

File _data.js_ has all data about blocks witch will be rendered on page.
Main array is **detailBlocks ** . Every object in _detailBlocks_ has some information about future block: 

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


