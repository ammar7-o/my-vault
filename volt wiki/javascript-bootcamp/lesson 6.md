# الدرس 6 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 26 إلى 30 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 26 — Number Challenge
**الدرس على الموقع:** https://elzero.org/javascript-2021-number-challenge/

### الكود الموجود في الدرس
```javascript
/*
  Number Challenge
*/

let a = 100;
let b = 2_00.5;
let c = 1e2;
let d = 2.4;

// Find Smallest Number In All Variables And Return Integer
console.log();

// Use Variables a + d One Time To Get The Needed Output
console.log(); // 10000

// Get Integer "2" From d Variable With 4 Methods
console.log();
console.log();
console.log();
console.log();

// Use Variables b + d To Get This Valus
console.log(); // 66.67 => String
console.log(); // 67 => Number
```

### الشرح بالعربي
هذا الدرس تحدٍّ تطبيقي على الأرقام (Numbers) بدون كود جاهز، والمطلوب منك كتابة الحلول داخل `console.log()` الفارغة.
نبدأ بأربع متغيرات: `a = 100`، و`b = 2_00.5` (شرطة السفلة `_` فاصل آلاف مسموح به في الجافاسكربت، فيصبح قيمتها 200.5)، و`c = 1e2` وهو الاختصار العلمي لـ 100 × 10² = 100، و`d = 2.4`.
المطلوب الأول: إيجاد أصغر عدد بين كل المتغيرات ثم إرجاعه كعدد صحيح (Integer)، أي استخدام `Math.min(a, b, c, d)` ثم `parseInt()` أو `Math.trunc()` أو `Math.floor()` للحصول على 2.
المطلوب الثاني: استخدام `a` و`d` مرة واحدة فقط للحصول على الناتج 10000، والحل هو القوة `Math.pow(a, d)` لأن 100 أس 2.4 = 10000.
المطلوب الثالث: استخراج الرقم الصحيح 2 من المتغير `d = 2.4` بأربع طرق مختلفة، مثل `Math.trunc(d)` و`Math.floor(d)` و`parseInt(d)` و`parseInt(d.toFixed(0))`.
المطلوب الرابع: استخدام `b` و`d` للحصول على النص "66.67" ثم على الرقم 67، فالطريقة هي `(b / d).toFixed(2)` الذي يرجع نصًا (String)، ثم تحويله للرقم بـ `Number()` أو `+` أو `parseInt()` أو `parseFloat()` ليصبح 66.67 تقريبًا، وأيضًا `(b / d).toFixed(0)` أو `Math.round(b / d)` للحصول على 67.
الدرس يعيد توجيهك إلى الفرق بين القيم العشرية والأعداد الصحيحة، وبأن `toFixed()` يُرجع نصًا دائمًا وليس رقمًا، وبأن هناك عدة طرق للتحويل بين النوعين.

## الدرس 27 — String Methods Part 1
**الدرس على الموقع:** https://elzero.org/javascript-2021-string-methods-part1/

### الكود الموجود في الدرس
```javascript
/* 
  String Methods
  - Access With Index
  - Access With charAt()
  - length
  - trim()
  - toUpperCase()
  - toLowerCase()
  - Chain Methods
*/

let theName = "  Ahmed  ";

console.log(theName);
console.log(theName[1]);
console.log(theName[5]);

console.log(theName.charAt(1));
console.log(theName.charAt(5));

console.log(theName.length);
console.log(theName.trim());

console.log(theName.toUpperCase());
console.log(theName.toLowerCase());

console.log(theName.trim().charAt(2).toUpperCase());
```

### الشرح بالعربي
هذا الدرس يبدأ بأهم دوال (الطريقة Methods) الخاصة بالنصوص (Strings)، والنص المستخدم هو `  Ahmed  ` وعليه مسافتان في البداية والنهاية.
الوصول للحرف عبر الفهرس مثل `theName[1]` يرجع الحرف الثاني (لأن العدّ يبدأ من صفر)، فـ `theName[1]` = "a" و`theName[5]` = " " (مسافة، لأن فهرس 5 يقع ضمن المسافات).
طريقة `charAt(1)` تفعل نفس الشيء تقريبًا وتعيد الحرف الموجود عند الفهرس المُمرَّر، و`theName.charAt(5)` تعيد المسافة أيضًا، لكن الفرق أن `charAt` ترجع نصًا فارغًا "" بدل `undefined` لو كان الفهرس خارج النص.
`theName.length` تعيد طول النص بما فيه المسافات، والنتيجة 9.
`theName.trim()` تحذف المسافات من البداية والنهاية فقط وتعيد "Ahmed".
`toUpperCase()` تحوّل كل الحروف إلى كبيرة فتُرجع "  AHMED  "، و`toLowerCase()` تحوّلها إلى صغيرة فتُرجع "  ahmed  ".
أخيرًا تُظهر فكرة سلسلة الطرق (Chain Methods) في سطر واحد: `theName.trim().charAt(2).toUpperCase()`، أي نظّف النص أولًا ← ثم أخذ الحرف رقم 2 من "Ahmed" وهو "m" ← ثم حوّلته لحرف كبير، والنتيجة "M".
ملاحظة: كل دوال النص تُرجع نصًا جديدًا ولا تغيّر النص الأصلي، لذلك يمكن ربطها معًا بالترتيب الذي نريده.

