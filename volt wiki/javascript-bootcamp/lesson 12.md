# الدرس 12 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 56 إلى 60 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 56 — Loop Challenge
**الدرس على الموقع:** https://elzero.org/javascript-2021-loop-challenge/

### الكود الموجود في الدرس
```javascript
/* 
  Loop Challenge
*/

let myAdmins = ["Ahmed", "Osama", "Sayed", "Stop", "Samera"];
let myEmployees = ["Amgad", "Samah", "Ameer", "Omar", "Othman", "Amany", "Samia", "Anwar"];

document.write(`<div>We Have X Admins</div>`);
```

### الشرح بالعربي
هذا الدرس عبارة عن تحدي تطبيقي على الحلقات (Loops). يتم تعريف مصفوفتين: المصفوفة الأولى `myAdmins` تحتوي على أسماء المديرين، ويوجد بينهم عنصر نصي هو "Stop" يُستخدم كعلامة نهاية (كما في حلقة `do while` مع `prompt`). المصفوفة الثانية `myEmployees` تحتوي على أسماء الموظفين. المطلوب في التحدي استخدام حلقة مثل `for` للمرور على مصفوفة المديرين، وعند الوصول إلى العنصر "Stop" يتم إيقاف الحلقة باستخدام `break`، ثم الانتقال لمصفوفة الموظفين لاستخراج مدير لكل قسم. الكود هنا يعرض فقط عبر `document.write` عنواناً داخل عنصر `div` نصه "We Have X Admins"، حيث سيتم لاحقاً استبدال حرف X بعدد المديرين الفعليين قبل علامة "Stop" (وهي 3: Ahmed وOsama وSayed). عند التشغيل يظهر في الصفحة: We Have 3 Admins.

## الدرس 57 — Function Intro And Basic Usage
**الدرس على الموقع:** https://elzero.org/javascript-2021-function-intro-and-basic-usage/

### الكود الموجود في الدرس
```javascript
/* 
  Function
  - What Is Function ?
  - User-Defined vs Built In
  - Syntax + Basic Usage
  - Example From Real Life
  - Parameter + Argument
  - Practical Example
*/

function sayHello(userName) {
  console.log(`Hi ${userName}`);
}

sayHello("Osama");
sayHello("Sayed");
sayHello("Ali");
```

### الشرح بالعربي
هذا الدرس تمهيد للدوال (Function). الدالة هي كتلة كود مُسماة نُعرّفها مرة واحدة ونستخدمها متى شئنا؛ هناك دوال مدمجة (Built-in) مثل `console.log` ودوال يُعرّفها المستخدم (User-Defined) مثل هذه. هنا نُعرّف دالة باسم `sayHello` تأخذ معامل (Parameter) اسمه `userName`، وجسم الدالة يطبع في الكونسول جملة "Hi " متبوعة بالاسم الممرر. ثم نستدعي الدالة ثلاث مرات ونمرر لها قيماً مختلفة (Arguments): "Osama" ثم "Sayed" ثم "Ali". عند التشغيل يُطبع في الكونسول: Hi Osama ثم Hi Sayed ثم Hi Ali. الفائدة أنك بدل تكرار كود الطباعة كل مرة تكتفي باستدعاء الدالة وتغيير القيمة المُمررة فقط.

## الدرس 58 — Function Advanced Example
**الدرس على الموقع:** https://elzero.org/javascript-2021-function-advanced-example/

### الكود الموجود في الدرس
```javascript
/* 
  Function Advanced Examples
*/

function sayHello(userName, age) {
  if (age < 20) {
    console.log(`App is Not Suitable For You`);
  } else {
    console.log(`Hello ${userName} Your Age is ${age}`);
  }
}

sayHello("Osama", 38);
sayHello("Sayed", 40);
sayHello("Ali", 18);

function generateYears(start, end, exclude) {
  for (let i = start; i <= end; i++) {
    if (i === exclude) {
      continue;
    }
    console.log(i);
  }
}

generateYears(1982, 2021, 2020);
```

