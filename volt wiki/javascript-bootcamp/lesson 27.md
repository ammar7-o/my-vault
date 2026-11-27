# الدرس 27 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 131 إلى 135 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 131 — Array.every Method
**الدرس على الموقع:** https://elzero.org/javascript-2021-array-every-method/

### الكود الموجود في الدرس
```javascript
/*
  Array Methods
  - Array.every(CallbackFunc(Element, Index, Array), This Argument)
  --- CallbackFunc => Function To Run On Every Element On The Given Array
  ------ Element => The Current Element To Process
  ------ Index => Index Of Current Element
  ------ Array => The Current Array Working With
  --- This Argument => Value To Use As This When Executing CallbackFunc
  --
*/

const locations = {
  20: "Place 1",
  30: "Place 2",
  50: "Place 3",
  40: "Place 4",
};

let mainLocation = 15;

let locationsArray = Object.keys(locations);

console.log(locationsArray);

let locationArrayNumbers = locationsArray.map((n) => +n);

console.log(locationArrayNumbers);

let check = locationArrayNumbers.every(function (e) {
  return e > this;
}, mainLocation);

console.log(check);
```

### الشرح بالعربي
طريقة `every` تمرّ على كل عناصر المصفوفة وتتحقق من شرط واحد، فترجع `true` فقط إذا كان **جميع** العناصر تحقق الشرط، وترجع `false` إذا فشل عنصر واحد على الأقل. هنا لدينا كائن `locations` مفاتيحه أرقام مخزّنة كنصوص. نأخذ المفاتيح عبر `Object.keys` فنحصل على مصفوفة نصوص، ثم نحوّلها إلى أرقام عبر `map` مع `+n`. ثم نستخدم `every` مع دالة تفحص هل كل رقم أكبر من قيمة `mainLocation`. الوسيط الثاني للدالة `mainLocation` (وقيمته 15) يُمرَّر ليصبح قيمة `this` داخل الدالة. بما أن أصغر القيم هي 20 وكلها أكبر من 15، فإن الناتج المطبوع هو `true`.

## الدرس 132 — Spread Syntax And Use Cases
**الدرس على الموقع:** https://elzero.org/javascript-2021-spread-syntax-and-use-cases/

### الكود الموجود في الدرس
```javascript
/*
  Spread Operator => ...Iterable
  "Allow Iterable To Expand In Place"
*/

// Spread With String => Expand String

console.log("Osama");
console.log(..."Osama");
console.log([..."Osama"]);

// Concatenate Arrays

let myArray1 = [1, 2, 3];
let myArray2 = [4, 5, 6];

let allArrays = [...myArray1, ...myArray2];
console.log(allArrays);

// Copy Array

let copiedArray = [...myArray1];
console.log(copiedArray);

// Push Inside Array

let allFriends = ["Osama", "Ahmed", "Sayed"];
let thisYearFriends = ["Sameh", "Mahmoud"];

allFriends.push(...thisYearFriends);

console.log(allFriends);

// Use With Math Object

let myNums = [10, 20, -100, 100, 1000, 500];
console.log(Math.max(...myNums));

// Spread With Objects => Merge Objects

let objOne = {
  a: 1,
  b: 2,
};
let objTwo = {
  c: 3,
  d: 4,
};

console.log({ ...objOne, ...objTwo, e: 5 });
```

### الشرح بالعربي
عامل النشر `...` (Spread) يفتح محتوى أي شيء قابل للتكرار وينثره في مكانه. مع النصوص نرى الفرق: `"Osama"` تُطبع كنص واحد، أما `..."Osama"` فتطبع الحروف منفصلة، و`[..."Osama"]` تصنع مصفوفة حروف. مع المصفوفات نستخدمه لدمج مصفوفتين في واحدة `allArrays`، ولعمل نسخة مستقلة `copiedArray` دون تعديل الأصل، ولإدخال عناصر مصفوفة داخل `push` بدل تمريرها كمصفوفة واحدة. مع كائن `Math` نمرّر الأرقام المنثورة إلى `Math.max` لنحصل على أكبر قيمة (1000) بدل `NaN`. مع الكائنات يدمج `objOne` و`objTwo` مع إضافة الخاصية `e` في كائن واحد جديد.

## الدرس 133 — Map And Set Challenge
**الدرس على الموقع:** https://elzero.org/javascript-2021-map-and-set-challenge/

### الكود الموجود في الدرس
```javascript
/*
  Map And Set + What You Learn => Challenge
  Requirements
  - You Cant Use Numbers Or True Or False 
  - Don't Use Array Indexes
  - You Cant Use Loop
  - You Cant Use Any Higher Order Function
  - Only One Line Solution Inside Console
  - If You Use Length => Then Only Time Only
  Hints
  - You Can Use * Operator Only In Calculation
  - Set
  - Spread Operator
  - Math Object Methods
*/

let n1 = [10, 30, 10, 20];
let n2 = [30, 20, 10];

console.log("Your Solution Here"); // 210
```

