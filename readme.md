## ✨ Project Overview | پروجیکٹ کا جائزہ ✨

The Hanafi Purity Tracker is a client-side web application designed to assist Muslim women following the Hanafi (Deoband) school of Fiqh in accurately tracking and calculating their periods of menstruation (Haidh), non-menstrual bleeding (Istihadah), and purity (Tuhr). This single-file application leverages IndexedDB for persistent local data storage, ensuring privacy and offline functionality. | حنفی طہارت ٹریکر ایک کلائنٹ سائیڈ ویب ایپلیکیشن ہے جسے حنفی (دیوبند) فقہ کی پیروی کرنے والی مسلم خواتین کی حیض، استحاضہ، اور طہارت کے دنوں کو درست طریقے سے ٹریک اور شمار کرنے میں مدد کرنے کے لیے ڈیزائن کیا گیا ہے۔ یہ سنگل فائل ایپلیکیشن مقامی ڈیٹا سٹوریج کے لیے IndexedDB کا استعمال کرتی ہے، جو رازداری اور آف لائن فعالیت کو یقینی بناتی ہے۔

---

## 🎯 Features | خصوصیات 🎯

*   **🌍 Bilingual Support (Urdu & English)** | **دو لسانی معاونت (اردو اور انگریزی)**
    *   Switch seamlessly between Urdu (default) and English for all UI text. | تمام UI ٹیکسٹ کے لیے اردو (پہلے سے طے شدہ) اور انگریزی کے درمیان آسانی سے سوئچ کریں۔
*   **🗓️ Comprehensive Fiqh Engine** | **جامع فقہ انجن**
    *   Strict adherence to Hanafi (Deoband) jurisprudence for Haidh, Istihadah, and Tuhr calculations. | حیض، استحاضہ اور طہارت کے حسابات کے لیے حنفی (دیوبند) فقہ کی سختی سے پابندی۔
*   **🔄 Habit ('Adah') Management** | **عادت (عادہ) کا انتظام**
    *   Automatically calculates, stores, and applies a user's Haidh and Tuhr habits based on valid cycles. | درست سائیکلوں کی بنیاد پر صارف کی حیض اور طہارت کی عادات کا خود بخود حساب، ذخیرہ اور اطلاق کرتا ہے۔
*   **📊 Intuitive Dashboard** | **بدیہی ڈیش بورڈ**
    *   Clearly displays current purity status, established habits, and context-aware action buttons. | موجودہ طہارت کی حیثیت، قائم شدہ عادات اور سیاق و سباق کے مطابق ایکشن بٹن واضح طور پر دکھاتا ہے۔
*   **✍️ Bleeding Event Logging** | **خون آنے کے واقعات کی لاگنگ**
    *   Easy logging of bleeding start and end times with date and time pickers. | تاریخ اور وقت کے انتخاب کاروں کے ساتھ خون آنے کے شروع اور اختتامی اوقات کی آسان لاگنگ۔
*   **📜 Cycle History View** | **سائیکل ہسٹری کا منظر**
    *   View a detailed, reverse-chronological list of all past cycles with their classification (Haidh/Istihadah). | تمام پچھلے سائیکلوں کی درجہ بندی (حیض/استحاضہ) کے ساتھ ایک تفصیلی، معکوس-تاریخی فہرست دیکھیں۔
*   **💾 Local Data Storage (IndexedDB)** | **مقامی ڈیٹا سٹوریج (IndexedDB)**
    *   All user data persists securely on the user's device, ensuring privacy and offline functionality. | تمام صارف کا ڈیٹا صارف کے آلے پر محفوظ طریقے سے برقرار رہتا ہے، جو رازداری اور آف لائن فعالیت کو یقینی بناتا ہے۔
*   **📦 Data Backup & Restore** | **ڈیٹا بیک اپ اور بحالی**
    *   Export and import application data (user profile and cycle history) for migration or backup purposes. | منتقلی یا بیک اپ کے مقاصد کے لیے ایپلیکیشن ڈیٹا (صارف کا پروفائل اور سائیکل ہسٹری) کو ایکسپورٹ اور امپورٹ کریں۔
*   **📱 Mobile-First & Responsive Design** | **موبائل-فرسٹ اور ریسپانسیو ڈیزائن**
    *   Built with Tailwind CSS for a clean, modern, and adaptive user interface across devices. | تمام آلات پر ایک صاف، جدید اور موافقت پذیر یوزر انٹرفیس کے لیے Tailwind CSS کے ساتھ بنایا گیا ہے۔
