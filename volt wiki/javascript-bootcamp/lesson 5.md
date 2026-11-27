# الدرس 5 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 21 إلى 25 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 21 — Assignment Operators
**الدرس على الموقع:** https://elzero.org/javascript-2021-assignment-operators/

### الكود الموجود في الدرس
```javascript
/*
  Assignment Operators
*/

let a = 10;

a = a + 20;

a = a + 70;

a += 100; // a = a + 100

a -= 50; // a = a - 50

a /= 50; // a = a / 50

```

### الشرح بالعربي
هذا الدرس يشرح **معاملات الإسناد (Assignment Operators)** وهي اختصارات لعمليات الحساب والإسناد معًا.
نبدأ بتعريف متغير `a` بقيمة `10`.
ثم `a = a + 20` تساوي مباشرة `a = 30`، وبعدها `a = a + 70` فتصبح `a = 100`.
ثم نستخدم الاختصارات: `a += 100` تعني `a = a + 100` فتصبح `a = 200`.
وبالمثل `a -= 50` تعني `a = a - 50` فتصبح `a = 150`.
وأخيرًا `a /= 50` تعني `a = a / 50` فتصبح `a = 3`.
ملاحظة: لا يوجد `console.log` في الكود، فالنتيجة النهائية لن تُطبع تلقائيًا بل نراها فقط لو طبّعنا `a` أو استعرضناه في الـ Console.

## الدرس 22 — Operators Challenges
**الدرس على الموقع:** https://elzero.org/javascript-2021-operators-challenges/

### الكود الموجود في الدرس
```javascript
/*
  Challenge 1
*/

let a = 10;
let b = "20";
let c = 80;

console.log(++a + +b++ + +c++ - +a++);
console.log(++a + -b + +c++ - -a++ + +a);
console.log(--c + +b + --a * +b++ - +b * a + --a - +true);

/*
  [++a] [+]
  [++a]
  - Value: 
  - Explain:
  [+]
  - Explain:
*/

/*
  Challenge 2
*/

let d = "-100";
let e = "20";
let f = 30;
let g = true;

// Only Use Variables Value
// Do Not Use Variable Twice

console.log(); // 2000
console.log(); // 173
```

### الشرح بالعربي
هذا درس **تحديات** لتطبيق قواعد المعاملات معًا، وليست شرحًا لمعامل جديد.
في Challenge 1: نعرّف `a = 10` و`b = "20"` (نص) و`c = 80`، ثم نحسب تعبيرات مركبة، والقواعد الأساسية فيها:
`++a` يعني زِد ثم أعد القيمة، بينما `a++` تعني أعد القيمة ثم زِد؛ ومعامل `+` وحده أمام متغير يحوّل القيمة إلى رقم (مثل `+b` التي تحوّل النص "20" إلى العدد 20).
لذلك كل `console.log` يطبع قيمة رقمية ناتجة عن تسلسل عمليات الزيادة والنقصان والجمع والطرح مع مراعاة أولوية العمليات (الضرب أولًا ثم الجمع والطرح).
التعليقات الفارغة `[++a]` و`- Value:` و`- Explain:` هي أماكن يكتب فيها الطالب تحليل كل جزء من التعبير يدويًا.
في Challenge 2: المتغيرات `d` و`e` نصوص و`f` رقم و`g` منطقي، والمطلوب ملء الـ `console.log()` الفارغة بحيث تكون النتائج `2000` و`173` باستخدام قيمة كل متغير مرة واحدة فقط دون تكراره.
الهدف من الدرس هو إتقان ترتيب تنفيذ المعاملات وتحويل الأنواع قبل الانتقال لدروس جديدة.

## الدرس 23 — Number
**الدرس على الموقع:** https://elzero.org/javascript-2021-number/

### الكود الموجود في الدرس
```javascript
/*
  Number
  - Double Precision
  - Syntactic Sugar "_"
  - e
  - **
  - With Decimal
  - Number + BigInt
  - Number Min Value
  - Number Max Value
*/

console.log(1000000);
console.log(1_000_000);
console.log(1e6);
console.log(10 ** 6);
console.log(10 * 10 * 10 * 10 * 10 * 10);
console.log(1000000.0);

console.log(Number.MAX_SAFE_INTEGER);
console.log(Number.MAX_VALUE);
console.log(Number.MAX_VALUE + 23434343434);
```

### الشرح بالعربي
هذا الدرس يشرح نوع **Number** وطرق كتابة الأرقام في جافاسكربت.
`1000000` و`1_000_000` و`1e6` و`10 ** 6` كلها طرق لكتابة المليون نفسه: الشرطة السفلية `_` مجرد "سكر نحوي" (Syntactic Sugar) لتسهيل قراءة الأرقام الكبيرة ولا تؤثر على القيمة، و`1e6` تعني 1 × 10⁶، و`10 ** 6` تعني 10 أس 6.
كذلك `10 * 10 * 10 * 10 * 10 * 10` تساوي المليون، و`1000000.0` تُطبع `1000000` لأن جافاسكربت تحذف الصفر الختامي بعد النقطة العشرية.
`Number.MAX_SAFE_INTEGER` هي أكبر عدد صحيح يمكن التعامل معه بأمان (≈ 9 كوادريليون)، وتجاوزها يؤدي لأخطاء في الحسابات.
`Number.MAX_VALUE` هي أكبر قيمة عشرية ممكنة، وعند جمع رقم عليها قد تصل للقيمة نفسها أو `Infinity` حسب القيمة المضافة.
النتيجة: فهم أن الرقم يُخزَّن كعدد عشري (Double Precision) وحدود الدقة التي يجب انتباهها.

