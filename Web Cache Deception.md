### Web Cache Deception - Study Notes

#### **Core Concept**

Web Cache Deception (WCD) is a web security attack that tricks a caching server (like a CDN or reverse proxy) into storing sensitive user-specific content and then serving it to other users. Unlike cache poisoning, WCD doesn't manipulate what goes into the cache but exploits how cache keys are generated to expose private data.

---

#### **How Web Caching Normally Works**

**Typical Caching Flow:**

1. User requests: `GET /account/profile HTTP/1.1`
    
2. Server returns sensitive response with cache headers
    
3. Caching server stores response based on cache key (usually URL)
    
4. Next user requests same URL → gets cached response
    

**Normal Cache Behavior:**

- Static files (CSS, JS, images) are cached
    
- Dynamic pages (user accounts, dashboards) are NOT cached
    
- Cache keys typically use: URL, HTTP method, headers
    

---

#### **How Web Cache Deception Works**

**The Vulnerability:**  
When a caching server can't distinguish between cacheable and non-cacheable content based on the URL alone, attackers can trick it into caching private pages.

**Attack Scenario:**

1. Attacker discovers the application serves sensitive pages without proper cache control
    
2. Attacker tricks a logged-in user to visit a malicious URL
    
3. The caching server stores the sensitive response
    
4. Attacker accesses the same URL and receives the victim's cached data
    

---

#### **Step-by-Step Attack Process**

**Phase 1: Reconnaissance**

- Identify cacheable endpoints (static resources)
    
- Find dynamic endpoints with sensitive data
    
- Test cache behavior with different URL patterns
    

**Phase 2: Crafting the Deception URL**

text

Legitimate sensitive page: https://example.com/account/profile
Attack URL: https://example.com/account/profile/style.css

**Phase 3: Execution**

1. **Social Engineering:** Send victim to deceptive URL
    
    text
    

<img src="https://example.com/account/profile/style.css">

1. **Cache Storage:** Server processes `/account/profile` but caching layer sees `.css` extension
    
2. **Data Extraction:** Attacker visits same URL and gets victim's cached profile data
    

---

#### **Technical Deep Dive**

**Why This Works:**

1. **URL-Based Caching:** Many caches determine cacheability by file extension
    
2. **Path Confusion:** Application serves content from `/account/profile` but cache thinks it's serving `style.css`
    
3. **Mismatched Behavior:**
    
    - **Application:** Processes path as `/account/profile` (returns user data)
        
    - **Cache Server:** Sees `.css` extension (caches the response)
        

**Cache Key Components:**

text

Cache Key = URL + HTTP Method + Specific Headers

If the cache key doesn't include session identifiers or user-specific headers, the attack succeeds.

---

#### **Advanced Attack Techniques**

**1. Path Extension Bypasses**

text

Original: /account/profile/style.css
Variations:
/account/profile/.css
/account/profile%2fstyle.css
/account/profile%3fstyle.css
/account/profile#.css

**2. Header Manipulation**

text

