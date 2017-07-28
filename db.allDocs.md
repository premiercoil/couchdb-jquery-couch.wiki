# allDocs: function(options)

Fetch all the docs in this db, you can specify an array of keys to fetch by passing the <code>keys</code> field in the `options` parameter.

@see <a href="http://docs.couchdb.org/en/latest/api/database/bulk-api.html#db-all-docs">docs for /db/all_docs/</a>

@param {ajaxSettings} options <a href="http://api.jquery.com/jQuery.ajax/#jQuery-ajax-settings">jQuery ajax settings</a>

The options passed to this function may contain a `keys` structure which is passed as __data__ with the GET request.

The response heretowith is as:
```
{
  offset: <num>,
  total_rows: <num>,
  rows: [...]
}
```