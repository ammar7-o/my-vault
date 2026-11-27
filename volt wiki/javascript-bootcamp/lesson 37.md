# الدرس 37 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 181 إلى 185 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 181 — Promise – Then, Catch And Finally
**الدرس على الموقع:** https://elzero.org/javascript-2021-promise-then-catch-and-finally/

### الكود الموجود في الدرس
```javascript
/*
  Promise Training

  We Will Go To The Meeting, Promise Me That We Will Find The 4 Employees
  .then(We Will Choose Two People)
  .then(We Will Test Them Then Get One Of Them)
  .catch(No One Came)

  Then    => Promise Is Successfull Use The Resolved Data
  Catch   => Promise Is Failed, Catch The Error
  Finally => Promise Successfull Or Failed Finally Do Something 
*/

const myPromise = new Promise((resolveFunction, rejectFunction) => {
  let employees = [];
  if (employees.length === 4) {
    resolveFunction(employees);
  } else {
    rejectFunction(Error("Number Of Employees Is Not 4"));
  }
});

myPromise
  .then((resolveValue) => {
    resolveValue.length = 2;
    return resolveValue;
  })
  .then((resolveValue) => {
    resolveValue.length = 1;
    return resolveValue;
  })
  .then((resolveValue) => {
    console.log(`The Choosen Emplyee Is ${resolveValue}`);
  })
  .catch((rejectedReason) => console.log(rejectedReason))
  .finally(console.log("The Operation Is Done"));
```

### الشرح بالعربي
نشئ وعدًا (Promise) يستقبل دالتين: الأولى للنجاح والأخرى للفشل، وبداخله مصفوفة `employees` فارغة. لأن طول المصفوفة لا يساوي 4 يتم استدعاء دالة الرفض مع رسالة خطأ "Number Of Employees Is Not 4"، فلا تنجح المحاولة. ملاحظة تعليمية: تعبر تسلسل `.then` في المسار الناجح من 4 موظفين إلى 2 ثم إلى 1، لكن هذه الكتل لا تعمل هنا لفشل الوعد. أما `.catch` فالتقط رسالة الرفض وطبعها في الكونسول. و`.finally` تعمل في نهاية المطاف سواء نجح الوعد أو فشل (وفي الكود أعلاه نُفّذ استدعاء `console.log("The Operation Is Done")` لحظة بناء السلسلة، فتظهر هذه الرسالة أولًا ثم رسالة الخطأ بعدها). النتيجة المتوقعة في الكونسول: `The Operation Is Done` ثم `Error: Number Of Employees Is Not 4`.

## الدرس 182 — Promise And XHR
**الدرس على الموقع:** https://elzero.org/javascript-2021-promise-and-xhr/

### الكود الموجود في الدرس
```javascript
/*
  Promise And XHR 
*/

const getData = (apiLink) => {
  return new Promise((resolve, reject) => {
    let myRequest = new XMLHttpRequest();
    myRequest.onload = function () {
      if (this.readyState === 4 && this.status === 200) {
        resolve(JSON.parse(this.responseText));
      } else {
        reject(Error("No Data Found"));
      }
    };

    myRequest.open("GET", apiLink);
    myRequest.send();
  });
};

getData("https://api.github.com/users/elzerowebschool/repos")
  .then((result) => {
    result.length = 10;
    return result;
  })
  .then((result) => console.log(result[0].name))
  .catch((rej) => console.log(rej));
```

### الشرح بالعربي
الدالة `getData` تأخذ رابط الـ API وترجع وعدًا (Promise) يحتوي داخله طلب `XMLHttpRequest`. عند اكتمال الطلب في `onload` نفحص أن الحالة `readyState === 4` وأن رمز الاستجابة `status === 200`، وعندئذٍ نحوّل نص الاستجابة إلى كائن JavaScript عبر `JSON.parse` ونمرره إلى `resolve`. وإذا فشل الطلب نستدعي `reject` مع رسالة "No Data Found". في سلسلة المعالجة: أول `.then` يقصّ المصفوفة إلى 10 عناصر فقط (قائمة Repos) ويرجعها، وثاني `.then` يطبع اسم أول مستودع في القائمة، و`.catch` يطبع أي خطأ يحدث أثناء العملية. النتيجة المتوقعة: اسم أول مستودع لحساب `elzerowebschool` في كونسول المتصفح.

