# الدرس 10 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 46 إلى 50 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 46 — Joining Arrays
**الدرس على الموقع:** https://elzero.org/javascript-2021-joining-arrays/

### الكود الموجود في الدرس
```javascript
/* 
  Arrays Methods [Joining]
  - concat(array, array) => Return A New Array
  - join(Separator)
*/

let myFriends = ["Ahmed", "Sayed", "Ali", "Osama", "Gamal", "Ameer"];
let myNewFriends = ["Samar", "Sameh"];
let schoolFriends = ["Haytham", "Shady"];

let allFriends = myFriends.concat(myNewFriends, schoolFriends, "Gameel", [1, 2]);

console.log(allFriends);

console.log(allFriends.join());
console.log(allFriends.join(""));
console.log(allFriends.join(" @ "));
console.log(allFriends.join("|"));
console.log(allFriends.join("|").toUpperCase());
```

### الشرح بالعربي
يشرح الدرس دمج المصفوفات باستخدام طريقتين أساسيتين: `concat` و`join`.
أولًا: نعرّف ثلاث مصفوفات `myFriends` و`myNewFriends` و`schoolFriends` تحتوي أسماء أصدقاء.
ثم نستخدم `myFriends.concat(...)` لدمج المصفوفات الثلاث معًا بالإضافة إلى القيم المفردة `"Gameel"` والمصفوفة `[1, 2]`.
ملاحظة مهمة: `concat` لا تعدّل المصفوفة الأصلية، بل تُرجع مصفوفة جديدة في المتغير `allFriends`.
طبعًا طباعة `allFriends` تعرض كل العناصر المدموجة في مصفوفة واحدة مرتبة.
ثانيًا: دالة `join()` تحوّل عناصر المصفوفة إلى نص واحد؛ بدون معامل تفصل بين العناصر بفاصلة تلقائية `,`.
و`join("")` تدمج العناصر دون أي فاصل على الإطلاق، و`join(" @ ")` تضع الفاصل `" @ "` بين كل عنصر والذي يليه، و`join("|")` تستخدم الخط العمودي.
وأخيرًا نربط `toUpperCase()` بنتيجة `join("|")` لتحويل النص الناتج بالكامل إلى أحرف كبيرة، فتظهر الأسماء كـ `AHMED|SAYED|...` والنتيجة المتوقعة سطر موحّد بأحرف كبيرة مفصولة بـ `|`.

## الدرس 47 — Array Challenge
**الدرس على الموقع:** https://elzero.org/javascript-2021-array-challenge/

### الكود الموجود في الدرس
```javascript
/* 
  Array Challenge
*/

let zero = 0;

let counter = 3;

let my = ["Ahmed", "Mazero", "Elham", "Osama", "Gamal", "Ameer"];

// Write Code Here

console.log(my); // ["Osama", "Elham", "Mazero", "Ahmed"]

console.log(my.slice("????")); // ["Elham", "Mazero"]

console.log(); // "Elzero"

console.log(); // "rO"
```

### الشرح بالعربي
هذا الدرس عبارة عن تحدٍّ (Challenge) يطلب منك كتابة الكود الناقص بعد التعليق `// Write Code Here` للوصول إلى النتائج المطلوبة الموضحة في التعليقات.
نبدأ بالمتغيرات `zero = 0` و`counter = 3` والمصفوفة `my` التي تحتوي ستة أسماء، وهي أدوات جاهزة لاستخدامها في الحل.
المطلوب الأول: جعل `my` تساوي `["Osama", "Elham", "Mazero", "Ahmed"]` أي عكس ترتيب العناصر الأربعة الأولى وإهمال `Gamal` و`Ameer`، وهو ما يُنجز بدمج `slice` و`reverse`.
المطلوب الثاني: طباعة `my.slice("????")` لتعطي `["Elham", "Mazero"]`، ويجب استبدال `"????"` برقمين صحيحين يحدّدان بداية ونهاية الشريحة المطلوبة.
المطلوب الثالث: طباعة النص `"Elzero"`، ويمكن الوصول إليه بربط عناصر المصفوفة ببعضها باستخدام `join` أو دمج القيم المتاحة.
المطلوب الرابع: طباعة `"rO"` باستخدام `slice` مع قيم منخفضة و`reverse` و`join` لقلب ترتيب حرفين من النص.
خلاصة الدرس: تدريب عملي على دمج عدة طرق للمصفوفات معًا للوصول إلى نتيجة دقيقة، ونتيجة التشغيل الصحيحة هي ما هو مكتوب في تعليقات `console.log`.

## الدرس 48 — Loop – For and The Concept Of Loop
**الدرس على الموقع:** https://elzero.org/javascript-2021-loop-for-and-the-concept-of-loop/

### الكود الموجود في الدرس
```javascript
/* 
  Loop
  - For
  for ([1] [2] [3]) {
    // Block Of Code
  }
*/

for (let i = 0; i < 10; i++) {
  console.log(i);
}
```

