جهاز **micro:bit** حاسوب صغير يمكنك استخدامه للتفاعل مع العالم من حولك.

سيساعدك هذا المشروع على **اكتشاف** ما يستطيع جهاز **micro:bit** فعله.

### ما الذي ستصنعه

هل تتساءل أحياناً عن النشاط التالي الذي يمكنك ممارسته؟ يمكن أن يساعدك جهاز micro:bit على الاختيار!

في هذا المشروع، ستصنع **مُنتقيًا عشوائيًا للهوايات**.

ستتعلم كيف:
+ تجعل مصابيح جهاز micro:bit تضيء وتعرض صوراً
+ تستخدم الأرقام العشوائية للاختيار
+ تستخدم مجموعات `إذا`{:class='microbitlogic'} للتحكم في الصور المعروضة
+ تستخدم الشعار أو الزر A لمسح الشاشة

--- no-print ---

### جرّب ▶️

--- task ---

ماذا يحدث إذا **هززت** جهاز micro:bit؟ ماذا يحدث إذا نقرت على **الشعار**؟

<div style="position:relative;height:100%;padding-bottom:125%;padding-top:0;overflow:hidden;">
<iframe style="position:absolute;top:0;left:0;width:100%;height:100%;" src="https://makecode.microbit.org/---run?id=S47133-08356-20146-01355" allowfullscreen="allowfullscreen" sandbox="allow-popups allow-forms allow-scripts allow-same-origin" frameborder="0"></iframe>
</div>

--- /task ---

--- /no-print ---

### افتح MakeCode

لبدء مشروعك على micro:bit، افتح محرر MakeCode.

--- task ---

