# KolScribe (קול סופר)

*Formerly "Live Transcribe" and before that "Hebrew Live Transcribe".*

Free speech-to-text and text recognition (OCR) for Windows and Mac. Speak Hebrew, English and 25+ other languages and watch the text appear live, or open a scanned page, a PDF or a picture and get text you can edit, search and export. Everything runs on your own computer: your audio and pages never leave it.

There are two standalone apps, built from the same code:

* **KolScribe (קול סופר)**: speech-to-text and OCR for Hebrew and English, including Hebrew handwriting. English and Hebrew interface.
* **KolScribe English**: speech-to-text and OCR for English and other languages. English interface (Hebrew can be switched on in Settings). Installs and runs side by side with KolScribe.

## Download

**[🖱 Easy download page](https://ceshlomo.github.io/live-transcribe/)** (which file to choose, in plain words, English by default with a Hebrew switch)

**[⬇ Download the latest version](https://github.com/CESHLOMO/live-transcribe/releases/latest)**

| KolScribe | KolScribe English | What it is |
|---|---|---|
| `KolScribe-Setup.exe` | `KolScribeEnglish-Setup.exe` | **Windows installer (recommended).** Per-user, no administrator needed, updates in place. |
| `KolScribe.exe` | `KolScribeEnglish.exe` | Portable Windows app (~110 MB). Extra models download once, the first time you use them. |
| `KolScribe-Offline.exe` | `KolScribeEnglish-Offline.exe` | The same app with the models inside, for computers without internet (large). |
| `KolScribe-Hebrew-Offline.exe` | — | A smaller offline Windows app (~600 MB) with only the Hebrew models inside. Models for other languages can be downloaded later from inside the app. |
| `KolScribe-mac.dmg` | `KolScribeEnglish-mac.dmg` | **Mac** (macOS 12+, Apple silicon and Intel). Open it and drag the app to Applications. |
| `KolScribe-Offline-mac.dmg` | `KolScribeEnglish-Offline-mac.dmg` | The Mac app with the models inside. |

Also in each release: `*.otzplugin` (optional plugins, see below), `SHA256SUMS.txt` to verify your download, and the files the apps use to update themselves (`latest-*.json`, `catalog.json`, the Mac `.zip` files).

Windows may warn that the app is unsigned (a blue window, "Windows protected your PC"): click **More info → Run anyway**. If there is no **Run anyway** button and Windows says the app was blocked, that is Smart App Control, a different thing: see [If Windows blocks the app](#if-windows-blocks-the-app-smart-app-control).

Mac: the first time, macOS says it cannot check the app (it is free and not registered with Apple). On macOS 15 or later press **Done**, then go to **System Settings → Privacy & Security** and click **Open Anyway**. On macOS 12–14, right-click the app and choose **Open**. For Type anywhere (**Control+Option+D**), allow the app under **Privacy & Security → Accessibility**.

## If Windows blocks the app (Smart App Control)

**Smart App Control** is a Windows 11 protection that only runs programs that are digitally signed or that Microsoft already knows. KolScribe is not signed yet, so when Smart App Control is on, Windows blocks the installer and there is no **Run anyway** button. (The blue "Windows protected your PC" warning with **More info → Run anyway** is SmartScreen, which is different.)

1. **Check where the file came from.** Only use a file from the [download page](https://ceshlomo.github.io/live-transcribe/) or the [releases page](https://github.com/CESHLOMO/live-transcribe/releases/latest). If it came from anywhere else, do not run it.
2. **See whether it is on.** Open **Windows Security → App & browser control → Smart App Control settings**. It shows whether it is **On**, in **Evaluation** mode, or **Off**.
3. **On an up-to-date Windows 11** (the March 2026 update or later), Microsoft lets you turn Smart App Control off and on again without reinstalling Windows. Run **Windows Update** first. Then choose **Off** on that same screen, install KolScribe, and turn it back on if you want.
4. **Good to know:** when you turn Smart App Control back on, it may block KolScribe from opening and from updating, because the app is not signed yet. If that happens, you can turn it off again, or leave it on and wait for a signed version.
5. **On an older Windows 11**, where that screen does not let you turn it back on, turning it off is one-way: it can only be turned on again by resetting or reinstalling Windows. That is your choice: update Windows first and look again, or leave it on and skip installing for now.
6. **A work or school computer:** the block there usually comes from the organization's policy (App Control for Business). Ask your IT department.

Only turn off Smart App Control, and only if you decide to. Do not turn off Microsoft Defender or other protections. Microsoft's own page: [Smart App Control FAQ](https://support.microsoft.com/windows/smart-app-control-faq-285ea03d-fa88-4d56-882e-6698afdb7003).

### אם Windows חוסם את האפליקציה (Smart App Control)

**Smart App Control** היא הגנה של Windows 11 שמריצה רק תוכנות חתומות דיגיטלית או תוכנות ש-Microsoft כבר מכירה. קול סופר עוד לא חתומה, ולכן כשההגנה פועלת, Windows חוסם את ההתקנה ואין כפתור "הפעל בכל זאת" (Run anyway). (האזהרה הכחולה "Windows הגן על המחשב שלך", עם **מידע נוסף ← הפעל בכל זאת**, היא SmartScreen, משהו אחר.)

1. **בדקו מאיפה הקובץ.** השתמשו רק בקובץ מ[עמוד ההורדה](https://ceshlomo.github.io/live-transcribe/?lang=he) או מ[עמוד הגרסאות](https://github.com/CESHLOMO/live-transcribe/releases/latest). אם הוא הגיע ממקום אחר, אל תפעילו אותו.
2. **ראו אם ההגנה פועלת.** פותחים **אבטחת Windows ← בקרת אפליקציות ודפדפן ← הגדרות Smart App Control** (Windows Security → App & browser control → Smart App Control settings). שם כתוב אם היא פועלת, במצב הערכה או כבויה.
3. **ב-Windows 11 מעודכן** (עדכון מרץ 2026 ומעלה) Microsoft מאפשרת לכבות ולהדליק את Smart App Control בלי להתקין את Windows מחדש. כדאי קודם להריץ **Windows Update**. אחר כך בוחרים **כבוי** באותו מסך, מתקינים את קול סופר, ואם רוצים מדליקים שוב.
4. **חשוב לדעת:** כשמדליקים את Smart App Control שוב, היא עלולה לחסום גם את פתיחת קול סופר וגם את העדכונים שלה, כי האפליקציה עוד לא חתומה. אם זה קורה, אפשר לכבות אותה שוב, או להשאיר אותה פועלת ולחכות לגרסה חתומה.
5. **ב-Windows 11 ישן יותר**, שבו המסך לא מאפשר להדליק אותה שוב, הכיבוי חד-כיווני: אפשר להדליק אותה שוב רק אחרי איפוס או התקנה מחדש של Windows. זו החלטה שלכם: לעדכן קודם את Windows ולבדוק שוב, או להשאיר אותה פועלת ולא להתקין עכשיו.
6. **מחשב של עבודה או ארגון:** שם החסימה באה בדרך כלל ממדיניות של הארגון (App Control for Business). פנו למחלקת המחשבים.

כבו רק את Smart App Control, ורק אם החלטתם. אל תכבו את Microsoft Defender או הגנות אחרות.

## What it does

* **Live transcription** as you speak, or transcribe an audio/video file.
* **Type anywhere:** dictate straight into Word, a browser, WhatsApp, any app, with a keyboard shortcut you choose.
* **Voice commands:** say "period", "new line", "scratch that", "delete last word", "stop dictation" and more, in English and Hebrew. Edit, add or import your own commands in Settings.
* **Hands-free start** (off by default): the app listens for "start dictation" (or "התחל הכתבה") and starts transcribing. Listening audio is never saved or sent.
* **Get more models:** add speech-to-text models from Hugging Face (catalog, search or paste a link), with a check of whether each model runs on your computer.
* **Rabbinic Hebrew boost** (KolScribe): better recognition of classical and rabbinic Hebrew vocabulary in any Hebrew model.
* **OCR (text recognition):** open a printed page, a PDF or a picture and get text you can edit, search and export (Word, text, searchable PDF), all on your own computer. Read a whole folder at a time. Hebrew handwriting is read in KolScribe only; KolScribe English reads English and other languages.
* **Library:** every recording and every scanned document is saved; play, correct, re-transcribe and export (TXT, SRT, VTT, Word).
* **Built-in AI on your computer** (new in 2.1): one click downloads a recommended model for Hebrew (DictaLM 3.0) or English (Qwen3); nothing you write leaves your computer. You can also use LM Studio, Ollama, ChatGPT, Claude, Gemini and others, and choose a model for each task.
* **AI tools:** Quick clean and Full clean (also automatically after every dictation), polish, summary, bullet points and translation, on the whole text or on any part you select. Results sit in a side panel, each labeled with the model that made it.
* **Ask AI** (new in 2.1): ask a question about one transcription or search all of them; the answer links to the exact second in the recording.
* **Word lists:** your own words and names, with built-in lists of specialist English and Hebrew phrases (KolScribe). **Learn from my edits** (new in 2.1): correct a word once in the editor and the app writes it your way from then on.
* **Guided tour** (new in 2.1): a short walk through every feature the first time you open the app (and any time from the **?** button).
* **Automatic updates** for the installer and portable versions (you can turn the check off). The Microsoft Store versions are updated by the Store.
* Models include GigaAM, Qwen3-ASR Hebrew, Whistle, Parakeet and Moonshine.
* English and Hebrew interface, light and dark themes.

## Otzaria plugins (optional)

If you use the [Otzaria](https://github.com/Otzaria) library app, each release also has plugins for it: live transcription, and a custom Word editor with dictation. Install in Otzaria via **Settings → Plugins → Install from file**. If KolScribe is not installed yet, the plugin shows the download links and how to install it.

### כתבן — תוסף לאוצריא

**כתבן** (`ceshlomo.katvan-1.0.0.otzplugin`, ב[גרסה האחרונה](https://github.com/CESHLOMO/live-transcribe/releases/latest)) הוא תוסף אחד לאוצריא עם לשוניות:

* **תמלול:** הכתבה חיה ותמלול קובץ שמע, עם האפליקציה קול סופר שבמחשב.
* **מסמכים:** צפייה בקובצי PDF ובתמונות, חיפוש בתוך המסמך, סימניות, תוכן עניינים, ותיקיות משלכם שמופיעות גם בחיפוש הספרייה של אוצריא.
* **זיהוי טקסט:** חילוץ הטקסט שכבר יש ב-PDF, וזיהוי טקסט עברי (OCR) בסריקות ובתמונות, במחשב ובלי אינטרנט.
* **ייצוא:** קובץ Word, קובץ טקסט ו-PDF עם טקסט לחיפוש.

התקנה: באוצריא, **הגדרות ← תוספים ← התקנה מקובץ**, ובוחרים את הקובץ. כל הלשוניות חוץ מהתמלול עובדות גם בלי קול סופר וגם בלי אינטרנט. משוב והצעות: [Issues](https://github.com/CESHLOMO/live-transcribe/issues).

## Privacy

Your voice and transcripts stay on your computer; the apps have no telemetry, analytics or account. See the full [privacy policy](PRIVACY.md) ([עברית](PRIVACY.he.md)).

## Feedback, bugs and feature requests

* **[Open an issue](https://github.com/CESHLOMO/live-transcribe/issues/new)** for bugs and feature requests.
* Anything private, complaints or questions: **[ceshlomo@gmail.com](mailto:ceshlomo@gmail.com)**

## Need software or AI for your business?

If you like this app, I build custom software and set up AI and automation for businesses. **[ceshlomo@gmail.com](mailto:ceshlomo@gmail.com)** · [github.com/CESHLOMO](https://github.com/CESHLOMO)

## License

KolScribe and KolScribe English are free to download and use. It is not open source: the app's source code is private and all rights are reserved by Shlomo Eisenberg. You may not copy, modify, redistribute or sell the app or its code without written permission.

Third-party parts keep their own licenses (see the notices inside the app and its releases). The **Custom Word editor plugin** is based on otzaria-word-editor and SuperDoc, which are licensed under the GNU AGPL v3; its full source is published here in [`word-editor-plugin/`](word-editor-plugin/) under that license.
