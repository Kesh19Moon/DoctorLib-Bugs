# DoctorLib-Bugs
Story of a bug found in Doctorlib
🩺 Three Doctolib Bugs, One Night, Small Bounty

It all started in a middle of a day in starbucks near bibliothèque françois mitterrand. Me. Hoodie on. Laptop humming. Brain buzzing with a question:

"What if patient login and account registration aren’t as airtight as they claim?"

Turns out… they weren’t.

💡 Bug #1 – The Patient Login Bypass

Imagine you’re trying to get into your own patient account, but the front door has a secret “magic key” nobody told you about.

Here’s what happened:

Doctolib has a login flow with a parameter called account_exists. Normally, it checks if the account exists. But if I flipped that parameter from false to true, the server just shrugged and let me in. No password, no OTP, just a straight path into someone’s account.

Exploitation:

Intercepted the login request using Burp Suite.

Found account_exists in the request.

Switched it from false → true.

Forwarded the request. Server said: “Sure, come on in.”

Impact:

Full access to sensitive patient data.

Ability to read and potentially modify account information.

GDPR/HIPAA compliance risk.

Fix:

Validate account_exists server-side.

Add proper authentication checks (2FA, CAPTCHA).

💡 Bug #2 – Duplicate Account Registration

Next, I poked around account creation.

Doctolib lets you register with a phone number. But I found a way to trick the system into letting me register multiple accounts with the same number.

How:

Go to account registration.

Enter a phone number already registered.

Intercept request with Burp Suite.

Change account_exists: true → false.

Server happily creates a new account with the same number.

Impact:

Multiple accounts tied to the same number → phishing risks.

Potential account takeover.

Confusion and security gaps for legitimate users.

Fix:

Enforce strict server-side duplicate checks.

Require stronger verification (OTP/email).

Rate-limit registrations.

🏆 The Outcome

These weren’t nation-state-level hacks. They were… low-key, but real.

Doctolib patched them quietly, and yes—they sent me a small bounty for the trouble. Not enough to retire on, but enough for a nice coffee and a smug grin.

🧠 Takeaways

Parameters are not always trustworthy.

Server-side validation is your first line of defense.

Even big platforms can have tiny cracks that matter.

Bug bounty isn’t always glory—it’s making the system safer, one sneaky trick at a time.

⚠️ PS: I also discovered a third bug, and it’s a huge one. To see when I post it and get all the details, follow me on LinkedIn - https://www.linkedin.com/in/keshor-murugesan-15b95b17a/ . The full write-up will also be available here on GitHub.

👀 Bonus Content: Job/Intern Hunt

Also… real talk: I don’t want to be in a digital cave forever, hacking away alone in the hoodie life. 😅

If your company is legit and needs someone who can:

Hunt bugs like a caffeinated ninja

Make your security systems slightly less embarrassing with petty bugs

Occasionally write fun stories about exploits

…then I’m open to SOC, penetration testing, or any junior-level positions or internships where I can learn more than I do alone.

DM me on LinkedIn or email me from a real company address. Please—no fake recruiters, no scams. Let’s make cybersecurity a little safer… and a little less lonely.

💻 Written by Keshor Murugesan keshorpuresoul@gmail.com Cybersecurity enthusiast, bug hunter, patient data guardian, and aspiring team player.
