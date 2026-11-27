# الدرس 34 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 166 إلى 170 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 166 — Generate Infinite Numbers
**الدرس على الموقع:** https://elzero.org/javascript-2021-generate-infinite-numbers/

### الكود الموجود في الدرس
```javascript
/*
  Generators
  - Generate Infinite Numbers
  - Use Return Inside Generators
*/

function* generateNumbers() {
  // yield 1;
  // yield 2;
  // return "A";
  // yield 3;
  // yield 4;
  let index = 0;

  while (true) {
    yield index++;
  }
}

let generator = generateNumbers();

console.log(generator.next());
console.log(generator.next());
console.log(generator.next());
console.log(generator.next());
```

### الشرح بالعربي
هذا الدرس يشرح الدوال المولِّدة (Generators) باستخدام علامة `*` بعد كلمة `function` لتعريف دالة اسمها `generateNumbers`.
التعليقات في البداية توضح الفكرة العامة: كلمة `yield` تُخرج قيمة ثم توقف تنفيذ الدالة مؤقتًا، ولو استخدمنا `return` لأُنهينا الدالة ولن نستطيع المتابعة بعدها.
داخل الدالة نُهيّئ متغيرًا `index` بقيمة 0، ثم ندخل في حلقة `while (true)` لا نهائية تعمل باستمرار.
في كل دورة من الحلقة نُرجع قيمة `yield index++` أي نُخرج قيمة `index` الحالية ثم نزيدها بمقدار واحد.
عند استدعاء الدالة `generateNumbers()` لا يُنفَّذ جسمها مباشرة، بل يُرجع كائنًا (Generator Object) نخزّنه في المتغير `generator`.
الدالة `generator.next()` تستأنف التنفيذ من موضع التوقف وتعيد كائن من الشكل `{value: ..., done: ...}`.
أول استدعاء يطبع `{value: 0, done: false}`، والثاني `{value: 1, done: false}`، ثم `{value: 2}`، ثم `{value: 3}`.
بهذه الطريقة نستطيع توليد أعداد لا نهائية بطلبنا متى شئنا، لأن الحلقة لا تنتي أبدًا ما دمنا لم نطلب قيمة بعد آخر `yield`.

## الدرس 167 — Modules Import And Export
**الدرس على الموقع:** https://elzero.org/javascript-2021-modules-import-and-export/

### الكود الموجود في الدرس

**الملف: index.html**
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link rel="stylesheet" href="main.css" />
    <title>Learn JavaScript</title>
  </head>
  <body>
    <script src="main.js" type="module"></script>
    <script src="app.js" type="module"></script>
  </body>
</html>
```

**الملف: main.js**
```javascript
/*
  Modules
  - Import And Export
*/

let a = 10;
let arr = [1, 2, 3, 4];

function saySomething() {
  return `Something`;
}

export { a, arr, saySomething };
```

**الملف: app.js**
```javascript
import { a, arr, saySomething as s } from "./main.js";

console.log(a);
console.log(arr);
console.log(s());
```

### الشرح بالعربي
هذا الدرس يُدخلنا في عالم الوحدات (Modules) في جافاسكربت، وهي طريقة لتقسيم البرنامج إلى ملفات منفصلة يتشارك منها الكود.
في ملف `index.html` نلاحظ أن السكربتات محمّلة بالخاصية `type="module"`، وهذا شرط أساسي ليعمل `import` و`export` داخل المتصفح.
في ملف `main.js` نُعرّف متغيرًا `a` وعددًا `arr` ودالة `saySomething`، ثم نُصدّرها كلها للخارج بجملة واحدة `export { a, arr, saySomething };`.
الكلمة المفتاحية `export` هي التي تجعل هذه العناصر متاحة لأي ملف آخر يستوردها، فبدونها لن يظهر منها شيء خارج الملف.
في ملف `app.js` نستورد هذه العناصر بجملة `import { ... } from "./main.js"` مع تحديد مسار الملف المصدر بين علامتي تنصيص.
لقطة مهمة: عبارة `saySomething as s` تعني تسمية بديلة (Alias)، أي أننا نستورد الدالة ونسميها `s` بدل اسمها الأصلي، فنستدعيها بالمسمى الجديد.
عند تشغيل الصفحة تطبع الواجهة السجلات: القيمة `10`، ثم المصفوفة `[1, 2, 3, 4]`، ثم نص `Something` الناتج عن استدعاء الدالة.
يجب دائمًا تشغيل صفحات الوحدات عبر خادم محلي (وليس بالنقر على الملف مباشرة) لأن المتصفح يحظر `file://` في وضع Module.

