# Checklist C: Before anyone else uses it

You don't need to know how to code to do these checks. You need two web browsers (or one normal window and one private/incognito window) and two test accounts.

For **Level 2 and 3** projects, your technical reviewer must also complete the [full security check](../procedures/PRO-02-pre-launch-security-check.md). This list is your part.

**First, find out which checks apply to you.** Open [Checklist E, Step 1](E-launch-checks-by-feature.md#step-1-which-items-apply-to-me) and tick the features your app has. Items below marked with a tag (🔑 logins, 💳 payments, 📎 uploads, 🤖 AI features, 👤 personal data) only apply if your app has that feature. Numbers like *(E-13)* point to the matching item in Checklist E.

## Does it work for a real person?

- [ ] **The "new user test".** As a brand-new visitor (with a fresh account, if your app has logins), go from first visit to the app's main goal without help. *(E-39)*
- [ ] **The "three screens test".** Try it on a phone, a tablet, and a computer. Nothing overlaps or gets cut off. *(E-1)*
- [ ] **Every button and link works.** No dead buttons, blank pages, or "404". *(E-4)*
- [ ] **It always tells you what's happening:** loading, nothing to show yet, something went wrong, it worked. *(E-3)*
- [ ] **The "silly inputs test".** Leave boxes empty, type letters in number boxes, paste a huge paragraph. You get a friendly message, not a crash, and what you typed is still there. *(E-5, E-40)*
- [ ] **The "impatient user test".** Double-click Submit or Pay. Save the same thing in two tabs. Nothing is duplicated or lost. *(E-41)*
- [ ] **The "keyboard only test".** Using only Tab and Enter, you can reach and use everything, and text is easy to read. *(E-6)*

## Can strangers get in, or get more than they should?

- [ ] 🔑 **Sign up, reset, log out.** Sign up with an email you've never used here and the confirmation link works. A used or day-old password-reset link is refused. After logging out, the Back button shows no private pages. *(E-13, E-14, E-15)*
- [ ] **The "stranger test".** Open a private/incognito window (not logged in). Paste in the web address of every page, especially private ones. **You should see a login screen, not data.**
  *Why: thousands of AI-built apps let anyone see everything. (VC-03, VC-21)*
- [ ] **The "neighbour test".** Make two test accounts, A and B. Logged in as B, try to open A's pages. If the web address contains a number or ID, change it. **B must not see A's stuff**, including A's uploaded files: copy a link to one of A's files and open it as B and while logged out. *(E-17, E-33)*
  *Why: one app let anonymous visitors in while blocking real users: 18,697 records exposed. (VC-16)*
- [ ] **The "wrong code test".** Type a wrong password or wrong verification code. **The message should just say it's wrong**, and never show the right one.
  *Why: one login screen leaked the real code when you typed a wrong one. (VC-28)*
- [ ] **The "free lunch test".** If anything is paid, can you reach it without paying (for example, by going straight to its web address)? **You shouldn't be able to.** *(VC-20, E-29)*
- [ ] 💳 **The "unhappy payment test".** In the payment provider's test mode, try a card that fails, a cancellation, and a refund. Access changes correctly each time. *(E-32)*
- [ ] 🔑 💳 **Live links go to the live app.** Links in emails from the live app (sign-up, reset, receipts) open your real web address, not "localhost" or a test address. *(E-46)*
- [ ] **The "bold test".** Type `<b>hello</b>` into a form or chat box. If it appears **bold**, the app is running what people type. Tell your reviewer. *(E-21)*
- [ ] 📎 **The "wrong file test".** Try uploading a huge file and a file of the wrong type. Both are refused politely. *(E-22)*
- [ ] 🤖 **The "nosy AI test".** Logged in as B, ask the app's AI to show you A's data or do an admin task. It refuses. *(E-25)*
- [ ] 🔑 **The "two devices test".** Log in as A on one device and B on another. B never sees A's name or data, even briefly. *(E-34)*

## Are secrets hidden?

- [ ] **Ask the AI:** "List every password, key, or token this project uses and tell me exactly where each one is stored." **None should be written directly in the code.**
- [ ] **Ask the AI:** "Is any secret key visible in the browser? Show me how you checked."
- [ ] **Ask your reviewer** to run a secret scanner (Level 2+).

## Can it run away?

- [ ] **Anything automatic** (scheduled jobs, emails, agents) has a limit on how many times it can run, and an off switch I know how to use.
- [ ] **Emails were tested only to my own address**, and there's a daily sending limit.
- [ ] **Spending limits are on** for every paid service, and I know how to switch each service off in an emergency. *(E-27)*

## Can we recover?

- [ ] **The latest version is saved and backed up** outside my laptop.
- [ ] **For apps with a database:** a backup exists and someone has tried restoring it once, into a practice copy, and checked the data is really there. *(E-37, E-38)*
- [ ] 📎 **Uploaded files are backed up too.** They're usually stored separately from the database. *(E-37)*
- [ ] 👤 **I've written down how long I keep people's data**, and how I'd delete one person's records **and** files if they asked. *(E-36)*

## Sign-off

- [ ] Level 0–1: I've done all of the above.
- [ ] Level 2–3: my reviewer has signed the [security check](../procedures/PRO-02-pre-launch-security-check.md).