GET /account/profile HTTP/1.1
Host: example.com
X-Forwarded-Host: attacker.com
Accept: text/css, */*; q=0.1

**3. Parameter Pollution**

text

/account/profile?cachebuster=123&format=css
/account/profile;style.css

**4. HTTP Method Switching**

text

POST /account/profile/style.css
Content-Type: application/x-www-form-urlencoded

(Server might process as GET for /account/profile)

---

#### **Real-World Examples**

**Case Study 1: PayPal Vulnerability**

- **URL:** `https://www.paypal.com/myaccount/home/stylesheet.css`
    
- **Impact:** Exposed full account information, transaction history, balance
    
- **Bounty:** $15,300
    

**Case Study 2: Facebook OAuth Token Leak**

- **URL:** `https://facebook.com/home.php/nonce.txt`
    
- **Impact:** Exposed OAuth tokens allowing account takeover
    
- **Cache Duration:** 5 minutes
    

**Case Study 3: E-commerce Platform**

text

Victim visits: /account/orders/print.css
Attacker accesses: /account/orders/print.css
Result: Gets cached order history with addresses, payment info

---

#### **Detection Methods**

**Manual Testing:**

1. Identify dynamic endpoints with sensitive data
    
2. Append cacheable extensions (`/endpoint/style.css`)
    
3. Check cache headers in response:
    
    text
    

X-Cache: HIT
Age: 120
Cache-Control: public, max-age=300

**Automated Tools:**

- Param Miner (Burp Suite extension)
    
- Custom scripts to test multiple extensions
    
- Cache poisoning scanners
    

**Testing Workflow:**

text

1. Find sensitive page: /dashboard
2. Test with extension: /dashboard/style.css
3. Verify cache hit with different user session
4. Check if sensitive data is exposed

---

#### **Exploitation Impact**

**Data Exposure:**

- Personal information (name, email, phone)
    
- Financial data (credit cards, transactions)
    
- Authentication tokens (session cookies, OAuth)
    
- Private messages and documents
    
- API keys and configuration data
    

**Business Impact:**

- Regulatory fines (GDPR, CCPA)
    
- Reputation damage
    
- Account takeover
    
- Financial fraud
    

---

#### **Prevention and Mitigation**

**1. Proper Cache Configuration**

nginx

# Nginx - Don't cache user-specific pages
location ~* \.(css|js|png|jpg|jpeg|gif|ico)$ {
    expires 1y;
    add_header Cache-Control "public";
}

location /account/ {
    proxy_cache off;
    add_header Cache-Control "private, no-cache, no-store";
}

**2. Application-Level Protection**

- **Strict Cache Control Headers:**
    
    http
    

Cache-Control: private, no-cache, no-store
Vary: Cookie, Authorization

**User-Specific Cache Keys:**

php

// Include user session in cache key
$cache_key = md5($_SERVER['REQUEST_URI'] . $_SESSION['user_id']);

**3. Security Headers**

http

Cache-Control: private
Vary: User-Agent, Cookie
X-Content-Type-Options: nosniff

**4. Input Validation**

- Reject malformed URLs with multiple extensions
    
- Normalize paths before processing
    
- Validate file extensions strictly
    

**5. Code Examples**

**Secure PHP Implementation:**

php

<?php
// Check for suspicious path patterns
$path = $_SERVER['REQUEST_URI'];
if (preg_match('/\.(css|js|png)(\?|$)/', $path) && 
    !preg_match('/^\/static\//', $path)) {
    header("Cache-Control: private, no-cache, no-store");
    http_response_code(404);
    exit;
}

// Dynamic content always gets private cache headers
header("Cache-Control: private, no-cache, no-store");
header("Vary: Cookie");
?>

**Secure Node.js Implementation:**

javascript

app.use((req, res, next) => {
  // Don't cache user routes, even with extensions
  if (req.path.startsWith('/account/') || 
      req.path.startsWith('/dashboard/')) {
    res.setHeader('Cache-Control', 'private, no-cache, no-store');
    res.setHeader('Vary', 'Cookie');
  }
  next();
});

---

#### **Defense in Depth Strategy**

**Layer 1: Infrastructure**

- Configure CDN/WAF to exclude dynamic paths from caching
    
- Implement strict cache key policies
    
- Regular cache configuration audits
    

**Layer 2: Application**

- Consistent cache control headers
    
- Path normalization and validation
    
- Session-aware caching logic
    

**Layer 3: Monitoring**

- Detect unusual cache hit patterns
    
- Monitor for data exposure incidents
    
- Regular security testing
    

---

#### **Key Takeaways**

- **Root Cause:** Mismatch between application routing and cache configuration
    
- **Exploitation:** Trick cache into storing private content as public
    
- **Impact:** Mass data leakage across user accounts
    
- **Prevention:** Proper cache controls, user-aware caching, security headers
    
- **Testing:** Always test dynamic endpoints with static extensions
    

Web Cache Deception remains a significant threat because it exploits the fundamental way web caching works. Proper cache configuration and consistent security headers are essential for preventing this attack vector.