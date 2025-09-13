# What is path traversal

Path traversal is also known as directory traversal. These vulnerabilities enable an attacker to read arbitrary files on the server that is running an application. This might include:

- Application code and data.
- Credentials for back-end systems.
- Sensitive operating system files.

In some cases, an attacker might be able to write to arbitrary files on the server, allowing them to modify application data or behaviour, and ultimately take full control of the server.

# Reading arbitrary files via path traversal

Imagine a shopping application that displays images of items for sale. This might load an image using the following HTML:

**``<img src="/loadImage?filename=218.png">``**

The `loadImage` URL takes a `filename` parameter and returns the contents of the specified file. The image files are stored on disk in the location `/var/www/images/`. To return an image, the application appends the requested filename to this base directory and uses a filesystem API to read the contents of the file. In other words, the application reads from the following file path:
**`/var/www/images/218.png`**
his application implements no defenses against path traversal attacks. As a result, an attacker can request the following URL to retrieve the `/etc/passwd` file from the server's filesystem:

`https://insecure-website.com/loadImage?filename=../../../etc/passwd`

This causes the application to read from the following file path:

`/var/www/images/../../../etc/passwd`

The sequence `../` is valid within a file path, and means to step up one level in the directory structure. The three consecutive `../` sequences step up from `/var/www/images/` to the filesystem root, and so the file that is actually read is:

`/etc/passwd`

On Unix-based operating systems, this is a standard file containing details of the users that are registered on the server, but an attacker could retrieve other arbitrary files using the same technique.

On Windows, both `../` and `..\` are valid directory traversal sequences. The following is an example of an equivalent attack against a Windows-based server:

`https://insecure-website.com/loadImage?filename=..\..\..\windows\win.ini`

# Common Obstacles to exploiting path traversal vulnerabilities 

1. Many applications that place user input into file paths implement defenses against path traversal attacks. These can often be bypassed.

If an application strips or blocks directory traversal sequences from the user-supplied filename, it might be possible to bypass the defense using a variety of techniques.

You might be able to use an absolute path from the filesystem root, such as `filename=/etc/passwd`, to directly reference a file without using any traversal sequences.
#### The Bypass Attack

The hacker sees that the application is filtering out `../`. So, they try something different. Instead of using a relative path with `../`, they give the librarian an **absolute path**.

They ask for: **`filename=/etc/passwd`**

The librarian (the application) checks the request:

- "Hmm, the user input is `/etc/passwd`."
    
- "I've been told to look for and remove any `../` sequences. I don't see any `../` here! This request looks fine."
    
- The application, designed to place user input into a file path, might simply take this input and use it directly.
    
- It goes to the very top of the filesystem (the root `/`) and then into `etc/` and fetches the `passwd` file.
    

The hacker has successfully bypassed the defense! The filter was only looking for the specific _relative_ traversal sequence (`../`) but wasn't prepared for someone to just ask for the full, absolute path directly.

### 2.You might be able to use nested traversal sequences, such as ....// or ....\/. These revert to simple traversal sequences when the inner sequence is stripped.
### Understanding the Bypass Technique

Many applications check for and remove or block common directory traversal sequences like `../` to prevent attacks. However, if the application removes `../` in a naive way, you can use nested sequences like `....//` to trick it. Here's why it works:

- The string `....//` contains a hidden `../` sequence between the last two dots and the first slash (i.e., the third dot, fourth dot, and first slash form `../`).
    
- When the application strips out `../`, it removes this hidden sequence, leaving behind the first two dots and the second slash, which form a new `../` sequence.
    

So, after stripping, `....//` becomes `../`. This allows you to effectively bypass the filter.

### 3. In some contexts, such as in a URL path or the `filename` parameter of a `multipart/form-data` request, web servers may strip any directory traversal sequences before passing your input to the application. You can sometimes bypass this kind of sanitization by URL encoding, or even double URL encoding, the `../` characters. This results in `%2e%2e%2f` and `%252e%252e%252f` respectively. Various non-standard encodings, such as `..%c0%af` or `..%ef%bc%8f`, may also work.

In easy terms 

### The Core Idea: Evading the Filter with Disguises

Imagine the application's defense is a **bouncer** at a club. This bouncer has one instruction: "Do not let anyone in who says the secret password `../`." This password is the "directory traversal sequence" he's been trained to spot and remove.

