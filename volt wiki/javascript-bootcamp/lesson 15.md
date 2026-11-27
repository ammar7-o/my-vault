# الدرس 15 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 71 إلى 75 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 71 — Higher Order Functions – Map
**الدرس على الموقع:** https://elzero.org/javascript-2021-higher-order-functions-map/

### الكود الموجود في الدرس
```javascript
/*
  Higher Order Functions
  ---> is a function that accepts functions as parameters and/or returns a function.

  - Map
  --- method creates a new array 
  --- populated with the results of calling a provided function on every element
  --- in the calling array.

  Syntax map(callBackFunction(Element, Index, Array) { }, thisArg)
  - Element => The current element being processed in the array.
  - Index => The index of the current element being processed in the array.
  - Array => The Current Array

  Notes
  - Map Return A New Array

  Examples
  - Anonymous Function
  - Named Function

*/

let myNums = [1, 2, 3, 4, 5, 6];

let newArray = [];

for (let i = 0; i < myNums.length; i++) {
  newArray.push(myNums[i] + myNums[i]);
}

console.log(newArray);

// Same Idea With Map

// let addSelf = myNums.map(function (element, index, arr) {
//   // console.log(`Current Element => ${element}`);
//   // console.log(`Current Index => ${index}`);
//   // console.log(`Array => ${arr}`);
//   // console.log(`This => ${this}`);
//   return element + element;
// }, 10);

// let addSelf = myNums.map((a) => a + a);

// console.log(addSelf);

function addition(ele) {
  return ele + ele;
}

let add = myNums.map(addition);

console.log(add);
```

### الشرح بالعربي
يعرّف الدرس الدوال من رتبة أعلى (Higher Order Functions) وهي الدوال التي تقبل دوالًا كمعاملات و/أو تُرجع دالة.
ثم يشرح دالة Map التي تُنشئ مصفوفة جديدة نتيجة تطبيق دالة معطاة على كل عنصر في المصفوفة الأصلية.
يبدأ الكود بمصفوفة myNums التي تحتوي الأرقام من 1 إلى 6، ثم مصفوفة فارغة newArray.
باستخدام حلقة for يُضاف كل عنصر إلى نفسه داخل المصفوفة الجديدة، فتكون النتيجة [2, 4, 6, 8, 10, 12] وتُطبع في الكونسول.
ثم يُظهر الكود المُعلّق نفس الفكرة باستخدام map بصيغة الدالة بدون اسم (Anonymous) وصيغة الدالة السهمية المختصرة.
في نهاية الكود تُعرَّف دالة باسم addition تُرجع العنصر مضافًا إلى نفسه، وتُمرَّر إلى map داخل المتغير add.
النتيجة النهائية للطريقتين متماثلة، فتُطبع المصفوفة [2, 4, 6, 8, 10, 12] مرتين في الكونسول.

## الدرس 72 — Higher Order Functions – Map Practice
**الدرس على الموقع:** https://elzero.org/javascript-2021-higher-order-functions-map-practice/

### الكود الموجود في الدرس
```javascript
/*
  Map 
  - Swap Cases
  - Inverted Numbers
  - Ignore Boolean Value
*/

let swappingCases = "elZERo";
let invertedNumbers = [1, -10, -20, 15, 100, -30];
let ignoreNumbers = "Elz123er4o";

// let sw = swappingCases
//   .split("")
//   .map(function (ele) {
//     // Condition ? True : False
//     return ele === ele.toUpperCase() ? ele.toLowerCase() : ele.toUpperCase();
//   })
//   .join("");

// Arrow Function Version

let sw = swappingCases
  .split("")
  .map((a) => (a === a.toUpperCase() ? a.toLowerCase() : a.toUpperCase()))
  .join("");

console.log(sw);

let inv = invertedNumbers.map(function (ele) {
  return -ele;
});

console.log(inv);

let ign = ignoreNumbers
  .split("")
  .map(function (ele) {
    return isNaN(parseInt(ele)) ? ele : "";
  })
  .join("");

console.log(ign);
```