افتح محرر MakeCode على [makecode.microbit.org](https://makecode.microbit.org)

--- collapse ---

---
title: إصدار المحرر غير المتصل بالإنترنت
---

يتوفر أيضاً [إصدار من محرر MakeCode يمكنك تنزيله](https://makecode.microbit.org/offline-app).

--- /collapse ---

--- /task ---

بعد فتح المحرر، عليك إنشاء مشروع جديد وتسميته.

--- task ---

انقر على زر **مشروع جديد**.

<img src="images/new-project-button.png" alt="زر «مشروع جديد» في MakeCode." width="250" />

--- /task ---

--- task ---

سمِّ مشروعك الجديد `مُنتقِي الهوايات` وانقر على **إنشاء**.

<img src="images/new-project.png" alt="مربع حوار إنشاء مشروع في MakeCode، وفيه حقل اسم المشروع وزر إنشاء." width="300" />

**نصيحة:** اختر لمشروعك اسماً واضحاً يناسب النشاط الذي تعمل عليه، حتى يسهل عليك العثور عليه لاحقاً.

--- /task ---

### محرر MakeCode

يضم **محرر MakeCode**، الذي أنشأته مؤسسة micro:bit، كل ما تحتاج إليه لبدء البرمجة على micro:bit.

![نافذة محرر MakeCode](images/makecode-tour.png)

يوجد **محاكي** على الجانب الأيمن. يمكنك اختبار شيفرتك على جهاز micro:bit افتراضي داخل المحاكي!

يحتوي على جميع الميزات والأزرار الموجودة في الإصدار الثاني (V2) من جهاز micro:bit، ومنها:
+ شاشة أضواء LED
+ مكبر الصوت
+ الميكروفون
+ أزرار الإدخال
    + A
    + B
    + الشعار

توجد في الوسط **لوحة المجموعات البرمجية**، وتتميّز المجموعات بألوان مختلفة ليسهل الوصول إليها.

توجد على الجانب الأيسر **لوحة محرر الشيفرة**، حيث تسحب المجموعات البرمجية وتفلتها لإنشاء برنامجك.

ستجد في لوحة محرر MakeCode مجموعتين جاهزتين: `عند البدء`{:class='microbitbasic'} و`للأبد`{:class='microbitbasic'}.

### عرض الشكل

ستستخدم مجموعة `للأبد`{:class='microbitbasic'} لترى كيف تعمل أضواء LED في المحاكي.

--- task ---

انقر على قائمة `أساسي`{:class='microbitbasic'} في لوحة المجموعات البرمجية. ستفتح القائمة لتعرض لك المجموعات المتاحة.

<img src="images/basic-blocks.png" alt="قائمة «أساسي» مع إبراز مجموعة «عرض الشكل»." width="300" />

اسحب مجموعة `عرض الشكل`{:class='microbitbasic'} وأفلتها **داخل** مجموعة `للأبد`{:class='microbitbasic'}. ينبغي أن تستقر في مكانها مثل قطعة من لعبة تركيب الصور.

```microbit
basic.forever(function () {
    basic.showIcon(IconNames.Heart)
})
```

--- /task ---

--- task ---

انقر على السهم المتجه إلى الأسفل في مجموعة «عرض الشكل»، ثم اختر أيقونة.

<img src="images/show-icons.png" alt="قائمة «عرض الشكل» مفتوحة وتعرض جميع الأيقونات المتاحة." width="300" />

![]()

--- /task ---

--- task ---

**اختبر:** انقر على زر التشغيل في المحاكي. ينبغي أن تضيء شاشة أضواء LED وتعرض الأيقونة التي اخترتها.

في هذا المثال، اخترنا الأيقونة `X`.

![محاكي micro:bit يعرض أيقونة «X» على أضواء LED، مع ظهور لوحة المجموعات البرمجية في الوسط.](images/led-display.png)

أحسنت! لقد نجحت في جعل جهاز micro:bit ينفّذ مهمة!

--- /task ---

### اختر هواياتك

--- task ---

اختر ثلاث هوايات أو أنشطة تحب ممارستها في وقت فراغك.

إليك بعض الأفكار لتبدأ بها:
+ 🎮 ألعاب الفيديو
+ 📚 القراءة
+ 🧁 إعداد المخبوزات
+ 📺 مشاهدة التلفاز
+ 🚶‍♀️ الخروج للمشي
+ 🏐 ممارسة الرياضة
+ 🎨 الرسم

--- /task ---

--- task ---

غيّر الأيقونة الحالية واختر أيقونة تمثّل هوايتك الأولى.

اخترنا شبح لعبة Pac-Man ليمثل ألعاب الفيديو! 👻

--- /task ---

### أنشئ متغيراً

ستستخدم ثلاث أيقونات مختلفة لتمثيل هواياتك الثلاث.

سيكون لكل هواية عدد خاص بها، وستنشئ متغيراً لتتمكن من تغيير الهواية التي تظهر.

--- task ---

افتح قائمة `المتغيرات`{:class='microbitvariables'} وانقر على **إنشاء متغير**.

<img src="images/variable-menu.png" alt="قائمة مجموعات المتغيرات مفتوحة، مع إبراز زر «إنشاء متغير»." width="350" />

--- /task ---

--- task ---

سمِّ المتغير الجديد `النشاط`، ثم انقر على زر **موافق**.

<img src="images/variable-name.png" alt="نافذة «اسم المتغير الجديد»، وقد كُتب فيها «النشاط»." width="350" />

--- /task ---

سترى الآن مجموعات برمجية جديدة. تتيح لك هذه المجموعات تعيين القيمة المخزنة في المتغير `النشاط`{:class='microbitvariables'} أو تغييرها أو استخدامها.

<img src="images/variable-blocks.png" alt="قائمة مجموعات المتغيرات، وفيها مجموعات جديدة لتعيين قيمة المتغير «النشاط» وتغييرها واستخدامها في شيفرتك." width="350" />

--- task ---

اسحب مجموعة `عيّن`{:class='microbitvariables'} إلى داخل مجموعة `عند البدء`{:class='microbitbasic'}.

```microbit
let activity = 0
```

--- /task ---

### أيّ هواية ستظهر؟

عند تعيين قيمة المتغير `النشاط`{:class='microbitvariables'} إلى `1`، ينبغي أن تظهر أيقونة هوايتك الأولى. عند تعيين قيمة المتغير `النشاط`{:class='microbitvariables'} إلى `2`، ينبغي أن تظهر أيقونة الهواية التالية.

ستستخدم مجموعات `إذا... ثم` للقيام بذلك.

--- task ---

افتح قائمة `المنطق`{:class='microbitlogic'} واختر مجموعة `إذا`{:class='microbitlogic'}.

<img src="images/if-block.png" alt="قائمة مجموعات المنطق مفتوحة مع إبراز مجموعة «إذا»." width="350" />

اسحب مجموعة `إذا`{:class='microbitlogic'} إلى داخل مجموعة الحلقة التكرارية `للأبد`{:class='microbitbasic'}. ضعها **فوق** مجموعة `عرض الشكل`{:class='microbitbasic'}.

```microbit
basic.forever(function () {
    if (true) {

    }
    basic.showIcon(IconNames.Ghost)
})
```

--- /task ---

--- task ---

من قائمة `المنطق`{:class='microbitlogic'}، اسحب مجموعة المقارنة `0 = 0`{:class='microbitlogic'}.

<img src="images/condition-block.png" alt="قائمة مجموعات المنطق مع إبراز مجموعة المقارنة «0 = 0»." width="350" />

ضعها في موضع `صواب` داخل مجموعة `إذا`{:class='microbitlogic'}.

```microbit
basic.forever(function () {
    if (0 == 0) {

    }
    basic.showIcon(IconNames.Ghost)
})
```

--- /task ---

--- task ---

عُد إلى قائمة `المتغيرات`{:class='microbitvariables'} واختر المجموعة الصغيرة المكتوب عليها `النشاط`{:class='microbitvariables'}.

اسحب هذه المجموعة إلى **أول** خانة فيها القيمة `0` في مجموعة المقارنة الجديدة.

غيّر العدد `0` الثاني إلى `1`.

```microbit
basic.forever(function () {
    let activity = 0
    if (activity == 1) {

    }
    basic.showIcon(IconNames.Ghost)
})
```

--- /task ---

--- task ---

اسحب مجموعة `عرض الشكل`{:class='microbitbasic'} **داخل** مجموعة `إذا`{:class='microbitlogic'}.

```microbit
basic.forever(function () {
    let activity = 0
    if (activity == 1) {
        basic.showIcon(IconNames.Ghost)
    }
})
```

--- /task ---

--- task ---

**اختبر** برنامجك:

عندما تغيّر مجموعة برمجية، سيُعاد تشغيل المحاكي.

ربما لاحظت أن أضواء LED لم تعرض شيئاً بعد التغيير الأخير.

ابحث مرة أخرى عن مجموعة `عيّن`{:class='microbitvariables'}. ملحوظة (تلميح): ستجدها داخل مجموعة `عند البدء`{:class='microbitbasic'}.

**غيّر** `0` إلى `1`.

**أعد الاختبار**:

عندما يُعاد تشغيل المحاكي بعد التغيير الأخير، ينبغي أن تظهر الأيقونة.

تأكد من **إعادة قيمة المتغير «النشاط» إلى `0`** استعداداً للخطوة التالية.

--- /task ---

### أضف المزيد من الهوايات

لإضافة المزيد من خيارات الهوايات إلى برنامجك، عليك إضافة شروط أخرى إلى مجموعة `إذا`{:class='microbitlogic'}.

--- task ---

انقر على الرمز `+` أسفل مجموعة `إذا`. ستظهر مجموعة `وإلا`.

<img src="images/if-plus-icon.png" alt="الرمز + في الركن السفلي الأيمن من مجموعة «إذا» داخل الحلقة التكرارية «للأبد»." width="250" />

--- /task ---

--- task ---

انقر على الرمز `+` أسفل مجموعة `وإلا`{:class='microbitlogic'}. ستظهر مجموعة `وإلا إذا`{:class='microbitlogic'}. كرر هذه الخطوة مرة أخرى ليصبح لديك مجموعتان من نوع `وإلا إذا`{:class='microbitlogic'}.

--- /task ---

--- task ---

انقر الآن على الرمز `-` بجوار مجموعة `وإلا`{:class='microbitlogic'} لإزالتها.

![باستخدام الرمز +، تُضاف عبارة «وإلا» وعبارتان «وإلا إذا» إلى الشرط. بعد ذلك تُزال عبارة «وإلا» بالنقر على الرمز - المجاور لها.](images/adding-ifs.gif)

--- /task ---

--- task ---

انقر بزر الفأرة الأيمن على مجموعة `=`{:class='microbitlogic'} بأكملها داخل مجموعة `إذا`{:class='microbitlogic'} الأولى.

انقر على طرف مجموعة المقارنة المجاور للمتغير «النشاط»، أو الطرف المجاور للقيمة `1`{:class='microbitlogic'}، للتأكد من تحديد المجموعة بأكملها.

انقر على **تكرار** لإنشاء نسخة.

اسحب نسخة مجموعة `=`{:class='microbitlogic'} إلى داخل مجموعة `وإلا إذا`{:class='microbitlogic'} الأولى. ثم غيّر العدد `1` إلى `2`.

![عند النقر بزر الفأرة الأيمن على مجموعة المقارنة في أول مجموعة «إذا»، تظهر قائمة. ثم يُنقر على الخيار الأول «تكرار». تظهر نسخة جديدة من مجموعة المقارنة، ثم تُسحب إلى مجموعة «وإلا إذا» الأولى.](images/duplicate-comparison.gif)

--- /task ---

--- task ---

أنشئ نسخة أخرى من مجموعة `=`{:class='microbitlogic'} واسحبها إلى مجموعة `وإلا إذا`{:class='microbitlogic'} الثانية. ثم غيّر العدد إلى `3`.

```microbit
basic.forever(function () {
    let activity = 0
    if (activity == 1) {
        basic.showIcon(IconNames.Ghost)
    } else if (activity == 2) {

    } else if (activity == 3) {

    }
})
```

--- /task ---

### صمّم أشكالاً لهواياتك

--- task ---

**اختر** صورتين إضافيتين لتمثيل هواياتك.

يمكنك استخدام مجموعة `عرض الشكل`{:class='microbitbasic'}، أو تصميم أيقونتك الخاصة باستخدام مجموعة `عرض المصابيح`{:class='microbitbasic'}.

--- collapse ---

---
title: استخدام مجموعة عرض المصابيح
---

من القائمة `أساسي`{:class='microbitbasic'}، اسحب مجموعة `عرض المصابيح`{:class='microbitbasic'} إلى داخل مجموعة `وإلا إذا`{:class='microbitlogic'}.

<img src="images/show-leds.png" alt="قائمة «أساسي» مع إبراز مجموعة عرض المصابيح." width="350" />

يمكنك النقر على المربعات التي تريد إضاءتها. ستضيء المربعات البيضاء على جهاز micro:bit.

<img src="images/draw-icon.png" alt="مجموعة عرض المصابيح، وفيها وجه مبتسم مرسوم بالمربعات البيضاء." width="350" />

--- /collapse ---

--- /task ---

### اختر هواية عشوائية

**اضبط** جهاز micro:bit ليختار هواية عشوائية عندما تهزه.

--- task ---

اسحب مجموعة `عند الهزّ`{:class='microbitinput'} من قائمة `عنصر الإدخال`{:class='microbitinput'}.

<img src="images/on-shake.png" alt="قائمة «عنصر الإدخال» مع إبراز مجموعة «عند الهزّ»." width="350" />

--- /task ---

--- task ---

من قائمة `المتغيرات`{:class='microbitvariables'}، اسحب مجموعة `عيّن`{:class='microbitvariables'} إلى داخل مجموعة `عند الهزّ`{:class='microbitinput'}.

--- /task ---

--- task ---

من قائمة `الحساب`{:class='microbitmath'}، اسحب مجموعة `إختيار عشوائي`{:class='microbitmath'} إلى موضع `0` في مجموعة `عيّن`{:class='microbitvariables'}.

<img src="images/pick-random.png" alt="قائمة «الحساب» مع إبراز مجموعة «إختيار عشوائي من 0 إلى 10»." width="350" />

غيّر الأعداد من `0 إلى 10` إلى `1 إلى 3`.

```microbit
let activity = 0
input.onGesture(Gesture.Shake, function () {
    activity = randint(1, 3)
})
```

--- /task ---

### امسح الشاشة

استخدم الشعار الحساس للمس في الإصدار الثاني (V2)، أو الزر A في الإصدار الأول (V1)، لمسح شاشة LED.

--- task ---

اسحب مجموعة `ضغطة على الشعار`{:class='microbitinput'} من قائمة `عنصر الإدخال`{:class='microbitinput'}.

<img src="images/onlogo-pressed.png" alt="قائمة «عنصر الإدخال» مع إبراز مجموعة «ضغطة على الشعار»." width="350" />

--- collapse ---

---
title: لمستخدمي micro:bit من الإصدار الأول (V1)
---

لا يتوفر الشعار الحساس للمس إلا في الإصدار الثاني (V2) من جهاز micro:bit.

إذا كنت تستخدم جهاز micro:bit من الإصدار الأول (V1)، فاسحب مجموعة `عند الضغط على الزر`{:class='microbitinput'} من قائمة `عنصر الإدخال`{:class='microbitinput'}، واختر الزر `A`.

<img src="images/button-a.png" alt="قائمة «عنصر الإدخال» مع إبراز مجموعة «عند الضغط على الزر A»." width="350" />

--- /collapse ---

--- /task ---

--- task ---

اسحب مجموعة `مسح الشاشة`{:class='microbitbasic'} من القائمة `أساسي`{:class='microbitbasic'} وضعها داخل مجموعة `ضغطة على الشعار`{:class='microbitinput'} (أو مجموعة `عند الضغط على الزر`{:class='microbitinput'} مع اختيار الزر `A` في الإصدار الأول V1).

```microbit
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    basic.clearScreen()
})
```

--- /task ---

--- task ---

الآن اسحب مجموعة `عيّن`{:class='microbitvariables'} من قائمة `المتغيرات`{:class='microbitvariables'} وضعها أسفل مجموعة `مسح الشاشة`{:class='microbitbasic'}. عيّن قيمة المتغير `النشاط`{:class='microbitvariables'} إلى `0`.

```microbit
let activity = 0
input.onLogoEvent(TouchButtonEvent.Pressed, function () {
    basic.clearScreen()
    activity = 0
})
```

--- /task ---

--- task ---

**اختبر** برنامجك:

**انقر** على زر SHAKE (الهزّ) في المحاكي لاختيار هواية عشوائياً.

**استخدم** الشعار (أو الزر A في الإصدار الأول من micro:bit) للتأكد من أن الشاشة تصبح فارغة.

--- /task ---

--- task ---

نزّل شيفرتك واختبرها على جهاز micro:bit حقيقي!

[[[download-to-microbit]]]

بعد نقل برنامجك إلى جهاز micro:bit، سيعمل فوراً.

**اختبر:** ينبغي أن ترى أيقونة عشوائية في كل مرة تهز فيها جهاز micro:bit.

--- /task ---

[[[microbit-share]]]

### المشروع الكامل

إذا أردت التحقق من شيفرتك، ستجد [المشروع الكامل هنا](https://makecode.microbit.org/S47133-08356-20146-01355){:target="_blank"}.

### طوّر مشروعك

يمكنك تطوير مشروعك ليصبح أكثر تشويقاً:

+ أضف المزيد من الهوايات لتصبح لديك خيارات أكثر.

تذكّر أن:
  + تضيف شكلاً مختلفاً يظهر لكل نشاط
  + تزيد عدد مجموعات `وإلا إذا` لتتمكن من إضافة المزيد من الأيقونات
  + توسّع نطاق الأرقام العشوائية ليشمل أكثر من ثلاثة أرقام، بما يتناسب مع عدد الهوايات بعد الإضافة
