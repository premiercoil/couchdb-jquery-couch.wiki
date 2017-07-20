# compactView: function(groupname, options)

Compacts the view indexes associated with the specified design

document. You can use this in place of the full database compaction

if you know a specific set of view indexes have been affected by a

recent database change.

@see <a href="http://docs.couchdb.org/en/latest/api/database/compact.html#db-compact-design-doc">docs for /db/_compact/design-doc</a>

@param {String} groupname Name of design-doc to compact

@param {ajaxSettings} options <a href="http://api.jquery.com/jQuery.ajax/#jQuery-ajax-settings">jQuery ajax settings</a>