### الشرح بالعربي
يُعرّف هذا الدرس الحلقة `for` وفكرة الحلقات (Loop) عمومًا، وهي طريقة لتكرار تنفيذ كتلة كود أكثر من مرة دون كتابة السطر يدويًا.
تركيب الحلقة يتكوّن من ثلاثة أجزاء داخل القوسين: `[1]` متغيّر العدّاد، و`[2]` شرط الاستمرار، و`[3]` خطوة التحديث.
في الكود: الجزء الأول `let i = 0` يبدأ عدّادًا اسمه `i` من الصفر.
والجزء الثاني `i < 10` شرط يقول: استمر طالما أن `i` أصغر من 10، وإذا انتهى الشرط تتوقف الحلقة.
والجزء الثالث `i++` يزيد العدّاد واحدًا بعد كل دورة حتى لا تدور الحلقة إلى ما لا نهاية.
كتلة الكود `{ console.log(i); }` تُنفَّذ في كل دورة، فتطبع `i` الحالية في الـ Console.
النتيجة المتوقعة عند التشغيل هي طباعة الأرقام من `0` إلى `9` كلٌّ في سطر مستقل (عشرة أسطر)، لأن الرقم 10 نفسه لا يحقق الشرط `i < 10`.

## الدرس 49 — Loop On Sequences
**الدرس على الموقع:** https://elzero.org/javascript-2021-loop-on-sequences/

### الكود الموجود في الدرس
```javascript
/* 
  Loop
  - Loop On Sequences 
*/

let myFriends = [1, 2, "Osama", "Ahmed", 3, 4, "Sayed", 6, "Ali"];

let onlyNames = [];

for (let i = 0; i < myFriends.length; i++) {
  if (typeof myFriends[i] === "string") {
    onlyNames.push(myFriends[i]);
  }
}

console.log(onlyNames);

// console.log(myFriends[0]);
// console.log(myFriends[1]);
// console.log(myFriends[2]);
// console.log(myFriends[3]);
// console.log(myFriends[4]);

// for (let i = 0; i < myFriends.length; i++) {
//   console.log(myFriends[i]);
// }
```

### الشرح بالعربي
يعرض الدرس كيف نمرّ على تسلسل (Sequence) من العناصر أي مصفوفة باستخدام حلقة `for` بدل الطباعة اليدوية لكل عنصر.
المصفوفة `myFriends` تحتوي أرقامًا وأسماءً معًا: `[1, 2, "Osama", "Ahmed", 3, 4, "Sayed", 6, "Ali"]`.
وننشئ مصفوفة فارغة `onlyNames = []` لتخزين الأسماء فقط داخلها.
الحلقة تبدأ من `i = 0` وتستمر طالما `i < myFriends.length` (طول المصفوفة) وتزيد `i` في كل دورة.
داخل الحلقة نستخدم `if (typeof myFriends[i] === "string")` للتحقق هل العنصر الحالي من نوع نص (string)؟
إذا كان نصًا نضيفه إلى `onlyNames` باستخدام `push`، أما الأرقام فنتخطاها.
النتيجة المتوقعة لطباعة `onlyNames` هي `["Osama", "Ahmed", "Sayed", "Ali"]`.
أما الأسطر المعلّقة في الأسفل فهي طرق قديمة يدوية (الوصول بالفهرس أو حلقة مكررة للطباعة) وُضعت للمقارنة مع الحلقة المنظمة.

## الدرس 50 — Nested Loops And Trainings
**الدرس على الموقع:** https://elzero.org/javascript-2021-nested-loops-and-trainings/

### الكود الموجود في الدرس
```javascript
/* 
  Loop 
  - Nested Loops
*/

let products = ["Keyboard", "Mouse", "Pen", "Pad", "Monitor"];

let colors = ["Red", "Green", "Black"];

let models = [2020, 2021];

for (let i = 0; i < products.length; i++) {
  console.log("#".repeat(15));
  console.log(`# ${products[i]}`);
  console.log("#".repeat(15));
  console.log("Colors: ");
  for (let j = 0; j < colors.length; j++) {
    console.log(`- ${colors[j]}`);
  }
  console.log("Models: ");
  for (let k = 0; k < models.length; k++) {
    console.log(`- ${models[k]}`);
  }
}
```

### الشرح بالعربي
يشرح الدرس الحلقات المتداخلة (Nested Loops) أي حلقة داخل حلقة أخرى، مع تدريبات عملية على استخدامها.
نعرّف ثلاثة مصفوفات: `products` تحتوي خمسة منتجات، و`colors` تحتوي ثلاثة ألوان، و`models` تحتوي موديلين `2020` و`2021`.
الحلقة الخارجية بمتغيّر `i` تمرّ على كل منتج في `products`؛ ولكل منتج تطبع سطرًا فاصلًا من `#` مكرّرة 15 مرة، ثم عنوان المنتج مثل `# Keyboard`، ثم فاصلًا آخر.
ثم تطبع كلمة `Colors:` وتدخل الحلقة الداخلية الأولى بمتغيّر `j` التي تمرّ على كل لون وتطبعه في سطر يبدأ بـ `- ` مثل `- Red`، وتستمر هذه الحلقة الداخلية لكل منتج.
وبعد الانتهاء من الألوان تطبع `Models:` وتدخل الحلقة الداخلية الثانية بمتغيّر `k` التي تطبع كل موديل في سطر مثل `- 2020`.
أي أن الحلقة الداخلية تعمل كاملة مع كل دورة واحدة من الحلقة الخارجية، لذلك تتكرر الألوان والموديلات تحت كل منتج.
النتيجة المتوقعة عند التشغيل: خمسة كتل (لكل منتج) وكل كتلة فيها الفاصل والعنوان وثلاثة ألوان وموديلان، بإجمالي كثير من الأسطر في الـ Console.
