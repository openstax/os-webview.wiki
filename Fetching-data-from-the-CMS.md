There is a Backbone model class named `PageModel` set up in `/models/pagemodel.js` It is configured to query the server URL by default. The most straightforward query looks like this:

```
new PageModel().fetch({
    data: {
        type: 'pages.HigherEducation'
    }
})
```

The `data` object within the parameter to `fetch` specifies a query string. Each page has its own `type`, so it is useful to query by that. The drawback to using this simple query is that it doesn't include much detail in its [return value](https://oscms-dev.openstax.org/api/v1/pages/?type=pages.HigherEducation). Instead, it includes an item indexed by `pages[0].meta.detail_url` that gives you [all the details](https://oscms-dev.openstax.org/api/v1/pages/88/).

This makes data-querying a two-step process. For situations where you need relatively few details, you can specify the detail fields as an array in your query, and they will be included. For example:
```
new PageModel().fetch({
    data: {
        type: 'pages.EcosystemAllies',
        fields: ['title', 'classroom_text']
    }
})
```
[The results look like this](https://oscms-dev.openstax.org/api/v1/pages/?type=pages.EcosystemAllies&fields=title,classroom_text).

In either case, `fetch` returns a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise). To handle what has been fetched, you pass a handling function to the Promise's `then` method. This example comes from the Higher Education page, which does the two-stage fetch, and wraps the whole thing in a new Promise that resolves when the second fetch has completed:
```
let detailPromise = new Promise((resolve) => {
    new PageModel().fetch({
        data: {
            type: 'pages.HigherEducation'
        }
    }).then((detailData) => {
        let detailUrl = detailData.pages[0].meta.detail_url;

        new PageModel().fetch({url: detailUrl}).then((data) => {
            resolve(data);
        });
    });
});
```

The second `fetch` is done within the handler that is passed to the first `fetch`'s `then` method.

The page data only needs to be fetched once, regardless of how many times the page is visited, so the Promise is set up outside the `HigherEd` class itself. Within the class's `onRender` method, we pass a handler to our Promise's `then` method:
```
        detailPromise.then((data) => {
            populateDataIdItems(data);
            ...
        });  
```

You can do whatever you need to with the data at this point, but the main thing you will usually want to do is plug the values in as the `innerHTML` of particular elements. To do this, I created a convention of giving the target elements a `data-id` attribute whose value is the same as the field name coming from the CMS. For example: `<h1 class="header" data-id="intro_heading"></h1>`

To populate that particular item, I might do
```
this.el.querySelector('[data-id="intro_heading"]).innerHTML = data.intro_heading;
```
but because my `data-id`s are all matched to the `data` member names, I can do all that mapping with a little helper function (which is in the Higher Ed page):
```
        let populateDataIdItems = (data) => {
            for (let el of this.el.querySelectorAll('[data-id]')) {
                let key = el.dataset.id;

                if (key in data) {
                    el.innerHTML = data[key];
                }
            }
        };
```
