# db: function(name, db_opts)

@namespace

$.couch.db is used to communicate with a specific CouchDB database

<pre><code>var $db = $.couch.db("mydatabase");

$db.allApps({

  success: function (data) {

    ... process data ...

  }

});

</code></pre>
