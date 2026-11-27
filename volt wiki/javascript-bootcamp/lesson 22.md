# الدرس 22 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 106 إلى 110 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 106 — Window Location Object
**الدرس على الموقع:** https://elzero.org/javascript-2021-window-location-object/

### الكود الموجود في الدرس
```javascript
/* 
  BOM [Browser Object Model]
  - location Object
  --- href Get / Set [URL || Hash || File || Mail]
  --- host
  --- hash
  --- protocol
  --- reload()
  --- replace()
  --- assign()
*/

console.log(location);
console.log(location.href);

// location.href = "https://google.com";
// location.href = "/#sec02";
// location.href = "https://developer.mozilla.org/en-US/docs/Web/JavaScript#reference";

// console.log(location.host);
// console.log(location.hostname);

// console.log(location.protocol);

// console.log(location.hash);
```

### الشرح بالعربي
يبدأ الكود بتعليقة توضيحية تذكر أن الدرس يخص كائن `location` في نموذج BOM، وأن منه خصائص مثل `href` للقراءة والكتابة، و`host` و`hash` و`protocol`، ودوال مثل `reload()` و`replace()` و`assign()`.
ثم يطبع `console.log(location)` لعرض الكائن كاملًا في وحدة التحكم بمعلومات الرابط الحالي.
وبعده يطبع `location.href` لعرض نص الرابط الحالي فقط كقيمة نصية.
الأسطر التي بعدها كلها معلّقة (commented) ولا تعمل عند التشغيل، وهي أمثلة: تغيير `location.href` للانتقال إلى جوجل، أو الانتقال إلى مُعرِّف `#sec02` في نفس الصفحة، أو الانتقال إلى صفحة في موقع MDN.
كما توجد أمثلة معلّقة لطباعة `location.host` و`location.hostname` و`location.protocol` و`location.hash` لقراءة أجزاء الرابط المختلفة.
النتيجة المتوقعة عند التشغيل: طباعتان في الكونسول فقط — كائن `location` ثم قيمة الرابط الحالي — دون أي انتقال لصفحة أخرى.
الدرس يهدف للتعرّف على كيفية قراءة وتعديل رابط الصفحة من خلال الجافاسكريبت.

## الدرس 107 — Window Open And Close
**الدرس على الموقع:** https://elzero.org/javascript-2021-window-open-and-close/

### الكود الموجود في الدرس
```javascript
/* 
  BOM [Browser Object Model]
  - open(URL [Opt], Window Name Or Target Attr [Opt], Win Features [Opt], History Replace [Opt])
  - close()
  - Window Features
  --- left [Num]
  --- top [Num]
  --- width [Num]
  --- height [Num]
  --- menubar [yes || no]

  Search
  - Window.Open Window Features
*/

setTimeout(function () {
  window.open("", "_self", "", false);
}, 2000);

setTimeout(function () {
  window.open("https://google.com", "_blank", "width=400,height=400,left=200,top=10");
}, 2000);
```

### الشرح بالعربي
تشرح التعليقة أولاً توقيع دالة `window.open` بأربع معاملات اختيارية: الرابط، واسم النافذة أو قيمة `target`، وميزات النافذة، وهل يتم استبدال سجل التاريخ.
وتذكر أيضًا دالة `close()` لمغلقة النوافذ، وميزات النافذة مثل `left` و`top` و`width` و`height` و`menubar`.
في أول `setTimeout` ينتظر ثانيتين ثم يستدعي `window.open("", "_self", "", false)` لفتح صفحة فارغة داخل نفس النافذة الحالية (وهذا النمط يُستخدم لإفراغ النافذة أو تجهيزها للإغلاق).
في ثاني `setTimeout` ينتظر ثانيتين أيضًا ثم يفتح موقع جوجل في تبويب جديد `"_blank"` بنافذة لها مقاس 400×400 وموضع `left=200` و`top=10`.
النتيجة المتوقعة: بعد ثانيتين من فتح الصفحة تظهر نافذة جديدة مقفلة الحجم والمواضع تحمل موقع جوجل.
قد يتداخل التنفيذ لأن المؤقتين يعملان تقريبًا في الوقت نفسه، والدرس يهدف لتوضيح طريقة فتح وإغلاق النوافذ من الجافاسكريبت.

## الدرس 108 — Window History Object
**الدرس على الموقع:** https://elzero.org/javascript-2021-window-history-object/

### الكود الموجود في الدرس
```javascript
/* 
  BOM [Browser Object Model]
  - History API
  --- Properties
  ------ length
  --- Methods
  ------ back()
  ------ forward()
  ------ go(Delta) => Position In History

  Search [For Advanced Knowledge]
  - pushState() + replaceState()
*/

console.log(history);
```