## الدرس 168 — Named vs Default Export And Import All
**الدرس على الموقع:** https://elzero.org/javascript-2021-named-vs-default-export-and-import-all/

### الكود الموجود في الدرس

**الملف: index.html**
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link rel="stylesheet" href="main.css" />
    <title>Learn JavaScript</title>
  </head>
  <body>
    <script src="main.js" type="module"></script>
    <script src="app.js" type="module"></script>
  </body>
</html>
```

**الملف: main.js**
```javascript
/*
  Modules
  - Export Alias
  - Named Export
  - Default Export
  - Import All
*/

let a = 10;
let arr = [1, 2, 3, 4];

function saySomething() {
  return `Something`;
}

export { a as myNumber, arr, saySomething };

export default function () {
  return `Hello`;
}
```

**الملف: app.js**
```javascript
// import elzero, { myNumber, arr, saySomething as s } from "./main.js";

// console.log(myNumber);
// console.log(arr);
// console.log(s());
// console.log(elzero());

import * as all from "./main.js";

console.log(all);

console.log(all.myNumber);
console.log(all.arr);
```

### الشرح بالعربي
هذا الدرس يقارن بين التصدير المُسمّى (Named Export) والتصدير الافتراضي (Default Export)، ويشرح أيضًا استيراد كل ما في الملف دفعة واحدة.
في `main.js` نرى `export { a as myNumber, arr, saySomething };` وهذه تصدير مُسمّى مع تغيير الاسم: المتغير `a` يُصدَّر باسم `myNumber`.
ثم تأتي `export default function () { return \`Hello\`; }` وهي تصدير افتراضي، ولا يُسمح بوجود أكثر من تصدير افتراضي واحد في الملف الواحد.
التصدير الافتراضي يُستورد دون أقواس ومن دون ذكر اسمه، لذلك يوضع أولًا في جملة `import` (كما في السطر المعلّق `import elzero, { ... }`).
في `app.js` السطور الأولى معلّقة كمثال على الطريقة العادية لاستيراد عنصر افتراضي مع عناصر مُسمّاة معًا.
السطر النشط `import * as all from "./main.js";` يجلب كل ما صُدَّر من الملف داخل كائن واحد اسمه `all`.
عند طباعة `all` نحصل على كائن يحوي كل المُصدَّرات (بما فيها `default`)، ثم نصل لأي عنصر عبر `all.myNumber` و`all.arr` و`all.default`.
النتيجة المتوقعة: كائن بالمُصدَّرات ثم قيمة `10` ثم المصفوفة `[1, 2, 3, 4]`.

## الدرس 169 — What Is JSON
**الدرس على الموقع:** https://elzero.org/javascript-2021-what-is-json/

### الكود الموجود في الدرس

**الملف: main.js**
```javascript
/*
  What Is JSON ?
  - JavaScript Object Notation
  - Format For Sharing Data Between Server And Client
  - JSON Derived From JavaScript
  - Alternative To XML
  - File Extension Is .json
  
  Why JSON ?
  - Easy To Use And Read
  - Used By Most Programming Languages And Its Frameworks
  - You Can Convert JSON Object To JS Object And Vice Versa

  JSON vs XML
  ===================================================
  = Text Based Format      = Markup Language        =
  = Lightweight            = Heavier                =
  = Does Not Use Tags      = Using Tags             =
  = Shorter                = Not Short              =
  = Can Use Arrays         = Cannot Use Arrays      =
  = Not Support Comments   = Support Comments       =
  ===================================================
*/
```

**الملف: test.json**
```json
{
  "widget": {
    "debug": "on",
    "window": {
      "title": "Sample Konfabulator Widget",
      "name": "main_window",
      "width": 500,
      "height": 500
    },
    "image": {
      "src": "Images/Sun.png",
      "name": "sun1",
      "hOffset": 250,
      "vOffset": 250,
      "alignment": "center"
    },
    "text": {
      "data": "Click Here",
      "size": 36,
      "style": "bold",
      "name": "text1",
      "hOffset": 250,
      "vOffset": 100,
      "alignment": "center",
      "onMouseUp": "sun1.opacity = (sun1.opacity / 100) * 90;"
    }
  }
}
```

**الملف: test.xml**
```text
<widget>
  <debug>on</debug>
  <window title="Sample Konfabulator Widget">
    <name>main_window</name>
    <width>500</width>
    <height>500</height>
  </window>
  <image src="Images/Sun.png" name="sun1">
    <hOffset>250</hOffset>
    <vOffset>250</vOffset>
    <alignment>center</alignment>
  </image>
  <text data="Click Here" size="36" style="bold">
    <name>text1</name>
    <hOffset>250</hOffset>
    <vOffset>100</vOffset>
    <alignment>center</alignment>
    <onMouseUp>
      sun1.opacity = (sun1.opacity / 100) * 90;
    </onMouseUp>
  </text>
</widget>
```

### الشرح بالعربي
هذا درس نظري يشرح معنى JSON وهو اختصار JavaScript Object Notation، أي ترميز (صيغة) مستوحاة من جافاسكربت.
وظيفته الأساسية أن يكون وسيلة لتبادل البيانات بين الخادم (Server) والعميل (Client)، وامتداد ملفاته `.json`.
أسباب انتشار JSON: سهل القراءة والاستخدام، تدعمه معظم لغات البرمجة وأطر العمل، ويمكن تحويله إلى كائن جافاسكربت والعكس بسهولة.
المقارنة مع XML توضح أن JSON نصّي وخفيف بلا وسوم (Tags) وأقصر ويدعم المصفوفات لكنه لا يدعم التعليقات، بينما XML وسومي وأثقل ويدعم التعليقات ولا يدعم المصفوفات.
في `test.json` نرى نفس البيانات مُمثَّلة ككائن JSON متداخل: كائن `widget` يحوي `window` و`image` و`text` وكلها مفاتيح بين قوسين مزدوجين.
أما `test.xml` فالمحتوى نفسه لكن مكتوب بوسوم مثل `<window>` و`<image>`، ولاحظ أن المصفوفات لا يمكن تمثيلها في XML بنفس السهولة.
ملحوظة من الدرس: الفرق الأساسي بين JSON Object والكائن العادي في جافاسكربت أن JSON ينتهي كل عنصر بفاصلة ما لم يكن الأخير، وكل مفاتيحه بين قوسين مزدوجين `"`، وكل قيمه داخل Square Brackets `[]` في حالة المصفوفات.

## الدرس 170 — JSON Syntax And Compare With JS Object
**الدرس على الموقع:** https://elzero.org/javascript-2021-json-syntax-and-compare-with-js-object/

### الكود الموجود في الدرس

**الملف: main.js**
```javascript
/*
  JSON Syntax
  - Data Added Inside Curly Braces {  }
  - Data Added With Key : Value
  - Key Should Be String Wrapped In Double Quotes
  - Data Separated By Comma
  - Square Brackets [] For Arrays
  - Curly Braces {} For Objects 

  Available Data Types
  - String
  - Number
  - Object
  - Array
  - Boolean Values
  - null
*/
```

**الملف: test.json**
```json
{
  "string": "Elzero",
  "number": 100,
  "object": { "EG": "Giza", "KSA": "Riyadh" },
  "array": ["HTML", "CSS", "JS"],
  "boolean": true,
  "null": null
}
```

### الشرح بالعربي
هذا الدرس يشرح صياغة JSON (Syntax) ويقارنها بالكائن العادي في جافاسكربت.
القواعد المذكورة في التعليبات: البيانات توضع داخل أقواس `{ }`، وكل عنصر على صورة `Key : Value`، والمفتاح إلزاميًا نص (String) محاط بقوسين مزدوجين `"`، والعناصر تُفصل بفاصلة `,`.
الأقواس المربعة `[]` للمصفوفات، والأقواس المعقوفة `{ }` للكائنات.
أنواع البيانات المسموح بها في JSON: نص String، رقم Number، كائن Object، مصفوفة Array، قيمة منطقية Boolean، و `null` فقط (لا توجد دوال ولا `undefined` ولا مساحات عمل في الاسم).
في `test.json` نرى مثالًا عمليًا: مفتاح `string` قيمته نص `Elzero`، ومفتاح `number` قيمته `100`.
ثم `object` كائن متداخل فيه مفتاحان `EG` و`KSA`، و`array` مصفوفة فيها ثلاثة عناصر نصية.
أخيرًا `boolean` قيمته `true` و`null` قيمته `null`.
النتيجة: ملف JSON صالح يُقرأ في أي لغة، وإذا حاولنا وضع علامة تعليق أو مفتاح بدون علامات تنصيص فسيفشل التحليل `JSON.parse`.
