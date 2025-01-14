To easily validate current exposure through publicly accesible widgets, open a page which doesn't redirect, e.g.:\
https://<yourinstance>.servicenow.com/login.do

Then, open the browser console ("developer tools"), and execute the following code:
```javascript
const response = await fetch("/api/now/sp/widget/widget-simple-list?t=TABLE", { method: "POST", headers: { "X-UserToken": g_ck } });
JSON.parse(await response.text()).result.data.count
````

If this doesn't yield results, the TABLE is most likely not publicly accessible, otherwise follow the ServiceNow Best Practices to harden your instance.