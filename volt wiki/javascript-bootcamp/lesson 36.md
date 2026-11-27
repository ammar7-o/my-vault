# الدرس 36 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 176 إلى 180 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 176 — What Is AJAX And Network Informations
**الدرس على الموقع:** https://elzero.org/javascript-2021-what-is-ajax-and-network-informations/

### الكود الموجود في الدرس
```javascript
/*
  AJAX
  - Asynchronous JavaScript And XML
  - Approach To Use Many Technologies Together [HTML, CSS, Js, DOM]
  - It Use "XMLHttpRequest" Object To Interact With The Server
  - You Can Fetch Data Or Send Data Without Page Refresh
  - Examples
  --- Youtube Studio
  --- Google Drive
  --- Upload Article Photo
  --- Form Check Name

  Test new XMLHttpRequest();
  Request And Response
  Status Code
*/

let req = new XMLHttpRequest();
console.log(req);
```

### الشرح بالعربي
هذا الدرس تعريفيّ نظريّ في أغلبه، ويحتوي على جزء عمليّ بسيط في آخره. في البداية يشرح المعلّق أن AJAX اختصار لـ Asynchronous JavaScript And XML، وهو ليس لغةً ولا مكتبةً مستقلة، بل أسلوب عمل (Approach) يجمع عدة تقنيات معًا: HTML و CSS و JavaScript و DOM، ليتفاعل مع الخادم (Server) دون إعادة تحميل الصفحة. الأداة الأساسية التي يعتمد عليها هي الكائن `XMLHttpRequest`، ومن خلاله يمكنك جلب البيانات (Fetch Data) أو إرسالها (Send Data) والصفحة ثابتة لا تُحدَّث. ثم يضرب أمثلة واقعية تستخدم هذا الأسلوب: استوديو يوتيوب، وجوجل درايف، ورفع صورة مقال، والتحقق من توفّر اسم مستخدم أثناء الكتابة في نموذج. وأخيرًا يذكر أن الدرس سيتناول الطلب والاستجابة (Request And Response) وأكواد الحالة (Status Code). أمّا الكود العملي فينشئ كائنًا جديدًا من `XMLHttpRequest` ويخزّنه في المتغير `req`، ثم يطبعه بـ `console.log`؛ والنتيجة المتوقعة عند التشغيل في المتصفح أن تظهر في الـ Console حالة الكائن المبدئية `readyState = 0` مع `status = 0`؛ أي أن الطلب لم يبدأ بعد.

---

## الدرس 177 — Request And Response From Real API
**الدرس على الموقع:** https://elzero.org/javascript-2021-request-and-response-from-real-api/

### الكود الموجود في الدرس
```javascript
/*
  Ajax
  - Ready State => Status Of The Request
  [0] Request Not Initialized
  [1] Server Connection Established 
  [2] Request Received
  [3] Processing Request
  [4] Request Is Finished And Response Is Ready
  - Status 
  [200] Response Is Successful
  [404] Not Found
*/

let myRequest = new XMLHttpRequest();
myRequest.open("GET", "https://api.github.com/users/elzerowebschool/repos");
myRequest.send();
console.log(myRequest);

myRequest.onreadystatechange = function () {
  // console.log(myRequest.readyState);
  // console.log(myRequest.status);
  if (this.readyState === 4 && this.status === 200) {
    console.log(this.responseText);
  }
};
```

### الشرح بالعربي
يبدأ الدرس بتوضيح معنى `readyState` وهو حالة الطلب، وله خمس مراحل: `0` الطلب لم يُهيَّأ بعد، و`1` تم الاتصال بالخادم، و`2` تم استلام الطلب، و`3` جارٍ معالجة الطلب، و`4` انتهى الطلب والاستجابة جاهزة. ثم يوضح رمز الحالة `status`: القيمة `200` تعني أن الاستجابة ناجحة، و`404` تعني أن المورد غير موجود. أمّا الكود فيقوم بإنشاء كائن `XMLHttpRequest` جديد، ثم يفتح اتصالًا من نوع `GET` إلى واجهة برمجية حقيقية من GitHub هي روابط مستودعات حساب `elzerowebschool`، ثم يرسل الطلب بـ `send()`. بعدها يطبع الكائن كاملًا في الـ Console لرؤية خصائصه. ثم يُسند إلى الخاصية `onreadystatechange` دالة تنفيذية تُستدعى تلقائيًا في كل مرة تتغيّر فيها حالة الطلب، ويستخدم داخلها `this` للوصول إلى الكائن نفسه. الشرط `readyState === 4 && status === 200` يعني: انتظر حتى ينتهي الطلب تمامًا وتكون الاستجابة ناجحة، وعندها فقط طباعة `responseText` وهو نص الاستجابة القادم من الخادم بصيغة JSON. النتيجة عند التشغيل: ظهور بيانات المستودعات كنصّ طويل في الـ Console، ولو كان العنوان خاطئًا لن تظهر النتيجة لأن الحالة لن تساوي `200`.

---

## الدرس 178 — Loop On Data
**الدرس على الموقع:** https://elzero.org/javascript-2021-loop-on-data/