### الشرح بالعربي
الدرس يُظهر أمثلة متقدمة على استخدام الدوال. المثال الأول: دالة `sayHello` تأخذ اسمين وهما `userName` و`age`، وتتحقق داخلها عبر `if` من أن العمر أقل من 20؛ إذا كان كذلك تطبع "App is Not Suitable For You" (التطبيق غير مناسب لك)، وإلا تطبع تحية مع الاسم والعمر. عند الاستدعاء بثلاث قيم: "Osama" بعمر 38 و"Sayed" بعمر 40 يُطبع لهما التحية، أما "Ali" بعمر 18 فيُطبع له رسالة عدم الملاءمة. المثال الثاني: دالة `generateYears` تأخذ سنة بداية وسنة نهاية وسنة مستثناة، وتجعل حلقة `for` تعد من بداية إلى نهاية، وتتخطى السنة المستثناة بجملة `continue` دون إيقاف الحلقة. عند استدعائها من 1982 إلى 2021 مع استثناء 2020 تطبع كل السنوات في الكونسول ما عدا 2020. الفكرة الأساسية أن الدالة تجعل الكود قابلاً لإعادة الاستخدام وتقبل معاملات متعددة تُستخدم داخل منطقها.

## الدرس 59 — Function Return Statement And Use Cases
**الدرس على الموقع:** https://elzero.org/javascript-2021-function-return-statement-and-use-cases/

### الكود الموجود في الدرس
```javascript
/* 
  Function
  - Return
  - Automatic Semicolon Insertion [No Line Terminator Allowed]
  - Interrupting
*/

function generate(start, end) {
  for (let i = start; i <= end; i++) {
    if (i === 15) {
      return `Interrupting`;
    }
    console.log(i);
  }
}

generate(10, 20);
```

### الشرح بالعربي
هذا الدرس يشرح جملة `return` في الدوال. جملة `return` تُعيد قيمة من الدالة إلى المكان الذي تم استدعاؤها منه، وعندما تُنفَّذ تتوقف الدالة فوراً عن العمل (Interrupting) فلا يُنفَّذ أي كود بعدها. هنا الدالة `generate` تأخذ رقماً للبداية ورقم للنهاية، وتجعل حلقة `for` تطبع الأرقام واحداً بعد آخر في الكونسول. لكن عند وصول العدد إلى 15 يتم تنفيذ `return` مع النص "Interrupting"، فتتوقف الحلقة والدالة معاً. عند الاستدعاء `generate(10, 20)` يطبع في الكونسول الأرقام 10 ثم 11 ثم 12 ثم 13 ثم 14 فقط، ثم تتوقف عند 15 ويعود القيمة "Interrupting" (ولم يتم طباعتها لأن الاستدعاء لم يطبع قيمة الـ return). ملاحظة أخرى في الشرائح: عند كتابة `return` لا يمكن وضع نهاية السطر مباشرة بعدها في نفس الجملة (No Line Terminator Allowed)؛ أي لا نكتب كوداً بعد `return` في السطر نفسه، وإلا يحصل خطأ أو سلوك غير متوقع بسبب إدراج الفاصلة المنقوطة تلقائياً.

## الدرس 60 — Function Default Parameters
**الدرس على الموقع:** https://elzero.org/javascript-2021-function-default-parameters/

### الكود الموجود في الدرس
```javascript
/* 
  Function
  - Default Function Parameters
  - Function Parameters Default [Undefined]
  - Old Strategies [Condition + Logical Or]
  - ES6 Method
*/

function sayHello(username = "Unknown", age = "Unknown") {
  // if (age === undefined) {
  //   age = "Unknown";
  // }
  // age = age || "Unknown";
  return `Hello ${username} Your Age Is ${age}`;
}

console.log(sayHello());
```

### الشرح بالعربي
هذا الدرس يشرح القيم الافتراضية للمعاملات (Default Parameters). عند استدعاء دالة دون تمرير قيمة لمعامل ما، تكون قيمته الافتراضية `undefined`. في الطريقة القديمة كان يتم التعامل مع ذلك بشروط مثل `if (age === undefined)` أو باستخدام المعامل المنطقي OR مثل `age = age || "Unknown"` لوضع قيمة بديلة؛ وكلاهما موجود هنا كمعلّق في الكود. أما في طريقة ES6 الحديثة فنعطي قيمة افتراضية مباشرة عند تعريف الدالة: `username = "Unknown"` و`age = "Unknown"`، فإن لم تمرَّر قيم يستخدم القيم الافتراضية تلقائياً. الدالة `sayHello` تُعيد جملة ترحيب تحتوي الاسم والعمر. عند استدعاء `sayHello()` دون أي معاملات وتشغيل الكود يطبع في الكونسول: Hello Unknown Your Age Is Unknown.
