# Security Lab: Cookie Poisoning & Manipulation

This project is a practical demonstration of **Cookie Poisoning** (also known as Cookie Manipulation). It highlights how trusting client-side data for authentication or authorization can lead to a complete security bypass.

## 🔍 The Vulnerability
In the `index.html` file, the application checks a cookie named `role` to determine if a user should see the Admin Control Panel. Because the logic is handled entirely on the frontend, a user can modify their own cookie values via the Browser Developer Tools (Application Tab).

### The "Attack" Flow:
1. Load the page as a `Regular User`.
2. Open Browser DevTools -> Application -> Cookies.
3. Manually change the `role` cookie value from `user` to `admin`.
4. Refresh the page to gain unauthorized access to the Admin Panel.



## 🛡️ The Defense (How to Fix It)
As a software engineer, I would prevent this vulnerability by implementing the following best practices:

* **Server-Side Sessions:** Store the user's role in a secure database on the server, linked to a random `Session ID` cookie.
* **HttpOnly Flag:** Set cookies with the `HttpOnly` flag so they cannot be accessed or modified by client-side JavaScript.
* **Cryptographic Signing:** Use a secret key to sign cookies. If the value is changed by a user, the signature becomes invalid, and the server rejects the request.
* **Secure & SameSite Flags:** Ensure cookies are only sent over HTTPS and are restricted to the correct site context.

## 🛠️ Tech Stack
* HTML5
* Vanilla JavaScript
* CSS3

---
*Disclaimer: This project is for educational purposes only. It demonstrates a known vulnerability to help developers build more secure applications.*