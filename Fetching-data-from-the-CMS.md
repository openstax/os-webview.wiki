There is a Backbone model class named `PageModel` set up in `/models/pagemodel.js` It is configured to query the server URL by default. The most straightforward query looks like this:

```
new PageModel().fetch({
    data: {
        type: 'pages.HigherEducation'
    }
})
```