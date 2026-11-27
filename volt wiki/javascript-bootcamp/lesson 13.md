# الدرس 13 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 61 إلى 65 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 61 — Function Rest Parameters
**الدرس على الموقع:** https://elzero.org/javascript-2021-function-rest-parameters/

### الكود الموجود في الدرس
```javascript
/* 
  Function 
  - Rest Parameters
  - Only One Allowed
  - Must Be Last Element
*/

function calc(...numbers) {
  // console.log(Array.isArray(numbers));
  let result = 0;
  for (let i = 0; i < numbers.length; i++) {
    result += numbers[i]; // result = result + numbers[i]
  }
  return `Final Result Is ${result}`;
}

console.log(calc(10, 20, 10, 30, 50, 30));
```

### الشرح بالعربي
يشرح هذا الدرس مفهوم Rest Parameters، وهو استخدام نقاط ثلاث (...) قبل آخر معامل في الدالة لتجميع كل الوسائط الزائدة تلقائيًا داخل مصفوفة جديدة.
شرطان مهمان: لا يُسمح إلا بمعامل Rest واحد واحد فقط في الدالة، ويجب أن يكون آخر عنصر بين المعاملات.
في الكود توجد دالة calc تقبل parameter واحد بالشكل ...numbers، أي أن أي عدد من الأرقام تمرّر للدالة يُخزَّن في مصفوفة اسمها numbers.
داخل الدالة تُهيَّأ متغير result بقيمة صفر، ثم نُمرَّر على المصفوفة بحلقة for ونضيف كل عنصر إلى النتيجة باستخدام result += numbers[i].
أخيرًا تُعاد النتيجة النهائية كنص قالب Template Literal بالشكل Final Result Is ثم القيمة.
عند استدعاء calc(10, 20, 10, 30, 50, 30) ستجمع الأرقام الستة فتُطبع النتيجة: Final Result Is 150.

## الدرس 62 — Practice – Ultimate Function
**الدرس على الموقع:** https://elzero.org/javascript-2021-practice-ultimate-function/

### الكود الموجود في الدرس
```javascript
/* 
  Function Advanced Practice
  - Parameters
  - Default
  - Rest
  - Loop
  - Condition
*/

function showInfo(us = "Un", ag = "Un", rt = 0, show = "Yes", ...sk) {
  document.write(`<div>`);
  document.write(`<h2>Welcome, ${us}</h2>`);
  document.write(`<p>Age: ${ag}</p>`);
  document.write(`<p>Hour Rate: $${rt}</p>`);
  if (show === "Yes") {
    if (sk.length > 0) {
      document.write(`<p>Skills: ${sk.join(" | ")}</p>`);
    } else {
      document.write(`<p>Skills: No Skills</p>`);
    }
  } else {
    document.write(`<p>Skills Is Hidden</p>`);
  }
  document.write(`</div>`);
}

showInfo("Osama", 38, 20, "No", "Html", "CSS");
```

### الشرح بالعربي
هذه تمرين متقدم يجمع عدة مفاهيم معًا: القيم الافتراضية Default Values، ومعامل الـ Rest، والشروط، والحلقات.
الدالة showInfo لها أربعة معاملات بقيم افتراضية (us, ag, rt, show) ومعامل Rest اسمه sk لتجميع المهارات المتبقية كمصفوفة.
يتم طباعة بطاقة HTML بداخلها اسم المستخدم والعمر والساعة بسطر باستخدام document.write.
إذا كان قيمة show تساوي "Yes" فنتحقق بعد من عدد عناصر مصفوفة المهارات sk:
إذا كانت أكبر من صفر نطبعها كلها مفصولة بعلامة | باستخدام join(" | ")، وإذا كانت فارغة نطبع "No Skills".
أما إذا لم تكن "Yes" نطبع "Skills Is Hidden".
الناتج المتوقع عند الاستدعاء showInfo("Osama", 38, 20, "No", "Html", "CSS") هو بطاقة فيها Welcome Osama و Age: 38 و Hour Rate: $20 و Skills Is Hidden.

## الدرس 63 — Random Arguments Function Challenge
**الدرس على الموقع:** https://elzero.org/javascript-2021-random-arguments-function-challenge/

### الكود الموجود في الدرس
```javascript
/* 
  Function - Random Argument Challenge
  ====================================
  Create Function showDetails
  Function Accept 3 Parameters [a, b, c]
  Data Types For Info Is
  - String => Name
  - Number => Age
  - Boolean => Status
  Argument Is Random
  Data Is Not Sorted Output Depend On Data Types
  - Use Ternary Conditional Operator
*/

showDetails("Osama", 38, true); // "Hello Osama, Your Age Is 38, You Are Available For Hire"
showDetails(38, "Osama", true); // "Hello Osama, Your Age Is 38, You Are Available For Hire"
showDetails(true, 38, "Osama"); // "Hello Osama, Your Age Is 38, You Are Available For Hire"
showDetails(false, "Osama", 38); // "Hello Osama, Your Age Is 38, You Are Not Available For Hire"
```

