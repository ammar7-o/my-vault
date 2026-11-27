# الدرس 32 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 156 إلى 160 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 156 — Add To Prototype Chain
**الدرس على الموقع:** https://elzero.org/javascript-2021-add-to-prototype-chain/

### الكود الموجود في الدرس
```javascript
/*
  Prototype
  - Add To Prototype Chain
  - Extend Built In Constructors Features
*/

class User {
  constructor(id, username) {
    this.i = id;
    this.u = username;
  }
  sayHello() {
    return `Hello ${this.u}`;
  }
}

let userOne = new User(100, "Elzero");
console.log(userOne.u);
console.log(User.prototype);
console.log(userOne);

User.prototype.sayWelcome = function () {
  return `Welcome ${this.u}`;
};

Object.prototype.love = "Elzero Web School";

String.prototype.addDotBeforeAndAfter = function (val) {
  return `.${this}.`;
};

let myString = "Elzero";
```

### الشرح بالعربي
نبدأ بتعريف كلاس `User` يحتوي على `constructor` يضع الخصائص `i` و`u` على الكائن، ودالة `sayHello` ترجع تحية باسم المستخدم. ثم ننشئ كائنًا اسمه `userOne`، وطباعة `userOne.u` تُظهر القيمة `Elzero`، وطباعة `User.prototype` تُظهر كائن النموذج (Prototype) الذي تُنشأ عنه كل نسخ الكلاس. المهم هنا أن أي شيء نضيفه إلى `User.prototype` يصبح متاحًا لجميع الكائنات المشتقة من هذا الكلاس، فنضيف `sayWelcome` فتصبح الدالة متاحة لكل مستخدم. بعد ذلك نضيف خاصية `love` إلى `Object.prototype`، وبذلك ترثها جميع الكائنات في جافاسكربت لأنها ترث في النهاية من `Object`. وأخيرًا نضيف دالة إلى `String.prototype` اسمها `addDotBeforeAndAfter`، فتصبح كل نصوص جافاسكربت قادرة على استدعائها وتأطير النص بنقطتين من الجهتين. هذه هي فكرة توسيع سلسلة البروتوتايب (Prototype Chain) وريثة المُنشئات المدمجة.

## الدرس 157 — Object Meta Data And Descriptor Part 1
**الدرس على الموقع:** https://elzero.org/javascript-2021-object-meta-data-and-descriptor-part-1/

### الكود الموجود في الدرس
```javascript
/*
  Object Meta Data And Descriptor
  - writable
  - enumerable
  - configurable [Cannot Delete Or Reconfigure]
*/

const myObject = {
  a: 1,
  b: 2,
};

Object.defineProperty(myObject, "c", {
  writable: false,
  enumerable: true,
  configurable: false,
  value: 3,
});

// Object.defineProperty(myObject, "c", {
//   writable: false,
//   enumerable: true,
//   configurable: true, <= Cannot redefine property
//   value: 3,
// });

myObject.c = 100;

console.log(delete myObject.c);

for (let prop in myObject) {
  console.log(prop, myObject[prop]);
}

console.log(myObject);
```

### الشرح بالعربي
هذا الدرس يشرح البيانات الوصفية (Descriptors) الخاصة بخصائص الكائن. ننشئ كائنًا فيه `a` و`b`، ثم نستخدم `Object.defineProperty` لإضافة خاصية جديدة اسمها `c` بثلاث وصفات: `writable: false` تعني أنه يُمنع تعديل القيمة، `enumerable: true` تعني أن الخاصية تظهر عند التكرار بحلقة `for...in`، و`configurable: false` تعني أنه يُمنع حذف الخاصية أو إعادة تعريفها مرة أخرى. التعليق المحذوف في الكود يوضّح أن محاولة إعادة تعريف `c` مرة أخرى سترمي خطأ لأن `configurable` كانت `false`. عندما نحاول `myObject.c = 100` فإن القيمة تبقى `3` لأن الخاصية غير قابلة للكتابة. ثم `delete myObject.c` تطبع `false` لأن الحذف ممنوع. في حلقة `for...in` نطبع `a` و`b` و`c` مع قيمها لأن الثلاثة قابلة للعرض (enumerable)، وأخيرًا تطبع الطبعة أن الكائن ما زال يحتوي على `c` بقيمته الأصلية.

## الدرس 158 — Object Meta Data And Descriptor Part 2
**الدرس على الموقع:** https://elzero.org/javascript-2021-object-meta-data-and-descriptor-part-2/

### الكود الموجود في الدرس
```javascript
/*
  Object Meta Data And Descriptor
  - Define Multiple Properties
  - Check Descriptors
*/

const myObject = {
  a: 1,
  b: 2,
};

Object.defineProperties(myObject, {
  c: {
    configurable: true,
    value: 3,
  },
  d: {
    configurable: true,
    value: 4,
  },
  e: {
    configurable: true,
    value: 5,
  },
});

console.log(myObject);

console.log(Object.getOwnPropertyDescriptor(myObject, "d"));
console.log(Object.getOwnPropertyDescriptors(myObject));
```

