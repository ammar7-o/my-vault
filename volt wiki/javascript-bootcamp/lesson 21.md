# الدرس 21 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 101 إلى 105 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 101 — DOM Challenge
**الدرس على الموقع:** https://elzero.org/javascript-2021-dom-challenge/

### الكود الموجود في الدرس
هذا الدرس يحتوي على شرائح (Slides) فقط بدون كود

### الشرح بالعربي
هذا الدرس عبارة عن تحدٍّ تطبيقي يُطلب منك تنفيذه بنفسك بعد الدرس السابق، وليس فيه شرح جديد للكود. الفكرة أن تطبّق ما تعلّمته عن الـ DOM: اختيار عناصر الصفحة عبر `document.querySelector` أو `document.getElementById`، ثم التعامل معها عبر تغيير النصوص أو الإضافات أو الحذف والاستماع لأحداث المستخدم. النتيجة المتوقعة أن يظهر لك التحدي على صورة في صفحة الدرس، وتقوم أنت ببناء الكود الذي يحقّق ذلك الشكل والسلوك. اعتبره تمرينًا عمليًا لقياس مدى استيعابك لمفاهيم الـ DOM قبل الانتقال إلى جزء الـ BOM.

## الدرس 102 — What Is BOM ?
**الدرس على الموقع:** https://elzero.org/javascript-2021-what-is-bom/

### الكود الموجود في الدرس
```javascript
/* 
  BOM [Browser Object Model]
  - Introduction
  --- Window Object Is The Browser Window
  --- Window Contain The Document Object
  --- All Global Variables And Objects And Functions Are Members Of Window Object
  ------ Test Document And Console
  - What Can We Do With Window Object ?
  --- Open Window
  --- Close Window
  --- Move Window
  --- Resize Window
  --- Print Document
  --- Run Code After Period Of Time Once Or More
  --- Fully Control The URL
  --- Save Data Inside Browser To Use Later
*/

window.document.title = "Hello JS";
```

### الشرح بالعربي
يشرح هذا الدرس مفهوم الـ BOM أي نموذج كائن المتصفح، وهو البوابة للتعامل مع المتصفح نفسه وليس الصفحة فقط. الكائن الأساسي هنا هو `window` الذي يمثّل نافذة المتصفح، ويحتوي في داخله كائن `document` أي صفحة الويب. كما أن كل المتغيرات والدوال والكائنات المُعرّفة عالميًا في الجافاسكربت تصبح أعضاءً داخل كائن `window`. السطر الوحيد المنفّذ في الكود هو `window.document.title = "Hello JS";` وهو يغيّر عنوان تبويب المتصفح إلى النص «Hello JS» — وملاحظة أن الكود يعمل بدون `window` لأنها ضمنيًا، لكن الدرس يكتبها صراحة لتوضيح العلاقة. كما يذكر التعليق أن الـ BOM يمكننا من فتح النافذة وإغلاقها وتحريكها وتوسيعها وطباعة الصفحة وتنفيذ كود بعد مدة زمنية والتحكم في الـ URL وحفظ بيانات داخل المتصفح لاستخدامها لاحقًا.

## الدرس 103 — Alert, Confirm, Prompt
**الدرس على الموقع:** https://elzero.org/javascript-2021-alert-confirm-prompt/

### الكود الموجود في الدرس
```javascript
/* 
  BOM [Browser Object Model]
  - alert(Message) => Need No Response Only Ok Available
  - confirm(Message) => Need Response And Return A Boolean
  - prompt(Message, Default Message) => Collect Data
*/

// alert("Test");
// console.log("Test");

// let confirmMsg = confirm("Are You Sure?");

// console.log(confirmMsg);

// if (confirmMsg === true) {
//   console.log("Item Deleted");
// } else {
//   console.log("Item Not Deleted");
// }

let promptMsg = prompt("Good Day To You?", "Write Day With 3 Characters");

console.log(promptMsg);
```

### الشرح بالعربي
يعرض هذا الدرس ثلاث دوال أساسية الخاصة بـ BOM للاستماع إلى المستخدم: الأولى `alert` وهي نافذة رسالة بسيط فيها زر موافقة فقط ولا تُرجع شيئًا، والثانية `confirm` وهي نافذة فيها زرّا موافقة ورفض وتُرجع قيمة منطقية `true` أو `false` حسب اختيار المستخدم، والثالثة `prompt` وهي نافذة لجمع بيانات نصية من المستخدم وتأخذ معاملين: رسالة السؤال والقيمة الافتراضية الظاهرة في حقل الكتابة. معظم الأمثلة في الكود معلّقة بعلامة `//` لعرض الطريقة فقط، مثل شرط `if` الذي يطبع «Item Deleted» إذا كان ردّ المستخدم `true`. السطر المنفّذ هو `prompt("Good Day To You?", "Write Day With 3 Characters");` الذي يفتح نافذة سؤال بها نص افتراضي، ثم يخزّن ما كتبه المستخدم في المتغير `promptMsg`. وأخيرًا يطبع المتصفح في وحدة التحكم القيمة التي أدخلها المستخدم، وإن ألغى النافذة سيطبع `null`.

