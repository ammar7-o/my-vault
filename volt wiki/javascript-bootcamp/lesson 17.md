# الدرس 17 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 81 إلى 85 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 81 — Nested Object And Advanced Examples
**الدرس على الموقع:** https://elzero.org/javascript-2021-nested-object-and-advanced-examples/

### الكود الموجود في الدرس
```javascript
/* 
  Object
  - Nested Object And Trainings
*/

let available = true;

let user = {
  name: "Osama",
  age: 38,
  skills: ["HTML", "CSS", "JS"],
  available: false,
  addresses: {
    ksa: "Riyadh",
    egypt: {
      one: "Cairo",
      two: "Giza",
    },
  },
  checkAv: function () {
    if (user.available === true) {
      return `Free For Work`;
    } else {
      return `Not Free`;
    }
  },
};

console.log(user.name);
console.log(user.age);
console.log(user.skills);
console.log(user.skills.join(" | "));
console.log(user.skills[2]); // Access With Index
console.log(user.addresses.ksa);
console.log(user.addresses.egypt.one);
console.log(user["addresses"].egypt.one);
console.log(user["addresses"]["egypt"]);
console.log(user["addresses"]["egypt"]["one"]);

console.log(user.checkAv());
```

### الشرح بالعربي
يُنشئ الكود كائنًا اسمه user يحوي خصائص عادية (name و age)، ومصفوفة skills، وخاصية available مساوية false، وكائنًا متداخلًا addresses بداخله ksa ومدينة egypt التي بدورها تحتوي على one و two، بالإضافة إلى دالة checkAv. المتغير الخارجي available لا علاقة له بالكائن؛ فالدالة تتحقق من الخاصية user.available الموجودة داخل الكائن. الطريقة الأولى للوصول هي النقطة: user.name تطبع Osama، و user.addresses.egypt.one تطبع Cairo. الطريقة الثانية هي القوسان المربعان مثل user["addresses"]["egypt"]["one"]، والطريقتان متساويتان تمامًا في النتيجة. مصفوفة skills تُطبع كاملة، و join(" | ") يدمج عناصرها في نص واحد مفصول بـ |، و skills[2] تجلب العنصر الثالث "JS" لأن العدّ يبدأ من صفر. عند استدعاء user.checkAv() تُقارن user.available بـ true فتكون false، لذلك ترجع النتيجة "Not Free".

## الدرس 82 — Create Object With New Keyword
**الدرس على الموقع:** https://elzero.org/javascript-2021-create-object-with-new-keyword/

### الكود الموجود في الدرس
```javascript
/* 
  Object
  - Create With New Keyword new Object();
*/

let user = new Object({
  age: 20,
});

console.log(user);

user.age = 38;
user["country"] = "Egypt";

user.sayHello = function () {
  return `Hello`;
};

console.log(user);
console.log(user.age);
console.log(user.country);
console.log(user.sayHello());
```

### الشرح بالعربي
يستخدم الدرس طريقة new Object() لإنشاء كائن، وهي مكافئة تمامًا لكتابة الكائن مباشرة بين قوسين {}. نمرر كائنًا فيه الخاصية age = 20، فتصبح النتيجة الأوليّة {age: 20}. بعد ذلك نُحدّث قيمة age إلى 38، ثم نضيف خاصية جديدة country باستخدام القوسين المربعين user["country"] = "Egypt"، وهو مسموح لأي مفتاح نصي. ثم نضيف دالة sayHello كخاصية داخل الكائن ترجع النص Hello. طباعة user بعد التعديل تُظهر الكائن كاملًا بخصائصه الأربعة، و user.age تطبع 38، و user.country تطبع Egypt، و user.sayHello() تستدعي الدالة فتطبع Hello. ملاحظة: الدالة هنا تُنفَّذ بعد نقطة، وليس بين قوسين، لأنها خاصية من خصائص الكائن.

## الدرس 83 — This Keyword
**الدرس على الموقع:** https://elzero.org/javascript-2021-this-keyword/

### الكود الموجود في الدرس
```javascript
/* 
  Function this Keyword
  - this Introduction
  - this Inside Object Method
  --- When a function is called as a method of an object, 
  --- its this is set to the object the method is called on.
  - Global Object 
  - Test Variables With Window And This
  - Global Context
  - Function Context

  Search
  - Strict Mode
*/

console.log(this);
console.log(this === window);

myVar = 100;

console.log(window.myVar);
console.log(this.myVar);

function sayHello() {
  console.log(this);
  return this;
}
sayHello();

console.log(sayHello() === window);

document.getElementById("cl").onclick = function () {
  console.log(this);
};

let user = {
  age: 38,
  ageInDays: function () {
    console.log(this);
    return this.age * 365;
  },
};

console.log(user.age);
console.log(user.ageInDays());
```

