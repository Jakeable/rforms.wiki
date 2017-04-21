Coming soon: an install guide

---


```javascript
function fetch() {
  var domain = "YOUR_DOMAIN_HERE"
  var key = "API_KEY"
  UrlFetchApp.fetch("https://" + domain + "/process?key=" + key)
}
```