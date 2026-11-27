# الدرس 24 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 116 إلى 120 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 116 — Destructuring Arrays Part 2
**الدرس على الموقع:** https://elzero.org/javascript-2021-destructuring-arrays-part-2/

### الكود الموجود في الدرس
```javascript
/*
  Destructuring
  - Destructuring Array Advanced Examples
*/

let myFriends = ["Ahmed", "Sayed", "Ali", ["Shady", "Amr", ["Mohamed", "Gamal"]]];

// console.log(myFriends[3][2][1]);

// let [, , , [a, , [, b]]] = myFriends;

let [, , , [a, , [, b]]] = myFriends;

console.log(a); // Shady
console.log(b); // Gamal
```

### الشرح بالعربي
هذا الدرس يشرح التخلّص من الترتيب (Destructuring) في المصفوفات المتداخلة (Nested Arrays).
نبدأ بمصفوفة `myFriends` تحتوي ثلاث عناصر نصية ثم مصفوفة فرعية، وهذه الفرعية بدورها تحتوي مصفوفة أخرى بداخلها.
السطر المعلّق `myFriends[3][2][1]` يوضّح الطريقة التقليدية للوصول إلى عنصر داخل عمق متعدد، وهي طويلة ويصعب قراءتها.
ثم نطبّق التخلّص من الترتيب: الفراغات `, , ,` تعني تجاوز العناصر الثلاثة الأولى دون إسنادها لأي متغيّر.
العنصر الرابع يُفكَّك داخل قوسين، مع تجاوز عنصر "Amr" بالفراغة التي تليه، ثم فكّك المصفوفة الأعمق للوصول إلى عنصر أخير.
النتيجة أن المتغيّر `a` يستلم القيمة "Shady" والمتغيّر `b` يستلم القيمة "Gamal".
عند التشغيل يطبع `Shady` ثم `Gamal` في وحدة التحكم، وكأننا حصلنا على العمق الثالث بسطرين فقط.

## الدرس 117 — Destructuring Arrays Part 3 Swap Variables
**الدرس على الموقع:** https://elzero.org/javascript-2021-destructuring-arrays-part-3-swap-variables/

### الكود الموجود في الدرس
```javascript
/*
  Destructuring
  - Destructuring Array => Swapping Variables
*/

let book = "Video";
let video = "Book";

// // Save Book Value In Stash
// let stash = book; // Video

// // Change Book Value
// book = video; // Book

// // Change Video Value
// video = stash; // Video

[book, video] = [video, book];

console.log(book);
console.log(video);
```

### الشرح بالعربي
هذا الدرس يعرض طريقة عملية لتبديل قيم متغيّرين (Swapping) باستخدام التخلّص من الترتيب.
نبدأ بمتغيّرين: `book` قيمته "Video" و`video` قيمته "Book"، أي أن القيم متبادلة الأسماء أصلًا.
الأسطر المعلّقة تشرح الطريقة الكلاسيكية: نحفظ قيمة `book` في متغيّر مؤقّت اسمه `stash`، ثم نسند لـ`book` قيمة `video`، وأخيرًا نعيد قيمة `stash` إلى `video`.
الطريقة التقليدية تحتاج متغيّرًا إضافيًا وثلاث خطوات يدويًا، وهنا يأتي سطر `[book, video] = [video, book];` كبديل مختصر.
يتم إنشاء مصفوفة مؤقّتة على اليمين تحتوي القيمتين بترتيبهما الجديد، ثم تُفكَّك في اليسار وتُسند إلى `book` و`video`.
عند التشغيل يطبع `Book` ثم `Video`، أي أن القيمتين تبادلتا بنجاح في سطر واحد فقط.

## الدرس 118 — Destructuring Objects Part 1
**الدرس على الموقع:** https://elzero.org/javascript-2021-destructuring-objects-part-1/

### الكود الموجود في الدرس
```javascript
/*
  Destructuring
  - Destructuring Object
*/

const user = {
  theName: "Osama",
  theAge: 39,
  theTitle: "Developer",
  theCountry: "Egypt",
};

// console.log(user.theName);
// console.log(user.theAge);
// console.log(user.theTitle);
// console.log(user.theCountry);

// let theName = user.theName;
// let theAge = user.theAge;
// let theTitle = user.theTitle;
// let theCountry = user.theCountry;

// console.log(theName);
// console.log(theAge);
// console.log(theTitle);
// console.log(theCountry);

// ({ theName, theAge, theTitle, theCountry } = user);
const { theName, theAge, theCountry } = user;

console.log(theName);
console.log(theAge);
console.log(theCountry);
```

### الشرح بالعربي
هذا الدرس يبدأ شرح التخلّص من الترتيب على الكائنات (Objects)، وهو الأشهر في JavaScript.
لدينا كائن `user` فيه خصائص: الاسم والعمر والمسمّى الوظيفي والدولة.
الأسطر المعلّقة الأولى تبيّن الطريقة المعتادة `user.theName` وهي صحيحة لكنها مكرّرة وطويلة.
الأسطر المعلّقة التالية تبيّن نسخ كل خاصية إلى متغيّر مستقل يدويًا، وهذه الطريقة مملّة مع الكائنات الكبيرة.
الحل هو استخدام القوسين `{ }` على يسار الإسناد، وبمجرّد ذكر أسماء الخصائص نحصل على متغيّرات بنفس الأسماء تلقائيًا.
نلاحظ أن السطر `({ theName, ... } = user);` يحتاج قوسين خارجيين لأنه يُنفَّذ كتعبير، أما `const { ... } = user;` فلا يحتاجهما.
في هذا الدرس نستخدم `const { theName, theAge, theCountry } = user;` لاستخراج ثلاث خصائص فقط.
عند التشغيل يطبع `Osama` ثم `39` ثم `Egypt`، وبذلك نحصل على القيم دون الحاجة لكتابة اسم الكائن في كل مرة.

