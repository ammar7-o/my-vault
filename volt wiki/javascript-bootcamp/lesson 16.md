# الدرس 16 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 76 إلى 80 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 76 — Higher Order Functions – Reduce Practice
**الدرس على الموقع:** https://elzero.org/javascript-2021-higher-order-functions-reduce-practice/

### الكود الموجود في الدرس
```javascript
/*
  Reduce
  - Longest Word
  - Remove Characters + Use Reduce
*/

let theBiggest = ["Bla", "Propaganda", "Other", "AAA", "Battery", "Test", "Propaganda_Two"];

let check = theBiggest.reduce(function (acc, current) {
  console.log(`Acc => ${acc}`);
  console.log(`Current Element => ${current}`);
  console.log(acc.length > current.length ? acc : current);
  console.log(`#############`);
  return acc.length > current.length ? acc : current;
});

console.log(check);

let removeChars = ["E", "@", "@", "L", "Z", "@", "@", "E", "R", "@", "O"];

let finalString = removeChars
  .filter(function (ele) {
    return ele !== "@";
  })
  .reduce(function (acc, current) {
    return `${acc}${current}`;
  });

console.log(finalString);
```

### الشرح بالعربي
هذا الدرس تطبيق عملي على دالة `reduce` لإيجاد أطول كلمة في مصفوفة وتنظيف الحروف.
نملك مصفوفة `theBiggest` تحتوي على عدة كلمات، ونعتمر عليها بـ `reduce` حيث تُمرَّر إليها قيمة تراكمية `acc` وعنصر حالي `current`.
في كل تكرار نقارن طول الكلمتين: إن كانت `acc` أطول نحتفظ بها، وإلا نأخذ `current`، ونعيد النتيجة لتكون بداية التكرار التالي.
بعد انتهاء المصفوفة تصبح `check` هي أطول كلمة، وفي هذه الحالة النتيجة هي `Propaganda_Two`.
ثم نأخذ مصفوفة `removeChars` التي تحتوي على حروف ورموز `@` ونعتمر عليها أولاً بـ `filter` لإزالة كل عنصر يساوي `@`.
ناتج `filter` هو مصفوفة حروف نقية، ونعتمر عليها بـ `reduce` مرة أخرى لكن هذه المرة ندمج الحروف بـ `` `${acc}${current}` `` لبناء كلمة واحدة متصلة.
النتيجة النهائية المطبوعة في الطرفية (Console) هي `ELZERO`.

## الدرس 77 — Higher Order Functions – ForEach And Practice
**الدرس على الموقع:** https://elzero.org/javascript-2021-higher-order-functions-foreach-and-practice/

### الكود الموجود في الدرس
```javascript
<ul>
  <li class="active">One</li>
  <li>Two</li>
  <li>Three</li>
</ul>
<div class="content">
  <div>Div One</div>
  <div>Div Two</div>
  <div>Div Three</div>
</div>
```

```javascript
/*
  - forEach
  --- method executes a provided function once for each array element.

  Syntax forEach(callBackFunction(Element, Index, Array) { }, thisArg)
  - Element => The current element being processed in the array.
  - Index => The index of the current element being processed in the array.
  - Array - The Current Array

  Note
  - Doesnt Return Anything [Undefined]
  - Break Will Not Break The Loop
*/

let allLis = document.querySelectorAll("ul li");
let allDivs = document.querySelectorAll(".content div");

allLis.forEach(function (ele) {
  ele.onclick = function () {
    // Remove Active Class From All Elements
    allLis.forEach(function (ele) {
      ele.classList.remove("active");
    });
    // Add Active Class To This Element
    this.classList.add("active");
    // Hide All Divs
    allDivs.forEach(function (ele) {
      ele.style.display = "none";
    });
  };
});
```

### الشرح بالعربي
الكتلة الأولى هي كود HTML يمثل قائمة غير مرتبة فيها ثلاثة عناصر `<li>` (الأول يحمل كلاس `active`) وصندوق `<div>` يحتوي على ثلاثة عناصر فرعية.
الكتلة الثانية هي كود جافاسكربت: نجلب كل عناصر القائمة بـ `querySelectorAll("ul li")` وكل الأقسام بـ `querySelectorAll(".content div")`.
دالة `forEach` تنفّذ دالة callback مرة واحدة لكل عنصر في المصفوفة، وتُمرّر لها العنصر والفهرس والمصفوفة نفسها، ولا تُرجع أي قيمة (تُرجع `undefined`)، كما أن `break` لا يعمل داخلها.
نعتمر على كل عنصر قائمة ونحدد له حدث `onclick`: عند الضغط نمر على كل العناصر أولاً ونحذف كلاس `active` منها.
ثم نضيف كلاس `active` للعنصر الذي تم الضغط عليه فقط، مستخدمين كلمة `this` التي تشير إلى العنصر نفسه داخل حدث النقر.
بعد ذلك نمر على كل الأقسام ونخفيها بـ `display: none`، فتظهر النتيجة أن النقر على أي عنصر يفعّله ويُخفي كل المحتوى. ملاحظة: في هذا المثال لا تظهر الأقسام من جديد إلا بإظهارها يدوياً لأن الكود لا يعرض القسم المقابل بعد الإخفاء.

## الدرس 78 — Higher Order Functions Challenge
**الدرس على الموقع:** https://elzero.org/javascript-2021-higher-order-functions-challenge/

### الكود الموجود في الدرس
```javascript
/*
  Higher Order Functions Challenges

  You Can Use 
  - ,
  - _
  - Space
  - True => 1 => One Time Only In The Code

  You Cannot Use
  - Numbers
  - Letters

  - You Must Use [Filter + Map + Reduce + Your Knowledge]
  - Order Is Not Important
  - All In One Chain

*/

