# query: function(mapFun, reduceFun, language, options)

Creates (and executes) a temporary view based on the view function supplied in the JSON request.

@see <a href="http://docs.couchdb.org/en/latest/api/database/temp-views.html#db-temp-view">docs for /db/_temp_view</a>

@param {Function} mapFun Map function

@param {Function} reduceFun Reduce function

@param {String} language Language the map / reduce funs are implemented in

@param {ajaxSettings} options <a href="http://api.jquery.com/jQuery.ajax/#jQuery-ajax-settings">jQuery ajax settings</a>
