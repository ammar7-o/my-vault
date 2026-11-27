# الدرس 8 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 36 إلى 40 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 36 — Nullish Coalescing Operator & Logical Or
**الدرس على الموقع:** https://elzero.org/javascript-2021-nullish-coalescing-operator-logical-or/

### الكود الموجود في الدرس
```javascript
/* 
  Logical Or ||
  -- Null + Undefined + Any Falsy Value
  Nullish Coalescing Operator ??
  -- Null + Undefined
*/

console.log(Boolean(100));
console.log(Boolean(-100));
console.log(Boolean(0));
console.log(Boolean(""));
console.log(Boolean(null));

let price = 0;

console.log(`The Price Is ${price || 200}`);
console.log(`The Price Is ${price ?? 200}`);
```

### الشرح بالعربي
يشرح الدرس الفرق بين العاملين `||` و `??`. نبدأ بدوال `Boolean` التي تحوّل القيمة إلى `true` أو `false`: الأرقام الموجبة والسالبة حقيقية (true)، بينما `0` و `""` و `null` زائفة (false). ثم نعرّف متغيرًا `price` قيمته `0`. عند استخدام `||` نحصل على القيمة اليمنى فقط إذا كانت اليسرى زائفة، وبما أن `0` قيمة زافية فتظهر النتيجة `The Price Is 200`. أما `??` فلا يعتمد على الفالسيتي بل يرجع القيمة اليمنى فقط إذا كانت اليسرى `null` أو `undefined` تحديدًا، ولأن `0` ليست منهما تبقى `0` فتظهر النتيجة `The Price Is 0`. النتيجة عند التشغيل: خمس نتائج `Boolean` ثم سطران يوضحان أن `||` استبدل الـ 0 أما `??` فاحتفظ بها.

## الدرس 37 — If Condition Challenge
**الدرس على الموقع:** https://elzero.org/javascript-2021-if-condition-challenge/

### الكود الموجود في الدرس
```javascript
/*
  If Condition Challenge
*/

let a = 10;

if (a < 10) {
  console.log(10);
} else if (a >= 10 && a <= 40) {
  console.log("10 To 40");
} else if (a > 40) {
  console.log("> 40");
} else {
  console.log("Unknown");
}

// Write Previous Condition With Ternary If Syntax

let st = "Elzero Web School";

if (“????” === “34”) {
  console.log(“Good”);
}

// W Position May Change
if ("????" === "w") {
  console.log("Good");
}

if ("????" !== "string") {
  console.log("Good");
}

if ("????" === "number") {
  console.log("Good");
}

if ("????" === "ElzeroElzero") {
  console.log("Good");
}
```

### الشرح بالعربي
تمرين تطبيقي على شرط `if` المتسلسل. المتغير `a` قيمته `10`، والشرط الأول `a < 10` يفشل، والثاني `a >= 10 && a <= 40` ينجح لأن 10 ضمن النطاق، فتطبع `10 To 40` ثم تتوقف السلسلة. بعد ذلك يأتي تمرين بحث: نحتاج كتابة الشرط نفسه بصيغة الـ Ternary، وتمرين آخر على النص `st` حيث نستبدل `????` بقيم مناسبة ليتحقق الشرط، مثل إيجاد حرف `w` في النص أو التأكد من أن النص لا يساوي `string` أو يساوي `ElzeroElzero`. القاعدة العامة: يُطبَّق الشرط الأول الذي تتحقق قيمته فقط، وأي شرط بعد نجاحه لا يُنفَّذ، والنتيجة المتوقعة للجزء الأول طباعة `10 To 40`.

## الدرس 38 — Switch Statement
**الدرس على الموقع:** https://elzero.org/javascript-2021-switch-statement/

### الكود الموجود في الدرس
```javascript
/* 
  Switch Statement
  switch(expression) {
    Case 1:
      // Code Block
      break;
    Case 2:
      // Code Block
      break;
    Default:
      // Code Block
  }
  - Default Ordering
  - Multiple Match
  - ===
*/

let day = "A";

switch (day) {
  default:
    console.log("Unknown Day");
    break;
  case 0:
    console.log("Saturday");
    break;
  case 1:
    console.log("Sunday");
    break;
  case 2:
  case 3:
    console.log("Monday");
    break;
}
```

### الشرح بالعربي
مقدمة إلى جملة `switch` التي تقارن متغيرًا مع عدة قيم (cases) باستخدام المقارنة الصارمة `===`. المتغير `day` قيمته `"A"`، فتبدأ المتصفح مطابقة القيمة مع كل `case` بالترتيب: `case 0` لا يطابق، ثم `case 1`، ثم `case 2` و `case 3`، ولا شيء يساوي `"A"`، فيذهب إلى `default` ويطبع `Unknown Day` ثم `break` يوقف التنفيذ. ملاحظتان مهمتان: أولًا، وحدة `default` هنا موضوعة في أعلى الـ switch لكنها تعمل كخيار احتياطي عند عدم تطابق أي قيمة (Default Ordering)؛ ثانيًا بما أن `case 2` لا يحتوي `break` يسقط التنفيط مباشرة إلى `case 3` فيطبع `Monday` (Multiple Match). النتيجة عند التشغيل: `Unknown Day`.