let myString = "1,2,3,EE,l,z,e,r,o,_,W,e,b,_,S,c,h,o,o,l,2,0,Z";

let solution = '?????';

console.log(solution); // Elzero Web School
```

### الشرح بالعربي
هذا الدرس تحدي (Challenge) يختبر مهاراتك في الدوال ذات الرتبة العليا: `filter` و`map` و`reduce`.
النص `myString` هو سلسلة مفصولة بفواصل فيها أرقام وحروف وشرطتان سفليتان `_` ورموز أخرى، والهدف إخراج العبارة `Elzero Web School`.
القواعد: لا يُسمح باستخدام الأرقام أو الحروف مباشرة في الحل، ويُسمح بالفواصل والشرطات السفلية والمسافات، كما يُسمح باستخدام `true` (أو ما يساويها مثل `1`) مرة واحدة فقط في الكود.
يجب استخدام `filter + map + reduce` معاً في سلسلة واحدة (All In One Chain) وترتيب الخطوات غير مهم بشرط الوصول للنتيجة.
الفكرة العامة: نحول السلسلة إلى مصفوفة بالـ `split`، ثم نرشّح العناصر غير المرغوبة بـ `filter`، ثم نحوّل القيم بـ `map`، ثم ندمجها بـ `reduce`.
متغير `solution` هو ما عليك كتابة الحل بداخله، وعند التشغيل الصحيح تطبع الطرفية `Elzero Web School`.

## الدرس 79 — Object – Introduction
**الدرس على الموقع:** https://elzero.org/javascript-2021-object-introduction/

### الكود الموجود في الدرس
```javascript
/* 
  Object
  - Intro and What Is Object
  - Testing Window Object
  - Accessing Object
*/

let user = {
  // Properties
  theName: "Osama",
  theAge: 38,
  // Methods
  sayHello: function () {
    return `Hello`;
  },
};

console.log(user.theName);
console.log(user.theAge);
console.log(user.sayHello());
```

### الشرح بالعربي
هذا الدرس مقدمة عن الكائنات (Objects) في جافاسكربت، والكائن هو بنية تحفظ بيانات مترابطة على شكل زوجين من (مفتاح: قيمة).
أنشأنا كائن اسمه `user` يحتوي على خصائص (Properties) وهي `theName` قيمتها `"Osama"` و`theAge` قيمتها `38`.
ويحتوي أيضاً على method (دالة داخل الكائن) اسمها `sayHello` وهي دالة عادية تُرجع النص `Hello`.
للوصول إلى قيمة خاصية داخل الكائن نستخدم النقطة: `user.theName` تعطينا `"Osama"` و`user.theAge` تعطينا `38`.
ولاستدعاء دالة الكائن نستخدم القوسين بعد النقطة: `user.sayHello()` فتُنفَّذ الدالة وتعيد `Hello`.
عند التشغيل تطبع الطرفية بالترتيب: `Osama` ثم `38` ثم `Hello`. ويُذكر في الدرس أن كائن `window` مثال حقيقي على الكائنات في المتصفح.

## الدرس 80 — Dot Notation vs Bracket Notation
**الدرس على الموقع:** https://elzero.org/javascript-2021-dot-notation-vs-bracket-notation/

### الكود الموجود في الدرس
```javascript
/* 
  Object
  - Dig Deeper
  - Dot Notation vs Bracket Notation
  - Dynamic Property Name
*/

let myVar = "country";

let user = {
  theName: "Osama",
  country: "Egypt",
};

console.log(user.theName);
console.log(user.country); // user.country
console.log(user.myVar); // user.country
console.log(user[myVar]); // user.country
```

### الشرح بالعربي
هذا الدرس يقارن بين طريقتين للوصول إلى خصائص الكائن: النقطة (Dot Notation) والأقواس (Bracket Notation).
لدينا متغير `myVar` قيمته النصية `"country"` وكائن `user` فيه خاصيتان: `theName` و`country`.
السطر `user.theName` يطبع `Osama` لأننا نستخدم النقطة مع اسم الخاصية كما هو.
أما `user.country` فيطبع `Egypt` مباشرة لأن `country` اسم خاصية موجود داخل الكائن.
أما `user.myVar` فيطبع `undefined` وليس قيمة المتغير؛ فالنقطة تبحث عن خاصية اسمها حرفيًا `myVar` داخل الكائن ولا توجد.
أما `user[myVar]` فيقرأ أولاً قيمة المتغير `myVar` وهي `"country"` ثم يبحث عن الخاصية بهذا الاسم، فيطبع `Egypt`.
وهذا هو فرق الأقواس: تسمح بـ Dynamic Property Name أي استخدام قيمة متغيّرة كمفتاح للوصول للخاصية، وهو مفيد جداً عندما يكون اسم الخاصية غير معروف مسبقاً.
