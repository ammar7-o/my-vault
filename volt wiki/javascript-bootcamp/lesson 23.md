# الدرس 23 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 111 إلى 115 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 111 — Local Storage
**الدرس على الموقع:** https://elzero.org/javascript-2021-local-storage/

### الكود الموجود في الدرس
```javascript
/* 
  BOM [Browser Object Model]
  Local Storage
  - setItem
  - getItem
  - removeItem
  - clear
  - key
  
  Info 
  - No Expiration Time
  - HTTP And HTTPS
  - Private Tab
*/

// Set
window.localStorage.setItem("color", "#F00");
window.localStorage.fontWeight = "bold";
window.localStorage["fontSize"] = "20px";

// Get
console.log(window.localStorage.getItem("color"));
console.log(window.localStorage.color);
console.log(window.localStorage["color"]);

// Remove One
// window.localStorage.removeItem("color");

// Remove All
// window.localStorage.clear();

// Get Key
console.log(window.localStorage.key(0));

// Set Color In Page
document.body.style.backgroundColor = window.localStorage.getItem("color");

console.log(window.localStorage);
console.log(typeof window.localStorage);
```

### الشرح بالعربي
يشرح هذا الدرس `localStorage` أحد كائنات نموذج BOM، والذي يُستخدم لحفظ بيانات داخل المتصفح بشكل دائم.
تسرد التعليقة الخمس الدوال الأساسية: `setItem` للحفظ، و`getItem` للقراءة، و`removeItem` لحذف مفتاح واحد، و`clear` لحذف كل البيانات، و`key` للحصول على اسم مفتاح محفوظ، إضافة إلى ملاحظات: لا انتهاء لصلاحية البيانات، والبيانات مرتبطة بنوع الرابط HTTP أو HTTPS، وسلوك مختلف في التبويب الخاص.
قسم Set يحفظ القيمة بثلاث طريقات متساوية: عبر `setItem("color", "#F00")`، وعبر إسناد خاصية مباشرة `fontWeight`، وعبر فهرسة المفتاح `["fontSize"]`.
قسم Get يقرأ قيمة `color` بالطرق الثلاث نفسها ويعرضها في الكونسول.
سطرا حذف واحد (`removeItem`) وحذف الكل (`clear`) معلّقان بعلامة `//` كأمثلة توضيحية فقط.
`console.log(window.localStorage.key(0));` يطبع اسم أول مفتاح موجود في التخزين.
ثم يُطبَّق اللون المحفوظ فعليًا على الصفحة عبر `document.body.style.backgroundColor`.
وأخيرًا يُطبع كائن `localStorage` كاملًا ونوعه، وهو `object`.
النتيجة المتوقعة عند التشغيل: خلفية الصفحة بالأحمر `#F00` وبعض القيم مطبوعة في الكونسول، وتبقى البيانات محفوظة بعد إعادة تحميل الصفحة أو إغلاق المتصفح لأن الـ Local Storage لا ينتهي وقته.

## الدرس 112 — Local Storage Color App Practice
**الدرس على الموقع:** https://elzero.org/javascript-2021-local-storage-color-app-practice/

### الكود الموجود في الدرس
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Learn JavaScript</title>
    <link rel="stylesheet" href="main.css" />
    <style>
      body {
        background-color: #eee;
      }
      ul {
        padding: 0;
        margin: 0;
        background-color: #ddd;
        margin: 20px auto;
        padding: 20px;
        width: 400px;
        list-style: none;
        display: flex;
        justify-content: space-between;
      }
      ul li {
        width: 60px;
        height: 60px;
        border: 2px solid transparent;
        opacity: 0.4;
        cursor: pointer;
        transition: 0.3s;
      }
      ul li.active,
      ul li:hover {
        opacity: 1;
      }
      ul li:first-child {
        background-color: red;
      }
      ul li:nth-child(2) {
        background-color: green;
      }
      ul li:nth-child(3) {
        background-color: blue;
      }
      ul li:nth-child(4) {
        background-color: black;
      }
      .experiment {
        background-color: red;
        width: 600px;
        height: 300px;
        margin: 20px auto;
      }
    </style>
  </head>
  <body>
    <ul>
      <li class="active" data-color="red"></li>
      <li data-color="green"></li>
      <li data-color="blue"></li>
      <li data-color="black"></li>
    </ul>
    <div class="experiment"></div>
    <script src="main.js">&lt;/script>
  </body>
</html>
```

```javascript
/* 
  BOM [Browser Object Model]
  Local Storage Practice
*/