*   **💡 Informative Disclaimer** | **معلوماتی دستبرداری**
    *   A clear disclaimer emphasizing the app as a tool and not a substitute for scholarly or medical advice. | ایک واضح دستبرداری جو ایپ کو ایک ٹول کے طور پر زور دیتی ہے نہ کہ علمی یا طبی مشورے کا متبادل۔

---

## ⚙️ Core Logic & Jurisprudence (Hanafi School) | بنیادی منطق اور فقہ (حنفی مکتب) ⚙️

The application's calculations are meticulously implemented based on the following Hanafi Fiqh principles: | ایپلیکیشن کے حسابات درج ذیل حنفی فقہ کے اصولوں کی بنیاد پر احتیاط سے نافذ کیے گئے ہیں:

### Haidh (Menstruation) | حیض (ماہواری)
*   **Minimum Duration:** 3 complete days and nights (exactly 72 hours). | **کم از کم مدت:** 3 مکمل دن اور رات (بالکل 72 گھنٹے)۔
*   **Maximum Duration:** 10 complete days and nights (exactly 240 hours). | **زیادہ سے زیادہ مدت:** 10 مکمل دن اور رات (بالکل 240 گھنٹے)۔

### Tuhr (Purity) | طہارت (پاکیزگی)
*   **Minimum Duration:** 15 complete days (exactly 360 hours). | **کم از کم مدت:** 15 مکمل دن (بالکل 360 گھنٹے)۔
*   **Maximum Duration:** No maximum limit. | **زیادہ سے زیادہ مدت:** کوئی زیادہ سے زیادہ حد نہیں۔

### Istihadah (Non-menstrual/Irregular Bleeding) | استحاضہ (غیر ماہواری/بے قاعدہ خون)
*   Any bleeding that lasts for less than 72 hours. | کوئی بھی خون جو 72 گھنٹے سے کم رہے۔
*   Any bleeding that continues beyond 240 hours. | کوئی بھی خون جو 240 گھنٹے سے آگے جاری رہے۔
*   Any bleeding that starts before 360 hours of purity have passed since the end of the last Haidh. | کوئی بھی خون جو پچھلے حیض کے اختتام کے بعد 360 گھنٹے کی طہارت گزرنے سے پہلے شروع ہو۔

### 'Adah (Habit) | عادہ (عادت)
*   The habit is determined by the duration of the most recent valid Haidh and the subsequent valid Tuhr. This habit is used to calculate future cycles, especially when bleeding exceeds 10 days. | عادت کا تعین سب سے حالیہ درست حیض اور اس کے بعد کی درست طہارت کی مدت سے ہوتا ہے۔ یہ عادت مستقبل کے سائیکلوں کا حساب لگانے کے لیے استعمال ہوتی ہے، خاص طور پر جب خون 10 دن سے تجاوز کر جائے۔

---

## 🛠️ Technologies Used | استعمال شدہ ٹیکنالوجیز 🛠️

*   **HTML5** | **ایچ ٹی ایم ایل 5**
    *   For structuring the web application. | ویب ایپلیکیشن کو منظم کرنے کے لیے۔
*   **Tailwind CSS** | **ٹیل ونڈ سی ایس ایس**
    *   For a modern, utility-first, and responsive design. Loaded via CDN. | ایک جدید، افادیت-اول، اور ریسپانسیو ڈیزائن کے لیے۔ CDN کے ذریعے لوڈ کیا گیا ہے۔
*   **JavaScript (ES6+)** | **جاوا اسکرپٹ (ES6+)**
    *   For all application logic, calculations, and DOM manipulation. | تمام ایپلیکیشن لاجک، حسابات اور DOM ہیرا پھیری کے لیے۔
*   **IndexedDB API** | **انڈیکسڈ ڈی بی اے پی آئی**
    *   For robust, persistent client-side data storage. | مضبوط، مستقل کلائنٹ سائیڈ ڈیٹا سٹوریج کے لیے۔

---

## 🚀 How to Use | استعمال کا طریقہ 🚀

1.  **Clone the repository:** | **ریپوزٹری کلون کریں:**
    ```bash
    git clone it
    ```
2.  **Open `index.html`:** | **`index.html` کھولیں:**
    Simply open the `index.html` file in your web browser. No server setup is required! | اپنے ویب براؤزر میں صرف `index.html` فائل کھولیں۔ کسی سرور سیٹ اپ کی ضرورت نہیں!

