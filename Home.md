# couchdb-jquery-couch


@namespace
$.couch is used to communicate with a CouchDB server, the server methods can
be called directly without creating an instance. Typically all methods are
passed an <code>options</code> object which defines a success callback which
is called with the data returned from the http request to CouchDB, you can
find the other settings that can be used in the <code>options</code> object
from <a href="http://api.jquery.com/jQuery.ajax/#jQuery-ajax-settings">
jQuery.ajax settings</a>
<pre><code>$.couch.activeTasks({
  success: function (data) {
    console.log(data);
  }
});</code></pre>

Outputs (for example):

<pre><code>
[
 {
  "pid" : "<0.11599.0>",
  "status" : "Copied 0 of 18369 changes (0%)",
  "task" : "recipes",
  "type" : "Database Compaction"
 }
]
</code></pre>

Starter:
```
var $db = $.couch.db("mydatabase");
```

## Methods

- [activeTasks](activeTasks)
- [allDbs](allDbs)
- [config](config)
- [session](session)
- [userDb](userDb)
- [signup](signup)
- [login](login)
- [logout](logout)
- [db](db)
- [db.compact](db.compact)
- [db.viewCleanup](db.viewCleanup)
- [db.compactView](db.compactView)
- [db.create](db.create)
- [db.drop](db.drop)
- [db.info](db.info)
- [db.changes](db.changes)
- [db.changes.onChange](db.changes.onChange)
- [db.changes.stop](db.changes.stop)
- [db.allDocs](db.allDocs)
- [db.allDesignDocs](db.allDesignDocs)
- [db.allApps](db.allApps)
- [db.openDoc](db.openDoc)
- [db.saveDoc](db.saveDoc)
- [db.bulkSave](db.bulkSave)
- [db.removeDoc](db.removeDoc)
- [db.bulkRemove](db.bulkRemove)
- [db.copyDoc](db.copyDoc)
- [db.query](db.query)
- [db.list](db.list)
- [db.view](db.view)
- [db.getDbProperty](db.getDbProperty)
- [db.setDbProperty](db.setDbProperty)
- [info](info)
- [replicate](replicate)
- [newUUID](newUUID)