## الدرس 104 — setTimeout and clearTimeout
**الدرس على الموقع:** https://elzero.org/javascript-2021-settimeout-and-cleartimeout/

### الكود الموجود في الدرس
```javascript
/* 
  BOM [Browser Object Model]
  - setTimeout(Function, Timeout, Additional Params)
  - clearTimeout(Identifier)
*/

// setTimeout(function () {
//   console.log("Msg");
// }, 3000);

// setTimeout(sayMsg, 3000);

// function sayMsg() {
//   console.log(`Iam Message`);
// }

// setTimeout(sayMsg, 3000, "Osama", 38);

// function sayMsg(user, age) {
//   console.log(`Iam Message For ${user} Age Is : ${age}`);
// }

let btn = document.querySelector("button");

btn.onclick = function () {
  clearTimeout(counter);
};

function sayMsg(user, age) {
  console.log(`Iam Message For ${user} Age Is : ${age}`);
}

let counter = setTimeout(sayMsg, 3000, "Osama", 38);
```

### الشرح بالعربي
يشرح هذا الدرس دالة `setTimeout` التي تنفّذ دالة معينة بعد مرور مدة زمنية بالميلي ثواني مرة واحدة فقط، وتُكتب كالتالي: الدالة أولًا ثم المدة ثانيًا ثم معاملات إضافية اختيارية تمرر للدالة. ودالة `clearTimeout` التي تُلغي التنفيذ المجدول عبر المعرّف (identifier) الذي تُرجعه `setTimeout`. في الكود يوجد أمثلة معلّقة توضّح تمرير دالة مجهولة أو دالة مُسمّاة أو معاملات إضافية مثل الاسم والعمر. السطر المنفّذ `let counter = setTimeout(sayMsg, 3000, "Osama", 38);` يجدول تنفيذ الدالة `sayMsg` بعد 3 ثوانٍ ويحفظ المعرّف في `counter`. وعند الضغط على الزر عبر `btn.onclick` تُستدعى `clearTimeout(counter)` فتُلغى الرسالة قبل ظهورها. النتيجة المتوقعة: عند فتح الصفحة لا يحدث شيء فورًا، وإذا لم تضغط الزر قبل انتهاء الثلاث ثوانٍ تُطبع الرسالة في الكونسول، أما إذا ضغطت الزر تُلغى ولن تُطبع.

## الدرس 105 — setInterval and clearInterval
**الدرس على الموقع:** https://elzero.org/javascript-2021-setinterval-and-clearinterval/

### الكود الموجود في الدرس
```javascript
/* 
  BOM [Browser Object Model]
  - setInterval(Function, Millseconds, Additional Params)
  - clearInterval(Identifier)
*/

// setInterval(function () {
//   console.log(`Msg`);
// }, 1000);

// setInterval(sayMsg, 1000);

// function sayMsg() {
//   console.log(`Iam Message`);
// }

// setInterval(sayMsg, 1000, "Osama", 38);

// function sayMsg(user, age) {
//   console.log(`Iam Message For ${user} His Age Is: ${age}`);
// }

let div = document.querySelector("div");

function countdown() {
  div.innerHTML -= 1;
  if (div.innerHTML === "0") {
    clearInterval(counter);
  }
}

let counter = setInterval(countdown, 1000);
```

### الشرح بالعربي
يشرح هذا الدرس دالة `setInterval` التي تُنفّذ الدالة المرسلة إليها بشكل متكرر كل مدة زمنية بالميلي ثواني مستمرة ما دام المتصفح مفتوحًا، وتشابه `setTimeout` لكن بفرق أنها تتكرر لا مرة واحدة، وتُكتب: الدالة ثم المدة ثم معاملات إضافية اختيارية. ودالة `clearInterval` التي توقف التكرار عبر المعرّف المُرجَع من `setInterval`. أمثلة التكرار معلّقة في الكود، أمّا الجزء المنفّذ فيبحث عن عنصر `div` في الصفحة ويعرّف دالة `countdown` التي تُنقص الرقم الموجود داخل العنصر واحدًا في كل مرة عبر `div.innerHTML -= 1`، وعندما يصبح المحتوى صفريًا بالضبط تُستدعى `clearInterval(counter)` لإيقاف العدّ. أخيرًا يُشغّل `let counter = setInterval(countdown, 1000);` عدًّا تنازليًا ينقص كل ثانية. النتيجة المتوقعة: عدٌّ تنازلي يظهر داخل عنصر الـ `div` ويبدأ من قيمته الأصلية ويتباطأ كل ثانية حتى يصل إلى صفر ثم يتوقف تمامًا.
