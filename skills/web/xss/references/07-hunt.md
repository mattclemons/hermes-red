# Hunt

### Discovery Techniques

#### Manual Testing

- Identify all input entry points:
  - URL parameters, fragments, and paths
  - Drop down menus
  - Form fields (visible and hidden)
  - HTTP headers (especially User-Agent, Referer)
  - File uploads (names and content)
  - Import/Export features
  - JSON/XML inputs
  - WebSockets
  - API endpoints
- Use automated scanners as part of your workflow:
  - Burp Suite Pro Active Scanner
  - OWASP ZAP
  - XSStrike
  - XSSer
- Deploy XSS monitoring tools for blind XSS:
  - XSS Hunter
  - XSS.Report
  - Hookbin

> [!NOTE]
>  Chrome, Firefox and Safari may suppress `alert`, `confirm` and `prompt` dialogs when the page is opened in a cross‑origin iframe or left in a background tab. For reliable detection prefer side‑effects such as `console.log`, network beacons (`fetch`/`XMLHttpRequest`), or DOM changes you can observe from DevTools.

Observe application response for:

- Character filtering/sanitization
- Encoding behavior
- Error messages
- Reflections in DOM

#### Additional Discovery Methods

1. **Using Burp Suite**:
   - Install Reflection and Sentinel plugins
   - Spider the target site
   - Check reflected parameters tab
   - Send parameters to Sentinel for analysis

2. **Using WaybackURLs and Similar Tools**:
   - Use Gau or WaybackURLs to collect URLs
   - Filter parameters using `grep "="` or GF patterns
   - Run Gxss or Bxss on the filtered URLs
   - Use Dalfox for automated testing

3. **Using Google Dorks**:
   - `site:target.com inurl:".php?"`
   - `site:target.com filetype:php`
   - Search for parameters in source code:
     - `var=`
     - `=""`
     - `=''`

4. **Hidden Variable Discovery**:
   - Inspect JavaScript and HTML source
   - Look for hidden form fields
   - Check error pages (404, 403) for reflected values
   - Test .htaccess file for 403 error reflections
   - Use Arjun for parameter discovery

5. **Testing Error Pages**:
   - Trigger 403/404 errors with payloads
   - Check for reflected values in error messages
   - Test custom error pages for XSS

#### Automated Discovery

- Use automated scanners as part of your workflow:
  - Burp Suite Pro Active Scanner
  - OWASP ZAP
  - XSStrike
  - XSSer
- Deploy XSS monitoring tools for blind XSS:
  - XSS Hunter
  - XSS.Report
  - Hookbin

### Context-Aware Testing

- Identify the context where input is reflected:
  - HTML body
  - HTML attribute
  - JavaScript string/variable
  - CSS property
  - URL context
  - Custom tags/frameworks
- Craft payloads specific to each context:

  ```
  # HTML Context
  <script>alert(1)</script>

  # HTML Attribute Context
  " onmouseover="alert(1)

  # JavaScript Context
  ';alert(1);//

  # CSS Context
  </style><script>alert(1)</script>
  ```