---

## 👨‍💻 Contribution | شراکت 👨‍💻

Contributions are welcome! If you have suggestions for features, improvements, or bug fixes, please feel free to open an issue or submit a pull request. | شراکتیں خوش آئند ہیں! اگر آپ کے پاس خصوصیات، بہتری یا بگ فکسز کے لیے تجاویز ہیں، تو براہ کرم ایک ایشو کھولیں یا پل کی درخواست جمع کروائیں۔

---

## ⚖️ License | لائسنس ⚖️

This project is open-sourced under the MIT License. | یہ پروجیکٹ MIT لائسنس کے تحت اوپن سورس ہے۔


---

## 🤲 Dua for Acceptance | دعائے قبولیت و التجا

> **وَإِذْ يَرْفَعُ إِبْرَاهِيمُ الْقَوَاعِدَ مِنَ الْبَيْتِ وَإِسْمَاعِيلُ رَبَّنَا تَقَبَّلْ مِنَّا ۖ إِنَّكَ أَنتَ السَّمِيعُ الْعَلِيمُ**
>
> *"Wa idh yarfa'u Ibrāhīmu al-qawā'ida mina al-bayti wa Ismā'īl, Rabbanā taqabbal minnā innaka anta as-Samī'u al-'Alīm."*
>
> **English Translation:** "And [mention] when Ibrāhīm was raising the foundations of the House and Ismā'īl, [saying], 'Our Lord, accept [this] from us. Indeed, You are the Hearing, the Knowing.'" — **Surah Al-Baqarah 2:127**
>
> **اردو ترجمہ:** "اور (وہ وقت بھی یاد کرو) جب ابراہیم (علیہ السلام) اور اسماعیل (علیہ السلام) بیت اللہ کی بنیادیں اٹھا رہے تھے (اور دعا مانگ رہے تھے کہ) **اے ہمارے رب! ہم سے (یہ خدمت) قبول فرما لے، بے شک تو ہی خوب سننے والا، خوب جاننے والا ہے۔**" — **سورۃ البقرۃ ۲:۱۲۷**

**عاجزانہ التجا و دعا (Urdu):**

یا اللہ! یا ارحم الراحمین! یا اکرم الاکرمین! اے ہمارے خالق و مالک، اے بے سہاروں کے سہارے اور اے ٹوٹے دلوں کے ملجا و ماویٰ!

ہم نہایت عاجزی، انکساری، شرمندگی اور شکستہ دلی کے ساتھ تیرے درِ اقدس پر ہاتھ پھیلائے کھڑے ہیں۔ ہماری کوئی اوقات نہیں، ہماری کوئی حیثیت نہیں، نہ ہمارا علم تیرے لائق ہے اور نہ ہماری یہ ٹوٹی پھوٹی محنت تیری عظمت کے شایانِ شان ہے — اگر تیرا فضل و کرم شاملِ حال نہ ہو تو ہم کچھ بھی نہیں۔ یا اللہ! جیسے تو نے سیدنا ابراہیم اور سیدنا اسماعیل علیہما السلام کی اس دعا کو شرفِ قبولیت بخشا تھا، آج اسی سنتِ ابراہیمی کے صدقے، اپنے پیارے حبیب حضرت محمد مصطفیٰ ﷺ کے طفیل، اپنی بے پایاں رحمت سے ہماری اس ناچیز سی کوشش، اس پروجیکٹ اور اس ادنیٰ سی خدمت کو اپنی بارگاہِ عالیہ میں شرفِ قبولیت عطا فرما۔

یا اللہ! اس کام کو ہم سے **قبولِ عامہ، قبولِ تامہ اور قبولِ دائمہ** عطا فرما۔ اسے ہر قسم کے ریا، دکھاوے، عُجب، تکبر، فخر اور نفسانی آمیزش سے پاک رکھ، اور اسے صرف اور صرف اپنی خالص رضا کے لیے خالص بنا دے۔ یا اللہ! ہم سے اس کام کے دوران جو بھی کوتاہیاں، غلطیاں، لغزشیں اور کمی رہ گئی ہوں، تو اپنے عفو و درگزر سے انہیں معاف فرما اور اپنی قدرتِ کاملہ سے انہیں خیر اور نفع سے بدل دے۔

