As of the refactor, we no longer use Backbone, and data fetching is built in to the `CMSPageController`. In the `init` function, setting a `this.slug` value will automatically trigger a fetch of data from the CMS.

In the `onDataLoaded` method, the fetched data will be available in `this.pageData`.

[`fetch`](https://developers.google.com/web/updates/2015/03/introduction-to-fetch?hl=en) is available and preferred over xhr requesting. This has, so far, raised one issue: `fetch` does not automatically include credentials (like cookies). In the case of the `user` API, credentials are needed:
`fetch(this.url, {credentials: 'include'})`