### الشرح بالعربي
نبدأ بنفس الكائن الذي يحوي `a` و`b`، ثم نستخدم `Object.defineProperties` لإضافة عدة خصائص دفعة واحدة في نداء واحد، وهي `c` و`d` و`e`، ولكل واحدة نحدد وصفاتها بشكل منفصل (هنا `configurable: true` مع قيمة كل خاصية). بعد التعريف تطبع الطبعة الكائن كاملًا وهو الآن يحتوي على خمس خصائص. ثم نستخدم `Object.getOwnPropertyDescriptor` لاستخراج وصفات خاصية واحدة محددة، فتظهر في الطرفية عناصر مثل `value` و`writable` و`enumerable` و`configurable` الخاصة بالخاصية `d`. وأخيرًا `Object.getOwnPropertyDescriptors` ترجع كائنًا كاملًا يحوي وصفات كل خصائص الكائن دفعة واحدة، وهذه الطريقة مفيدة لمعرفة الإعدادات الدقيقة لكل خاصية أو نسخها إلى كائن آخر.

## الدرس 159 — Date And Time Introduction
**الدرس على الموقع:** https://elzero.org/javascript-2021-date-and-time-introduction/

### الكود الموجود في الدرس
```javascript
/*
  Date And Time
  - Date Constructor

  Static Methods
  - Date.now()

  - To Track Time You Need Starting Point
  - Epoch Time Or Unix Time In Computer Science Is The Number of Seconds Since January 1, 1970.
  - Why 1970 [829 Days To 136 Years]

  Search For 
  - Year 2038 Problem in Computer Science.
*/

let dateNow = new Date();

console.log(dateNow);

console.log(Date.now()); // 1000 Mill = 1 Second

let seconds = Date.now() / 1000; // Number Of Seconds
console.log(`Seconds ${seconds}`);

let minutes = seconds / 60; // Number Of Minutes
console.log(`Minutes ${minutes}`);

let hours = minutes / 60; // Number Of Hours
console.log(`Hours ${hours}`);

let days = hours / 24; // Number Of Days
console.log(`Days ${days}`);

let years = days / 365; // Number Of Years
console.log(`Years ${years}`);
```

### الشرح بالعربي
نستورد كائن `Date` بإنشائه عبر `new Date()`، فنحصل على التاريخ والوقت الحالي ويظهر في الطرفية. ثم نستخدم الطريقة الثابتة `Date.now()` التي ترجع عدد الثواني (بالأحرى الميلي ثواني) المنقضية منذ نقطة البداية. لنَتتبّع الوقت نحتاج نقطة انطلاق، وهذه هي Epoch Time أو Unix Time، أي عدد الثواني منذ 1 يناير 1970. ثم نحوّل القيمة خطوة بخطوة: القسمة على `1000` تعطينا عدد الثواني، وقسمتها على `60` تعطي الدقائق، وعلى `60` أخرى تعطي الساعات، وعلى `24` تعطي الأيام، وقسمتها على `365` تعطي عدد السنوات. ملاحظة مهمة: `Date.now()` ترجع ميلي ثواني، أي أن 1000 ميلي ثانية تساوي ثانية واحدة. يُستحسن البحث عن مشكلة العام 2038 في علوم الحاسوب لمعرفة حدود الأنظمة القديمة.

## الدرس 160 — Get Date And Time
**الدرس على الموقع:** https://elzero.org/javascript-2021-get-date-and-time/

### الكود الموجود في الدرس
```javascript
/*
  Date And Time
  - getTime() => Number Of Milliseconds
  - getDate() => Day Of The Month
  - getFullYear()
  - getMonth() => Zero Based
  - getDay() => Day Of The Week
  - getHours()
  - getMinutes()
  - getSeconds()
*/

let dateNow = new Date();
let birthday = new Date("Oct 25, 82");
let dateDiff = dateNow - birthday;

console.log(dateDiff);
console.log(dateDiff / 1000 / 60 / 60 / 24 / 365);

console.log(dateNow);
console.log(dateNow.getTime());
console.log(dateNow.getDate());
console.log(dateNow.getFullYear());
console.log(dateNow.getMonth());
console.log(dateNow.getDay());
console.log(dateNow.getHours());
console.log(dateNow.getMinutes());
console.log(dateNow.getSeconds());
```

### الشرح بالعربي
ننشئ كائنًا `dateNow` يمثل التاريخ الحالي، وكائنًا آخر `birthday` من نص التاريخ `Oct 25, 82`، ثم نطرح أحدهما من الآخر فيحصل `dateDiff` على فرق الزمن بوحدة الميلي ثانية. الطبعة الأولى تطبع هذا الرقم الكبير، والطبعة الثانية تقسمه على `1000 / 60 / 60 / 24 / 365` لتحوّل الميلي ثواني إلى ثوانٍ ثم دقائق ثم ساعات ثم أيام ثم سنوات، فنعرف كم سنة مضت بين التاريخين. ثم نعرض طرق جلب عناصر التاريخ من الكائن: `getTime()` ترجع الميلي ثواني منذ 1970، و`getDate()` ترجع يوم الشهر (من 1 إلى 31)، و`getFullYear()` ترجع السنة كاملة مثل 2026، و`getMonth()` ترجع الشهر لكن تبدأ العدّ من صفر (يناير = 0)، و`getDay()` ترجع رقم يوم الأسبوع (الأحد = 0)، وأخيرًا `getHours()` و`getMinutes()` و`getSeconds()` ترجع الساعة والدقيقة والثانية.
