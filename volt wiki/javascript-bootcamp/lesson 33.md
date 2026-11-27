# الدرس 33 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 161 إلى 165 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 161 — Set Date And Time
**الدرس على الموقع:** https://elzero.org/javascript-2021-set-date-and-time/

### الكود الموجود في الدرس
```javascript
/*
  Date And Time
  - setTime(Milliseconds)
  - setDate() => Day Of The Month [Negative And Positive]
  - setFullYear(year, month => Optional [0-11], day => Optional [1-31])
  - setMonth(Month [0-11], Day => Optional [1-31]) [Negative And Positive]
  - setHours(Hours [0-23], Minutes => Optional [0-59], Seconds => Optional [0-59], MS => Optional [0-999])
  - setMinutes(Minutes [0-59], Seconds => Optional [0-59], MS => Optional [0-999])
  - setSeconds(Seconds => [0-59], MS => Optional [0-999])
*/

let dateNow = new Date();
console.log(dateNow);

console.log("#".repeat(66));

// dateNow.setTime(0);
// console.log(dateNow);

// console.log("#".repeat(66));

// dateNow.setTime(10000);
// console.log(dateNow);

// console.log("#".repeat(66));

// dateNow.setDate(35);
// console.log(dateNow);

// dateNow.setFullYear(2020, 13);
// console.log(dateNow);

dateNow.setMonth(15);
console.log(dateNow);
```

### الشرح بالعربي
هذا الدرس مكمّل لدرس `Date` السابق، لكنه مخصص لدوال **التعديل (Set)** التي تسمح بتغيير قيمة داخل كائن التاريخ بدلًا من قراءتها فقط.
- السطر `let dateNow = new Date();` ينشئ كائن تاريخ يحمل لحظة التشغيل الحالية (التاريخ والوقت الحاليان على جهازك)، ويطبعه `console.log(dateNow)` بصيغة تاريخ كاملة.
- الأمر `console.log("#".repeat(66));` ليس له علاقة بالتاريخ؛ هو مجرد فاصل بصري يطبع 66 علامة `#` لتسهيل التمييز بين المخرجات في الطرفية.
- الدوال المذكورة في التعليق الأعلى هي قائمة الدوال المتاحة للتعديل: `setTime` تغيّر التاريخ عبر عدد الميلي ثانية منذ بداية الزمن (1 يناير 1970)، و`setDate` تغيّر يوم الشهر، و`setFullYear` تغيّر السنة (مع الشهر واليوم اختياريًا)، و`setMonth` تغيّر الشهر، و`setHours` و`setMinutes` و`setSeconds` تغيّر الوقت.
- مهم جدًا: الشهر في JavaScript يبدأ من الصفر، أي أن `0` = يناير و`11` = ديسمبر، أما يوم الشهر فيبدأ من `1`.
- الأسطر المسبوقة بـ `//` معطّلة (لا تُنفَّذ)، وقد وُضعت في الدرس لعرض أمثلة ثم التعليق عليها حتى يجرّبها المتعلم بنفسه.
- المثال النشط الوحيد في النهاية هو `dateNow.setMonth(15);` ثم `console.log(dateNow);`. القيمة `15` أكبر من الحد الأقصى المسموح (`11`)؛ ولأن دوال `Set` تقبل القيم **السالبة والموجبة** وتتجاوز الحدود تلقائيًا، فسيتم احتساب الشهر كزيادة فوق نهاية السنة الحالية.
- النتيجة المتوقعة: تاريخ اليوم كما هو، لكن بعد نقل الشهر 15 خطوة من شهر يناير بدلًا من شهره الأصلي؛ أي أن الزيادة تقفز إلى السنة التالية. وعمليًا يظهر كأن الشهر قد دار إلى موضعه الجديد مع بقاء اليوم والسنة معدّلين حسب عدد الأشهر المضافة.

## الدرس 162 — Formatting Date And Time
**الدرس على الموقع:** https://elzero.org/javascript-2021-formatting-date-and-time/

