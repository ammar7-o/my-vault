# الدرس 14 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 66 إلى 70 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 66 — Arrow Function Syntax
**الدرس على الموقع:** https://elzero.org/javascript-2021-arrow-function-syntax/

### الكود الموجود في الدرس
```javascript
/* 
  Function
  - Arrow Function
  -- Regular vs Arrow [Param + No Param]
  -- Multiple Lines
*/

let print = function () {
  return 10;
};

let print = () => 10;

let print = function (num) {
  return num;
};

let print = num => num;

let print = function (num1, num2) {
  return num1 + num2;
};

let print = (num1, num2) => num1 + num2;

console.log(print(100, 50));
```

### الشرح بالعربي
يعرض هذا الدرس الفرق بين الدالة العادية (Regular Function) ودالة السهم (Arrow Function) عبر معادلات متكافئة.
الكتابة الأولى تعرّف دالة بدون معاملات تُرجع العدد 10، وتبديلها بـ `() => 10` تعطي النتيجة نفسها مع اختصار كبير.
الكتابة الثانية تعرّف دالة تأخذ معاملًا واحدًا `num` وترجعه كما هو، ودالة السهم المكافئة `num => num` تفعل الشيء ذاته بدون كلمة `return` وقوسين.
الكتابة الثالثة تعرّف دالة بمعاملين تُرجع مجموعهما، ومكافئها `(num1, num2) => num1 + num2`.
ملاحظة: هذه الكتابات المتعددة للاسم `print` مدرجة للمقارنة التعليمية فقط، وتشغيل الملف كما هو سيُسبّب خطأ لتكرار إعلان نفس المتغيّر بـ `let`؛ لذا نُبقي تعريفًا واحدًا عند التجربة.
النتيجة عند استدعاء `print(100, 50)` مع بقاء التعريف الأخير هي طباعة `150` في الكونسول.
القاعدة: عند وجود أقواس المعاملات يُستخدم قوسان للجسم، وعند وجود معامل واحد يمكن حذف الأقواس حوله، وإذا كان جسم الدالة سطرًا واحدًا يمكن حذف القوسين وكلمة `return`.

## الدرس 67 — Scope – Global And Local
**الدرس على الموقع:** https://elzero.org/javascript-2021-scope-global-and-local/

### الكود الموجود في الدرس
```javascript
/* 
  Scope
  - Global And Local Scope
*/

var a = 1;
let b = 2;

function showText() {
  var a = 10;
  let b = 20;
  console.log(`Function - From Local ${a}`);
  console.log(`Function - From Local ${b}`);
}

console.log(`From Global ${a}`);
console.log(`From Global ${b}`);

showText();
```

### الشرح بالعربي
يشرح الدرس الفرق بين النطاق العام (Global Scope) والنطاق المحلي (Local Scope) للمتغيّرات.
خارج الدالة نُعرّف `a = 1` بـ `var` و `b = 2` بـ `let`، وهما متغيّران عامّان يمكن الوصول إليهما من أي مكان.
داخل الدالة `showText` نُعرّف `a = 10` و `b = 20`، وهذه الإعلانات محلية وتُخفي المتغيّرات العامة بنفس الاسم طوال تنفيذ الدالة.
أول سطرين في الكونسول يطبعان قيم المتغيّرات العامة: `From Global 1` ثم `From Global 2`.
بعد ذلك نستدعي `showText()`، فتُطبع القيم المحلية: `Function - From Local 10` ثم `Function - From Local 20`.
القاعدة أن الدالة تبحث أولًا عن المتغيّر داخل نطاقها (المحلي)، فإن لم تجده تعود إلى النطاق العام، والمتغيّر المحلي لا يُرى خارج الدالة التي عُلّق فيها.

## الدرس 68 — Scope – Block
**الدرس على الموقع:** https://elzero.org/javascript-2021-scope-block/

### الكود الموجود في الدرس
```javascript
/* 
  Scope
  - Block Scope [If, Switch, For]
*/

var x = 10;

if (10 === 10) {
  let x = 50;
  console.log(`From If Block ${x}`);
}

console.log(`From Global ${x}`);
```

### الشرح بالعربي
يشرح الدرس النطاق الكتلي (Block Scope) أي نطاق الأقواس المعقوفة `{ }` مثل كتل `if` و `switch` و `for`.
نُعرّف `var x = 10` في النطاق العام، ثم داخل كتلة `if` (الشرط صحيح لأن 10 تساوي 10) نُعرّف `let x = 50`.
المتغيّر المُعلن بـ `let` داخل الكتلة يخص الكتلة فقط، فلا يرى أو يؤثر على المتغيّر العام الذي يحمل الاسم نفسه.
أول طباعة تتم داخل الكتلة فتظهر: `From If Block 50`.
بعد إغلاق الكتلة نطبع من النطاق العام فتظهر: `From Global 10`.
النتيجة إذن أن القيمتين تتشاركان الاسم `x` دون تعارض لأن كل واحدة في نطاق مختلف.
لو استخدمنا `var` داخل الكتلة لكانت القيمة نفسها للعالم لأن `var` لا يحترم حدود الكتلة بل نطاق الدالة أو العام.