### الشرح بالعربي
تشرح التعليقة أن الكائن `history` جزء من واجهة BOM ويتولى سجل تصفح المتصفح (History API).
يذكر أن منه خاصية واحدة رئيسية هي `length` التي تعرض عدد الصفحات في سجل التصفح.
ويذكر ثلاث دوال: `back()` للرجوع للصفحة السابقة، و`forward()` للانتقال للصفحة التالية، و`go(Delta)` للانتقال إلى موضع محدد في السجل (رقم موجب للأمام ورقم سالب للخلف).
كما يشير إلى دالتين للمستوى المتقدم هما `pushState()` و`replaceState()` للتعامل مع سجل التاريخ دون إعادة تحميل الصفحة.
السطر الوحيد المنفّذ هو `console.log(history)` الذي يطبع كائن التاريخ كاملًا في وحدة التحكم.
النتيجة المتوقعة: عرض كائن `history` في الكونسول يحوي الخاصيات والدوال المذكورة.
الدرس تعريفي غالبًا بلا منطق تنفيذي إضافي.

## الدرس 109 — Scroll, ScrollTo, ScrollBy, Focus, Print, Stop
**الدرس على الموقع:** https://elzero.org/javascript-2021-scroll-scrollto-scrollby-focus-print-stop/

### الكود الموجود في الدرس
```javascript
/* 
  BOM [Browser Object Model]
  - stop()
  - print()
  - focus()
  - scrollTo(x, y || Options)
  - scroll(x, y || Options)
  - scrollBy(x, y || Options)
*/

// let myNewWindow = window.open("https://google.com", "", "width=500,height=500");

// window.scrollTo({
//   left: 500,
//   top: 200,
//   behavior: "smooth"
// });
```

### الشرح بالعربي
تشرح التعليقة قائمة من دوال كائن `window`: `stop()` لإيقاف تحميل الصفحة، و`print()` لفتح نافذة طباعة الصفحة، و`focus()` لإعطاء التركيز للنافذة.
ثم تذكر ثلاث دوال للتمرير: `scrollTo(x, y)` للانتقال إلى إحداثيات محددة، و`scroll(x, y)` بنفس الغرض تقريبًا، و`scrollBy(x, y)` للتمرير بالنسبة إلى موضع التمرير الحالي بمقدار معيّن.
كل الأسطر التنفيذية في هذا الدرس معلّقة: أول سطر كان سيفتح موقع جوجل في نافذة بعرض 500 وارتفاع 500.
والسطر الثاني `window.scrollTo` كان سيفتح التمرير بسلاسة إلى موضع `left: 500` و`top: 200` باستخدام خيار `behavior: "smooth"`.
النتيجة المتوقعة عند التشغيل: لا يحدث شيء على الشاشة لأن الكود كله تعليقات، والدرس يوثّقي للمفاهيم أكثر منه لتطبيق فعلي.

## الدرس 110 — Scroll To Top Using ScrollY Practice
**الدرس على الموقع:** https://elzero.org/javascript-2021-scroll-to-top-using-scrolly-practice/

### الكود الموجود في الدرس
```javascript
/* 
  BOM [Browser Object Model]
  - Practice => Scroll To Top
  - scrollX [Alias => PageXOffset]
  - scrollY [Alias => PageYOffset]
*/

// console.log(window.scrollX === window.pageXOffset);

let btn = document.querySelector("button");

window.onscroll = function () {
  if (window.scrollY >= 600) {
    btn.style.display = "block";
  } else {
    btn.style.display = "none";
  }
};

btn.onclick = function () {
  window.scrollTo({
    left: 0,
    top: 0,
    behavior: "smooth",
  });
};
```

### الشرح بالعربي
تشرح التعليقة أن هذا تمرين عملي للعودة إلى أعلى الصفحة، وأن `scrollX` و`scrollY` تكافئان `pageXOffset` و`pageYOffset` على الترتيب.
أول سطر (معلّق) كان سيتحقق من تساوي `window.scrollX` مع `window.pageXOffset` في الكونسول.
ثم يجلب الكود زر الصفحة الأول بـ `document.querySelector("button")` ويحفظه في المتغير `btn`.
يعرّف بعدها معالج `window.onscroll` الذي يعمل عند كل تمرير في الصفحة: إذا كانت `window.scrollY` (موضع التمرير الرأسي) 600 بكسل أو أكثر يظهر الزر بجعل `display` تساوي `block`، وإلا يخفيه بجعلها `none`.
وهذا يعني أن الزر لا يظهر إلا بعد نزول المستخدم 600 بكسل إلى الأسفل.
ثم يعرّف `btn.onclick` لتحديد ما يحدث عند النقر: يستدعي `window.scrollTo` بخصائص `left: 0` و`top: 0` مع `behavior: "smooth"` للعودة إلى أعلى الصفحة بحركة سلسة.
النتيجة المتوقعة: عند التمرير للأسفل يظهر زر عائم، وعند الضغط عليه ينزلق الموقع بسلاسة إلى البداية، ويخفى الزر مجددًا لأن `scrollY` يصبح أقل من 600.