### الكود الموجود في الدرس
```javascript
/*
  Date And Time

  new Date(timestamp)
  new Date(Date String)
  new Date(Numeric Values)

  Format
  - "Oct 25 1982"
  - "10/25/1982"
  - "1982-10-25" => ISO International Standard
  - "1982 10"
  - "1982"
  - "82"
  - 1982, 9, 25, 2, 10, 0
  - 1982, 9, 25
  - "1982-10-25T06:10:00Z"

  Date.parse("String") // Read Date From A String
*/

console.log(Date.parse("Oct 25 1982"));

let date1 = new Date(0);
console.log(date1);

let date2 = new Date(404344800000);
console.log(date2);

let date3 = new Date("10-25-1982");
console.log(date3);

let date4 = new Date("1982-10-25");
console.log(date4);

let date5 = new Date("1982-10");
console.log(date5);

let date6 = new Date("82");
console.log(date6);

let date7 = new Date(1982, 9, 25, 2, 10, 0);
console.log(date7);

let date8 = new Date(1982, 9, 25);
console.log(date8);

let date9 = new Date("1982-10-25T06:10:00Z");
console.log(date9);
```

### الشرح بالعربي
هذا الدرس يشرح **الطرق المختلفة لإنشاء كائن تاريخ محدد** بدلًا من تاريخ اللحظة الحالية، والفرق بين تمرير رقم أو نص كتاريخ.
- `Date.parse("Oct 25 1982")` يحوّل نص التاريخ إلى رقم يمثل عدد الميلي ثانية بين 1 يناير 1970 وهذا التاريخ، وهذا الرقم هو ما يمكن استخدامه لاحقًا. لاحظ هنا أن الشهر يُكتب بالحروف لتفادي التباس الترتيب.
- `new Date(0)` ينشئ تاريخًا من **الطابع الزمني (timestamp)**، أي عدد الميلي ثانية منذ بداية الزمن، فالقيمة `0` تعطي 1 يناير 1970 بتوقيت غرينتش (وقد يظهر لك تاريخ مختلف قليلًا بحسب منطقتك الزمنية).
- `new Date(404344800000)` نفس الفكرة، لكن بالرقم الكبير الذي استخرجناه من `Date.parse` في السطر الأول، ولذلك سيعطي نفس تاريخ `Oct 25 1982` (مع فرق المنطقة الزمنية).
- عند تمرير **نص** تاريخ، تدعم JavaScript عدة صيغ كما في التعليق: `"10-25-1982"` بصيغة الشهر/اليوم/السنة، و`"1982-10-25"` وهي صيغة **ISO** القياسية الدولية والأكثر أمانًا لأنها تعني السنة/الشهر/اليوم، و`"1982-10"` أي السنة والشهر فقط، و`"82"` وهي حالة خاصة تُفهم على أنها سنة 1982.
- تنبيه مهم: النص `"82"` يعطي سنة 1982 وليس 1982 بسنة كاملة كما قد يتوقع البعض؛ فضمن نطاق معيّن يفهمها المتصفح كسنة من القرن الماضي.
- عند تمرير **قيم رقمية** نحصل على أكبر تحكم: `new Date(1982, 9, 25, 2, 10, 0)` أي السنة 1982، والشهر `9` (لأن العدّ يبدأ من الصفر فالرقم 9 = أكتوبر)، واليوم 25، والساعة 2، والدقيقة 10، والثانية 0. أما `new Date(1982, 9, 25)` فتكتفي بالتاريخ وتجعل الوقت منتصف الليل.
- `new Date("1982-10-25T06:10:00Z")` صيغة ISO كاملة مع الوقت، والحرف `Z` يعني أن الوقت بتوقيت **غرينتش UTC** وليس بتوقيتك المحلي، لذلك قد يتغير العرض عندك بحسب فرق الساعات.
- النتيجة المتوقعة عند التشغيل: طباعة رقم واحد ثم تسعة تواريخ، بعضها يمثل 25 أكتوبر 1982 وبعضها يعرض فرقًا في الساعات بسبب المنطقة الزمنية، مما يوضّح عمليًا خطورة الاعتماد على الصيغ النصية الفضفاضة.

## الدرس 163 — Tracking Operations Time
**الدرس على الموقع:** https://elzero.org/javascript-2021-tracking-operations-time/

### الكود الموجود في الدرس
```javascript
/*
  Date And Time
  - Track Operations Time

  Search 
  - performance.now()
  - performance.mark()
*/

// Start Time
let start = new Date();

// Operation
for (let i = 0; i < 100000; i++) {
  // document.write(`<div>${i}</div>`);
  let div = document.createElement("div");
  div.appendChild(document.createTextNode(i));
  document.body.appendChild(div);
}

// Time End
let end = new Date();

// Operation Duration
let duration = end - start;

console.log(duration);
```