## الدرس 24 — Number Methods
**الدرس على الموقع:** https://elzero.org/javascript-2021-number-methods/

### الكود الموجود في الدرس
```javascript
/* 
  Number Methods
  - Two Dots To Call A Methods
  - toString()
  - toFixed()
  - parseInt()
  - parseFloat()
  - isInteger() [ES6]
  - isNaN() [ES6]
*/

console.log((100).toString());
console.log(100.10.toString());

console.log(100.554555.toFixed(2));

console.log(Number("100 Osama"));
console.log(+"100 Osama");
console.log(parseInt("100 Osama"));
console.log(parseInt("Osama 100 Osama"));
console.log(parseInt("100.500 Osama"));
console.log(parseFloat("100.500 Osama"));

console.log(Number.isInteger("100"));
console.log(Number.isInteger(100.500));
console.log(Number.isInteger(100));

console.log(Number.isNaN("Osama" / 20));
```

### الشرح بالعربي
هذا الدرس يشرح **دوال (Methods) الخاصة بالأرقام**.
`(100).toString()` تحوّل الرقم إلى نص، ونستخدم قوسين `(100)` لأن النقطة بعد رقم مباشرة ستُقرأ كنقطة عشرية، لذلك نقول "نقطتان لاستدعاء method" أي فصل بين الرقم والنقطة بقوس.
`toFixed(2)` تُقرِّب العدد لخانتين عشريتين وتعيد نص: `100.554555` تصبح `"100.55"`.
`Number("100 Osama")` و`+"100 Osama"` ترجعان `NaN` لأن النص كاملاً ليس رقمًا، بينما `parseInt("100 Osama")` تلتقط أول رقم من النص فتعيد `100`.
`parseInt("Osama 100 Osama")` تعيد `NaN` لأنه لا يوجد رقم في البداية، و`parseInt("100.500 Osama")` تعيد `100` لأنها توقف عند النقطة، أما `parseFloat` فتحتفظ بالعشري فتعيد `100.5`.
`Number.isInteger("100")` تعيد `false` لأنها نص، و`100.500` تعيد `false` لأنها عشرية، و`100` وحدها تعيد `true`.
أخيرًا `"Osama" / 20` تساوي `NaN` لأن القسمة على نص تنتج `NaN`، فيطبع `Number.isNaN(...)` النتيجة `true`.

## الدرس 25 — Math Object
**الدرس على الموقع:** https://elzero.org/javascript-2021-math-object/

### الكود الموجود في الدرس
```javascript
/* 
  Math Object
  - round()
  - ceil()
  - floor()
  - min()
  - max()
  - pow()
  - random()
  - trunc() [Es6]
*/

console.log(Math.round(99.2));
console.log(Math.round(99.5));

console.log(Math.ceil(99.2));
console.log(Math.floor(99.9));

console.log(Math.min(10, 20, 100, -100, 90));
console.log(Math.max(10, 20, 100, -100, 90));

console.log(Math.pow(2, 4));
console.log(Math.random());
console.log(Math.trunc(99.5));
```

### الشرح بالعربي
هذا الدرس يشرح كائن **Math** وهو مجموعة ثابتة من الدوال الرياضية، نستدعيها دائمًا عبر `Math.` .
`Math.round(99.2)` تطبع `99` (تقريب عادي) و`Math.round(99.5)` تطبع `100` لأنها تقرِّب لأقرب عدد (ونصف فأعلى تصعيده).
`Math.ceil(99.2)` تعني "سقف" فتصعد لأعلى فتطبع `100`، و`Math.floor(99.9)` تعني "أرضية" فتهبط لأسفل فتطبع `99`.
`Math.min(10, 20, 100, -100, 90)` تطبع أصغر قيمة أي `-100`، و`Math.max(...)` تطبع أكبر قيمة أي `100`.
`Math.pow(2, 4)` ترجع 2 أس 4 أي `16`.
`Math.random()` تولّد رقمًا عشوائيًا عشريًا بين 0 (مُدرَجة) و 1 (غير مُدرَجة) تقريبًا، فتختلف نتيجته في كل تشغيل.
`Math.trunc(99.5)` تطبع `99` لأنها تقص الجزء العشري فقط بدون تقريب (دالة من ES6).
النتيجة العامة: نحصل على قيم تقريبية وحدود وأُسس وأرقام عشوائية بسهولة دون كتابة معادلات يدوية.
