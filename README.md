# open-redirect-attacks
Day 37 – Open Redirect Vulnerabilities in Phishing Attacks
Overview

On Day 37, I explored Open Redirect vulnerabilities and how attackers abuse them to launch phishing attacks using trusted domains. Open redirects allow an application to redirect users to an unvalidated external URL, which can be manipulated by attackers to trick users into visiting malicious websites.

What is an Open Redirect?

An Open Redirect occurs when a web application accepts a user-controlled input for redirection without proper validation.

Example vulnerable pattern:

https://example.com/redirect?url=https://malicious.com


Instead of validating the destination, the app blindly redirects the user, enabling phishing and malware delivery.

How Attackers Abuse It

Attackers use open redirects to:

Hide malicious links behind trusted domains

Perform phishing campaigns

Bypass security filters

Steal credentials

Deliver malware

Because the link starts with a legitimate site, users are more likely to trust it.

Example Attack Scenario

Attacker finds a vulnerable redirect endpoint.

Crafts a malicious URL:

https://trusted.com/login?next=https://evil.com/phish


Victim clicks the trusted-looking link.

User is silently redirected to a phishing page.

Credentials get stolen.

Prevention Techniques

To prevent open redirects:

Allow only whitelisted domains

Use relative paths instead of full URLs

Validate and sanitize redirect parameters

Display confirmation pages before redirecting

Avoid user-controlled redirect parameters

Testing for Open Redirect

You can test by injecting payloads like:

https://target.com/redirect?url=https://google.com
https://target.com/redirect?next=//evil.com
https://target.com/redirect?redirect=https://attacker.com


If the site redirects externally without validation, it's vulnerable.

Learning Outcome

Understood open redirect vulnerability

Learned phishing exploitation techniques

Practiced testing redirect parameters

Studied real-world attack scenarios

Improved secure coding awareness 