### الشرح بالعربي
هذا الدرس تحدٍّ عملي (Challenge) لا كود جاهز للحل. المطلوب كتابة حل من سطر واحد داخل `console.log` يطبع النتيجة **210**، مع قيود صارمة: ممنوع كتابة أرقام أو `true`/`false` مباشرة، وممنوع استخدام فهارس المصفوفة أو الحلقات أو دوال الترتيب الأعلى، وإن استُخدمت `length` فمرة واحدة فقط. التلميحات توجهك لاستخدام كائن `Set` للتخلص من القيم المكررة، وعامل النشر `...`، ودوال الكائن `Math`، على أن يُستخدم المعامل `*` في الحساب فقط. المصفوفتان `n1` و`n2` هما مدخلات الحل، والمشكلة الأساسية هي استنتاج الطريقة التي تعطي المجموع 210 اعتمادًا على هذه التلميحات. الكود الحالي يطبع نصًّا مؤقتًا في انتظار حلّك.

## الدرس 134 — Intro And What Is Regular Expression?
**الدرس على الموقع:** https://elzero.org/javascript-2021-intro-and-what-is-regular-expression/

### الكود الموجود في الدرس
```javascript
/*
  Regular Expression
  - Email
  - IP
  - Phone
  - URL
*/

let str1 = '10 20 100 1000 5000';
let str2 = 'Os1 Os12 Os123 Os123Os Os12312Os123';

let invalidEmail = 'Osama@@@gmail....com';
let validEmail = 'o@nn.sa';

let ip = '192.168.2.1'; // IPv4

let url = 'elzero.org';
let url = 'elzero.org/';
let url = 'http://elzero.org/';
let url = 'http://www.elzero.org/';
let url = 'https://.elzero.org/';
let url = 'https://www.elzero.org/';
let url = 'https://www.elzero.org/?facebookid=asdasdasd';
```

### الشرح بالعربي
هذا الدرس تمهيدي للتعرف على **التعبيرات النمطية** (Regular Expression) وهي أنماط نصية تُستخدم للبحث والتحقق من صحة النصوص (Validation) واستخراج الأجزاء المطلوبة منها. الكود لا ينفّذ عملية منطقية، بل يعرض أمثلة واقعية للحالات التي نحتاج فيها إلى Regex: البريد الإلكتروني (الصالح مثل `o@nn.sa` وغير الصالح مثل `Osama@@@gmail....com`)، وعنوان الـ IP بنسخته IPv4 مثل `192.168.2.1`، وأرقام الهواتف، والروابط (URL) بأشكالها المختلفة من `elzero.org` إلى الرابط الكامل مع بارامترات الاستعلام. كما يعرض نصوصًا مثل `str1` و`str2` تحتوي أرقامًا متداخلة بطرق مختلفة لتدريب العين على أنماط الأرقام قبل كتابة النمط الذي يطابقها. الغرض هو فهم **ما هي** الـ Regex وأين تُستخدم قبل تعلّم صياغتها.

## الدرس 135 — Regular Expression – Modifiers
**الدرس على الموقع:** https://elzero.org/javascript-2021-regular-expression-modifiers/

### الكود الموجود في الدرس
```javascript
/*
  Regular Expression

  Syntax
  /pattern/modifier(s);
  new RegExp("pattern", "modifier(s)")

  Modifiers => Flags
  i => case-insensitive
  g => global
  m => Multilines

  Search Methods
  - match(Pattern)

  Match
  -- Matches A String Against a Regular Expression Pattern
  -- Returns An Array With The Matches
  -- Returns null If No Match Is Found.
*/

let myString = "Hello Elzero Web School I Love elzero";

let regex = /elzero/ig;

console.log(myString.match(regex));
```

### الشرح بالعربي
هنا نتعلم صياغة التعبير النمطي بطريقتين: الكتابة الحرفية `/pattern/modifiers` أو عبر الكائن `new RegExp("pattern", "modifiers")`. المعدِّلات (Modifiers أو Flags) تغيّر سلوك البحث: `i` تجعل البحث غير حساس لحالة الأحرف، و`g` تجعله يبحث عن كل التطابقات لا أول تطابق فقط، و`m` تجعله يتعامل مع عدة أسطر. في المثال النص `myString` يحتوي كلمة `Elzero` بحرف كبير و`elzero` بحروف صغيرة، والنمط `/elzero/ig` يجمع بين `i` و`g`. تُستخدم الدالة `match` مع النص، فترجع مصفوفة بكل التطابقات، وترجع `null` إن لم تجد أي تطابق. النتيجة المتوقعة عند التشغيل هي `[ 'Elzero', 'elzero' ]`.
