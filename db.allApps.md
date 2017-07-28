# allApps: function(options)

Fetch all the design docs with an index.html, `options` parameter expects an <code>eachApp</code> field which is a callback called on each app found.

@param {ajaxSettings} options <a href="http://api.jquery.com/jQuery.ajax/#jQuery-ajax-settings">jQuery ajax settings</a>

```
$db.allApps({
	eachApp(){
		console.log(arguments)
	}
})
```