let lis = document.querySelectorAll("ul li");
let exp = document.querySelector(".experiment");

if (window.localStorage.getItem("color")) {
  // If There Is Color In Local Storage
  // [1] Add Color To Div
  exp.style.backgroundColor = window.localStorage.getItem("color");
  // [2] Remove Active Class From All Lis
  lis.forEach((li) => {
    li.classList.remove("active");
  });
  // [3] Add Active Class To Current Color
  document.querySelector(`[data-color="${window.localStorage.getItem("color")}"]`).classList.add("active");
}

lis.forEach((li) => {
  li.addEventListener("click", (e) => {
    // console.log(e.currentTarget.dataset.color);
    // Remove Active Class From all Lis
    lis.forEach((li) => {
      li.classList.remove("active");
    });
    // Add Active Class To Current Element
    e.currentTarget.classList.add("active");
    // Add Current Color To Local Storage
    window.localStorage.setItem("color", e.currentTarget.dataset.color);
    // Change Div Background Color
    exp.style.backgroundColor = e.currentTarget.dataset.color;
  });
});
```

### الشرح بالعربي
يعرض هذا الدرس تطبيقًا عمليًا يجمع بين HTML وCSS وJavaScript: تختار لونًا فيختفي ويبقى محفوظًا بعد إعادة تحميل الصفحة.
في HTML توجد قائمة `ul` بأربع عناصر `li`، كل عنصر يحمل سمة `data-color` باسم لونه (red, green, blue, black)، وأولها يبدأ بالصنف `active`، ومعها صندوق `div` بصنف `experiment` يمثّل منطقة التجربة.
في CSS تُلوَّن عناصر القائمة الأربعة بألوانها، وتكون شفافية `0.4` على الجميع ترتفع إلى `1` عند تمرير المؤشر أو للعنصر النشط، مع انتقال سلس `transition: 0.3s`، ويبدأ صندوق التجربة باللون الأحمر بمقاس 600×300.
في JavaScript أولًا يُجلب كل عناصر القائمة في `lis` والصندوق في `exp`.
عند تحميل الصفحة يتحقق الكود مما إذا كان هناك لون محفوظ في `localStorage`، فإن وُجد يقوم بثلاث خطوات: يضع اللون في خلفية الصندوق، ويحذف الصنف `active` من كل العناصر، ثم يعيد الصنف للعنصر المطابق للون المحفوظ عبر اختيار العنصر الذي تساوي سمة `data-color` مع قيمة اللون.
وبعدها يُسجَّل مستمع حدث `click` لكل عنصر: يحذف `active` من الجميع، ويضيفه للعنصر المضغوط، ويحفظ لونه في `localStorage` تحت مفتاح `color`، ويغيّر خلفية الصندوق فورًا.
النتيجة المتوقعة: الضغط على أي لون يلوّن الصندوق ويُبرز مربعه اللوني، وبعد إعادة تحميل الصفحة يبقى نفس اللون مع بقاء الصنف `active` على اللون نفسه لأنه محفوظ في المتصفح.

## الدرس 113 — Session Storage And Use Cases
**الدرس على الموقع:** https://elzero.org/javascript-2021-session-storage-and-use-cases/

### الكود الموجود في الدرس
```html
<form action="">
  <input type="text" class="name" />
</form>
```

```javascript
/* 
  BOM [Browser Object Model]
  Session Storage 
  - setItem
  - getItem
  - removeItem
  - clear
  - key
  
  Info 
  - New Tab = New Session
  - Duplicate Tab = Copy Session
  - New Tab With Same Url = New Session
*/

// window.localStorage.setItem("color", "red");
// window.sessionStorage.setItem("color", "blue");