## الدرس 69 — Scope – Lexical (Static)
**الدرس على الموقع:** https://elzero.org/javascript-2021-scope-lexical-static/

### الكود الموجود في الدرس
```javascript
/* 
  Scope
  - Lexical Scope

  Search
  - Execution Context
  - Lexical Environment
*/

function parent() {
  let a = 10;

  function child() {
    console.log(a);
    console.log(`From Child ${b}`);

    function grand() {
      let b = 100;
      console.log(`From Grand ${a}`);
      console.log(`From Grand ${b}`);
    }
    grand();
  }
  child();
}
parent();
```

### الشرح بالعربي
يشرح الدرس النطاق المعجمي (Lexical / Static Scope) أي أن الدالة تُحدد نطاقها حسب مكان كتابتها في الكود لا حسب مكان استدعائها.
الدالة `child` مكتوبة داخل `parent`، لذا يرى نطاقها كل ما يخص `parent` والنطاق العام، بينما لا يرى ما هو مكتوب داخل دالة أخرى متداخلة أسفله.
أول سطر في `child` يطبع `a` فتهبط البحث في البيئة المعجمية حتى تجدها في `parent` القيمة 10، فتظهر `10`.
السطر التالي يحاول طباعة `b`، لكن `b` مُعلَّنة داخل `grand` أي داخل دالة فرعية من `child` ولا يظهر لمكان كتابتها الأعلى، فيحدث خطأ `ReferenceError: b is not defined` ويتوقف تنفيذ بقية الكود قبل وصولنا إلى `grand()`.
لو استمر التنفيذ لأعطت `grand` النتيجة الصحيحة لأنها ترى الطرفين: `From Grand 10` و `From Grand 100`.
الخلاصة أن مسار البحث عن المتغيّر يسير دائمًا من الدالة الحالية إلى الدوال المحيطة بها نحو الخارج (_lexical chain_)، ولا يمكن للدالة الأب الوصول إلى متغيّرات دالتها الابنة.

## الدرس 70 — Arrow Function Challenge
**الدرس على الموقع:** https://elzero.org/javascript-2021-arrow-function-challenge/

### الكود الموجود في الدرس
```javascript
/* 
  Function Arrow Challenges
*/

// [1] One Statement In Function
// [2] Convert To Arrow Function
// [3] Print The Output [Arguments May Change]

let names = function () {
  // Parameter ?
  return "???";
};

console.log(names("Osama", "Mohamed", "Ali", "Ibrahim"));
// String [Osama], [Mohamed], [Ali], [Ibrahim] => Done !

/* ================================= */

// [1] Replace ??? In Return Statement To Get The Output
// [2] Create The Same Function With Regular Syntax
// [3] Use Array Inside The Arguments To Get The Output

let myNumbers = [20, 50, 10, 60];

let calc = (one, two, ...nums) => "???";

console.log(calc(10, "???", "???")); // 80
```

### الشرح بالعربي
هذا الدرس تحدي (Challenge) على دوال السهم، والكود المعروض هو البداية التي يجب حلّها.
التحدي الأول: تعديل الدالة `names` لتصبح دالة سهم من سطر واحد تقبل أي عدد من المعاملات باستخدام `...names` (Rest Parameters) وترجع كل اسم محاطًا بالأقواس المربعة مفصولًا بفاصلة، النتيجة المطلوبة: `[Osama], [Mohamed], [Ali], [Ibrahim]`.
يجب أيضًا كتابة نفس الدالة بالصيغة العادية والتأكد من أن `console.log` يطبع المخرج المطلوب مهما تغيّرت الأسماء.
التحدي الثاني: استبدال `"???"` في دالة `calc` بجملة تُرجع مجموع القيم، بحيث تأخذ المعامل الأول `one` والثاني `two` والباقي في مصفوفة `nums` عبر `...nums`.
ثم نستدعي `calc` بتمرير مصفوفة `myNumbers` داخل القيم (عبر `...myNumbers`) لتحصل على المجموع `80` كما يوضح التعليق.
الدالة هنا مكتوبة أصلًا بدالة سهم وجسم تعبير واحد (Expression) فيُرجع ناتج التعبير مباشرة بدون كلمة `return`.