## الدرس 183 — Fetch API
**الدرس على الموقع:** https://elzero.org/javascript-2021-fetch-api/

### الكود الموجود في الدرس
```javascript
/*
  Fetch API 
  - Return A Representation Of the Entire HTTP Response
*/

fetch("https://api.github.com/users/elzerowebschool/repos")
  .then((result) => {
    console.log(result);
    let myData = result.json();
    console.log(myData);
    return myData;
  })
  .then((full) => {
    full.length = 10;
    return full;
  })
  .then((ten) => {
    console.log(ten[0].name);
  });

// const getData = (apiLink) => {
//   return new Promise((resolve, reject) => {
//     let myRequest = new XMLHttpRequest();
//     myRequest.onload = function () {
//       if (this.readyState === 4 && this.status === 200) {
//         resolve(JSON.parse(this.responseText));
//       } else {
//         reject(Error("No Data Found"));
//       }
//     };

//     myRequest.open("GET", apiLink);
//     myRequest.send();
//   });
// };

// getData("https://api.github.com/users/elzerowebschool/repos")
//   .then((result) => {
//     result.length = 10;
//     return result;
//   })
//   .then((result) => console.log(result[0].name))
//   .catch((rej) => console.log(rej));
```

### الشرح بالعربي
دالة `Fetch API` ترسل طلبًا إلى الرابط المحدد وتعيد وعدًا (Promise) يُحصّل فيه كائن استجابة HTTP كامل. في أول `.then` نطبع كائن الاستجابة `result`، ثم نستدعي `result.json()` التي تحوّل النص إلى كائن JavaScript وهي بدورها تعيد وعدًا، ونُعيد هذا الوعد ليصل القيمة المحوّلة إلى السلسلة. في ثاني `.then` نحصل على المصفوفة الكاملة `full` ونقصّ طولها إلى 10 عناصر ثم نعيدها. في ثالث `.then` نطبع اسم أول عنصر `ten[0].name`. الجزء التعليق أسفل الكود يوضح نفس الفكرة لكن بطريقة يدوية عبر `XMLHttpRequest` داخل وعد، وهي الطريقة التي يعتمد عليها `fetch` داخليًا. النتيجة المتوقعة: طباعة كائن الاستجابة، ثم وعدًا قيد الانتظار (Promise)، ثم اسم أول مستودع في القائمة.

## الدرس 184 — Promise – All, All Settled, Race
**الدرس على الموقع:** https://elzero.org/javascript-2021-promise-all-all-settled-race/

### الكود الموجود في الدرس
```javascript
/*
  Promise
  - All
  - All Settled
  - Race
*/

const myFirstPromise = new Promise((res, rej) => {
  setTimeout(() => {
    res("Iam The First Promise");
  }, 5000);
});

const mySecondPromise = new Promise((res, rej) => {
  setTimeout(() => {
    rej("Iam The Second Promise");
  }, 1000);
});

const myThirdPromise = new Promise((res, rej) => {
  setTimeout(() => {
    res("Iam The Third Promise");
  }, 2000);
});

// Promise.all([myFirstPromise, mySecondPromise, myThirdPromise]).then(
//   (resolvedValues) => console.log(resolvedValues),
//   (rejectedValue) => console.log(`Rejected: ${rejectedValue}`)
// );

// Promise.allSettled([myFirstPromise, mySecondPromise, myThirdPromise]).then(
//   (resolvedValues) => console.log(resolvedValues),
//   (rejectedValue) => console.log(`Rejected: ${rejectedValue}`)
// );

Promise.race([myFirstPromise, mySecondPromise, myThirdPromise]).then(
  (resolvedValues) => console.log(resolvedValues),
  (rejectedValue) => console.log(`Rejected: ${rejectedValue}`)
);
```

