# view: function(name, options)

Executes the specified view-name from the specified design-doc design document, you can specify a list of <code>keys</code> in the options object to receive only those keys.

@see <a href="http://docs.couchdb.org/en/latest/api/ddoc/views.html#db-design-design-doc-view-view-name">docs for /db/_design/design-doc/_view/name</a>

@param {String} name View to run list against (string should have the design-doc name followed by a slash and the view name)

@param {ajaxSettings} options <a href="http://api.jquery.com/jQuery.ajax/#jQuery-ajax-settings">jQuery ajax settings</a>


e.g. `$db.list('app/ul').then(fn)`