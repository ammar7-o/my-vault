# الدرس 2 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 6 إلى 10 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 6 — Comments And Bad Practice
**الدرس على الموقع:** https://elzero.org/javascript-2021-comments-and-bad-practice/

### الكود الموجود في الدرس
```javascript
// Wait The Window To Load
window.onload = function () {
  // Single Line Comment
  document.querySelector("h1").style.color = "Blue"; // Single Line Comment
};

// Single Line Comment
// Single Line Comment
// Single Line Comment

/* Single Line Comment */

/* 
  1
  2
  3
  4
  5
*/

// Ctrl + /
```

### الشرح بالعربي
يشرح هذا الدرس التعليقات (Comments) في جافاسكربت وكيفية كتابتها بأسلوبين: التعليق من سطر واحد يبدأ بـ `//`، والتعليق متعدد الأسطر يبدأ بـ `/*` وينتهي بـ `*/`. التعليقات لا يتنفيذها المتصفح إطلاقًا، وإنما تُستخدم لتوثيق الكود أو شرحه أو تعطيله مؤقتًا. السطر `window.onload = function () { ... }` ينتظر اكتمال تحميل عناصر الصفحة أولًا ثم ينفذ ما بداخله: يغيّر لون عنصر `h1` إلى الأزرق باستخدام `document.querySelector`. وأخيرًا يوضح الدرس اختصار لوحة المفاتيح `Ctrl + /` لتعليق أو إلغاء تعليق الأسطر المحددة بسرعة، وهو من أفضل الممارسات (Best Practices) أثناء البرمجة.

## الدرس 7 — Output To Screen
**الدرس على الموقع:** https://elzero.org/javascript-2021-output-to-screen/

### الكود الموجود في الدرس
```javascript
/* 
  Output To Screen
  - window.alert()
  - document.write()
  - console.log()

  Syntax
*/

window.alert("Hello From JS File");

document.write("<h1>Hello <span>Page</span></h1>");

console.log("Hello From JS File");
```

### الشرح بالعربي
يعرض هذا الدرس الطرق الأساسية الثلاث لإخراج (عرض) النتائج من جافاسكربت على الشاشة. الأولى `window.alert()` تُظهر نافذة منبثقة (Popup) تحتوي النص ويجب على المستخدم إغلاقها لتختفي. الثانية `document.write()` تكتب النص مباشرة داخل صفحة HTML، ويمكنها كتابة وسوم HTML مثل عنوان `<h1>` و`<span>` فتظهر كعناصر حقيقية في الصفحة. الثالثة `console.log()` تطبع النص في وحدة تحكم المتصفح (Console) وهي الطريقة الأكثر استخدامًا من المطورين للتصحيح، لأنها لا تزعج مستخدم الصفحة. النتيجة المتوقعة: نافذة تنبيه أولًا، ثم عنوان كبير في الصفحة، ثم نفس الرسالة في الكونسول.

## الدرس 8 — Console Methods And Styling And Web API
**الدرس على الموقع:** https://elzero.org/javascript-2021-console-methods-and-styling-and-web-api/

### الكود الموجود في الدرس
```javascript
/* 
  Console Methods
  - log
  - error
  - table

  Web API

  Styling Console
  - Directive %c
*/

console.log("Log");
console.error("Error");
console.table(["Osama", "Ahmed", "Sayed"]);

console.log("Hello From %cJS %cFile", "color: red; font-size: 40px", "color: blue; font-size: 40px");
```

### الشرح بالعربي
يشرح الدرس بعض دوال الكونسول المتقدمة: `console.log()` لطباعة رسالة عادية، و`console.error()` لطباعة رسالة خطأ باللون الأحمر مع أيقونة تنبيه داخل الكونسول، و`console.table()` لعرض المصفوفة على شكل جدول منظم يسهل قراءته. كما يُعرِّف الدرس Web API وهي واجهات برمجية يوفرها المتصفح لجافاسكربت للتفاعل مع عناصر الصفحة والنظام. وأخيرًا التنسيق داخل الكونسول باستخدام العبارة الإرشادية `%c` (Directive): كل `%c` في النص تستبدل بالنمط CSS الذي يليها، فتظهر كلمة "JS" بالأحمر والحجم 40 بكسل وكلمة "File" باللون الأزرق والحجم 40 بكسل.

## الدرس 9 — What Is ECMAScript ?
**الدرس على الموقع:** https://elzero.org/javascript-2021-what-is-ecmascript/

### الكود الموجود في الدرس
```javascript
/* 
  ES6
*/

var myName = "Osama";

console.log("Hello " + myName);
console.log(`Hello ${myName}`);
```

### الشرح بالعربي
يوضح الدرس معنى ECMAScript وهو المعيار الذي وُضعت عليه لغة جافاسكربت، وتطور الإصدارات مثل إصدار ES6 الذي جاء بتحسينات كثيرة. الكود العملي يعرّف متغيرًا باسم `myName` ويعطيه قيمة نصية "Osama". السطر الأول يعرض التحية بأسلوب دمج النصوص القديم باستخدام علامة الجمع `+`. السطر الثاني يستخدم Template Literals من ES6، أي كتابة النص داخل علامة backtick، وإدراج المتغير داخل `${}`، وتعطي نفس النتيجة "Hello Osama" ولكن بطريقة أنظف وأسهل عند دمج عدة متغيرات. ويُذكر في الدرس أن الموقع المرجعي للمعيار هو ECMA International، وأداة Babel لتحويل الكود الحديث إلى كود يفهمه كل المتصفحات.

## الدرس 10 — Data Types And typeof Operator
**الدرس على الموقع:** https://elzero.org/javascript-2021-data-types-and-typeof-operator/

### الكود الموجود في الدرس
```javascript
/*
  Data Types Intro
  - String
  - Number
  - Array => Object
  - Object
  - Boolean
*/

console.log("Osama Mohamed");
console.log(typeof "Osama Mohamed");
console.log(typeof 5000);
console.log(typeof 5000.99);
console.log(typeof [10, 15, 17]);
console.log(typeof { name: "Osama", age: 17, country: "Eg" });
console.log(typeof true);
console.log(typeof false);
console.log(typeof undefined);
console.log(typeof null);
```

### الشرح بالعربي
يعرّف هذا الدرس أنواع البيانات الأساسية في جافاسكربت: النصوص (String)، والأرقام (Number) سواء صحيحة أو عشرية، والمصفوفات (Array) التي هي نوع من الأוביكتات، والأוביكتات (Object)، والقيم المنطقية (Boolean). ثم يشرح عامل `typeof` الذي يُرجع نوع البيانات كنص، فتظهر النتائج في الكونسول: "string" للنص وللمصفوفة والـ object، و"number" للعدد 5000 وللعشرى 5000.99، و"boolean" لـ true وfalse. ملاحظة مهمة: المصفوفة `[10, 15, 17]` يُظهرها `typeof` كـ "object" لأنها في الأساس كائن، وقيمة `undefined` تظهر كـ "undefined"، أما `null` فتظهر بشكل مفاجئ كـ "object" وهي خاصية تاريخية معروفة في جافاسكربت لا داعي للقلق منها الآن.
