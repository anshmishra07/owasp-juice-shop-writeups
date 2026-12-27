# OWASP Juice Shop: DOM XSS

- **Challenge:** DOM XSS (`localXssChallenge`)
- **Category:** Cross-Site Scripting (XSS)
- **Status:** Solved (Main Challenge, Find It & Fix It)

## 1. Exploit (Main Challenge)
**Goal:** Perform a DOM XSS attack using `<iframe src="javascript:alert(`xss`)">`.

1. Enter the following payload into the OWASP Juice Shop search bar:
   ```html
   <iframe src="javascript:alert(`xss`)">
   ```
2. The search bar reads the `q` query parameter directly from the URL and renders it without sanitization, executing the script in the DOM and triggering the solved banner.

## 2. Find It (Root Cause)
In `filterTable()`, **line 6** explicitly disables Angular's built-in XSS protection on untrusted URL input:

```typescript
filterTable () {
  let queryParam : string = this.route.snapshot.queryParams.q
  if (queryParam) {
    queryParam = queryParam.trim()
    this.dataSource.filter = queryParam.toLowerCase()
    this.searchValue = this.sanitizer.bypassSecurityTrustHtml(queryParam) // <-- Vulnerable line
```

* Line 2 reads untrusted user input directly from the URL query parameter (`q`).
* Line 4 only calls `.trim()`, which does not sanitize HTML or JavaScript.
* Line 6 calls `bypassSecurityTrustHtml()`, telling Angular to render raw HTML instead of escaping it.

## 3. Fix It (Remediation)
Selected the fix option that replaces the unsafe `bypassSecurityTrustHtml()` call so the untrusted `queryParam` is no longer rendered as raw HTML:

```diff
- this.searchValue = this.sanitizer.bypassSecurityTrustHtml(queryParam)
+ this.searchValue = this.sanitizer.bypassSecurityTrustResourceUrl(queryParam)
```

*(Best practice in Angular is to remove the `bypassSecurityTrust*` call altogether so Angular applies default contextual escaping automatically: `this.searchValue = queryParam`.)*

## Proof / Screenshots
- [Score Board Screenshot](../assets/dom-xss-solved.png)