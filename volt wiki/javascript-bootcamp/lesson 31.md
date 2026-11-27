# الدرس 31 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 151 إلى 155 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 151 — Update Properties & Built In Constructors
**الدرس على الموقع:** https://elzero.org/javascript-2021-update-properties-built-in-constructors/

### الكود الموجود في الدرس
```javascript
/*
  Constructor Function
  - Update Properties
  - Built In Constructors
*/

class User {
  constructor(id, username, salary) {
    this.i = id;
    this.u = username;
    this.s = salary;
  }
  updateName(newName) {
    this.u = newName;
  }
}

let userOne = new User(100, "Elzero", 5000);

console.log(userOne.u);
userOne.updateName("Osama");
console.log(userOne.u);

let strOne = "Elzero";
let strTwo = new String("Elzero");

console.log(typeof strOne);
console.log(typeof strTwo);

console.log(strOne instanceof String);
console.log(strTwo instanceof String);

console.log(strOne.constructor === String);
console.log(strTwo.constructor === String);
```

### الشرح بالعربي
يبدأ الكود بتعريف الكلاس `User` الذي يحتوي على دالة البناء `constructor` التي تستقبل ثلاثة قيم `id` و`username` و`salary` وتخزّنها في خصائص الكائن `this.i` و`this.u` و`this.s`. ثم نضيف دالة (Method) اسمها `updateName` وظيفتها تعديل قيمة الخاصية `u` إلى الاسم الجديد الذي يمرَّر لها، وهذا يوضّح مفهوم «تحديث الخصائص» أي إمكانية تغيير بيانات الكائن بعد إنشائه.
عند إنشاء الكائن `userOne` بالقيم `100` و`"Elzero"` و`5000`، فإن أول `console.log(userOne.u)` يطبع `Elzero`، وبعد استدعاء `userOne.updateName("Osama")` وتغيير قيمة `u`، يطبع السطر التالي `Osama`.
ثم ينتقل الدرس إلى «دوال البناء المدمجة» (Built In Constructors) مثل `String`، فنلاحظ الفرق بين `strOne` وهو نص حرفي (Primitive) و`strTwo` وهو كائن نصّي أُنشئ بواسطة `new String()`. لذلك `typeof strOne` يعطي `string` بينما `typeof strTwo` يعطي `object`.
أما `instanceof String` فيسأل هل القيمة أُنشئت من الكلاس `String`، فتكون النتيجة `false` للنص الحرفي و`true` للكائن. وبالمثل `strOne.constructor === String` تعطي `true` لأن محرّك جافاسكربت يغلّف النص الحرفي مؤقتًا للوصول إلى دوال النص، وكلاهما في النهاية يشير إلى `String`.

## الدرس 152 — Class Static Properties And Methods
**الدرس على الموقع:** https://elzero.org/javascript-2021-class-static-properties-and-methods/

### الكود الموجود في الدرس
```javascript
/*
  Class
  - Static Properties And Methods
*/

class User {
  // Static Property
  static count = 0;

  constructor(id, username, salary) {
    this.i = id;
    this.u = username;
    this.s = salary;
    User.count++;
  }

  // Static Methods
  static sayHello() {
    return `Hello From Class`;
  }
  static countMembers() {
    return `${this.count} Members Created`;
  }
}

let userOne = new User(100, "Elzero", 5000);
let userTwo = new User(101, "Ahmed", 5000);
let userThree = new User(102, "Sayed", 5000);

console.log(userOne.u);
console.log(userTwo.u);
console.log(userOne.count);
console.log(User.count);
console.log(User.sayHello());
console.log(User.countMembers());
```

