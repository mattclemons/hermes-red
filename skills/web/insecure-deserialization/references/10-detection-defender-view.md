# Detection / Defender View

Understanding defensive detection helps you craft payloads that avoid alerts.

**Network signatures defenders match:**
- Java magic bytes `ac ed 00 05` / Base64 `rO0AB` in HTTP traffic
- .NET `AAEAAAD/////` in form fields or cookies
- PHP `O:\d+:"` in request parameters
- `$type` keys in JSON bodies (Json.NET)
- `_$$ND_FUNC$$_` in Node.js cookies
- `!!python/object` tags in YAML inputs

**Runtime defenses you will encounter:**
- Java `ObjectInputFilter` (JEP 290) -- class allowlists/denylists. Bypass with
  chains operating entirely within the allowed set.
- .NET `SerializationBinder` -- restricts type resolution. Bypass with types within
  the allowed namespace that still enable execution.
- PHP `allowed_classes` in `unserialize()` -- limits instantiation. Check for
  usable gadgets within the allowed classes. On PHP before 8.0, restrictions on
  a separate `unserialize()` call do not cover automatic PHAR metadata loading;
  PHP 8+ metadata calls have their own deserialization options.
- WAF rules on serialized patterns -- bypass with encoding, compression, or
  content-type switching.
- RASP -- instruments deserialization calls. Test with URLDNS or sleep payloads
  first to gauge coverage.

**Log artifacts your attack generates:**
- `ClassNotFoundException` / `ClassCastException` in server logs (failed chain)
- Stack traces referencing `ObjectInputStream`, `readObject`, `readResolve`
- Unusual outbound DNS/HTTP from the application server
- Process spawning from the JVM/interpreter process

---