### الشرح بالعربي
تطبيق عملي على دالة Map بثلاثة أمثلة.
المثال الأول (تبديل حالة الأحرف): يُقسَّم النص "elZERo" إلى مصفوفة حروف بـ split، ثم تُعكس حالة كل حرف (الكبير يصبح صغيرًا والعكس) داخل map بمعاملة شرطية، ثم تُعاد الحروف بـ join، فتكون النتيجة "ELzeRO".
المثال الثاني (عكس الأرقام): تُمرَّر المصفوفة invertedNumbers إلى map فتُرجع كل رقم بإشارته المعاكسة، فتكون النتيجة [-1, 10, 20, -15, -100, 30].
المثال الثالث (تجاهل الأرقام): يُقسَّم النص "Elz123er4o" إلى حروف، ويُستبدل كل رقم بـ "" بعد التحقق من أنه رقم، وتبقى الحروف فقط، فتكون النتيجة "Elzero".
يُلاحظ أن الكود يعرض النسخة المُعلّقة بطريقة الدالة العادية ثم النسخة الفعّالة باستخدام الدالة السهمية المختصرة.

## الدرس 73 — Higher Order Functions – Filter
**الدرس على الموقع:** https://elzero.org/javascript-2021-higher-order-functions-filter/

### الكود الموجود في الدرس
```javascript
/*
  - Filter
  --- method creates a new array 
  --- with all elements that pass the test implemented by the provided function.

  Syntax filter(callBackFunction(Element, Index, Array) { }, thisArg)
  - Element => The current element being processed in the array.
  - Index => The index of the current element being processed in the array.
  - Array => The Current Array
*/

// Get Friends With Name Starts With A
let friends = ["Ahmed", "Sameh", "Sayed", "Asmaa", "Amgad", "Israa"];

let filterdFriends = friends.filter(function (el) {
  return el.startsWith("A") ? true : false;
});

console.log(filterdFriends);

// Get Even Numbers Only
let numbers = [11, 20, 2, 5, 17, 10];

let evenNumbers = numbers.filter(function (el) {
  return el % 2 === 0;
});

console.log(evenNumbers);

// Test Map vs Filter

// let addMap = numbers.map(function (el) {
//   return el + el;
// });

// console.log(addMap);

// let addFilter = numbers.filter(function (el) {
//   return el + el;
// });

// console.log(addFilter);
```

### الشرح بالعربي
يشرح الدرس دالة Filter التي تُنشئ مصفوفة جديدة تحتوي فقط على العناصر التي تجتاز الاختبار الذي تُمرَّر إليها كدالة إرجاع.
أول مثال: مصفوفة friends، تُفحص كل عبارة وتُبقي فقط الأسماء التي تبدأ بحرف A، فتكون النتيجة ["Ahmed", "Asmaa", "Amgad", "Israa"].
ثاني مثال: مصفوفة numbers، تُبقي فقط الأرقام الزوجية عبر شرط el % 2 === 0، فتكون النتيجة [20, 2, 10].
الجزء الأخير من الكود مُعلّق ويقارن بين Map وFilter: مع map يمر على كل العناصر مهما كانت النتيجة، أما filter فيُبقي فقط العناصر التي تُرجع true.
إذا نُفِّذ الجزء المُعلّق لـ filter لما كان سيرجع أي عنصر لأن القيمة المُرجَعة (el + el) لا تساوي true.

## الدرس 74 — Higher Order Functions – Filter Practice
**الدرس على الموقع:** https://elzero.org/javascript-2021-higher-order-functions-filter-practice/