### الشرح بالعربي
هذا الدرس يشرح الخصائص والدوال «الساكنة» (Static) التي تنتمي إلى الكلاس نفسه ولا تنتمي إلى أي كائن مُنشأ منه. نعرّف خاصية ساكنة `static count = 0` تعمل كعدّاد مشترك لكل الكائنات.
داخل دالة البناء نزيد هذا العدّاد بواسطة `User.count++` في كل مرة يتم فيها إنشاء كائن جديد، لذلك بعد إنشاء `userOne` و`userTwo` و`userThree` تصبح قيمة العدّاد ثلاثة. لاحظ أننا نصل إليها عبر اسم الكلاس `User.count` وليس عبر الكائن.
الدالة الساكنة `static sayHello()` ترجع رسالة نصية ثابتة، وتُستدعى بواسطة اسم الكلاس `User.sayHello()`. أما `static countMembers()` فتستخدم `this.count` حيث يشير `this` هنا داخل الدالة الساكنة إلى الكلاس نفسه، فترجع عدد الأعضاء الذين تم إنشاؤهم.
عند التشغيل تُطبع أسماء المستخدمين `Elzero` و`Ahmed`، ثم قيمة `userOne.count` والتي تعطي `undefined` لأن الكائن لا يمتلك هذه الخاصية، بينما `User.count` يعطي `3`. ثم `User.sayHello()` تطبع `Hello From Class`، و`User.countMembers()` تطبع `3 Members Created`.
الخلاصة: نستخدم `static` للخصائص أو الدوال المشتركة بين كل الكائنات، ولا يمكن الوصول إليها من خلال الكائن المُنشأ بل من خلال الكلاس مباشرة.

## الدرس 153 — Class Inheritance
**الدرس على الموقع:** https://elzero.org/javascript-2021-class-inheritance/

### الكود الموجود في الدرس
```javascript
/*
  Class
  - Inheritance
*/

// Parent Class
class User {
  constructor(id, username) {
    this.i = id;
    this.u = username;
  }
  sayHello() {
    return `Hello ${this.u}`;
  }
}

// Derived Class
class Admin extends User {
  constructor(id, username, permissions) {
    super(id, username);
    this.p = permissions;
  }
}

class Superman extends Admin {
  constructor(id, username, permissions, ability) {
    super(id, username, permissions);
    this.a = ability;
  }
}

let userOne = new User(100, "Elzero");
let adminOne = new Admin(110, "Mahmoud", 1);

console.log(userOne.u);
console.log(userOne.sayHello());
console.log("####");
console.log(adminOne.i);
console.log(adminOne.u);
console.log(adminOne.p);
console.log(adminOne.sayHello());
```

### الشرح بالعربي
هذا الدرس يشرح الوراثة (Inheritance) في الكلاسات، وهي أن يرث كلاس جديد خصائص ودوال كلاس آخر لتجنّب تكرار الكود. الكلاس `User` هنا هو الكلاس الأب (Parent Class) ويحتوي على دالة بناء تُخزّن `id` و`username`، ودالة `sayHello()` ترجع رسالة ترحيب بالاسم.
الكلاس `Admin` هو كلاس مشتق (Derived Class) لأنه يستخدم الكلمة `extends User`، أي أنه يورث كل ما في `User`. داخل دالة البناء الخاصة به نستدعي `super(id, username)` لتنفيذ دالة بناء الكلاس الأب أولًا وتهيئة الخصائص الموروثة، ثم نضيف خاصية جديدة `this.p = permissions`. من المهم أن يكون استدعاء `super` قبل استخدام `this`.
بعد ذلك يعرّف الكلاس `Superman` الذي يرث من `Admin` بدوره، أي سلسلة وراثة من ثلاث مستويات، ويستدعي `super(id, username, permissions)` ثم يضيف خاصية `ability`. هذا يوضّح أن الوراثة يمكن أن تتسلسل.
عند التشغيل نرى أن `userOne.u` يطبع `Elzero` و`userOne.sayHello()` تطبع `Hello Elzero`. ثم بعد الفاصل `####` نجد أن `adminOne` يرث الخصائص `i` و`u` من `User` ويطبع `110` و`Mahmoud`، ويطبع خاصيته الخاصة `p` بالقيمة `1`، كما يستطيع استدعاء الدالة الموروثة `sayHello()` فتطبع `Hello Mahmoud`.

## الدرس 154 — Class Encapsulation
**الدرس على الموقع:** https://elzero.org/javascript-2021-class-encapsulation/