### الشرح بالعربي
هذا الدرس تطبيق عملي على `Date`، وفكرته قياس **كم من الوقت استغرقت عملية معينة** حتى نعرف أداء الكود.
- الفكرة تتلخص في ثلاث خطوات: نسجّل وقتًا قبل العملية، ثم نُجري العملية، ثم نسجّل وقتًا بعدها، وأخيرًا نطرح الوقتين.
- `let start = new Date();` يخزّن لحظة البداية في المتغير `start`.
- الحلقة `for` تعمل 100000 مرة (من 0 إلى 99999)، وداخلها ينشئ الكود عنصر `<div>` جديد عبر `document.createElement("div")`، ثم يضع داخله رقم العدّاد باستخدام `document.createTextNode(i)`، ثم يضيف الـ div إلى الصفحة بـ `document.body.appendChild(div)`.
- السطر `// document.write(...)` معطّل، وهو مجرد بديل قديم لعرض نفس الأرقام في الصفحة، وتُرك مكتوبًا للمقارنة فقط.
- `let end = new Date();` يخزّن لحظة الانتهاء في المتغير `end`.
- السطر `let duration = end - start;` هو جوهر الدرس: عند طرح كائنين من نوع تاريخ تُجبرهما JavaScript تلقائيًا على التحول إلى أرقام (عدد الميلي ثانية)، فيكون الناتج هو **المدة بالميلي ثانية** لا كائن تاريخ.
- ثم `console.log(duration);` يطبع المدة التي احتاجتها الحلقة لإتمام 100000 مرة.
- نتيجة التشغيل المتوقعة: رقم في حدود عشرات أو مئات الميلي ثانية (يختلف من جهاز لآخر ومن متصفح لآخر)، وملاحظة عملية أن إنشاء عناصر وإضافتها للصفحة عملية "ثقيلة" نسبيًا. وذكر التعليق أن هناك أدوات أدق للقياس مثل `performance.now()` و`performance.mark()`.
- تنبيه: إضافة 100000 عنصر إلى الصفحة ستملأ الشاشة فعليًا، لذا يُفضَّل تجربة الرقم على قيمة أصغر.

## الدرس 164 — Generator Function Introduction
**الدرس على الموقع:** https://elzero.org/javascript-2021-generator-function-introduction/

### الكود الموجود في الدرس
```javascript
/*
  Generators
  - Generator Function Run Its Code When Required.
  - Generator Function Return Special Object [Generator Object]
  - Generators Are Iterable
*/

function* generateNumbers() {
  yield 1;
  console.log("Hello After Yield 1");
  yield 2;
  yield 3;
  yield 4;
}

let generator = generateNumbers();

console.log(typeof generator);
console.log(generator);

console.log(generator.next());
console.log(generator.next());
console.log(generator.next());
console.log(generator.next());
console.log(generator.next());

for (let value of generateNumbers()) {
  console.log(value);
}

for (let value of generator) {
  console.log(value);
}
```

### الشرح بالعربي
هذا الدرس مقدمة إلى **دوال المولّد (Generator Functions)**، وهي نوع خاص من الدوال يمتاز بقدرته على التوقف والعودة للعمل لاحقًا.
- يُكتب المولّد بوضع نجمة بعد كلمة `function` هكذا: `function* generateNumbers()`.
- داخل المولّد نستخدم الكلمة `yield` بدلًا من `return`؛ و`yield` تعني "أخرج هذه القيمة ثم **توقّف هنا** واحفظ مكانك حتى يُطلب منك المتابعة".
- القاعدة الأولى في التعليق: دالة المولّد **لا تُنفَّذ فور استدعائها**، بل تُنفَّذ عند الطلب فقط وتدريجيًا.
- `let generator = generateNumbers();` لا يُنفّذ جسم الدالة، بل يرجع **كائنًا خاصًا** يسمى Generator Object، وهذا هو ما يقصده التعليق الثاني.
- `console.log(typeof generator)` يطبّع `"object"`، و`console.log(generator)` يعرض الكائن وبداخله حالة المولّد ومكان توقفه الحالي.
- كل استدعاء لـ `generator.next()` يحرّك المولّد إلى `yield` التالية ويعيد كائنًا من شكلين: `{ value: 1, done: false }` أي أن القيمة هي 1 ولم ينتهِ المولّد بعد، وعند الوصول لما بعد آخر `yield` نحصل على `{ value: undefined, done: true }` أي انتهى المولّد.
- في المثال: `next()` الأولى تعطي 1، والثانية تطبع `"Hello After Yield 1"` لأن الكود يبدأ التنفيذ من حيث توقف الماضي ثم تعطي 2؛ وهكذا 3 ثم 4، ثم الاستدعاء الخامس يعطي `done: true`.
- السطر `for (let value of generateNumbers()) { ... }` يثبت أن المولّدات **قابلة للتكرار (Iterable)**؛ فهذا السطر ينشئ مولّدًا **جديدًا** ويشغّله من الصفر، والحلقة `for...of` تستدعي `next()` تلقائيًا حتى ينتهي، فتطبع 1 ثم 2 ثم 3 ثم 4، وبين 1 و2 سيظهر أيضًا نص `"Hello After Yield 1"` لأن كل الكود الموجود بين الـ `yield` يُنفَّذ فعليًا.
- أما الحلقة الثانية `for (let value of generator)` فتعمل على **نفس الكائن المستهلك سابقًا**، ولأن المولّد وصل بالفعل إلى `done: true` فلن تطبع شيئًا.
- النتيجة المتوقعة: طباعة نوع الكائن، ثم الكائن نفسه، ثم خمس نتائج من `next()`، ثم الأرقام 1 إلى 4 من الحلقة الأولى، ولا شيء من الحلقة الثانية.