### الكود الموجود في الدرس
```javascript
/*
  Ajax
  Loop On Data

  Search
  - Cross Origin API [CORS]
  - API Authentication
*/

let myRequest = new XMLHttpRequest();
myRequest.open("GET", "https://api.github.com/users/elzerowebschool/repos");
myRequest.send();
myRequest.onreadystatechange = function () {
  if (this.readyState === 4 && this.status === 200) {
    // console.log(this.responseText);
    let jsData = JSON.parse(this.responseText);
    // console.log(jsData);
    for (let i = 0; i < jsData.length; i++) {
      let div = document.createElement("div");
      let repoName = document.createTextNode(jsData[i].full_name);
      div.appendChild(repoName);
      document.body.appendChild(div);
    }
  }
};
```

### الشرح بالعربي
هذا الدرس هو التطبيق العمليّ الكامل لما سبق: جلب بيانات من واجهة برمجية حقيقية ثم عرضها في الصفحة. في المعلّق يذكّر بمفهومين للبحث لاحقًا: `CORS` الخاص بالطلبات من أصل مختلف (واجهات خارج نطاق موقعك)، و`API Authentication` أي مصادقة الواجهات. في الكود ننشئ كائن `XMLHttpRequest` ونفتح اتصالًا بـ `GET` نحو نفس واجهة GitHub السابقة، ونرسل الطلب. بعد ذلك نضع دالة `onreadystatechange` التي تعمل عند كل تغيّر في حالة الطلب، وداخلها الشرط المعتاد `readyState === 4 && status === 200` للتأكد من اكتمال الطلب ونجاحه. داخل الشرط نحوّل نصّ الاستجابة من JSON إلى مصفوفة كائنات حقيقية بواسطة `JSON.parse(this.responseText)` ونخزّنها في `jsData`. ثم نمر على هذه المصفوفة بحلقة `for` تبدأ من `i = 0` وتستمر ما دام `i` أصغر من طول المصفوفة `jsData.length`. في كل دورة ننشئ عنصر `div` بـ `createElement`، وننشئ عقدة نصية تحتوي اسم المستودع الكامل `jsData[i].full_name` بـ `createTextNode`، ثم نضيف النص داخل الـ `div` بـ `appendChild`، وأخيرًا نضيف الـ `div` إلى جسم الصفحة `document.body`. النتيجة عند التشغيل: ظهور قائمة بأسماء مستودعات الحساب، كل اسم في سطر مستقل أسفل الصفحة.

---

## الدرس 179 — Callback Hell Or Pyramid Of Doom
**الدرس على الموقع:** https://elzero.org/javascript-2021-callback-hell-or-pyramid-of-doom/

### الكود الموجود في الدرس
```javascript
/*
  To Understand Ajax, Fetch, Promises

  Pyramid Of Doom || Callback Hell

  - What Is Callback
  - Callback Hell Example

  What Is Callback
  - A Function That Is Passed Into Another One As An Argument To Be Executed Later
  - Function To Handle Photos
  --- [1] Download Photo From URL
  --- [2] Resize Photo
  --- [3] Add Logo To The Photo
  --- [4] Show The Photo In Website
*/

function makeItRed(e) {
  e.target.style.color = "red";
}

let p = document.querySelector(".test");
p.addEventListener("click", makeItRed);

function iamACallback() {
  console.log("Iam A Callback Function");
}

setTimeout(iamACallback, 2000);

setTimeout(() => {
  console.log("Download Photo From URL");
  setTimeout(() => {
    console.log("Resize Photo");
    setTimeout(() => {
      console.log("Add Logo To The Photo");
      setTimeout(() => {
        console.log("Show The Photo In Website");
      }, 1000);
    }, 1000);
  }, 1000);
}, 1000);
```

### الشرح بالعربي
هدف الدرس تمهيديّ لفهم AJAX و Fetch و Promises عبر شرح مشكلة «الجحيم المُسمّى Callback Hell» أو «هرم الهلاك Pyramid Of Doom». يبدأ بتعريف الـ Callback: هو دالة تُمرَّر كوسيط (Argument) إلى دالة أخرى لتُنفَّذ لاحقًا، وليس فورًا. ثم يعطي مثالًا واقعيًّا: دالة للتعامل مع الصور تحتاج أربع خطوات متتالية: تنزيل الصورة من رابط، ثم تصغير حجمها، ثم إضافة شعار عليها، ثم إظهارها في الموقع. في الكود أول مثال على الـ Callback: الدالة `makeItRed` تُمرَّر إلى `addEventListener` فتُنفَّذ عند النقر على العنصر الذي صنفه `.test`، وداخلها `e.target` هو العنصر المُنقَر عليه ويُغيَّر لونه إلى الأحمر. والمثال الثاني: دالة `iamACallback` تُمرَّر إلى `setTimeout` مع مدة 2000 مللي ثانية (ثانيتين) فتظهر رسالتها في الـ Console بعد التأخير فقط. ثم يأتي مثال المشكلة: أربع دوال `setTimeout` متداخلة داخل بعضها، كل واحدة تؤخّر التنفيذ ثانية. النتيجة عند التشغيل: تُطبع العبارات بترتيب صحيح متتابع («Download Photo From URL» ثم «Resize Photo» ثم «Add Logo To The Photo» ثم «Show The Photo In Website») بفاصل ثانية بين كل واحدة، لأن كل خطوة تعتمد على انتهاء التي قبلها. والعيب هنا واضح: الكود يتقدّم نحو اليمين على شكل هرم متدرّج، ويصبح صعب القراءة والصيانة ومعالجة الأخطاء كلما زادت الخطوات، وهذا بالضبط ما ستُحلّه الـ Promises في الدرس القادم.

