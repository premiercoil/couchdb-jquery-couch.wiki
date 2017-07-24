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

<pre><code>[
 {
  "pid" : "<0.11599.0>",
  "status" : "Copied 0 of 18369 changes (0%)",
  "task" : "recipes",
  "type" : "Database Compaction"
 }
]</code></pre>

Starter:
```
var $db = $.couch.db("mydatabase");
```

## Methods

- [activeTasks](activeTasks)
- [allDbs](allDbs)
- [config](config)
- [info](info)
- [newUUID](newUUID)
- [login](login)
- [logout](logout)
- [replicate](replicate)
- [session](session)
- [userDb](userDb)
- [signup](signup)
- [db](db)
- [db.allApps](db.allApps)
- [db.allDesignDocs](db.allDesignDocs)
- [db.allDocs](db.allDocs)
- [db.bulkRemove](db.bulkRemove)
- [db.bulkSave](db.bulkSave)
- [db.changes](db.changes)
- [db.changes.onChange](db.changes.onChange)
- [db.changes.stop](db.changes.stop)
- [db.compact](db.compact)
- [db.compactView](db.compactView)
- [db.copyDoc](db.copyDoc)
- [db.create](db.create)
- [db.drop](db.drop)
- [db.getDbProperty](db.getDbProperty)
- [db.info](db.info)
- [db.list](db.list)
- [db.openDoc](db.openDoc)
- [db.query](db.query)
- [db.removeDoc](db.removeDoc)
- [db.saveDoc](db.saveDoc)
- [db.setDbProperty](db.setDbProperty)
- [db.view](db.view)
- [db.viewCleanup](db.viewCleanup)
