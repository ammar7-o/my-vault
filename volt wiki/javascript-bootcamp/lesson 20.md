# الدرس 20 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 96 إلى 100 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 96 — CSS Styling And Stylesheets
**الدرس على الموقع:** https://elzero.org/javascript-2021-css-styling-and-stylesheets/

### الكود الموجود في الدرس
```javascript
/* 
  DOM [CSS]
  - style
  - cssText
  - removeProperty(propertyName) [Inline, Stylesheet]
  - setProperty(propertyName, value, priority)
*/

let element = document.getElementById("my-div");

element.style.color = "red";
element.style.fontWeight = "bold";

element.style.cssText = "font-weight: bold; color: green; opacity: 0.9";

element.style.removeProperty("color");
element.style.setProperty("font-size", "40px", "important");

document.styleSheets[0].rules[0].style.removeProperty("line-height");
document.styleSheets[0].rules[0].style.setProperty("background-color", "red", "important");
```

### الشرح بالعربي
يشرح الدرس كيفية التحكم في التنسيقات (CSS) من خلال الجافاسكريبت. نختار أولاً العنصر بالـ id ثم نغيّر لونه إلى الأحمر ونصيره عريض عبر الخاصية style مع كتابة اسم الخاصية بـ camelCase مثل fontWeight. بعد ذلك نستخدم cssText لإعادة تعيين كل التنسيقات الداخلية دفعة واحدة بسلسلة نصية واحدة، فتُستبدل القيم السابقة بقيم "خط عريض ولون أخضر وشفافية 0.9". ثم نحذف خاصية color باستخدام removeProperty، ونضيف خاصية font-size بقيمة 40px مع أولوية important عبر setProperty. وأخيراً ننتقل إلى ملف الـ CSS نفسه عبر document.styleSheets ونحذف الخاصية line-height من أول قاعدة، ونضيف background-color بالأحمر بأولوية important، فيظهر أثر التعديلات على العناصر مباشرة.

## الدرس 97 — Before, After, Prepend, Append, Remove
**الدرس على الموقع:** https://elzero.org/javascript-2021-before-after-prepend-append-remove/

### الكود الموجود في الدرس
```javascript
/* 
  DOM [Deal With Elements]
  - before [Element || String]
  - after [Element || String]
  - append [Element || String]
  - prepend [Element || String]
  - remove
*/

let element = document.getElementById("my-div");
let createdP = document.createElement("p");

// element.remove();
```

### الشرح بالعربي
يعرض الدرس الطرق الأساسية لإضافة عناصر جديدة أو حذف عناصر موجودة من الصفحة. المذكورة في التعليقات هي before وafter وappend وprepend، وهي طرق تقبل عنصراً جديداً أو نصاً بسيطاً: before تضع المحتوى قبل العنصر، وafter بعد العنصر، وprepend في بدايته، وappend في نهايته. في الكود نحصل على العنصر my-div بالـ id، وننشئ عنصر p جديد باستخدام createElement لاستخدامه لاحقاً في عمليات الإضافة. أما سطر remove فمعلّق، وعند تشغيله يحذف العنصر my-div بالكامل من صفحة الويب.

## الدرس 98 — DOM Traversing
**الدرس على الموقع:** https://elzero.org/javascript-2021-dom-traversing/

### الكود الموجود في الدرس
```javascript
/* 
  DOM [Traversing]
  - nextSibling
  - previousSibling
  - nextElementSibling
  - previousElementSibling
  - parentElement
*/

let span = document.querySelector(".two");

console.log(span.parentElement);

span.onclick = function () {
  span.parentElement.remove();
}
```

