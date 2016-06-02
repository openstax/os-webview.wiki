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