### الشرح بالعربي
نشئ ثلاثة أوعد: الأول ينجح بعد 5 ثوانٍ، والثاني يفشل بعد ثانية واحدة، والثالث ينجح بعد ثانيتين. `Promise.all` تنتظر اكتمال الجميع وتعيد مصفوفة القيم، لكنها تفشل فورًا لو فشل أي وعد منها فتطبع رسالة الرفض. `Promise.allSettled` تنتظر الجميع أيضًا لكنها لا تفشل أبدًا، بل تعيد مصفوفة تصف نتيجة كل وعد (نجاحًا أو فشلًا). أما `Promise.race` فتتنافس مع أول وعد يكتمل (نجاحًا أو فشلًا) وتتعامل مع نتيجته. في الكود المفعّل هنا `Promise.race`: أول وعد يكتمل هو الثاني (الرافض عند 1000 مللي ثانية)، لذلك يذهب التنفيذ إلى فرع الرفض ويطبع `Rejected: Iam The Second Promise` بعد ثانية واحدة تقريبًا.

## الدرس 185 — Async And Training
**الدرس على الموقع:** https://elzero.org/javascript-2021-async-and-training/

### الكود الموجود في الدرس
```javascript
/*
  Async
  - Async Before Function Mean This Function Return A Promise
  - Async And Await Help In Creating Asynchronous Promise Behavior With Cleaner Style
*/

// function getData() {
//   return new Promise((res, rej) => {
//     let users = [];
//     if (users.length > 0) {
//       res("Users Found");
//     } else {
//       rej("No Users Found");
//     }
//   });
// }

// getData().then(
//   (resolvedValue) => console.log(resolvedValue),
//   (rejectedValue) => console.log("Rejected " + rejectedValue)
// );

// function getData() {
//   let users = ["Osama"];
//   if (users.length > 0) {
//     return Promise.resolve("Users Found");
//   } else {
//     return Promise.reject("No Users Found");
//   }
// }

// getData().then(
//   (resolvedValue) => console.log(resolvedValue),
//   (rejectedValue) => console.log("Rejected " + rejectedValue)
// );

async function getData() {
  let users = [];
  if (users.length > 0) {
    return "Users Found";
  } else {
    throw new Error("No Users Found");
  }
}

console.log(getData());

getData().then(
  (resolvedValue) => console.log(resolvedValue),
  (rejectedValue) => console.log("Rejected " + rejectedValue)
);
```

### الشرح بالعربي
الدرس يقارن ثلاث طرق لكتابة نفس الوظيفة: التعليقات الأولى تبني الوعد يدويًا بـ `new Promise`، والتعليقات الثانية تستخدم `Promise.resolve` و`Promise.reject` مباشرة، أما الطريقة المفعّلة فهي وضع `async` قبل الدالة. كلمة `async` تجعل الدالة تعيد وعدًا (Promise) تلقائيًا: قيمة الإرجاع تصبح قيمة نجاح الوعد، وأي `throw` داخلها يتحول إلى رفض للوعد. في الكود المفعّل المصفوفة `users` فارغة، لذا يذهب التنفيذ إلى فرع `throw new Error("No Users Found")`. عند الطباعة `console.log(getData())` نرى وعدًا مرفوضًا (Promise rejected) وليس القيمة الخام. أما استدعاء `getData().then(...)` مع دالة الرفض فينفّذ المعالج الثاني ويطبع `Rejected Error: No Users Found`. فائدة `async/await` أنها تجعل كتابة العمليات غير المتزامنة أبسط وأوضح من تسلسلات `.then`.
