# config: function(options, section, option, value)

View and edit the CouchDB configuration, called with just the options

parameter the entire config is returned, you can be more specific by

passing the section and option parameters, if you specify a value that

value will be stored in the configuration.

@see <a href="http://docs.couchdb.org/en/latest/api/server/configuration.html#config-section-key">docs for /_config</a>

@param {ajaxSettings} options

<a href="http://api.jquery.com/jQuery.ajax/#jQuery-ajax-settings">jQuery ajax settings</a>

@param {String} [section] the section of the config

@param {String} [option] the particular config option

@param {String} [value] value to be set