### الكود الموجود في الدرس
```javascript
/*
  Encapsulation
  - Class Fields Are Public By Default
  - Guards The Data Against Illegal Access.
  - Helps To Achieve The Target Without Revealing Its Complex Details.
  - Will Reduce Human Errors.
  - Make The App More Flexible And Manageable.
  - Simplifies The App.
*/

class User {
  // Private Property
  #e;
  constructor(id, username, eSalary) {
    this.i = id;
    this.u = username;
    this.#e = eSalary;
  }
  getSalary() {
    return parseInt(this.#e);
  }
}

let userOne = new User(100, "Elzero", "5000 Gneh");

console.log(userOne.u);
console.log(userOne.getSalary() * 0.3);
```

### الشرح بالعربي
هذا الدرس يشرح مبدأ التغليف (Encapsulation) أي إخفاء البيانات الحسّاسة داخل الكائن وحمايتها من الوصول غير المشروع، وذلك لأن خصائص الكلاس تكون عامة (Public) بشكل افتراضي، أي يمكن لأي أحد قراءتها أو تعديلها من الخارج.
لحل هذه المشكلة نستخدم الخصائص الخاصة (Private) بكتابة علامة `#` قبل اسم الخاصية، وهنا عرّفنا `#e` لإخفاء قيمة الراتب. داخل دالة البناء نخزّن القيم: `this.i` للمعرّف و`this.u` للاسم و`this.#e` للراتب، ولا يمكن الوصول إلى `#e` من خارج الكلاس إطلاقًا.
للوصول إلى الراتب بطريقة آمنة نضيف دالة `getSalary()` التي ترجع القيمة بعد تحويلها من نص إلى رقم صحيح بواسطة `parseInt`، لأن الراتب مخزَّن كسلسلة نصية `"5000 Gneh"` فيأخذ منها `parseInt` الرقم `5000` ويتجاهل بقية النص.
عند التشغيل يطبع `userOne.u` القيمة `Elzero`، ثم يُحسب `userOne.getSalary() * 0.3` أي ثلاثين بالمئة من الراتب `5000` فتكون النتيجة `1500`. وهكذا نلاحظ أن المستخدم لا يستطيع رؤية أو تغيير الراتب مباشرة بل فقط عبر الدالة التي حدّدناها.

## الدرس 155 — Prototype Introduction
**الدرس على الموقع:** https://elzero.org/javascript-2021-prototype-introduction/

### الكود الموجود في الدرس
```javascript
/*
  Prototype
  - Introduction
  - Prototypes are the mechanism by which JavaScript objects 
    inherit features from one another.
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

let strOne = "Elzero";

console.log(String.prototype);
```

### الشرح بالعربي
هذا الدرس مقدمة عن الـ Prototype وهو الآلية التي ترث بها الكائنات في جافاسكربت الميزات والدوال من بعضها البعض. فكل دالة أو كلاس في جافاسكربت يمتلك كائنًا خاصًا يُسمّى `prototype` تُخزَّن فيه الدوال والخصائص المشتركة.
عند تعريف الكلاس `User` فإن الخصائص التي تُنشأ داخل دالة البناء (`this.i` و`this.u`) تكون خاصة بكل كائن على حدة، أما الدالة `sayHello()` فتُخزَّن مرة واحدة في `User.prototype` ليتشاركها كل الكائنات المُنشأة منه، وهذا يوفّر الذاكرة ويمنع تكرار الدوال.
ننشئ الكائن `userOne` بالقيم `100` و`"Elzero"`، فيطبع `console.log(userOne.u)` القيمة `Elzero`. وعند طباعة `console.log(User.prototype)` نرى كائنًا يحتوي على دالة `sayHello` ومؤشّر `constructor` يشير عودةً إلى الكلاس `User`.
ثم نعرّف نصًا حرفيًا `strOne = "Elzero"` ونطبع `String.prototype`، فنجد أنها تحتوي على كل دوال النصوص المدمجة مثل `toUpperCase` و`length` وغيرها. هذا يوضّح أن جافاسكربت نفسها مبنية على نظام الـ Prototype، وأن النصوص والأرقام والمصفوفات كلها ترث دوالها من هذه الكائنات.