یا اللہ! اس کاوش کو قیامت تک آنے والی پوری امتِ مسلمہ کے لیے علمِ نافع، ہدایت، خیر اور برکت کا ذریعہ بنا دے۔ اسے ہمارے لیے، ہمارے والدین کے لیے، ہمارے اساتذہ، مشائخ، اہلِ خانہ، احباب اور ہر اس شخص کے لیے جس نے اس کام میں ذرہ برابر بھی حصہ لیا یا اس سے فائدہ اٹھایا، **صدقۂ جاریہ، ذخیرۂ آخرت، نجات کا سبب اور تیری رضا و جنت الفردوس میں بلندیِ درجات کا ذریعہ** بنا دے۔ یا اللہ! اس کی وجہ سے ہمیں کبھی مایوسی، تکلیف یا رسوائی نہ دکھا، بلکہ اس کے نور کو دنیا کے کونے کونے تک پہنچا دے اور مرنے کے بعد بھی ہماری قبروں میں اس کی ٹھنڈک اور روشنی پہنچاتا رہ۔

یا اللہ! ہمارے دلوں کو توڑ دے مگر اپنی یاد اور محبت سے جوڑ دے، ہمارے ہاتھوں سے صرف وہی کام لے جو تجھے پسند ہو، اور ہمارا خاتمہ ایمان، عافیت اور تیری مکمل رضا پر فرما۔ یا اللہ! تو ہی سننے والا ہے، تو ہی جاننے والا ہے، تیرے سوا ہمارا کوئی نہیں — پس تو اسے قبول فرما لے، قبول فرما لے، قبول فرما لے!

**آمِین، ثم آمِین، یا رب العالمین، برحمتک یا ارحم الراحمین۔**

**Heartfelt Arabic Supplication:**

*اللَّهُمَّ إِنَّا نَسْأَلُكَ بِذِلَّتِنَا وَعَجْزِنَا وَافْتِقَارِنَا إِلَيْكَ، وَبِاسْمِكَ الْأَعْظَمِ وَرَحْمَتِكَ الَّتِي وَسِعَتْ كُلَّ شَيْءٍ، أَنْ تَتَقَبَّلَ مِنَّا هَذَا الْعَمَلَ الْيَسِيرَ قَبُولًا عَامًّا تَامًّا دَائِمًا خَالِصًا لِوَجْهِكَ الْكَرِيمِ. اللَّهُمَّ اجْعَلْهُ عِلْمًا نَافِعًا، وَصَدَقَةً جَارِيَةً، وَذُخْرًا لَنَا وَلِوَالِدَيْنَا وَلِمَشَايِخِنَا وَلِلْمُسْلِمِينَ أَجْمَعِينَ يَوْمَ لَا يَنْفَعُ مَالٌ وَلَا بَنُونَ إِلَّا مَنْ أَتَى اللَّهَ بِقَلْبٍ سَلِيمٍ. اللَّهُمَّ طَهِّرْ نِيَّاتِنَا مِنَ الرِّيَاءِ وَالْعُجْبِ وَالسُّمْعَةِ، وَاغْفِرْ تَقْصِيرَنَا وَزَلَّاتِنَا، وَانْفَعْ بِهِ عِبَادَكَ إِلَى يَوْمِ الدِّينِ، إِنَّكَ أَنْتَ السَّمِيعُ الْعَلِيمُ. آمِينَ يَا رَبَّ الْعَالَمِينَ.*

**Humble English Dua:**

*O Allah, Most Merciful of all who show mercy, we stand before You in utter humility, helplessness, and need — fully aware that our knowledge is small, our effort is imperfect, and we have nothing worthy of Your Majesty except Your boundless grace. Just as You accepted the supplication of Prophet Ibrahim and Prophet Ismail (peace be upon them), we beg You, for the sake of Your beloved Messenger ﷺ and Your infinite mercy, to accept this humble work from us with **complete, universal, and everlasting acceptance (Qabool-e-Aama, Taama, and Daima)**.*

*Purify our intentions from every trace of showing off, pride, or self-admiration, and make it purely for Your noble Countenance. Forgive every shortcoming, mistake, and oversight in it. Make it beneficial knowledge, a source of guidance for the Ummah until the Day of Judgment, and an enduring charity (Sadaqah Jariyah), a treasure for the Hereafter, and a means of forgiveness and elevation for us, our parents, our teachers, our elders, our families, and everyone who contributed to or benefited from it. Indeed, You alone are the All-Hearing, the All-Knowing. **Ameen, thumma Ameen, Ya Rabbal Alameen.***
