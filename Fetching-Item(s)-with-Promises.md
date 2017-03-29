```Javascript
function fetchItems(ids, cb) {
  var items = []
  var promises = []
  ids.forEach(function(id) {
    promises.push(itemRefJSON(id))
  })
  Promise.all(promises).then(function(values) {
    items = values
    if (items.length >= ids.length) {
      cb(items)
    }
  })
}
```