## الدرس 119 — Destructuring Objects Part 2
**الدرس على الموقع:** https://elzero.org/javascript-2021-destructuring-objects-part-2/

### الكود الموجود في الدرس
```javascript
/*
  Destructuring
  - Destructuring Object
  --- Naming The Variables
  --- Add New Property
  --- Nested Object
  --- Destructuring The Nested Object Only
*/

const user = {
  theName: "Osama",
  theAge: 39,
  theTitle: "Developer",
  theCountry: "Egypt",
  theColor: "Black",
  skills: {
    html: 70,
    css: 80,
  },
};

const {
  theName: n,
  theAge: a,
  theCountry,
  theColor: co = "Red",
  skills: { html: h, css },
} = user;

console.log(n);
console.log(a);
console.log(theCountry);
console.log(co);
console.log(`My HTML Skill Progress Is ${h}`);
console.log(`My CSS Skill Progress Is ${css}`);

const { html: skillOne, css: skillTwo } = user.skills;

console.log(`My HTML Skill Progress Is ${skillOne}`);
console.log(`My CSS Skill Progress Is ${skillTwo}`);
```

### الشرح بالعربي
هذا الدرس يتوسّع في التخلّص من الترتيب على الكائنات بأربع تقنيات متقدّمة.
الأولى: إعادة التسمية باستخدام النقطتين، مثل `theName: n` فتصبح القيمة في متغيّر اسمه `n` بدل اسم الخاصية.
الثانية: إسناد قيمة افتراضية، مثل `theColor: co = "Red"`، فإن لم تكن الخاصية موجودة في الكائن يأخذ المتغيّر القيمة الافتراضية.
الثالثة: فكّك الخاصية المتداخلة (Nested Object) مثل `skills` بقوسين `{ html: h, css }` فيأخذ `h` قيمة 70 ويأخذ `css` قيمتها 80 مباشرة.
لاحظنا أن `theCountry` كُتب بلا إعادة تسمية، فيصبح المتغيّر باسمه الأصلي `theCountry`، وكذلك `css` في المتداخلة.
الرابعة: فكّك الكائن الفرعي وحده بفصله عن الأم، وهذا ما فعلناه في السطر `const { html: skillOne, css: skillTwo } = user.skills;`.
عند التشغيل تُطبع القيم المستخرجة ثم تقدّم المهارة HTML وCSS مرتين حسب الطريقتين المتساويتين في النتيجة.

## الدرس 120 — Destructuring Function Parameters
**الدرس على الموقع:** https://elzero.org/javascript-2021-destructuring-function-parameters/

### الكود الموجود في الدرس
```javascript
/*
  Destructuring
  - Destructuring Function Parameters
*/

const user = {
  theName: "Osama",
  theAge: 39,
  skills: {
    html: 70,
    css: 80,
  },
};

showDetails(user);

// function showDetails(obj) {
//   console.log(`Your Name Is ${obj.theName}`);
//   console.log(`Your Age Is ${obj.theAge}`);
//   console.log(`Your CSS Skill Progress Is ${obj.skills.css}`);
// }

function showDetails({ theName: n, theAge: a, skills: { css: c } } = user) {
  console.log(`Your Name Is ${n}`);
  console.log(`Your Age Is ${a}`);
  console.log(`Your CSS Skill Progress Is ${c}`);
}
```

### الشرح بالعربي
هذا الدرس يجمع ما سبق: تطبيق التخلّص من الترتيب مباشرة على معاملات الدالة (Function Parameters).
لدينا كائن `user` فيه الاسم والعمر ومهارة CSS متداخلة داخل `skills`، ثم نستدعي `showDetails(user)`.
الطريقة المعلّقة تبيّن الشكل التقليدي: الدالة تستقبل `obj` ثم تطبع `obj.theName` و`obj.theAge` و`obj.skills.css` في كل سطر.
الشكل المختصر يجعل الدالة تستقبل الكائن وتفكّكه فورًا في المعامل نفسه باستخدام القوسين `{ theName: n, theAge: a, skills: { css: c } }`.
أي أن الدالة لا تحتاج اسمًا للمستقبِل ثم فكّكه بعده، بل تفكّكه من أول سطر وتُسمّي المتغيّرات أثناء الفكّ.
وإذا لم يُمرَّر أي معامل عند الاستدعاء، فإن `= user` يعطيها القيمة الافتراضية وهو الكائن `user`، فتعمل الدالة كما لو استُدعيت بتمريره.
عند التشغيل تطبع: `Your Name Is Osama` ثم `Your Age Is 39` ثم `Your CSS Skill Progress Is 80`.
