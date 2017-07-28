# info: function(options)

Gets information about the specified database.

@see <a href="http://docs.couchdb.org/en/latest/api/database/common.html#get--db">docs for GET /db/</a>

@param {ajaxSettings} options <a href="http://api.jquery.com/jQuery.ajax/#jQuery-ajax-settings">jQuery ajax settings</a>

Yields somesuch:
```
{
  compact_running: <bool>,
  data_size: <num>,
  db_name: <string>,
  disk_format_version: <num>,
  disk_size: <num>,
  doc_count: <num>,
  doc_del_count: <num>,
  instance_start_time: <num>,
  purge_seq: <num>,
  update_seq: <hash>
  other: {
    data_size: <num>
  },
  sizes {
    active: <num>,
    external: <num>,
    file: <num>
  }
}
```