### الشرح بالعربي
يشرح الدرس التنقل بين عناصر الـ DOM بخصائص الجوار والأبوة، مثل nextSibling وpreviousSibling للحصول على الجار التالي أو السابق (شامل المسافات البيضاء)، وnextElementSibling وpreviousElementSibling للحصول على عنصر الجار فقط، وparentElement للحصول على العنصر الأب. في الكود نختار العنصر span ذا الكلاس two ونطبع عنصره الأب في الكونسول لرؤيته. ثم نجعل عند الضغط على هذا العنصر تنفيذ دالة تعرض العنصر الأب وتقوم بإزالته remove من الصفحة، فيختفي الأب وكل ما بداخله.

## الدرس 99 — DOM Cloning
**الدرس على الموقع:** https://elzero.org/javascript-2021-dom-cloning/

### الكود الموجود في الدرس
```javascript
/* 
  DOM [Cloning]
  - cloneNode(Deep)
*/

let myP = document.querySelector("p").cloneNode(true);
let myDiv = document.querySelector("div");

myP.id = `${myP.id}-clone`;

myDiv.appendChild(myP);

```

### الشرح بالعربي
يتعلم الدرس هنا نسخ العناصر باستخدام cloneNode. نختار أولاً أول عنصر p في الصفحة ونستدعي عليه cloneNode مع القيمة true أي النسخ العميق الذي يشمل العناصر الداخلية أيضاً، فنحصل على نسخة كاملة من الفقرة. ثم نختار أول عنصر div في الصفحة. نغيّر معرف النسخة id ليصبح قيمته الأصلية متبوعة بـ -clone حتى لا يتكرر نفس المعرف في الصفحة ويحدث تعارض. وأخيراً نضيف النسخة إلى داخل الـ div باستخدام appendChild، فنرى الفقرة مكررة داخل عنصر الديف.

## الدرس 100 — addEventListener
**الدرس على الموقع:** https://elzero.org/javascript-2021-addeventlistener/

### الكود الموجود في الدرس
```javascript
/* 
  DOM [Add Event Listener]
  - addEventListener
  - Use Without On
  - Attach Multiple Events
  - Error Test

  Search
  - Capture & Bubbling JavaScript
  - removeEventListener
*/

let myP = document.querySelector("p");

// myP.onclick = one;
// myP.onclick = two;

// function one() {
//   console.log("Message From OnClick 1");
// }
// function two() {
//   console.log("Message From OnClick 2");
// }

// window.onload = "Osama";

// myP.addEventListener("click", function () {
//   console.log("Message From OnClick 1 Event");
// });

// myP.addEventListener("click", one);
// myP.addEventListener("click", two);

// myP.addEventListener("click", "String"); // Error

myP.onclick = function () {
  let newP = myP.cloneNode(true);
  newP.className = "clone";
  document.body.appendChild(newP);
};

// let cloned = document.querySelector(".clone"); // Error

// cloned.onclick = function () {
//   console.log("Iam Cloned");
// };

document.addEventListener("click", function (e) {
  if (e.target.className === "clone") {
    console.log("Iam Cloned");
  }
});
```

### الشرح بالعربي
يشرح الدرس طريقة addEventListener لإضافة الأحداث بدل من استخدام onclick. فمع onclick لا يمكن ربط أكثر من دالة بنفس الحدث لأن التعيين الثاني يلغي الأول، بينما addEventListener تسمح بإضافة عدة دوال للحدث نفسه. كما نرى في الأسطر المعلقة أن تمرير نص string بدلاً من دالة يسبب خطأ، لأن المعامل الثاني يجب أن يكون دالة. في الكود الفعال: عند الضغط على الفقرة p يتم نسخها cloneNode(true) وإعطاؤها كلاس clone ثم إضافتها إلى نهاية الجسم. ولأن النسخة تُنشأ لاحقاً فلا يمكن استهدافها مسبقاً بالـ querySelector، لذلك نستخدم document.addEventListener للاستماع لكل النقرات في الصفحة، ونفحص إذا كان العنصر المُنقر كلاسه clone نطبع في الكونسول "Iam Cloned"، وهذه تسمى تقنية التفويض Delegation.