## الدرس 165 — Delegate Generator Function
**الدرس على الموقع:** https://elzero.org/javascript-2021-delegate-generator-function/

### الكود الموجود في الدرس
```javascript
/*
  Generators
  - Delegate Generator
*/

function* generateNums() {
  yield 1;
  yield 2;
  yield 3;
}

function* generateLetters() {
  yield "A";
  yield "B";
  yield "C";
}

function* generateAll() {
  yield* generateNums();
  yield* generateLetters();
  yield* [4, 5, 6];
}

let generator = generateAll();

console.log(generator.next());
console.log(generator.next());
console.log(generator.next());
console.log(generator.next());
console.log(generator.next());
console.log(generator.next());
console.log(generator.return("Z"));
console.log(generator.next());
console.log(generator.next());
console.log(generator.next());
```

### الشرح بالعربي
هذا الدرس يشرح **تفويض المولّد (Delegate Generator)** أي أن يجمع مولّد واحد نواتج عدة مولّدات أخرى بدلًا من كتابتها يدويًا.
- لدينا مولّدان صغيران: `generateNums()` يعطي الأرقام 1 و2 و3 بـ `yield`، و`generateLetters()` يعطي الحروف `"A"` و`"B"` و`"C"`.
- المولّد الرئيسي `generateAll()` يستخدم بداخله النجمة مع `yield` هكذا: `yield* ` وهي علامة **التفويض**، ومعناها "فوّض الأمر لهذا المولّد واعرض كل ما يخرجه واحدًا واحدًا".
- السطر `yield* generateNums();` يجعل `generateAll` تمر على 1 و2 و3، ثم `yield* generateLetters();` تمر على "A" و"B" و"C"، ثم `yield* [4, 5, 6];` وفيه نرى أن `yield*` تعمل أيضًا مع أي شيء **قابل للتكرار** مثل المصفوفة، فتخرج 4 و5 و6.
- إذًا الترتيب الكلي للنواتج هو: 1, 2, 3, "A", "B", "C", 4, 5, 6، والمجموع تسع قيم.
- ثم نأخذ كائن المولّد في المتغير `generator` ونستدعي `next()` ست مرات، فتحصل على القيم الست الأولى: 1, 2, 3, "A", "B", "C" كل واحدة على شكل `{ value: ..., done: false }`.
- بعدها يأتي السطر المهم `generator.return("Z")`؛ فالدالة `return` تُنهي المولّد **قسرًا وفورًا** من الخارج، وتُرجع كائنًا يحتوي على القيمة التي مررناها نحن (هنا `"Z"`) مع `done: true`، أي أن المولّد أُغلق ولن يكمل باقي قيمه (4 و5 و6).
- لهذا فإن الاستدعاءات الثلاثة التالية لـ `next()` تعطي جميعها `{ value: undefined, done: true }` لأن المولّد انتهى ولم يتبقَّ فيه شيء.
- النتيجة المتوقعة عند التشغيل: ست مخرجات بقيم 1، 2، 3، "A"، "B"، "C"، ثم `{ value: "Z", done: true }`، ثم ثلاث مخرجات فارغة القيمة مع `done: true`.
