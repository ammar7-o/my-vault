# الدرس 30 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 146 إلى 150 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 146 — Regular Expression Challenge
**الدرس على الموقع:** https://elzero.org/javascript-2021-regular-expression-challenge/

### الكود الموجود في الدرس
```javascript
/*
  Regular Expression
  - Challenge
*/

let url1 = 'elzero.org';
let url2 = 'http://elzero.org';
let url3 = 'https://elzero.org';
let url4 = 'https://www.elzero.org';
let url5 = 'https://www.elzero.org:8080/articles.php?id=100&cat=topics';

let re = //;

console.log(url1.match(re));
console.log(url2.match(re));
console.log(url3.match(re));
console.log(url4.match(re));
console.log(url5.match(re));
```

### الشرح بالعربي
هذا الدرس عبارة عن تحدٍّ عملي لتثبيت معرفتك بالتعبيرات النمطية (Regular Expression). في البداية نعرّف خمس متغيرات تمثل أشكالًا مختلفة لروابط الموقع: رابطًا بدون بروتوكول، ورابطًا بـ `http`، وآخر بـ `https`، ورابطًا يبدأ بـ `www`، ورابطًا كاملًا يحتوي على رقم المنفذ `8080` ومسار الملف ومعاملات الاستعلام.
المطلوب منك هو كتابة تعبير نمطي واحد يوضع في المتغير `re` يستطيع التعامل مع كل هذه الحالات الخمس معًا.
الدالة `match` تُنفَّذ على كل رابط وتُعيد مصفوفة (Array) تحتوي على أول تطابق وجميع المجموعات (Groups) إن وُجدت، وإذا لم يوجد أي تطابق تُعيد `null`.
لاحظ أن السطر `let re = //;` مكتوب في الدرس بهذا الشكل وهو في الحقيقة تعليق فارغ، أي أن التعبير النمطي متروك لك لتكتبه بنفسك داخل الشرطتين المائلتين.
عند حل التحدي بشكل صحيح ستُعيد `match` مصفوفة غير فارغة لكل الروابط الخمسة؛ ولهذا يجب أن يكون تعبيرك مرنًا ليحتوي على جزء اختياري للبروتوكول، وجزء اختياري لـ `www`، وجزء اختياري لرقم المنفذ والمسار.

## الدرس 147 — OOP Introduction
**الدرس على الموقع:** https://elzero.org/javascript-2021-oop-introduction/

### الكود الموجود في الدرس
هذا الدرس يحتوي على شرائح (Slides) فقط بدون كود

### الشرح بالعربي
هذا الدرس مقدمة نظرية لمفهوم البرمجة كائنية التوجّه (Object Oriented Programming) ولا يحتوي على أي كود، بل على شرائح يمكن تحميلها من الموقع.
الفكرة الأساسية هي الانتقال من التفكير بالمتغيرات والدوال المتفرقة إلى التفكير بالكائنات التي تجمع البيانات والسلوك في وحدة واحدة.
تُبنى البرمجة الكائنية على أربعة مبادئ: التغليف (Encapsulation) الذي يخفي التفاصيل الداخلية، والوراثة (Inheritance) التي تسمح لصنف بأن يرث من صنف آخر، وتعدد الأشكال (Polymorphism) الذي يجعل نفس الدالة تتصرف بطرق مختلفة، والتجريد (Abstraction) الذي يركّز على الوظيفة لا على التفاصيل.
بعد هذا الدرس ستتعلم كيف نصنع قوالب (Classes) لإنشاء كائنات متعددة بنفس الخصائص والدوال، وهذا ما سنراه عمليًا في الدروس التالية.

## الدرس 148 — Constructor Function Introduction
**الدرس على الموقع:** https://elzero.org/javascript-2021-constructor-function/

### الكود الموجود في الدرس
```javascript
/*
  Constructor Function
*/

function User(id, username, salary) {
  this.i = id;
  this.u = username;
  this.s = salary + 1000;
}

let userOne = new User(100, "Elzero", 5000);
let userTwo = new User(101, "Hassan", 6000);
let userThree = new User(102, "Sayed", 7000);

console.log(userOne.i);
console.log(userOne.u);
console.log(userOne.s);

console.log(userTwo.i);
console.log(userTwo.u);
console.log(userTwo.s);

console.log(userThree.i);
console.log(userThree.u);
console.log(userThree.s);

// const userOne = {
//   id: 100,
//   username: "Elzero",
//   salary: 5000,
// };

// const userTwo = {
//   id: 101,
//   username: "Hassan",
//   salary: 6000,
// };

// const userThree = {
//   id: 102,
//   username: "Sayed",
//   salary: 7000,
// };
```

### الشرح بالعربي
هنا نتعلم فكرة دالة الصانع (Constructor Function) التي تُستخدم كقالب لإنشاء كائنات متشابهة بدل تكرار كتابة كائن منفصل لكل مستخدم.
الدالة `User` تستقبل ثلاث معاملات هي `id` و`username` و`salary`، وكلمة `this` داخل الدالة تشير إلى الكائن الجديد الذي سيتم إنشاؤه.
في السطر `this.i = id;` نخزّن المعرّف داخل الخاصية `i`، وكذلك `u` للاسم و`s` للراتب، مع إضافة `1000` إلى قيمة الراتب.
عند استدعاء الدالة بكلمة `new` تُنشأ نسخة جديدة (Instance) من الكائن، وكل نسخة تحصل على قيمها الخاصة بها.
تم إنشاء ثلاثة كائنات: `userOne` و`userTwo` و`userThree`؛ ولاحظ أن كل واحد منها مستقل تمامًا عن الآخر حتى لو تغيّرت قيمه.
عند تنفيذ `console.log` سيُطبع لكل كائن معرّفه واسمه وراتبه بعد الزيادة، أي: `100 / Elzero / 6000` ثم `101 / Hassan / 7000` ثم `102 / Sayed / 8000`.
الجزء المعلَّق في نهاية الدرس يوضّح الطريقة القديمة وهي إنشاء كائن منفصل يدويًا لكل مستخدم، وهذا يوضّح مقدار التوفير الذي تقدمه دالة الصانع.

