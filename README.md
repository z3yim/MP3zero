<div align="center">

<img src="docs/screenshots/app-icon.png" width="112" alt="MP3zero icon">

# MP3zero

**Zero Tags. Full Quality.**

<p dir="rtl" lang="ar"><b>احذف الوسوم والأغلفة من ملفاتك الصوتية، والصوت يبقى كما هو بتاً بتاً.</b></p>

[![Version](https://img.shields.io/github/v/release/z3yim/MP3zero?style=flat-square&label=version&color=0E7C86)](https://github.com/z3yim/MP3zero/releases/latest)
[![License](https://img.shields.io/badge/license-©_ZLM_Software-555555?style=flat-square)](legal/en/TERMS_OF_USE.md)
[![Windows](https://img.shields.io/badge/Windows-10_%7C_11_x64-0078D4?style=flat-square&logo=windows&logoColor=white)](#requirements)
[![Updates](https://img.shields.io/badge/updates-signed_%2B_SHA--256-2EA44F?style=flat-square)](#security)

[![Download](https://img.shields.io/badge/⬇_Download_for_Windows-2.0.3-0E7C86?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/z3yim/MP3zero/releases/download/v2.0.2/MP3zero-Setup-2.0.2.exe)

[English](#english) · [العربية](#arabic) · [Security](#security)

</div>

![MP3zero main window](docs/screenshots/main-en-dark.png)

---

<a id="english"></a>
## English

### Overview
MP3zero removes covers, tags, lyrics and hidden metadata from MP3, FLAC, WAV and M4A files. It copies the audio bit for bit, never re-encodes it, and checks every cleaned file before it replaces the original. File names and dates stay the same. It works entirely on your PC, is free, and has no account, no ads and no telemetry.

### Features
| Feature | What it does |
|---|---|
| Complete clean-up | Removes embedded covers, artist, album, title, comments, lyrics, chapters and hidden or private tags (ID3v1, ID3v2, APEv2, Lyrics3, Vorbis comments, FLAC pictures, WAV LIST/INFO and bext, M4A metadata). |
| Full quality | The audio is copied bit for bit and never re-encoded. Each result is re-read and its audio fingerprint compared with the original before the original is replaced. |
| Safe by design | Locked, read-only and damaged files are left untouched and reported by name. Technical headers a player needs (for example the MP3 LAME header or FLAC STREAMINFO) are kept. |
| Right-click menu | Select files and folders in Explorer and choose **MP3zero**: one click cleans them all, subfolders included. Links and junctions are never followed. |
| The window | Drag and drop, file and folder pickers, live progress, counts of covers and tags removed, and the audio check result. |
| Built-in engine | Its own engine: no FFmpeg, Python or other program needed. |
| Arabic and English | Full right-to-left Arabic and English interface, light and dark themes. |
| Signed updates | Checks GitHub for updates (you can turn this off), installs only updates signed by ZLM Software, keeps your settings and restarts by itself. |

### Screenshots
| English | العربية |
|---|---|
| ![Main window, dark theme](docs/screenshots/main-en-dark.png)<br>Main window, dark theme | ![الواجهة الرئيسية، المظهر الداكن](docs/screenshots/main-ar-dark.png)<br>الواجهة الرئيسية، المظهر الداكن |
| ![Main window, light theme](docs/screenshots/main-en-light.png)<br>Main window, light theme | ![الواجهة الرئيسية، المظهر الفاتح](docs/screenshots/main-ar-light.png)<br>الواجهة الرئيسية، المظهر الفاتح |
| ![Settings](docs/screenshots/settings-en.png)<br>Settings | ![الإعدادات](docs/screenshots/settings-ar.png)<br>الإعدادات |
| ![Right-click result](docs/screenshots/toast-en.png)<br>Result after a right-click clean | ![نتيجة التنظيف من قائمة كليك يمين](docs/screenshots/toast-ar.png)<br>نتيجة التنظيف من قائمة كليك يمين |
| ![Setup](docs/screenshots/setup-en.png)<br>Setup | ![التثبيت](docs/screenshots/setup-ar.png)<br>التثبيت |
| ![Uninstall](docs/screenshots/uninstall-en.png)<br>Uninstall | ![الإزالة](docs/screenshots/uninstall-ar.png)<br>الإزالة |
| ![Privacy policy inside the app](docs/screenshots/legal-en.png)<br>Privacy policy inside the app | ![سياسة الخصوصية داخل التطبيق](docs/screenshots/legal-ar.png)<br>سياسة الخصوصية داخل التطبيق |

### ⬇️ Install (new users)
1. Download [MP3zero-Setup-2.0.3.exe](https://github.com/z3yim/MP3zero/releases/download/v2.0.3/MP3zero-Setup-2.0.3.exe).
2. Run it and choose **Install**. It installs for your Windows account only, in `%LOCALAPPDATA%\Programs\MP3zero`, and needs no administrator rights.
3. Right-click audio files or folders and choose **MP3zero** (on Windows 11 under **Show more options**), or open MP3zero from the Start menu.

> [!NOTE]
> The installer is not signed with a code-signing certificate, so Windows SmartScreen may show "Windows protected your PC" the first time. Check the SHA-256 below, then choose **More info → Run anyway**.

### 🔄 Update (existing users)
MP3zero checks for updates once a day (Settings → Updates; you can turn it off) or when you choose **Check for updates**. It downloads the new setup from this repository, installs it only if its ZLM signature and SHA-256 match, keeps your settings and restarts by itself. If anything fails, the previous version is restored. You can also run the new setup over the installed version.

<a id="requirements"></a>
### 📋 Requirements
| | |
|---|---|
| System | Windows 10 (version 2004 or later) or Windows 11, 64-bit (x64) |
| Disk space | About 9 MB |
| Rights | A normal user account; no administrator rights |
| Internet | Only to check for and download updates |

### Privacy
MP3zero works on your PC. It has no account, no advertising, no analytics, no telemetry and no crash upload, and it never uploads your audio files or their contents. It connects to the internet only to check for and download its own updates from GitHub, and you can turn the automatic check off. Read the full [privacy policy](legal/en/PRIVACY_POLICY.md), also online at [z3yim.github.io/mp3zero/privacy-policy.html](https://z3yim.github.io/mp3zero/privacy-policy.html).

### Legal disclaimer
MP3zero is free software provided "as is" and "as available", without warranties of any kind, express or implied, including merchantability, fitness for a particular purpose and non-infringement, to the extent the law allows.

Removing metadata changes your files permanently. MP3zero verifies the audio of every file before it replaces the original and leaves a file unchanged when a check fails, but it does not keep a copy of the removed tags, cover pictures, lyrics or chapters. Keep backups of files whose metadata you may need.

To the extent the law allows, ZLM Software is not liable for loss of data, metadata, profits or any indirect or consequential damage arising from the use of MP3zero or from being unable to use it. Nothing here limits liability that cannot be limited by law, or rights you have as a consumer that cannot be waived. Full text: [Disclaimer](legal/en/DISCLAIMER.md).

### ⚖️ License and credits
MP3zero is free: no price, no ads, no subscriptions. Copyright © 2026 ZLM Software. Use is governed by the [Terms of Use](legal/en/TERMS_OF_USE.md). Third-party components (the Go runtime, and the fonts Alexandria and JetBrains Mono under the SIL Open Font License 1.1) are listed in [Third-party licences](legal/en/THIRD_PARTY_LICENSES.md) and [Credits](legal/en/CREDITS.md). ZLM Software claims no ownership of third-party components.

---

<div dir="rtl" lang="ar">

<h2 id="arabic">العربية</h2>

### نظرة عامة
يحذف MP3zero الأغلفة والوسوم والكلمات والبيانات الوصفية المخفية من ملفات MP3 وFLAC وWAV وM4A. ينسخ الصوت بتاً بتاً دون أي إعادة ترميز، ويتحقق من كل ملف منظَّف قبل أن يستبدل الأصل، وتبقى أسماء الملفات وتواريخها كما هي. يعمل بالكامل على جهازك، وهو مجاني، بلا حساب ولا إعلانات ولا قياس عن بُعد.

### المميزات
| الميزة | ماذا تفعل |
|---|---|
| تنظيف كامل | يحذف الأغلفة المضمّنة والفنان والألبوم والعنوان والتعليقات والكلمات والفصول والوسوم المخفية أو الخاصة. |
| الجودة الأصلية | يُنسخ الصوت بتاً بتاً ولا يُعاد ترميزه أبداً، ويُعاد فحص كل نتيجة ومقارنة بصمة صوتها بالأصل قبل الاستبدال. |
| أمان في التصميم | الملفات المقفلة أو للقراءة فقط أو التالفة تبقى دون تغيير ويُذكر اسمها. وتبقى الترويسات التقنية التي يحتاجها المشغّل. |
| قائمة كليك يمين | حدّد الملفات والمجلدات في المستكشف واختر **MP3zero**: نقرة واحدة تنظّفها كلها مع المجلدات الفرعية، دون تتبّع الاختصارات أو الوصلات. |
| النافذة | سحب وإفلات، واختيار ملفات ومجلدات، وتقدّم مباشر، وعدد الأغلفة والوسوم المحذوفة، ونتيجة فحص الصوت. |
| محرك مدمج | محرك خاص به، فلا حاجة إلى FFmpeg أو Python أو أي برنامج آخر. |
| عربي وإنجليزي | واجهة عربية كاملة من اليمين إلى اليسار وواجهة إنجليزية، بمظهرين فاتح وداكن. |
| تحديثات موقّعة | يبحث عن التحديثات في GitHub (ويمكنك إيقاف ذلك)، ولا يثبّت إلا تحديثاً موقّعاً من ZLM Software، ويحتفظ بإعداداتك ويعيد تشغيل نفسه. |

### الصور
الصور في جدول القسم الإنجليزي أعلاه، بالعربية والإنجليزية جنباً إلى جنب.

### ⬇️ التثبيت للمستخدم الجديد
1. نزّل [MP3zero-Setup-2.0.3.exe](https://github.com/z3yim/MP3zero/releases/download/v2.0.3/MP3zero-Setup-2.0.3.exe).
2. شغّله واختر **تثبيت**. يُثبَّت لحسابك في Windows فقط، في المجلد `%LOCALAPPDATA%\Programs\MP3zero`، ولا يحتاج صلاحيات المسؤول.
3. انقر بزر الفأرة الأيمن على الملفات الصوتية أو المجلدات واختر **MP3zero** (في Windows 11 ضمن **عرض المزيد من الخيارات**)، أو افتح MP3zero من قائمة ابدأ.

> [!NOTE]
> المثبت غير موقّع بشهادة توقيع برمجي، لذلك قد يعرض Windows SmartScreen رسالة "حمى Windows جهاز الكمبيوتر" في أول مرة. تحقّق من بصمة SHA-256 أدناه، ثم اختر **مزيد من المعلومات ← تشغيل على أي حال**.

### 🔄 التحديث للمستخدم الحالي
يبحث MP3zero عن التحديثات مرة يومياً (الإعدادات ← التحديثات، ويمكنك إيقاف ذلك) أو عند اختيار **التحقق من التحديثات**. ينزّل المثبت الجديد من هذا المستودع، ولا يثبّته إلا إذا طابق توقيع ZLM وبصمة SHA-256، ويحتفظ بإعداداتك ويعيد تشغيل نفسه. وإذا فشل أي شيء أعاد الإصدار السابق. ويمكنك أيضاً تشغيل المثبت الجديد فوق الإصدار المثبت.

### 📋 المتطلبات
| | |
|---|---|
| النظام | ويندوز 10 (الإصدار 2004 أو أحدث) أو ويندوز 11، 64 بت (x64) |
| المساحة | نحو 9 ميغابايت |
| الصلاحيات | حساب مستخدم عادي، دون صلاحيات المسؤول |
| الإنترنت | للتحقق من التحديثات وتنزيلها فقط |

### الخصوصية
يعمل MP3zero على جهازك، بلا حساب ولا إعلانات ولا تحليلات ولا قياس عن بُعد ولا رفع لتقارير الأعطال، ولا يرفع ملفاتك الصوتية أو محتواها أبداً. لا يتصل بالإنترنت إلا للتحقق من تحديثاته وتنزيلها من GitHub، ويمكنك إيقاف التحقق التلقائي. اقرأ [سياسة الخصوصية](legal/ar/PRIVACY_POLICY.md) كاملة، وهي منشورة أيضاً على [z3yim.github.io/mp3zero/privacy-policy.html](https://z3yim.github.io/mp3zero/privacy-policy.html#ar).

### إخلاء المسؤولية القانونية
MP3zero برنامج مجاني يُقدَّم "كما هو" و"حسب التوفر" دون أي ضمانات صريحة أو ضمنية، بما فيها ضمانات القابلية للتسويق والملاءمة لغرض معين وعدم التعدي، وذلك في الحدود التي يسمح بها القانون.

حذف البيانات الوصفية يغيّر ملفاتك نهائياً. يتحقق MP3zero من صوت كل ملف قبل استبدال الأصل، ويترك الملف دون تغيير إذا فشل أي فحص، لكنه لا يحتفظ بنسخة من الوسوم أو صور الأغلفة أو الكلمات أو الفصول المحذوفة. احتفظ بنسخ احتياطية من الملفات التي قد تحتاج بياناتها الوصفية.

في الحدود التي يسمح بها القانون، لا تتحمل ZLM Software المسؤولية عن فقدان البيانات أو البيانات الوصفية أو الأرباح، أو عن أي ضرر غير مباشر أو تبعي ناتج عن استخدام MP3zero أو تعذّر استخدامه. لا شيء هنا يحدّ من مسؤولية لا يجوز تحديدها قانوناً، أو من حقوقك كمستهلك التي لا يجوز التنازل عنها. النص الكامل: [إخلاء المسؤولية](legal/ar/DISCLAIMER.md).

### ⚖️ الترخيص والحقوق
MP3zero مجاني: بلا سعر ولا إعلانات ولا اشتراكات. حقوق النشر © 2026 ZLM Software. يخضع الاستخدام لـ [شروط الاستخدام](legal/ar/TERMS_OF_USE.md). مكوّنات الأطراف الثالثة (بيئة تشغيل Go، والخطان Alexandria وJetBrains Mono بموجب رخصة SIL Open Font License 1.1) مذكورة في [تراخيص الأطراف الثالثة](legal/ar/THIRD_PARTY_LICENSES.md) و[الشكر والتقدير](legal/ar/CREDITS.md). لا تدّعي ZLM Software ملكية أي مكوّن من أطراف ثالثة.

</div>

---

<a id="security"></a>
## 🛡️ Security and verification

<div dir="rtl" lang="ar"><b>الأمان والتحقق:</b> كل تحديث موقّع بمفتاح ZLM Software، ولكل ملف بصمة SHA-256 منشورة في صفحة الإصدار.</div>

- **Signed updates:** every release has `MP3zero-Setup-<version>.exe.zlmsig`, an ECDSA P-256 signature (key `zlm-update-2026-01`, app id `ZLM.MP3zero`) over the setup's SHA-256. The in-app updater installs nothing without a valid signature and a matching SHA-256, and never installs an older version.
- **Check a download yourself** in PowerShell; the result must equal the SHA-256 on the [release page](https://github.com/z3yim/MP3zero/releases/latest):
  ```powershell
  Get-FileHash .\MP3zero-Setup-2.0.3.exe -Algorithm SHA256
  ```
- **No telemetry, no uploads:** the only network use is the update check and download, over HTTPS to GitHub.
- **Report a vulnerability privately:** [security policy](https://github.com/z3yim/.github/blob/main/SECURITY.md).

© 2026 ZLM Software
