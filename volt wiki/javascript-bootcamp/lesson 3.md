# الدرس 3 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 11 إلى 15 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 11 — Variables Introduction
**الدرس على الموقع:** https://elzero.org/javascript-2021-variables-introduction/

### الكود الموجود في الدرس
```javascript
/*
  Variables Intro
  - What Is Variable ?
  - Why We Use Variables ?
  - Declare A Variable And Use
  - Syntax ( Keyword | Variable Name | Assignment Operator | Variable Value )
  - Variable Without Var
  - Multiple Variables In The Same Line
  - Id And Global Variable
  - Loosely Typed vs Strongly Typed
*/

var user = "Sayed";
console.log(user);
```

### الشرح بالعربي
في هذا الدرس نتعرّف على فكرة "المتغير" (Variable)، وهو بمثابة صندوق نضع فيه قيمة ونعطي الصندوق اسمًا لنستدعيه لاحقًا. الكتلة الأولى بين `/* */` هي تعليق لا يُنفَّذ، وتلخّص أفكار الدرس مثل معنى المتغير وسبب استخدامه وصيغة إنشائه. أما السطر `var user = "Sayed";` فهو إنشاء متغير بالكلمة المفتاحية `var`، حيث `user` هو اسم المتغير، وعلامة `=` هي معامل الإسناد، و`"Sayed"` هي القيمة المخزّنة. بعد ذلك يأتي السطر `console.log(user);` ليطبع قيمة المتغير في لوحة التحكم (Console) داخل المتصفح. النتيجة المتوقعة عند التشغيل هي ظهور كلمة `Sayed` في الكونسول. والمتغيرات في جافاسكربت "ضعيفة النوع" أي لا نشترط تحديد نوع القيمة عند الإعلان عنه.

## الدرس 12 — Identifiers Name Conventions And Rules
**الدرس على الموقع:** https://elzero.org/javascript-2021-identifiers-name-conventions-and-rules/

### الكود الموجود في الدرس
```javascript
/*
  Identifiers
  - Name Conventions And Rules
  - Reserved Words
*/

var userName = "Sayed";

console.log(userName);
```

### الشرح بالعربي
الدرس يتحدّث عن "المعرّفات" (Identifiers) أي أسماء المتغيرات التي نخترعها بأنفسنا، وما هي القواعد والاصطلاحات المتّبعة عند تسميتها، إضافةً إلى الكلمات المحجوزة (Reserved Words) التي لا يجوز استخدامها كأسماء. التعليق بين `/* */` يوضّح هذه المحاور دون أن يُنفَّذ. السطر `var userName = "Sayed";` يُنشئ متغيرًا اسمه `userName` ويخزّن فيه النص `Sayed`. لاحظ أسلوب التسمية `camelCase` حيث يبدأ الاسم بحرف صغير وكل كلمة تالية تبدأ بحرف كبير. السطر `console.log(userName);` يطبع قيمة المتغير. النتيجة المتوقعة عند التشغيل هي ظهور `Sayed` في الكونسول، والهدف من الدرس تعلّم اختيار أسماء واضحة وصحيحة للمتغيرات.

## الدرس 13 — Var, Let, Const Compare
**الدرس على الموقع:** https://elzero.org/javascript-2021-var-let-const-compare/

### الكود الموجود في الدرس
```javascript
/*
  Var
  - Redeclare (Yes)
  - Access Before Declare (Undefined)
  - Variable Scope Drama [Added To Window] ()
  - Block Or Scope Function

  Let
  - Redeclare (No => Error)
  - Access Before Declare (Error)
  - Variable Scope Drama ()
  - Block Or Scope Function

  Const
  - Redeclare (No => Error)
  - Access Before Declare (Error)
  - Variable Scope Drama ()
  - Block Or Scope Function
*/

```