### الشرح بالعربي
يشرح الدرس كلمة this التي تشير إلى الكائن الذي تُنفَّذ عليه الدالة. في السياق العام (خارج أي دالة) يساوي this كائن المتصفح window، لذلك this === window تطبع true. المتغير myVar مكتوب بدون let فيصبح خاصية على الكائن العام، فـ window.myVar و this.myVar يطبعان 100. عند استدعاء الدالة العادية sayHello() في الوضع غير الصارم يساوي this داخلها أيضًا window، فتطبع true المقارنة. عند وضع دالة على حدث الزر onclick يمثل this داخلها عنصر الزر نفسه لأنه الكائن الذي وقع عليه الحدث. أما داخل طريقة كائن فـ this تشير إلى الكائن user، فـ this.age تساوي 38 و ترجع 38 × 365 = 13870. والخلاصة: this ديناميكية وتتغير قيمتها حسب طريقة الاستدعاء، وفي الوضع الصارم (Strict Mode) لا تساوي this في الدوال العادية شيئًا بل undefined.

## الدرس 84 — Create Object With Create Method
**الدرس على الموقع:** https://elzero.org/javascript-2021-create-object-with-create-method/

### الكود الموجود في الدرس
```javascript
/* 
  Object
  - Create Object With Create Method
*/

let user = {
  age: 20,
  doubleAge: function () {
    return this.age * 2;
  },
};

console.log(user);
console.log(user.age);
console.log(user.doubleAge());

let obj = Object.create({});

obj.a = 100;

console.log(obj);

let copyObj = Object.create(user);

copyObj.age = 50;

console.log(copyObj);
console.log(copyObj.age);
console.log(copyObj.doubleAge());
```

### الشرح بالعربي
يستخدم الدرس Object.create() لإنشاء كائن جديد يكون الكائن الممرَّر له هو الكائن الأب (الـ prototype) الذي يرث منه خصائصه ودواله. أولًا: نُنشئ user فيه age = 20 ودالة doubleAge تضرب العمر في 2، فتطبع 20 ثم 40. ثانيًا: obj = Object.create({}) ينشئ كائنًا فارغ والوالد كائن فارغ، ثم نضيف له a = 100. ثالثًا: copyObj = Object.create(user) ينشئ كائنًا جديدًا يرث من user دون نسخ خصائصه، وعندما نضيف copyObj.age = 50 تصبح هذه الخاصية ملكًا للكائن الجديد وتتجاوز قيمة الوالد. عند طباعة copyObj تظهر الخاصية age = 50 مع وجود user في سلسلة الوراثة. طباعة copyObj.age تطبع 50، أما copyObj.doubleAge() فتُستدعى من الوالد لكن this داخلها تشير إلى copyObj، فتقرأ 50 وترجع 100.

## الدرس 85 — Create Object With Assign Method
**الدرس على الموقع:** https://elzero.org/javascript-2021-create-object-with-assign-method/

### الكود الموجود في الدرس
```javascript
/* 
  Object
  - Create Object With Assign Method
*/

let obj1 = {
  prop1: 1,
  meth1: function () {
    return this.prop1;
  },
};

let obj2 = {
  prop2: 2,
  meth2: function () {
    return this.prop2;
  },
};

let targetObject = {
  prop1: 100,
  prop3: 3,
};

let finalObject = Object.assign(targetObject, obj1, obj2);

finalObject.prop1 = 200;
finalObject.prop4 = 4;

console.log(finalObject);

let newObject = Object.assign({}, obj1, { prop5: 5, prop6: 6 });

console.log(newObject);
```

### الشرح بالعربي
يشرح الدرس Object.assign(target, ...sources) التي تنسخ الخصائص من مصادر متتابعة إلى كائن الهدف وتعيد الهدف نفسه. finalObject هو نفس مرجع targetObject وليست نسخة جديدة. ترتيب النسخ مهم: تُنسخ خصائص targetObject أولًا (prop1 = 100 و prop3 = 3)، ثم تأتي خصائص obj1 فتستبدل prop1 بالقيمة 1 وتضيف meth1، ثم خصائص obj2 فتضيف prop2 و meth2. بعدها نعدّل يدويًا finalObject.prop1 = 200 ونضيف prop4 = 4، فتصبح النتيجة: prop1 = 200 و prop2 = 2 و prop3 = 3 و prop4 = 4 مع الدوال. المثال الثاني يوضّح الطريقة الآمنة: Object.assign({}, obj1, { prop5: 5, prop6: 6 }) تبدأ بـ هدف فارغ {} فتحصل على كائن جديد منفصل لا يمس obj1 الأصل، وتحوي prop1 و meth1 و prop5 و prop6.