## الدرس 149 — Constructor Function New Syntax
**الدرس على الموقع:** https://elzero.org/javascript-2021-constructor-function-new-syntax/

### الكود الموجود في الدرس
```javascript
/*
  Constructor Function
  - New Syntax
*/

class User {
  constructor(id, username, salary) {
    this.i = id;
    this.u = username;
    this.s = salary + 1000;
  }
}

let userOne = new User(100, "Elzero", 5000);

console.log(userOne.i);
console.log(userOne.u);
console.log(userOne.s);

console.log(userOne instanceof User);
console.log(userOne.constructor === User);
```

### الشرح بالعربي
في هذا الدرس نتعرف على الصيغة الحديثة (New Syntax) لإنشاء القوالب باستعمال كلمة `class` بدل دالة عادية، وهي الطريقة الأوضح والأنسب للبرمجة الكائنية.
الصنف `User` يحتوي على دالة خاصة اسمها `constructor` وهي التي تُنفَّذ تلقائيًا عند إنشاء كائن جديد بواسطة `new`، وفيها يتم تعريف الخصائص `i` و`u` و`s`.
الفرق الجوهري عن الدرس السابق أن الشكل تغيّر فقط، أما النتيجة عند التشغيل فهي نفسها: كائن يحمل الخصائص المطلوبة وقيمة الراتب بعد إضافة `1000`.
بعد إنشاء `userOne` سيُطبع: `100` ثم `Elzero` ثم `6000`.
العامل `instanceof` يُستخدم للتحقق مما إذا كان الكائن منتميًا إلى صنف معيّن، ونتيجته هنا `true` لأن `userOne` أُنشئ من الصنف `User`.
أما `userOne.constructor === User` فتتحقق من أن الدالة التي بنت هذا الكائن هي نفسها الصنف `User`، ونتيجتها أيضًا `true`.
هذان السطران الأخيران مهمّان جدًا للتحقق من نوع الكائنات، وسنحتاجهما كثيرًا في الدروس القادمة عند الوراثة.

## الدرس 150 — Deal With Properties And Methods
**الدرس على الموقع:** https://elzero.org/javascript-2021-deal-with-properties-and-methods/

### الكود الموجود في الدرس
```javascript
/*
  Constructor Function
  - Deal With Properties And Methods
*/

class User {
  constructor(id, username, salary) {
    // Properties
    this.i = id;
    this.u = username || "Unknown";
    this.s = salary < 6000 ? salary + 500 : salary;
    this.msg = function () {
      return `Hello ${this.u} Your Salary Is ${this.s}`;
    };
  }
  // Methods
  writeMsg() {
    return `Hello ${this.u} Your Salary Is ${this.s}`;
  }
}

let userOne = new User(100, "Elzero", 5000);
let userTwo = new User(101, "", 6000);

console.log(userOne.u);
console.log(userOne.s);
console.log(userOne.msg());
console.log(userOne.writeMsg());

console.log(userTwo.u);
console.log(userTwo.s);
console.log(userTwo.msg); // Native Code
console.log(userTwo.writeMsg); // Native Code
```

### الشرح بالعربي
هذا الدرس يوضّح الفرق بين الخصائص (Properties) والدوال (Methods) داخل الصنف، وكيفية التعامل مع كل منهما.
الخاصية `this.u = username || "Unknown";` تعني أنه إذا كان الاسم فارغًا أو غير مُمرَّر فسيتم تعيين القيمة الافتراضية `"Unknown"`.
أما `this.s = salary < 6000 ? salary + 500 : salary;` فهي معامل شرطي ثلاثي: إن كان الراتب أقل من `6000` يُضاف إليه `500`، وإلا يُترك كما هو.
الدالة `msg` عُرِّفت داخل الـ `constructor` كخاصية تحمل دالة، بينما الدالة `writeMsg` عُرِّفت خارج الـ `constructor` كطريقة (Method) من طرق الصنف.
النتيجة عند التشغيل: سيطبع `Elzero` و`5500` لأن الراتب أقل من `6000`، ثم نصّ `msg()` ونصّ `writeMsg()` وهما متساويان.
أما الكائن `userTwo` فاسمه فارغ لذلك سيصبح `"Unknown"`، وراتبه `6000` لن يتغير لأنه ليس أقل من `6000`.
لاحظ الفرق المهم: `console.log(userTwo.msg)` بدون أقواس يطبع كود الدالة نفسه، و`console.log(userTwo.writeMsg)` بدون أقواس يطبع أيضًا كود الدالة، ولهذا كُتب بجانبهما تعليق `Native Code`.
الدرس يعلّمك قاعدة عملية: استخدم الأقواس `()` عند تنفيذ الدالة، واتركها عند الرغبة في عرض الدالة نفسها بدل نتيجتها.
