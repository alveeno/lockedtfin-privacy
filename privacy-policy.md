# Privacy Policy — LTFI

**Last updated: 10 August 2026**

LTFI is a small app made by one person. It is currently distributed
through TestFlight to a handful of testers.

This policy explains what the app records about you, where it is kept, who else
can see it, and how to get a copy or delete it. It is written to be read, not to
be survived.

Questions about anything here: **emily.pfeiffer9685@carpecool.fr**

---

## The short version

- Everything you log is **private by default**. Nobody else can see any of it.
- It becomes visible to other users **only if you choose to list yourself on the
  Market**, and even then you control two of the fields — but not all of them.
  The section "If you list yourself" spells out exactly which.
- There is **no analytics, no crash reporting and no advertising** in this app.
  No third-party company receives anything about what you log.
- You can **export everything** or **delete your account** from the You tab, in
  one tap each. Deletion is permanent.

---

## Who is responsible for your data

LTFI is an independent project, not a company. The developer is the data
controller and can be reached at **emily.pfeiffer9685@carpecool.fr**.

---

## What the app records

### Your account

- The **username** you choose.
- The **ticker symbol** you choose. This is effectively permanent — the app
  tells you so when you pick it.
- Your **email address**, and which way you signed in — Apple, Google, or an
  emailed link. Apple and Google tell the app your address when you approve the
  sign-in; they are not told anything about you in return, and they never learn
  what you log.
  **If you use Apple's "Hide My Email", the app only ever sees the forwarding
  address Apple invents for it, and never your real one.**
- Your **password**, if you have one — stored only as a bcrypt hash, never in a
  readable form. Most accounts have no password at all. Where there is one there
  is **no password reset and no account recovery**: if you lose it, that way in
  is gone.
- The date you signed up.
- A record of **sign-in attempts** against your username, successful and failed,
  used to slow down password guessing. This records the username tried and
  whether it worked — not your IP address or location.

Your email address is used for **one thing**: identifying your account when you
sign in. There is no mailing list, no product email, and nothing is ever sent to
it except the sign-in link you asked for.

### What you log

This is the heart of the app, and it is the most sensitive thing in it:

- Which **urges** you selected.
- What you were **avoiding** — including anything you typed yourself. Note that
  free text you type here is saved as a reusable entry on your account, so it is
  kept until you delete your account, not only on the one log.
- Any **custom urge names** you create.
- Which **feelings** you selected, and the **intensity** you set.
- The **note** you wrote, if you wrote one.
- The **deadline** you set.
- Your **verdict** — resisted or gave in — how you felt afterwards, and the
  **reflection** you wrote, if you wrote one.
- Whether you answered a blank day as clean or not logged.

### Your price and your trading

- Your daily price history, and the individual events that moved it (a log, a
  resist, a gave-in, a clean day, an inactive day).
- Any **shares you buy, sell, short or cover** in other users, including the
  price and time.
- Your **cash balance**.

Because trading has two sides, a trade you make also appears permanently in the
records of the person whose stock you traded, and vice versa.

### Moderation

- Anyone you have **blocked**, and anyone who has blocked you.
- Any **report** you file, including the reason and — only when you pick
  "Something else" — the detail you type. Reports filed about you are also kept.

### Your device

- If you turn notifications on, a **push token** identifying your device, and
  whether it is an iPhone or Android phone.

---

## What the app does *not* record

- No location, no contacts, no photos, no microphone, no health data.
- No advertising identifier, and no advertising of any kind.
- No IP address logging by the app.
- **No analytics and no crash reporting.** There is no Sentry, no Firebase, no
  Amplitude, no Mixpanel, no PostHog. This was a deliberate decision: the app's
  subject matter is confessions, and no third party is going to receive them.
  Signing in with Google does not change this — it uses Google's sign-in library
  directly and no Firebase project is involved.

---

## Where it is kept

On **Supabase**, a hosted database provider, in their Singapore region
(`ap-southeast-1`). Supabase stores and processes the data on the developer's
behalf and does not use it for their own purposes.

---

## Who else can see what you log

**By default, nobody.** A new account is private. Other users cannot see your
logs, your notes, your price, your balance or your trades.

### If you list yourself

Listing yourself on the Market ("going public") is a deliberate, one-way choice
you make on the IPO screen. Once listed, any signed-in user of the app can see:

**Always, and you cannot switch these off:**

- Your username and ticker.
- Your price, and your full daily price history.
- How many logs you resisted and how many you gave in to, in total.
- How many people hold your stock.
- On any day you logged: **which urges you had**, and **whether you resisted or
  gave in**.