## الدرس 39 — Switch And If Condition Challenge
**الدرس على الموقع:** https://elzero.org/javascript-2021-switch-and-if-condition-challenge/

### الكود الموجود في الدرس
```javascript
/* 
  Switch Challenge
*/

let job = "Manager";
let salary = 0;

if (job === "Manager") {
  salary = 8000;
} else if (job === "IT" || job === "Support") {
  salary = 6000;
} else if (job === "Developer" || job === "Designer") {
  salary = 7000;
} else {
  salary = 4000;
}

/* 
  If Challenge
*/

let holidays = 0;
let money = 0;

switch (holidays) {
  case 0:
    money = 5000;
    console.log(`My Money is ${money}`);
    break;
  case 1:
  case 2:
    money = 3000;
    console.log(`My Money is ${money}`);
    break;
  case 3:
    money = 2000;
    console.log(`My Money is ${money}`);
    break;
  case 4:
    money = 1000;
    console.log(`My Money is ${money}`);
    break;
  case 5:
    money = 0;
    console.log(`My Money is ${money}`);
    break;
  default:
    money = 0;
    console.log(`My Money is ${money}`);
}
```

### الشرح بالعربي
تمرينان في ملف واحد. الأول: راتب حسب الوظيفة باستخدام `if / else if` — المتغير `job` قيمته `"Manager"` فيتطابق الشرط الأول ويصبح `salary = 8000` ولا تُفحص بقية الشروط. لو كانت القيمة `IT` أو `Support` لكان الراتب 6000، ولو كانت `Developer` أو `Designer` لكان 7000، وأي شيء آخر = 4000. الثاني: عدد أيام الإجازة `holidays = 0` يدخل في `switch` ويطابق `case 0` فيصبح `money = 5000` وتطبع `My Money is 5000` ثم `break` يمنع تسرب التنفيذ إلى بقية الحالات. لاحظ تجميع `case 1` مع `case 2` لإعطائما نفس النتيجة (3000)، وأن `default` يعمل كخيار أخير لأي عدد إجازات غير مذكور. النتيجة: `My Money is 5000`.

## الدرس 40 — Array Big Introduction
**الدرس على الموقع:** https://elzero.org/javascript-2021-array-big-introduction/

### الكود الموجود في الدرس
```javascript
/* 
  Arrays
  - Create Arrays [Two Methods] new Array() + []
  - Access Arrays Elements
  - Nested Arrays
  - Change Arrays Elements
  - Check For Array Array.isArray(arr);
*/

let myFriends = ["Ahmed", "Mohamed", "Sayed", ["Marwan", "Ali"]];

console.log(`Hello ${myFriends[0]}`);
console.log(`Hello ${myFriends[2]}`);
console.log(`${myFriends[1][2]}`);
console.log(`Hello ${myFriends[3][1]}`);
console.log(`${myFriends[3][1][2]}`);

console.log(myFriends);
myFriends[1] = "Gamal";
console.log(myFriends);
myFriends[3] = ["Sameh", "Ameer"];
console.log(myFriends);

console.log(Array.isArray(myFriends));
```

### الشرح بالعربي
مقدمة شاملة للمصفوفات (Arrays). نُنشئ مصفوفة `myFriends` بالقوس المربع `[]` (ويمكن أيضًا بـ `new Array()`) تحتوي ثلاثة أسماء ومصفوفة متداخلة في الموضع الرابع. الفهرسة تبدأ من صفر: `myFriends[0]` تطبع `Hello Ahmed`، و `myFriends[2]` تطبع `Hello Sayed`. للوصول إلى عنصر داخل عنصر نستخدم فهرسين: `myFriends[1][2]` هو الحرف الثالث من كلمة `Mohamed` فتطبع `h`. أما `myFriends[3][1]` فهي المصفوفة الداخلية ثم عنصرها الأول `Ali` فتطبع `Hello Ali`، و `myFriends[3][1][2]` يحاول فهرسة حرف `l` من كلمة `Ali` بعنصر إضافي فتطبع قيمة `undefined`. بعد ذلك نغيّر العناصر بالإندكس: `myFriends[1] = "Gamal"` تستبدل Mohamed بـ Gamal، و `myFriends[3] = ["Sameh", "Ameer"]` تستبدل المصفوفة الداخلية كلها. أخيرًا `Array.isArray(myFriends)` تطبع `true` لأن المتغير مصفوفة فعلًا.