### الشرح بالعربي
هذا الدرس تحدي Challenge وليس فيه كود الحل جاهزًا؛ التعليق في أول الكود يشرح شروط التمرين، ثم تظهر نداءات الدالة المتوقعة مع النتائج في التعليقات.
الشروط: إنشاء دالة اسمها showDetails تأخذ ثلاثة معاملات a و b و c، أنواعها نص String (الاسم) ورقم Number (العمر) وقيمة منطقية Boolean (الحالة الوظيفية).
المفتاح في التحدي أن الوسائط تأتي بترتيب عشوائي، فالأمر الأول قد يكون الاسم والثاني العمر والثالث الحالة أو أي ترتيب آخر، فلا يمكن افتراض موقع ثابت لقيمة معينة.
لذلك يجب تحديد نوع كل قيمة باستخدام typeof ثم البناء وفق النوع لا وفق الموقع، والنتيجة النهائية واحدة في كل الحالات: Hello [الاسم], Your Age Is [العمر], ثم Available أو Not Available For Hire حسب قيمة Boolean.
التمرين يطلب استخدام المعامل الشرطي الثلاثي Ternary Conditional Operator لاختصار الكتابة، وتدربك على التعامل مع أنواع البيانات ديناميكيًا.

## الدرس 64 — Anonymous Function and Use Cases
**الدرس على الموقع:** https://elzero.org/javascript-2021-anonymous-function-and-use-cases/

### الكود الموجود في الدرس
```javascript
/* 
  Function
  - Anonymous Function
  - Calling Named Function vs Anonymous Function
  - Argument To Other Function
  - Task Without Name
  - SetTimeout
*/

let calculator = function (num1, num2) {
  return num1 + num2;
};

console.log(calculator(10, 20));

function sayHello() {
  console.log("Hello Osama");
}

document.getElementById("show").onclick = sayHello;

setTimeout(function elzero() {
  console.log("Good");
}, 2000);
```

### الشرح بالعربي
يشرح الدرس الدالة Anonymous Function أي الدالة بدون اسم، حيث تُعرَّف مباشرة كقيمة لمتغير بدل إسنادها إلى اسم مميز.
هنا تم إنشاء المتغير calculator وأعطيته دالة تجمع رقمين num1 و num2، وعند استدعاء calculator(10, 20) يطبع النتيجة 30.
الدالة المسمّاة Named Function كالدالة sayHello يمكن تمريرها كمرجع بدون أقواس إلى حدث، مثل إسنادها إلى onclick لعنصر زر يظهر عند الضغط عليه.
الفائدة من التمرير بدون اسم هو أن نداء الحدث يتم بشكل غير مباشر عند وقوعه، وليس في لحظة تعريف الحدث.
استخدام آخر شائع للدوال المسماة والبديلة هو كون الدالة كArgument لدالة أخرى، مثل setTimeout.
في setTimeout تم تمرير دالة داخلها setTimeout نفسها، وتأخر تنفيذها 2000 ملي ثانية ثم طبعت Good بعد مرور ثانيتين.
الخلاصة: الدالة البديلة مفيدة للمهام المؤقتة أو المستخدمة مرة واحدة التي لا نحتاج لاسم لها.

## الدرس 65 — Return Nested Function
**الدرس على الموقع:** https://elzero.org/javascript-2021-return-nested-function/

### الكود الموجود في الدرس
```javascript
/* 
  Function
  - Function Inside Function
  - Return Function
*/

// Example 1

function sayMessage(fName, lName) {
  let message = `Hello`;
  // Nested Function
  function concatMsg() {
    message = `${message} ${fName} ${lName}`;
  }
  concatMsg();
  return message;
}

console.log(sayMessage("Osama", "Mohamed"));

// Example 2

function sayMessage(fName, lName) {
  let message = `Hello`;
  // Nested Function
  function concatMsg() {
    return `${message} ${fName} ${lName}`;
  }
  return concatMsg();
}

console.log(sayMessage("Osama", "Mohamed"));

// Example 3

function sayMessage(fName, lName) {
  let message = `Hello`;
  // Nested Function
  function concatMsg() {
    function getFullName() {
      return `${fName} ${lName}`;
    }
    return `${message} ${getFullName()}`;
  }
  return concatMsg();
}

console.log(sayMessage("Osama", "Mohamed"));
```

### الشرح بالعربي
يشرح الدرس الدوال المتداخلة Nested Functions، أي تعريف دالة داخل دالة أخرى، مع إمكانية إرجاع دالة أو استخدام الدوال الداخلية لبناء القيمة المُعادة.
في المثال الأول توجد الدالة sayMessage التي تعرّف دالة داخلية concatMsg تعدّل متغير message الأصلي وتضيف الاسم الأول والاسم الثاني إليه، ثم تُستدعى من الداخل ويعاد الناتج Hello Osama Mohamed.
في المثال الثاني تتولى concatMsg مهمة الإرجاع بدل التعديل، فتحوّل البناء إلى return، ثم الدالة الخارجية تعيد نتيجة concatMsg() بالطريقة نفسها.
في المثال الثالث تتداخل ثلاث طبقات: داخل concatMsg دالة ثالثة getFullName تُعيد الاسم الكامل وحده، وتستهلكها concatMsg داخل نص القالب الذي يجمع الرسالة مع الاسم الكامل ثم تعيد النتيجة للخارج.
الفكرة الأساسية أن الدالة الداخلية ترى المتغيرات والنطاق Scope الخاص بالدوال الأعلى منها، لذلك تستطيع الوصول إلى fName و lName و message بسهولة.
الناتج في كل الأمثلة الثلاثة هو نفسه: Hello Osama Mohamed.
