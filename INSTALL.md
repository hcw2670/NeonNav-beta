# How to install NeonNav (the easy guide)

This takes about 10 minutes, once. Do it parked, at home, on Wi-Fi.

**[← Back to the NeonNav beta page](README.md)**

## First, the short version

You'll put **3 apps** on your phone. Only one of them is NeonNav:

| App | What it's for | Do you need it later? |
|---|---|---|
| **NeonNav** | The navigation app | Yes, it's the one you drive with |
| **UnknownAuto** | Installs NeonNav so Android Auto shows it | Only to install updates |
| **Shizuku** | Gives UnknownAuto permission to do that | Only to install updates |

**Why?** Android Auto only shows apps that came from the Play Store. NeonNav is a beta that isn't there, so UnknownAuto installs it and marks it as a Play Store app. Shizuku is the helper that lets UnknownAuto do that, without a computer or rooting.

**Worried about Developer options?** You only need them on **while you install**. When you're done, turn them off (step 6) and NeonNav keeps working in your car. Banking apps that complain about Developer options will be happy again.

## Before you start

- [ ] Android 11 or newer
- [ ] Connected to **Wi-Fi** (Shizuku needs it to start)
- [ ] About 10 minutes, parked

---

## Step 1: Download NeonNav (1 minute)

1. On your phone, tap **[Download NeonNav](https://github.com/hcw2670/NeonNav-beta/raw/main/NeonNav-beta.apk)**.
2. **Don't open the file.** If you install it by tapping it, Android Auto will hide NeonNav. Just let it sit in Downloads.

✅ **Done when:** your phone says the download finished.

## Step 2: Get UnknownAuto (2 minutes)

1. Open **[UnknownAuto's download page](https://github.com/GitMag/UnknownAuto/releases/latest)**.
2. Scroll to **Assets** and tap the file that ends in **.apk**. Skip the "Source code" files.
3. Open the downloaded file and tap **Install**.
   - Phone asks to allow installs from your browser? Allow it.
   - Play Protect warns you? Tap **More details → Install anyway**.
   - **Samsung** says it's blocked by **Auto Blocker**? Go to **Settings → Security and privacy → Auto Blocker**, turn it off, and try again. You can turn it back on at the end.
4. Open UnknownAuto. When it asks to install unknown apps, allow it.

✅ **Done when:** UnknownAuto is open on your screen.

## Step 3: Turn on Developer options (1 minute)

1. Open **Settings → About phone**. (**Samsung:** About phone → **Software information**. **Xiaomi:** About phone → **OS version**.)
2. Tap **Build number** 7 times. Enter your PIN if asked.

✅ **Done when:** you see "You are now a developer!"

> **Xiaomi, Redmi or POCO only:** also go to **Settings → Additional settings → Developer options** and turn on **USB debugging (Security settings)**. Without it, Shizuku shows "adb permission is limited" later.

## Step 4: Start Shizuku (4 minutes)

This is the fiddly part. Take it slowly and it works.

1. In UnknownAuto, tap **Install Shizuku** (or get **Shizuku** from the Play Store). Open it.
2. Under **Start via Wireless debugging**, tap **Pairing**. Allow notifications when asked. A Shizuku notification appears.
3. Go to **Settings → Developer options → Wireless debugging**. Turn it **on**.
4. Tap the words **Wireless debugging** to open it, then tap **Pair device with pairing code**. A 6-digit code shows up. **Leave this screen open.**
5. Pull down your notifications. On Shizuku's notification, tap **Enter pairing code** and type the 6 digits.
6. Go back to the Shizuku app and tap **Start**.

✅ **Done when:** Shizuku says **"Shizuku is running"**.

## Step 5: Install NeonNav with UnknownAuto (1 minute)

1. Open UnknownAuto and tap **Load APK or XAPK…**
2. Pick the NeonNav file from Downloads.
3. Tap **Install NeonNav for Android Auto** and confirm.
   - Careful: **Install UnknownAuto for Android Auto** installs UnknownAuto itself, not NeonNav.
   - Play Protect asks? Tap **More details → Install without scanning**.
4. Open NeonNav and allow location and notifications. A **Setup check** pops up.

✅ **Done when:** the Setup check shows a ✔ next to **Android Auto**.

## Step 6: Turn Developer options off (1 minute, optional)

NeonNav doesn't need Developer options, Shizuku or UnknownAuto to run. If a banking or payment app complains, or you'd just rather have them off:

1. Go to **Settings → Developer options** (Samsung, Xiaomi and most phones: it's in the main Settings list or under System).
2. Turn the switch at the top **off**.
3. Samsung: turn **Auto Blocker** back on if you turned it off.

NeonNav still shows up in Android Auto. Keep UnknownAuto and Shizuku installed for updates.

## Step 7: Drive

Plug in or connect to Android Auto and open NeonNav from the app list. Don't see it? In Android Auto's settings, tap **Customize launcher** and turn NeonNav on.

---

## When an update comes out

NeonNav tells you when there's a new version.

1. If you turned Developer options off: turn them back on (**Settings → Developer options**), then turn on **Wireless debugging**.
2. Open Shizuku and tap **Start**. No new pairing code needed.
3. In NeonNav, tap **Download update**. UnknownAuto opens with it loaded: tap **Install NeonNav for Android Auto**.
4. Turn Developer options off again if you like.

Your settings and saved places stay.

## If something goes wrong

| What you see | What to do |
|---|---|
| **NeonNav isn't in Android Auto** | It was installed by tapping the file. Install the same file again through UnknownAuto (step 5). Then check Android Auto → **Customize launcher**. |
| **UnknownAuto: "Connecting to Shizuku" forever, or "Shizuku isn't running"** | Shizuku stops when the phone restarts or Wireless debugging turns off. Turn Wireless debugging on and tap **Start** in Shizuku. |
| **Shizuku: pairing stuck on "Searching"** | Keep the 6-digit code screen open while you type the code, and stay on Wi-Fi. Some phones need Shizuku's battery setting on **No restrictions**. |
| **Shizuku: "adb permission is limited"** (Xiaomi, Redmi, POCO) | Turn on **USB debugging (Security settings)** in Developer options, turn Wireless debugging off and on, and tap **Start** again. |
| **Wireless debugging won't turn on** | Connect to Wi-Fi first. Samsung: turn off **Auto Blocker** while you set up. |
| **Shizuku closes by itself when you start it** (seen on the Android 18 beta) | Uninstall it and get **Shizuku** from the Play Store instead. UnknownAuto works with either one. |
| **Shizuku says "Start failed" or shows an error** | Turn Wireless debugging off and on, then tap **Start** again. Still stuck? Do the pairing again (step 4, from point 2). |
| **"App not installed"** | Uninstall the old NeonNav first (this resets its settings), then install through UnknownAuto again. |
| **Download opens a page instead of a file** | Press and hold the link, choose **Download link**, or open it in Chrome. |
| **A banking app won't open** | Turn Developer options off (step 6). NeonNav keeps working. |

**Still stuck?** In NeonNav, go to **Settings → Help & feedback → Report a bug**, or email **neonnavsupport@gmail.com** with a screenshot of the error. We'll walk you through it.
