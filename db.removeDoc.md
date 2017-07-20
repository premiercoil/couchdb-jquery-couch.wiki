# removeDoc: function(doc, options)

Deletes the specified document from the database.

You must supply the current (latest) revision and <code>id</code> of the document to delete eg `removeDoc({_id:"mydoc", _rev: "1-2345"})`

@see <a href="http://docs.couchdb.org/en/latest/api/document/common.html#delete--db-docid">docs for DELETE /db/doc</a>

@param {Object} doc Document to delete

@param {ajaxSettings} options <a href="http://api.jquery.com/jQuery.ajax/#jQuery-ajax-settings">jQuery ajax settings</a>