## الدرس 28 — String Methods Part 2
**الدرس على الموقع:** https://elzero.org/javascript-2021-string-methods-part2/

### الكود الموجود في الدرس
```javascript
/* 
  String Methods
  - indexOf(Value [Mand], Start [Opt] 0)
  - lastIndexOf(Value [Mand], Start [Opt] Length)
  - slice(Start [Mand], End [Opt] Not Include End)
  - repeat(Times) [ES6]
  - split(Separator [Opt], Limit [Opt])
*/

let a = "Elzero Web School";

console.log(a.indexOf("Web"));
console.log(a.indexOf("Web", 8));
console.log(a.indexOf("o")); // 5
console.log(a.lastIndexOf("o")); // 15

console.log(a.slice(2, 6));
console.log(a.slice(-5, -3));

console.log(a.repeat(5));

console.log(a.split("", 6));
```

### الشرح بالعربي
يتابع الدرس دوال النص مع نص جديد هو `"Elzero Web School"`، ونبدأ بدوال البحث عن مواقع الأحرف.
`indexOf("Web")` ترجع فهرس أول ظهور للنص "Web"، و`indexOf("Web", 8)` تبحث بدءًا من الفهرس 8 فتعيد -1 لأن "Web" تبدأ قبله، و`indexOf("o")` ترجع 5 وهو أول "o" في "Elzero".
`lastIndexOf("o")` تبحث من النهاية إلى البداية فترجع 15 وهو آخر "o" في "School"، وإلا لكان هناك "o" في "Web" أيضًا.
`slice(2, 6)` تأخذ قطعة من النص من الفهرس 2 حتى 6 بدون تضمين 6، فتكون "zero"، وتقبل الأرقام السالبة فـ `slice(-5, -3)` تعدّ من النهاية وتعيد "ho".
`repeat(5)` تكرّر النص 5 مرات وتعيد النص الكامل مكررًا خمس مرات (وهي دالة من ES6).
`split("", 6)` تقسم النص إلى مصفوفة (Array) من كل حرف، والمعامل الثاني 6 يحدّد الحد الأقصى لعدد العناصر، فنحصل على أول 6 أحرف فقط.
النتيجة المعروضة هي مصفوفة تبدأ بـ ["E", "l", "z", "e", "r", "o"]، وتُظهر أن `split` تحوّل النص إلى مصفوفة يمكن التعامل معها لاحقًا.

## الدرس 29 — String Methods Part 3
**الدرس على الموقع:** https://elzero.org/javascript-2021-string-methods-part3/

### الكود الموجود في الدرس
```javascript
/* 
  String Methods
  - substring(Start [Mand], End [Opt] Not Including End) 
  --- Start > End Will Swap
  --- Start < 0 It Start From 0
  --- Use Length To Get Last Character
  - substr(Start [Mand], Characters To Extract)
  --- Start >= Length = ""
  --- Negative Start From End
  - includes(Value [Mand], Start [Opt] Default 0) [ES6]
  - startsWith(Value [Mand], Start [Opt] Default 0) [ES6]
  - endsWith(Value [Mand], Length [Opt] Default Full Length) [ES6]
*/

let a = "Elzero Web School";

console.log(a.length);

console.log(a.substring(2, 6));
console.log(a.substring(6, 2));
console.log(a.substring(-10, 6)); // 0 - 6
console.log(a.substring(a.length - 5, a.length - 3));

console.log(a.substr(0, 6));
console.log(a.substr(17));
console.log(a.substr(-3));
console.log(a.substr(-5, 2));

console.log(a.includes("Web"));
console.log(a.includes("Web", 8));

console.log(a.startsWith("E"));
console.log(a.startsWith("E", 2));
console.log(a.startsWith("zero", 2));

console.log(a.endsWith("l"));
```