- What you were avoiding, how you felt, how strong it was, and what time it was.

**Only if you switch them on** (both are off by default):

- The **note** you wrote while logging.
- The **reflection** you wrote while judging.

Those last two are the only parts of a log that stay yours by choice. If it
matters to you that something you write is never read by another person, do not
turn those on — or do not write it in those fields.

Listing yourself also means other users can buy or short your stock, and the
Market list shows your username, price and recent price line to everyone.

---

## What leaves the database, and where it goes

Two things, both in one direction.

**Sign-in.** When you sign in with Apple or Google, that conversation happens
between your phone and them — the app is handed the result. When you ask for an
emailed link, your address goes to the service that sends the mail so that it
can be delivered. None of them is told anything about what you log, and none of
them can read anything in the app.

If you turn notifications on, the app sends push notifications through
**Expo's push service** and then Apple's or Google's, which is the only way a
notification can reach a phone. A notification about somebody trading your stock
carries: your device's push token, the other person's username, a number of
shares and a dollar amount. A notification to the moderator about a report
carries a reference code and a reason, and never a username.

**No notification ever contains anything you logged** — no urge, no note, no
feeling, no reflection. Deadline reminders do name the urge, but those are
created and shown by your own phone and never leave it.

If you use **Export**, the file is handed to iOS's share sheet and where it goes
after that is entirely your choice.

---

## Getting a copy

**You → Export my data** produces a single JSON file containing your profile,
balance, every log with its notes, verdicts and reflections, your clean days,
your custom urges and avoiding entries, your price events and daily prices, your
trades, your holdings, the reports you filed and the accounts you blocked, and
which devices are registered.

For security reasons the export deliberately leaves out your password hash, your
session tokens and your push tokens.

It does not currently include your **email address** or which way you sign in.
Those are the two things it is missing; ask at the address above and they will be
sent to you. It also does not include reports other
people have filed **about** you, since those are not yours to read.

---

## Deleting your account

**You → Delete account.** Three steps, and it is permanent — there is no undo
and no recovery.

**What is deleted:** every log, note, feeling, verdict and reflection; your
custom urges and avoiding entries; your price history and price events; your
clean-day answers; your wallet; your own trade records; your registered devices
and push tokens; your sign-in attempt history; and all your sign-in sessions on
every device.

Before any of that happens, any positions between you and other users are
**closed at that day's price**, so nobody is left holding a stock that no longer
exists.

**What deliberately survives, and why:**

- **A minimal record of the account itself.** Your username is replaced with an
  anonymous one, your email address is erased, the record of how you signed in
  is deleted outright, any password is replaced with an unusable random value,
  and
  the profile is marked deleted. Your username is released and someone else may
  register it later.
- **Your ticker symbol is kept forever**, so it is never reissued to somebody
  else and so other people's old trade records still make sense.
- **Reports filed about you, and reports you filed**, are kept. Deleting an
  account must not be a way to erase a moderation history.
- **Blocks in both directions** are kept.
- **Trades other people made in your stock** remain in their records, because
  they are that person's financial history and not only yours.
- Pending notification records that mention your old username may persist for up
  to **7 days** before they are automatically purged.

---

## How long things are kept

While your account exists, the app keeps what you log indefinitely — that is the
point of it, since the price is built from your whole history. When you delete
your account, the above happens immediately. Internal notification delivery
records are purged after 7 days. A device's push token is removed automatically
if the notification service reports the device is no longer reachable.

---

## Security

- Passwords, where an account has one, are hashed with **bcrypt** (cost 12) and
  never stored in a readable form.
- Signing in with Apple or Google never gives the app your password for those
  accounts. They hand the app a signed, single-use pass proving who you are, and
  the app trades that for its own session token immediately and discards it.
- Sign-in produces a session token that is shown to your device once and stored
  in the **iOS keychain**. Only a SHA-256 hash of it is kept on the server.
- The database enforces per-user access rules, so one account cannot read
  another's private rows.
- No system is perfectly secure, and this one is a personal project rather than
  an audited commercial service. That is worth knowing before you write
  something in it you could not stand to have exposed.

---

## Age

This app is not intended for children. It deals with adult subject matter and
you should be 18 or older to use it.

---

## Your rights

You can export everything and delete everything from inside the app, at any
time, without asking anyone. If you want a correction, a question answered, or
anything else regarding your data, email
**emily.pfeiffer9685@carpecool.fr** and you will get a reply.

---

## Changes to this policy

If this policy changes, the date at the top changes with it. Material changes
will be mentioned in the app.

---

## Contact

**emily.pfeiffer9685@carpecool.fr**
