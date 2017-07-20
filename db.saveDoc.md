# saveDoc: function(doc, options)

Create a new document in the specified database, using the supplied JSON document structure.

If the JSON structure includes the _id field, then the document will be created with the specified document ID.

If the _id field is not specified, a new unique ID will be generated.

@see <a href="http://docs.couchdb.org/en/latest/api/document/common.html#put--db-docid">docs for PUT /db/doc</a>

@param {String} doc document to save

@param {ajaxSettings} options <a href="http://api.jquery.com/jQuery.ajax/#jQuery-ajax-settings">jQuery ajax settings</a>