document.querySelector(".name").onblur = function () {
  // console.log(this.value);
  window.localStorage.setItem("input-name", this.value);
};
```

### الشرح بالعربي
يشرح هذا الدرس `sessionStorage` واستخداماته، مع مقارنة سريعة مع `localStorage`.
في HTML يوجد نموذج `form` بسيط يحوي حقل نص واحد صنفه `name`.
تسرد التعليقة دوات التخزين نفسها: `setItem` و`getItem` و`removeItem` و`clear` و`key`، وثلاث قواعد مهمّة للجلسات: التبويب الجديد = جلسة جديدة، وتكرار التبويب = نسخة من الجلسة، والتبويب الجديد بنفس الرابط = جلسة جديدة.
سطران معلّقان يوضّحان طريقة الحفظ في `localStorage` مقابل `sessionStorage` للمقارنة.
الكود المنفّذ يمسك بحقل الإدخال ويربط به حدث `onblur` أي لحظة خروج التركيز من الحقل، فتحفظ الدالة قيمة الحقل الحالية في `localStorage` تحت المفتاح `input-name`.
ملاحظة: الكود المنشور في الصفحة يستخدم `localStorage` في السطر المنفّذ رغم أن موضوع الدرس هو `sessionStorage`، والفرق الجوهري أن بيانات الـ Session تُمسح تلقائيًا عند إغلاق التبويب بينما بيانات الـ Local تبقى.
النتيجة المتوقعة عند التشغيل: تكتب نصًا في الحقل ثم تنتقل خارجه فيُحفظ تلقائيًا، ويمكنك قراءته لاحقًا عبر `getItem("input-name")`.

## الدرس 114 — BOM Challenge
**الدرس على الموقع:** https://elzero.org/javascript-2021-bom-challenge/

### الكود الموجود في الدرس
هذا الدرس يحتوي على شرائح (Slides) فقط بدون كود

### الشرح بالعربي
هذا الدرس عبارة عن تحدٍّ تطبيقي (Challenge) يُطلب منك تنفيذه بنفسك بعد الدروس السابقة عن نموذج BOM، وليس فيه شرح جديد للكود.
لا يحتوي على أي كود جاهز، بل يعرض شكل التحدي المطلوب على صورة متحركة GIF في صفحة الدرس.
المطلوب أن تبني الكود الذي يحقّق نفس السلوك الظاهر في الصورة باستخدام أدوات BOM التي تعلمتها: كائن `window` وخصائصه، والتنبيهات `alert` و`confirm` و`prompt`، والتايمرات `setTimeout` و`setInterval`، وأدوات التخزين.
اعتبره تمرينًا عمليًا لقياس مدى استيعابك لهذه الأدوات قبل الانتقال إلى الجزء التالي من الدورة.
النتيجة المتوقعة أن تطابق صفحتك مخرجات التحدي بالضبط بعد كتابة الكود بنفسك دون نسخ الحل.

## الدرس 115 — Destructuring Arrays Part 1
**الدرس على الموقع:** https://elzero.org/javascript-2021-destructuring-arrays-part-1/

### الكود الموجود في الدرس
```javascript
/*
  Destructuring
  " is a JavaScript expression that allows us to extract data from arrays, 
    objects, and maps and set them into new, distinct variables. "
  - Destructuring Array
*/

let a = 1;
let b = 2;
let c = 3;
let d = 4;

let myFriends = ["Ahmed", "Sayed", "Ali", "Maysa"];

[a = "A", b, c, d, e = "Osama"] = myFriends;

console.log(a);
console.log(b);
console.log(c);
console.log(d);
console.log(e);

// console.log(myFriends[4]);

let [, y, , z] = myFriends;

console.log(y);
console.log(z);
```

### الشرح بالعربي
يشرح هذا الدرس مفهوم Destructuring (التفكيك) في جافاسكربت، وهو تعبير يسمح باستخراج قيم من المصفوفات (والأكائن والخرائط) ووضعها مباشرة في متغيرات جديدة منفصلة، كما ورد في التعليقة.
يبدأ الكود بتعريف أربعة متغيرات `a` و`b` و`c` و`d` بقيم رقمية، ثم مصفوفة `myFriends` تحتوي أربعة أسماء.
السطر المهم `[a = "A", b, c, d, e = "Osama"] = myFriends;` يسند قيم المصفوفة إلى المتغيرات واحدة تلو الأخرى: فتصبح `a = "Ahmed"` (ولذلك لا تُستخدم قيمتها الافتراضية `"A"` لأن العنصر موجود)، و`b = "Sayed"`، و`c = "Ali"`، و`d = "Maysa"`.
أما `e` فلا يوجد لها عنصر خامس في المصفوفة فتأخذ قيمتها الافتراضية `"Osama"`، وهذا بديل أنيق لطباعة `myFriends[4]` التي كانت ستُطبع `undefined`.
ثم يوضّح السطر `let [, y, , z] = myFriends;` كيف نتخطّى بعض العناصر بوضع فراغات: الفتحة الأولى تتجاوز `Ahmed` فيصبح `y = "Sayed"`، والفراغ التالي يتجاوز `Ali` فيصبح `z = "Ali"`.
النتيجة المتوقعة في الكونسول بالترتيب: `Ahmed`، ثم `Sayed`، ثم `Ali`، ثم `Maysa`، ثم `Osama`، وبعدها `Sayed`، وأخيرًا `Ali`.