### الشرح بالعربي
هذا الدرس مقارنة نظرية بين الطرق الثلاث للإعلان عن المتغيرات: `var` و`let` و`const`، والكود هنا عبارة عن تعليق فقط يشرح الفروق دون تنفيذ فعلي. بالنسبة لـ`var` نستطيع إعادة الإعلان عن نفس الاسم من جديد، وعند استخدام المتغير قبل الإعلان عنه نحصل على القيمة `undefined` بدل خطأ، كما أنه يُضاف إلى الكائن العام `window`. أما `let` فلا نستطيع إعادة الإعلان عنه، ويظهر خطأ عند استخدامه قبل الإعلان، ولا يُضاف إلى `window`. وبالنسبة لـ`const` فالقواعد مشابهة لـ`let` من ناحية منع الإعادة والخطأ عند الاستخدام المبكر، لكنه مخصّص للقيم الثابتة التي لا نعيد إسنادها. الفكرة الأساسية أن الجميع يتشاركون في نطاق الكتلة (Block Scope) والوصول داخل الدوال، والخلاف في التفاصيل المذكورة أعلاه.

## الدرس 14 — String Syntax And Characters Escape Sequences
**الدرس على الموقع:** https://elzero.org/javascript-2021-string-syntax-and-characters-escape-sequences/

### الكود الموجود في الدرس
```javascript
/*
  String Syntax + Character Escape Sequences
  \ Escape + Line Continue
  \n
*/

console.log('Elzero Web "School"');
console.log("Elzero Web 'School'");
console.log("Elzero Web \"School\"");
console.log('Elzero \\ Web \'School\'');
console.log("Elzero \
Web \
School");
console.log("Elzero\nWeb\nSchool");
```

### الشرح بالعربي
الدرس يشرح صيغة النصوص (Strings) وكيفية كتابة الرموز الخاصة داخلها باستخدام الشرطة المائلة العكسية `\`. في السطر الأول نضع علامات الاقتباس المزدوجة داخل نص محاط بعلامات فردية دون مشكلة، وفي السطر الثاني العكس. أما السطران الثالث والرابع فيعرضان "التخطي" (Escape) باستخدام `\"` لإظهار اقتباس مزدوج و`\'` لإظهار اقتباس فردي و`\\` لإظهار شرطة عكسية واحدة. السطر الخامس يوضّح "متابعة السطر" (Line Continue) حيث تكتب `\` في نهاية السطر لتكمل النص على السطر التالي دون إدخال فاصل فعلي. السطر الأخير يستخدم `\n` لإضافة سطر جديد فعلي داخل النص. النتيجة المتوقعة طباعة ستة أسطر في الكونسول، بعضها فيه علامات اقتباس ظاهرة وبعضها موزّع على عدّة أسطر.

## الدرس 15 — Concatenation
**الدرس على الموقع:** https://elzero.org/javascript-2021-concatenation/

### الكود الموجود في الدرس
```javascript
/*
  Concatenation
*/

let a = "We Love";
let b = "JavaScript";

document.write(a + " " + b);

console.log(a, b);
```

### الشرح بالعربي
الدرس مخصّص لعملية "دمج النصوص" (Concatenation) أي ضم نص إلى نص باستخدام العلامة `+`. السطر `let a = "We Love";` يُنشئ متغيرًا `a` ويخزّن فيه النص `We Love`، والسطر `let b = "JavaScript";` يُنشئ متغيرًا `b` ويخزّن فيه النص `JavaScript`. ثم نجد `document.write(a + " " + b);` التي تدمج قيمة `a` مع مسافة فارغة `" "` مع قيمة `b`، وتكتب النتيجة مباشرة داخل صفحة المتصفح. وأخيرًا `console.log(a, b);` تطبع المتغيرين في الكونسول مفصولين بمسافة تلقائية. النتيجة المتوقعة: ظهور `We Love JavaScript` في الصفحة، وظهور القيمتين في الكونسول. لاحظ أن المسافة بين النصين في `document.write` جاءت من نص فارغ أضفناه يدويًا.