### الشرح بالعربي
الدرس يقارن بين `substring` و`substr` ويدور حول نفس النص `"Elzero Web School"` وطوله `a.length` = 17.
`substring(2, 6)` تأخذ من الفهرس 2 حتى قبل 6 فتعيد "zero"، وإذا كان البداية أكبر من النهاية مثل `substring(6, 2)` فإنها تُبدّلهما تلقائيًا فتعيد النتيجة نفسها "zero"، وإذا كان رقم سالب مثل `substring(-10, 6)` فتتعامل معه كأنه 0 فتأخذ من 0 إلى 6.
وللحصول على آخر حرفين بطريقة `substring` نستخدم الطول: `substring(a.length - 5, a.length - 3)` أي من 12 إلى 14 فتعيد "ho".
أما `substr(0, 6)` فمعلولها الأول هو الفهرس والثاني عدد الأحرف المطلوب سحبها، فتعيد "Elzero"؛ و`substr(17)` لأن البداية تساوي الطول فتعيد نصًا فارغًا ""، و`substr(-3)` تعدّ من النهاية وتعيد آخر 3 أحرف "ool"، و`substr(-5, 2)` تبدأ من 5 أحرف قبل النهاية وتسحب حرفين فتعيد "Sc".
من ES6 ظهرت `includes("Web")` وتعيد `true` لأن "Web" موجودة، و`includes("Web", 8)` تبدأ البحث من الفهرس 8 فتعيد `false`.
و`startsWith("E")` تعيد `true` لأن النص يبدأ بـ E، أما `startsWith("E", 2)` فلا تعود بالفهرس 2 فتهيّئ النص من "zero..." فلا تجد E فتعيد `false`، بينما `startsWith("zero", 2)` تعود بالفهرس 2 فتجد "zero" فتعيد `true`.
أخيرًا `endsWith("l")` تفحص نهاية النص وتعيد `true` لأنه ينتهي بحرف l.
خلاصة الدرس: `substring` تأخذ فهرسَي بداية ونهاية، و`substr` تأخذ فهرس بداية وعدد أحرف، ودوال التحقق `includes` و`startsWith` و`endsWith` ترجع قيمة منطقية `true` أو `false`.

## الدرس 30 — String Challenge
**الدرس على الموقع:** https://elzero.org/javascript-2021-string-challenge/

### الكود الموجود في الدرس
```javascript
/*
  String Challenge
  All Solutions Must Be In One Chain
  You Can Use Concatenate
*/

let a = "Elzero Web School";

// Include This Method In Your Solution [slice, charAt]
console.log(); // Zero

// 8 H
console.log(); // HHHHHHHH

// Return Array
console.log(); // ["Elzero"]

// Use Only "substr" Method + Template Literals In Your Solution
console.log(); // Elzero School

// Solution Must Be Dynamic Because String May Changes
console.log(); // eLZERO WEB SCHOOl
```

### الشرح بالعربي
هذا الدرس تحدٍّ ختامي على النصوص، والمطلوب كتابة كل الحلول في سلسلة واحدة (One Chain) مع الإمكانية استخدام concatenate، والنص المعطى هو `"Elzero Web School"`.
المطلوب الأول: إرجاع "Zero" باستخدام `slice` أو `charAt` فقط، والحل مثل `a.slice(3, 7)` لأن الحروف من الفهرس 3 إلى 6 هي "Zero".
المطلوب الثاني: إرجاع ثمانية حروف "HHHHHHHH"، ويمكن عمل ذلك بـ `a.charAt(0).toUpperCase().repeat(8)` أو بتكرار الحرف H ثم دمجها.
المطلوب الثالث: إرجاع مصفوفة تحتوي على كلمة واحدة `["Elzero"]`، ويمكن الحصول عليها بـ `a.slice(0, a.indexOf(" ")).split("")` مع دمج النتيجة بـ `concat`، أو بـ `a.split(" ", 1)` التي ترجع مصفوفة بأول كلمة فقط.
المطلوب الرابع: إرجاع "Elzero School" باستخدام دالة `substr` فقط مع القوالب (Template Literals)، أي دمج جزئين مثل `` `${a.substr(0,6)} ${a.substr(12)}` ``.
المطلوب الأصعب: إرجاع "eLZERO WEB SCHOOl" بطريقة ديناميكية أي بدون كتابة الحروف يدويًا لأن النص قد يتغير، والحل بتغيير حالة الحروف: أول حرف صغير وبقية الكلمة كبيرة، وذلك بدمج `a[0].toLowerCase()` مع بقية الحروف بحالة كبيرة عبر حلقة أو `replace` مع دالة، ثم الحرف الأخير من النص صغير.
النتيجة النهائية للنص الحالي هي أن كلمة "Elzero" تصبح "eLZERO"، وكلمة "Web" تصبح "WEB"، وكلمة "School" تصبح "SCHOOl" بحالة أول حرف كبير وآخر صغير.
الهدف من التحدي هو تركيب عدة طرق معًا في تعبير واحد (Chain) والاعتماد على `length` و`indexOf` و`slice` بحيث تبقى الحلول صحيحة مع أي نص آخر.