---

## الدرس 180 — Promise Intro And Syntax
**الدرس على الموقع:** https://elzero.org/javascript-2021-promise-intro-and-syntax/

### الكود الموجود في الدرس
```javascript
/*
  Promise Intro And Syntax
  - Promise In JavaScript Is Like Promise In Real Life 
  - Promise Is Something That Will Happen In The Future
  - Promise Avoid Callback Hell
  - Promise Is The Object That Represent The Status Of An Asynchronous Operation And Its Resulting Value

  - Promise Status
  --- Pending: Initial State
  --- Fulfilled: Completed Successfully
  --- Rejected: Failed

  Story
  - Once A Promise Has Been Called, It Will Start In A Pending State
  - The Created Promise Will Eventually End In A Resolved State Or In A Rejected State
  - Calling The Callback Functions (Passed To Then And Catch) Upon Finishing.

  - Then
  --- Takes 2 Optional Arguments [Callback For Success Or Failure]
*/

// const myPromise = new Promise((resolveFunction, rejectFunction) => {
//   let connect = false;
//   if (connect) {
//     resolveFunction("Connection Established");
//   } else {
//     rejectFunction(Error("Connection Failed"));
//   }
// }).then(
//   (resolveValue) => console.log(`Good ${resolveValue}`),
//   (rejectValue) => console.log(`Bad ${rejectValue}`)
// );

const myPromise = new Promise((resolveFunction, rejectFunction) => {
  let connect = true;
  if (connect) {
    resolveFunction("Connection Established");
  } else {
    rejectFunction(Error("Connection Failed"));
  }
});

console.log(myPromise);

let resolver = (resolveValue) => console.log(`Good ${resolveValue}`);
let rejecter = (rejectValue) => console.log(`Bad ${rejectValue}`);

myPromise.then(resolver, rejecter);

myPromise.then(
  (resolveValue) => console.log(`Good ${resolveValue}`),
  (rejectValue) => console.log(`Bad ${rejectValue}`)
);

myPromise.then(
  (resolveValue) => console.log(`Good ${resolveValue}`),
  (rejectValue) => console.log(`Bad ${rejectValue}`)
);
```

### الشرح بالعربي
هذا الدرس مقدّمة إلى الـ Promise. الفكرة كما يشرحها المعلّق: الوعد في جافاسكربت يشبه الوعد في الحياة الواقعية، فهو شيء سيحدث في المستقبل، ويُستخدم لتجنّب الـ Callback Hell. والـ Promise هو كائن (Object) يمثّل حالة عملية غير متزامنة (Asynchronous Operation) والنتيجة الناتجة عنها. وله ثلاث حالات: `Pending` وهي الحالة الابتدائية قبل الحسم، و`Fulfilled` أي اكتمل بنجاح، و`Rejected` أي فشل. وحكايته: بمجرد إنشائه يبدأ في حالة `Pending`، ثم ينتهي إمّا إلى حالة `Resolved` وإمّا `Rejected`، وعند الانتهاء تُستدعى الدوال المُمرَّرة إلى `then` أو `catch`. والدالة `then` تقبل وسيطين اختياريين: دالة عند النجاح ودالة عند الفشل. في الكود نُنشئ وعدًا جديدًا عبر `new Promise` ونمرّر له دالتين: `resolveFunction` عند النجاح و`rejectFunction` عند الفشل. المتغير `connect` مضبوط على `true`، لذلك يدخل الفرع الأول ويُنفَّذ `resolveFunction("Connection Established")` فتنجح العملية. ولو غيّرنا القيمة إلى `false` لانتقلنا إلى `rejectFunction` ولفشلت العملية. ثم نطبع الوعد نفسه بـ `console.log(myPromise)` فتظهر حالته `fulfilled` مع قيمته. بعد ذلك نعرّف دالتين مختصرتين: `resolver` تطبع `Good` مع القيمة، و`rejecter` تطبع `Bad` مع القيمة. ثم نستدعي `myPromise.then(resolver, rejecter)`، مرّتين أخريين بدوال مضمّنة (Arrow Functions). النتيجة عند التشغيل: يظهر الوعد في الـ Console، ثم تُطبع `Good Connection Established` ثلاث مرات لأن حالة الوعد ثابتة لا تتغيّر، وكل استدعاء لـ `then` ينفّذ دالة النجاح فقط. المقطع الأول في الأعلى معلّق (مُهمَل) ويوضّح الحالة المعاكسة عندما يكون `connect = false`، حيث تُنفَّذ دالة الفشل وتُطبع `Bad Error: Connection Failed`.