You know the secret password, but you also know that if you say it plainly, the bouncer will throw you out. So, you need to **disguise** the password.

**URL Encoding** is that disguise. It's a way of representing characters using a percent sign (`%`) followed by a special code.

- The character `.` becomes `%2e`
    
- The character `/` becomes `%2f`
    
- So, the sequence `../` becomes `%2e%2e%2f`
    

---

### How This Bypass Works: A Step-by-Step Story

Let's follow the journey of your malicious filename through the system.

1. **You Send the Request:**  
    You change your request to use the encoded version:  
    `GET /image?filename=%2e%2e%2f%2e%2e%2f%2e%2e%2fetc%2fpasswd`
    
2. **The Bouncer (First Filter) Checks It:**  
    The bouncer's job is to look for the literal string `../`. He scans the input: `%2e%2e%2f%2e%2e%2f%2e%2e%2fetc%2fpasswd`  
    He doesn't see `../` anywhere! It just looks like a bunch of weird codes. He thinks it's safe and lets it pass through to the application.
    
3. **The Application (The Librarian) Processes It:**  
    The web application receives the input. Part of its normal job is to **URL decode** inputs. This is a standard process that converts codes like `%2e` back into their original characters.  
    So, it automatically converts:  
    `%2e%2e%2f%2e%2e%2f%2e%2e%2fetc%2fpasswd` **into** `../../../etc/passwd`
    
4. **The Attack Succeeds:**  
    The application, now holding the fully decoded string `../../../etc/passwd`, uses it to load a file. It goes up three directories and fetches the sensitive `/etc/passwd` file, sending its contents back to you.  
    You have successfully tricked the system!
    

---

### What is "Double URL Encoding"?

Sometimes, the bouncer is smarter. He might also be checking for the _encoded_ version of the attack (`%2e%2e%2f`). To beat him, you use a double disguise.

- You take the code for one percent sign: `%` is `%25`
    
- You encode each character in your payload a second time:
    
    - `%` (from your first encoding) becomes `%25`
        
    - `2` becomes `%32`
        
    - `e` becomes `%65`
        
    - etc.
        

So, the first `%2e` from the single encoding becomes `%252e` in double encoding.  
The full sequence `../` becomes `%252e%252e%252f`.

**The Journey of a Double-Encoded Request:**

1. **You Send:** `filename=%252e%252e%252f%252e%252e%252f%252e%252e%252fetc%252fpasswd`
    
2. **The Bouncer Checks:** He looks for `../` and doesn't see it. He _might_ also look for `%2e%2e%2f` and doesn't see that either (because it's now `%252e`). He lets it pass.
    
3. **The Application Decodes It... Once:** The server does its standard URL decoding and converts `%25` back into a `%` sign. The string now becomes: `%2e%2e%2f%2e%2e%2f%2e%2e%2fetc%2fpasswd`
    
4. **The Application Decodes It... Again:** In many systems, the input might be processed by another component that also performs URL decoding. This second decoding step converts `%2e%2e%2f` into `../../../etc/passwd`.
    
5. **The Attack Succeeds.**


### 4. An application may require the user-supplied filename to start with the expected base folder, such as `/var/www/images`. In this case, it might be possible to include the required base folder followed by suitable traversal sequences. For example: `filename=/var/www/images/../../../etc/passwd`.

### 5. An application may require the user-supplied filename to end with an expected file extension, such as `.png`. In this case, it might be possible to use a null byte to effectively terminate the file path before the required extension. For example: `filename=../../../etc/passwd%00.png`.


## How to prevent a path traversal attack

The most effective way to prevent path traversal vulnerabilities is to avoid passing user-supplied input to filesystem APIs altogether. Many application functions that do this can be rewritten to deliver the same behavior in a safer way.

If you can't avoid passing user-supplied input to filesystem APIs, we recommend using two layers of defense to prevent attacks:

- Validate the user input before processing it. Ideally, compare the user input with a whitelist of permitted values. If that isn't possible, verify that the input contains only permitted content, such as alphanumeric characters only.
- After validating the supplied input, append the input to the base directory and use a platform filesystem API to canonicalize the path. Verify that the canonicalized path starts with the expected base directory.

Below is an example of some simple Java code to validate the canonical path of a file based on user input:

`File file = new File(BASE_DIRECTORY, userInput); if (file.getCanonicalPath().startsWith(BASE_DIRECTORY)) { // process file }`