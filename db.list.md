# list: function(list, view, options, ajaxOptions)

Fetch a _list view output, you can specify a list of <code>keys</code> in the options object to receive only those keys.

@see <a href="http://docs.couchdb.org/en/latest/api/ddoc/render.html#db-design-design-doc-list-list-name-view-name">docs for /db/_design/design-doc/_list/list/view</a>

@param {String} list Listname in the form of ddoc/listname

@param {String} view View to run list against

@param {Object} options CouchDB <a href="http://docs.couchdb.org/en/latest/api/ddoc/views.html#get--db-_design-ddoc-_view-view">View Options</a>

@param {ajaxSettings} ajaxOptions <a href="http://api.jquery.com/jQuery.ajax/#jQuery-ajax-settings">jQuery ajax settings</a>

e.g. `$db.list('app/ul', 'all').then(fn)`