### الكود الموجود في الدرس
```javascript
/*
  Filter
  - Filter Longest Word By Number
*/

// Filter Words More Than 4 Characters
let sentence = "I Love Foood Code Too Playing Much";

let smallWords = sentence
  .split(" ")
  .filter(function (ele) {
    return ele.length <= 4;
  })
  .join(" ");

console.log(smallWords);

// Ignore Numbers
let ignoreNumbers = "Elz123er4o";

let ign = ignoreNumbers
  .split("")
  .filter(function (ele) {
    return isNaN(parseInt(ele));
  })
  .join("");

console.log(ign);

// Filter Strings + Multiply
let mix = "A13BS2ZX";

let mixedContent = mix
  .split("")
  .filter(function (ele) {
    return !isNaN(parseInt(ele));
  })
  .map(function (ele) {
    return ele * ele;
  })
  .join("");

console.log(mixedContent);
```

### الشرح بالعربي
تطبيق عملي على دالة Filter مع سلاسل النصوص، ويتكوّن من ثلاثة أمثلة.
أول مثال (ترشيح الكلمات القصيرة): يُقسَّم الجملة إلى كلمات بـ split(" ")، ثم يُبقي فقط الكلمات التي طولها 4 أحرف أو أقل، ثم تُعاد بـ join(" ")، فتُطبع "I Love Code Too Much".
ثاني مثال (تجاهل الأرقام): يُقسَّم النص "Elz123er4o" إلى حروف، ويُرشَّى كل حرف تأكُّد أنه ليس رقمًا عبر isNaN(parseInt(ele))، فتبقى الحروف وتُطبع "Elzero".
ثالث مثال (ترشيح الأرقام ثم تربيعها): يُقسَّم النص "A13BS2ZX" إلى حروف، ويبقى فقط الأرقام (1، 3، 2) بعد عكس شرط isNaN، ثم تُمرَّر إلى map لمربع كل رقم، وعند join تُطبع "194".

## الدرس 75 — Higher Order Functions – Reduce
**الدرس على الموقع:** https://elzero.org/javascript-2021-higher-order-functions-reduce/

### الكود الموجود في الدرس
```javascript
/*
  - Reduce
  --- method executes a reducer function on each element of the array, 
  --- resulting in a single output value.

  Syntax 
  reduce(callBackFunc(Accumulator, Current Val, Current Index, Source Array) { }, initialValue)
  - Accumulator => the accumulated value previously returned in the last invocation
  - Current Val => The current element being processed in the array
  - Index => The index of the current element being processed in the array. 
  ---------- Starts from index 0 if an initialValue is provided. 
  ---------- Otherwise, it starts from index 1.
  - Array => The Current Array
*/

let nums = [10, 20, 15, 30];

let add = nums.reduce(function (acc, current, index, arr) {
  console.log(`Acc => ${acc}`);
  console.log(`Current Element => ${current}`);
  console.log(`Current Element Index => ${index}`);
  console.log(`Array => ${arr}`);
  console.log(acc + current);
  console.log(`#############`);
  return acc + current;
}, 5);

console.log(add);
```

### الشرح بالعربي
يشرح الدرس دالة Reduce التي تنفّذ دالة مُخفِّضة (reducer) على كل عنصر في المصفوفة وتُرجع قيمة واحدة مُجمَّعة.
لها معاملان: الدالة التي تستقبل (المُجمِّع acc، العنصر الحالي، الفهرس، المصفوفة) والقيمة الابتدائية initialValue.
المصفوفة nums تحتوي [10, 20, 15, 30] والقيمة الابتدائية 5، ولهذا يبدأ الفهرس من 0 لأن القيمة الابتدائية مُعطاة.
في كل تكرار يطبع الكود المُجمِّع والعنصر الحالي وفهرسه والمصفوفة ثم مجموعهما، ويعيد return المجموع الجديد ليصبح المُجمِّع للتكرار التالي.
سيرير العمليات: 5+10=15 ثم 15+20=35 ثم 35+15=50 ثم 50+30=80.
النتيجة النهائية التي يُطبعها console.log(add) هي الرقم 80.
