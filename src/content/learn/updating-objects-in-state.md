---
title: تحديث الكائنات في الحالة
---

<Intro>

يمكن أن تحتوي الحالة على أي نوع من قيم JavaScript، بما في ذلك الكائنات. لكن ينبغي ألا تعدّل مباشرةً الكائنات التي تحتفظ بها في حالة React. بدلًا من ذلك، عندما تريد تحديث كائن، عليك إنشاء كائن جديد (أو إنشاء نسخة من كائن موجود)، ثم ضبط الحالة لاستخدام تلك النسخة.

</Intro>

<YouWillLearn>

- كيفية تحديث كائن في حالة React بطريقة صحيحة
- كيفية تحديث كائن متداخل دون تعديله مباشرةً
- ما المقصود بعدم القابلية للتغيير (Immutability)، وكيف تحافظ عليها
- كيفية تقليل تكرار نسخ الكائنات باستخدام Immer

</YouWillLearn>

## ما المقصود بالتعديل (Mutation)؟ {/*whats-a-mutation*/}

يمكنك تخزين أي نوع من قيم JavaScript في الحالة.

```js
const [x, setX] = useState(0);
```

حتى الآن، تعاملت مع الأعداد والسلاسل النصية والقيم المنطقية. هذه الأنواع من قيم JavaScript «غير قابلة للتغيير» (immutable)، أي لا يمكن تغييرها، أو إنها «للقراءة فقط» (read-only). يمكنك تشغيل إعادة التصيير (re-render) _لاستبدال_ قيمة:

```js
setX(5);
```

تغيّرت قيمة الحالة `x` من `0` إلى `5`، لكن _العدد `0` نفسه_ لم يتغير. لا يمكن إجراء أي تغييرات على القيم البدائية المضمّنة في JavaScript، مثل الأعداد والسلاسل النصية والقيم المنطقية.

والآن، لننظر إلى كائن موجود في الحالة:

```js
const [position, setPosition] = useState({ x: 0, y: 0 });
```

من الناحية التقنية، يمكنك تغيير محتويات _الكائن نفسه_. **ويُسمّى ذلك تعديلًا (Mutation):**

```js
position.x = 5;
```

لكن رغم أن الكائنات الموجودة في حالة React قابلة للتعديل من الناحية التقنية، ينبغي أن تتعامل معها **كما لو كانت** غير قابلة للتغيير، مثل الأعداد والقيم المنطقية والسلاسل النصية. وبدلًا من تعديلها مباشرةً، ينبغي لك دائمًا استبدالها بكائنات جديدة.

## تعامل مع الحالة على أنها للقراءة فقط {/*treat-state-as-read-only*/}

بعبارة أخرى، ينبغي لك **التعامل مع أي كائن JavaScript تضعه في الحالة على أنه للقراءة فقط.**

يحتفظ هذا المثال بكائن في الحالة لتمثيل موضع المؤشر الحالي. من المفترض أن تتحرك النقطة الحمراء عندما تلمس منطقة المعاينة أو تحرّك المؤشر فوقها. لكن النقطة تبقى في موضعها الأولي:

<Sandpack>

```js {expectedErrors: {'react-compiler': [11]}}
import { useState } from 'react';

export default function MovingDot() {
  const [position, setPosition] = useState({
    x: 0,
    y: 0
  });
  return (
    <div
      onPointerMove={e => {
        position.x = e.clientX;
        position.y = e.clientY;
      }}
      style={{
        position: 'relative',
        width: '100vw',
        height: '100vh',
      }}>
      <div style={{
        position: 'absolute',
        backgroundColor: 'red',
        borderRadius: '50%',
        transform: `translate(${position.x}px, ${position.y}px)`,
        left: -10,
        top: -10,
        width: 20,
        height: 20,
      }} />
    </div>
  );
}
```

```css
body { margin: 0; padding: 0; height: 250px; }
```

</Sandpack>

تكمن المشكلة في الجزء التالي من الشيفرة.

```js
onPointerMove={e => {
  position.x = e.clientX;
  position.y = e.clientY;
}}
```

يعدّل هذا الكود الكائن المسند إلى `position` من [عملية التصيير السابقة.](/learn/state-as-a-snapshot#rendering-takes-a-snapshot-in-time) لكن من دون استخدام دالة ضبط الحالة، لن يعرف React أن هذا الكائن قد تغيّر. لذلك لن يفعل React أي شيء استجابةً لهذا التغيير. يشبه الأمر محاولة تغيير طلبك بعد أن انتهيت بالفعل من تناول وجبتك. رغم أن تعديل الحالة مباشرةً قد ينجح في بعض الحالات، فإننا لا ننصح بذلك. ينبغي لك التعامل مع قيمة الحالة التي يمكنك الوصول إليها أثناء التصيير على أنها للقراءة فقط.

لتشغيل [إعادة التصيير](/learn/state-as-a-snapshot#setting-state-triggers-renders) فعليًا في هذه الحالة، **أنشئ كائنًا *جديدًا* ومرّره إلى دالة ضبط الحالة:**

```js
onPointerMove={e => {
  setPosition({
    x: e.clientX,
    y: e.clientY
  });
}}
```

باستخدام `setPosition`، فأنت تخبر React بما يلي:

* استبدل قيمة `position` بهذا الكائن الجديد.
* أعد تصيير هذا المكوّن.

لاحظ كيف أصبحت النقطة الحمراء تتبع مؤشرك عندما تلمس منطقة المعاينة أو تحرّك المؤشر فوقها:

<Sandpack>

```js
import { useState } from 'react';

export default function MovingDot() {
  const [position, setPosition] = useState({
    x: 0,
    y: 0
  });
  return (
    <div
      onPointerMove={e => {
        setPosition({
          x: e.clientX,
          y: e.clientY
        });
      }}
      style={{
        position: 'relative',
        width: '100vw',
        height: '100vh',
      }}>
      <div style={{
        position: 'absolute',
        backgroundColor: 'red',
        borderRadius: '50%',
        transform: `translate(${position.x}px, ${position.y}px)`,
        left: -10,
        top: -10,
        width: 20,
        height: 20,
      }} />
    </div>
  );
}
```

```css
body { margin: 0; padding: 0; height: 250px; }
```

</Sandpack>

<DeepDive>

#### التعديل المحلي مقبول {/*local-mutation-is-fine*/}

الشيفرة التالية تسبب مشكلة لأنها تعدّل كائنًا *موجودًا بالفعل* في الحالة:

```js
position.x = e.clientX;
position.y = e.clientY;
```

لكن الشيفرة التالية **مقبولة تمامًا** لأنك تعدّل كائنًا جديدًا أنشأته *للتو*:

```js
const nextPosition = {};
nextPosition.x = e.clientX;
nextPosition.y = e.clientY;
setPosition(nextPosition);
```

في الواقع، هذه الشيفرة مكافئة تمامًا لكتابة ما يلي:

```js
setPosition({
  x: e.clientX,
  y: e.clientY
});
```

لا يصبح التعديل المباشر (Mutation) مشكلة إلا عندما تغيّر كائنات *موجودة بالفعل* في الحالة. أما تعديل كائن أنشأته للتو فهو أمر مقبول، لأن *أي شيفرة أخرى لا تشير إليه بعد.* لذلك لن يؤدي تغييره إلى التأثير عن طريق الخطأ في شيء يعتمد عليه. يُسمّى هذا «التعديل المحلي» (local mutation). يمكنك حتى إجراء تعديل محلي [أثناء التصيير.](/learn/keeping-components-pure#local-mutation-your-components-little-secret) وهذا مريح جدًا ومقبول تمامًا!

</DeepDive>

## نسخ الكائنات باستخدام صياغة الانتشار (Spread) {/*copying-objects-with-the-spread-syntax*/}

في المثال السابق، يُنشأ كائن `position` من جديد دائمًا اعتمادًا على موضع المؤشر الحالي. لكنك غالبًا ما ستحتاج إلى تضمين بيانات *موجودة مسبقًا* ضمن الكائن الجديد الذي تنشئه. على سبيل المثال، قد ترغب في تحديث *حقل واحد فقط* في نموذج، مع الاحتفاظ بالقيم السابقة لجميع الحقول الأخرى.

حقول الإدخال هذه لا تعمل لأن معالجات `onChange` تعدّل الحالة مباشرةً:

<Sandpack>

```js {expectedErrors: {'react-compiler': [11, 15, 19]}}
import { useState } from 'react';

export default function Form() {
  const [person, setPerson] = useState({
    firstName: 'Barbara',
    lastName: 'Hepworth',
    email: 'bhepworth@sculpture.com'
  });

  function handleFirstNameChange(e) {
    person.firstName = e.target.value;
  }

  function handleLastNameChange(e) {
    person.lastName = e.target.value;
  }

  function handleEmailChange(e) {
    person.email = e.target.value;
  }

  return (
    <>
      <label>
        First name:
        <input
          value={person.firstName}
          onChange={handleFirstNameChange}
        />
      </label>
      <label>
        Last name:
        <input
          value={person.lastName}
          onChange={handleLastNameChange}
        />
      </label>
      <label>
        Email:
        <input
          value={person.email}
          onChange={handleEmailChange}
        />
      </label>
      <p>
        {person.firstName}{' '}
        {person.lastName}{' '}
        ({person.email})
      </p>
    </>
  );
}
```

```css
label { display: block; }
input { margin-left: 5px; margin-bottom: 5px; }
```

</Sandpack>

على سبيل المثال، يعدّل هذا السطر الحالة من عملية تصيير سابقة:

```js
person.firstName = e.target.value;
```

الطريقة الموثوقة للحصول على السلوك الذي تريده هي إنشاء كائن جديد وتمريره إلى `setPerson`. لكنك تحتاج هنا أيضًا إلى **نسخ البيانات الموجودة مسبقًا إليه**، لأن حقلًا واحدًا فقط هو الذي تغيّر:

```js
setPerson({
  firstName: e.target.value, // New first name from the input
  lastName: person.lastName,
  email: person.email
});
```

يمكنك استخدام صياغة [انتشار الكائنات (object spread)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax#spread_in_object_literals) باستخدام `...`، حتى لا تضطر إلى نسخ كل خاصية على حدة.

```js
setPerson({
  ...person, // Copy the old fields
  firstName: e.target.value // But override this one
});
```

والآن أصبح النموذج يعمل!

لاحظ أنك لم تعرّف متغير حالة منفصلًا لكل حقل إدخال. في النماذج الكبيرة، يكون جمع جميع البيانات داخل كائن واحد أمرًا مريحًا جدًا، ما دمت تحدّثه بالطريقة الصحيحة!

<Sandpack>

```js
import { useState } from 'react';

export default function Form() {
  const [person, setPerson] = useState({
    firstName: 'Barbara',
    lastName: 'Hepworth',
    email: 'bhepworth@sculpture.com'
  });

  function handleFirstNameChange(e) {
    setPerson({
      ...person,
      firstName: e.target.value
    });
  }

  function handleLastNameChange(e) {
    setPerson({
      ...person,
      lastName: e.target.value
    });
  }

  function handleEmailChange(e) {
    setPerson({
      ...person,
      email: e.target.value
    });
  }

  return (
    <>
      <label>
        First name:
        <input
          value={person.firstName}
          onChange={handleFirstNameChange}
        />
      </label>
      <label>
        Last name:
        <input
          value={person.lastName}
          onChange={handleLastNameChange}
        />
      </label>
      <label>
        Email:
        <input
          value={person.email}
          onChange={handleEmailChange}
        />
      </label>
      <p>
        {person.firstName}{' '}
        {person.lastName}{' '}
        ({person.email})
      </p>
    </>
  );
}
```

```css
label { display: block; }
input { margin-left: 5px; margin-bottom: 5px; }
```

</Sandpack>

لاحظ أن صياغة الانتشار `...` تنفّذ نسخًا «سطحيًا» (shallow)، أي إنها تنسخ مستوى واحدًا فقط من الخصائص. وهذا ما يجعلها سريعة، لكنه يعني أيضًا أنك ستحتاج إلى استخدامها أكثر من مرة إذا أردت تحديث خاصية متداخلة.

<DeepDive>

#### استخدام معالج أحداث واحد لعدة حقول {/*using-a-single-event-handler-for-multiple-fields*/}

يمكنك أيضًا استخدام القوسين `[` و`]` داخل تعريف الكائن لتحديد خاصية ذات اسم ديناميكي. إليك المثال نفسه، ولكن باستخدام معالج أحداث واحد بدلًا من ثلاثة معالجات مختلفة:

<Sandpack>

```js
import { useState } from 'react';

export default function Form() {
  const [person, setPerson] = useState({
    firstName: 'Barbara',
    lastName: 'Hepworth',
    email: 'bhepworth@sculpture.com'
  });

  function handleChange(e) {
    setPerson({
      ...person,
      [e.target.name]: e.target.value
    });
  }

  return (
    <>
      <label>
        First name:
        <input
          name="firstName"
          value={person.firstName}
          onChange={handleChange}
        />
      </label>
      <label>
        Last name:
        <input
          name="lastName"
          value={person.lastName}
          onChange={handleChange}
        />
      </label>
      <label>
        Email:
        <input
          name="email"
          value={person.email}
          onChange={handleChange}
        />
      </label>
      <p>
        {person.firstName}{' '}
        {person.lastName}{' '}
        ({person.email})
      </p>
    </>
  );
}
```

```css
label { display: block; }
input { margin-left: 5px; margin-bottom: 5px; }
```

</Sandpack>

هنا، تشير `e.target.name` إلى الخاصية `name` المحددة لعنصر DOM من النوع `<input>`.

</DeepDive>

## تحديث كائن متداخل {/*updating-a-nested-object*/}

تأمل بنية كائن متداخل مثل البنية التالية:

```js
const [person, setPerson] = useState({
  name: 'Niki de Saint Phalle',
  artwork: {
    title: 'Blue Nana',
    city: 'Hamburg',
    image: 'https://react.dev/images/docs/scientists/Sd1AgUOm.jpg',
  }
});
```

إذا أردت تحديث `person.artwork.city`، فمن الواضح كيفية تنفيذ ذلك عن طريق التعديل المباشر:

```js
person.artwork.city = 'New Delhi';
```

لكن في React، عليك التعامل مع الحالة على أنها غير قابلة للتغيير! لتغيير `city`، عليك أولًا إنشاء كائن `artwork` جديد (مع ملئه مسبقًا ببيانات الكائن السابق)، ثم إنشاء كائن `person` جديد يشير إلى كائن `artwork` الجديد:

```js
const nextArtwork = { ...person.artwork, city: 'New Delhi' };
const nextPerson = { ...person, artwork: nextArtwork };
setPerson(nextPerson);
```

أو يمكنك كتابة ذلك في استدعاء دالة واحد:

```js
setPerson({
  ...person, // Copy other fields
  artwork: { // but replace the artwork
    ...person.artwork, // with the same one
    city: 'New Delhi' // but in New Delhi!
  }
});
```

قد تبدو هذه الشيفرة مطوّلة بعض الشيء، لكنها تعمل جيدًا في كثير من الحالات:

<Sandpack>

```js
import { useState } from 'react';

export default function Form() {
  const [person, setPerson] = useState({
    name: 'Niki de Saint Phalle',
    artwork: {
      title: 'Blue Nana',
      city: 'Hamburg',
      image: 'https://react.dev/images/docs/scientists/Sd1AgUOm.jpg',
    }
  });

  function handleNameChange(e) {
    setPerson({
      ...person,
      name: e.target.value
    });
  }

  function handleTitleChange(e) {
    setPerson({
      ...person,
      artwork: {
        ...person.artwork,
        title: e.target.value
      }
    });
  }

  function handleCityChange(e) {
    setPerson({
      ...person,
      artwork: {
        ...person.artwork,
        city: e.target.value
      }
    });
  }

  function handleImageChange(e) {
    setPerson({
      ...person,
      artwork: {
        ...person.artwork,
        image: e.target.value
      }
    });
  }

  return (
    <>
      <label>
        Name:
        <input
          value={person.name}
          onChange={handleNameChange}
        />
      </label>
      <label>
        Title:
        <input
          value={person.artwork.title}
          onChange={handleTitleChange}
        />
      </label>
      <label>
        City:
        <input
          value={person.artwork.city}
          onChange={handleCityChange}
        />
      </label>
      <label>
        Image:
        <input
          value={person.artwork.image}
          onChange={handleImageChange}
        />
      </label>
      <p>
        <i>{person.artwork.title}</i>
        {' by '}
        {person.name}
        <br />
        (located in {person.artwork.city})
      </p>
      <img
        src={person.artwork.image}
        alt={person.artwork.title}
      />
    </>
  );
}
```

```css
label { display: block; }
input { margin-left: 5px; margin-bottom: 5px; }
img { width: 200px; height: 200px; }
```

</Sandpack>

<DeepDive>

#### الكائنات ليست متداخلة فعلًا {/*objects-are-not-really-nested*/}

قد يبدو كائن مثل هذا «متداخلًا» في الشيفرة:

```js
let obj = {
  name: 'Niki de Saint Phalle',
  artwork: {
    title: 'Blue Nana',
    city: 'Hamburg',
    image: 'https://react.dev/images/docs/scientists/Sd1AgUOm.jpg',
  }
};
```

لكن وصف الكائنات بأنها «متداخلة» ليس طريقة دقيقة لفهم سلوكها. عند تنفيذ الشيفرة، لا يوجد في الواقع شيء اسمه كائن «متداخل». ما تراه هو كائنان مختلفان:

```js
let obj1 = {
  title: 'Blue Nana',
  city: 'Hamburg',
  image: 'https://react.dev/images/docs/scientists/Sd1AgUOm.jpg',
};

let obj2 = {
  name: 'Niki de Saint Phalle',
  artwork: obj1
};
```

الكائن `obj1` ليس «داخل» `obj2`. فعلى سبيل المثال، يمكن للكائن `obj3` أن «يشير» إلى `obj1` أيضًا:

```js
let obj1 = {
  title: 'Blue Nana',
  city: 'Hamburg',
  image: 'https://react.dev/images/docs/scientists/Sd1AgUOm.jpg',
};

let obj2 = {
  name: 'Niki de Saint Phalle',
  artwork: obj1
};

let obj3 = {
  name: 'Copycat',
  artwork: obj1
};
```

إذا أجريت تعديلًا مباشرًا على `obj3.artwork.city`، فسيتأثر كل من `obj2.artwork.city` و`obj1.city`. والسبب هو أن `obj3.artwork` و`obj2.artwork` و`obj1` تشير جميعها إلى الكائن نفسه. يصعب ملاحظة ذلك عندما تفكر في الكائنات على أنها «متداخلة». لكن الأدق أنها كائنات منفصلة «يشير» بعضها إلى بعض من خلال خصائصها.

</DeepDive>

### اكتب منطق تحديث مختصرًا باستخدام Immer {/*write-concise-update-logic-with-immer*/}

إذا كانت الحالة لديك متداخلة بعمق، فقد ترغب في التفكير في [تسطيح بنيتها.](/learn/choosing-the-state-structure#avoid-deeply-nested-state) لكن إذا لم تكن تريد تغيير بنية الحالة، فقد تفضّل استخدام طريقة مختصرة بدلًا من تكرار صياغة الانتشار للكائنات المتداخلة. تُعد [Immer](https://github.com/immerjs/use-immer) مكتبة شائعة تتيح لك الكتابة باستخدام صياغة مريحة تبدو وكأنها تعدّل الكائنات مباشرةً، بينما تتولى هي إنشاء النسخ اللازمة نيابةً عنك. مع Immer، تبدو الشيفرة التي تكتبها وكأنك «تخالف القواعد» وتعدّل كائنًا مباشرةً:

```js
updatePerson(draft => {
  draft.artwork.city = 'Lagos';
});
```

لكن على خلاف التعديل المباشر المعتاد، فإنها لا تستبدل الحالة السابقة!

<DeepDive>

#### كيف تعمل Immer؟ {/*how-does-immer-work*/}

الكائن `draft` الذي توفره Immer هو نوع خاص من الكائنات يُسمّى [Proxy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy)، وهو «يسجّل» التغييرات التي تجريها عليه. ولهذا يمكنك تعديله بحرية كما تشاء! في الخلفية، تحدد Immer الأجزاء التي تغيّرت من `draft`، ثم تنشئ كائنًا جديدًا بالكامل يتضمن تعديلاتك.

</DeepDive>

لتجربة Immer:

1. نفّذ الأمر `npm install use-immer` لإضافة Immer كاعتمادية للمشروع.
2. ثم استبدل `import { useState } from 'react'` بـ `import { useImmer } from 'use-immer'`.

إليك المثال السابق بعد تحويله لاستخدام Immer:

<Sandpack>

```js
import { useImmer } from 'use-immer';

export default function Form() {
  const [person, updatePerson] = useImmer({
    name: 'Niki de Saint Phalle',
    artwork: {
      title: 'Blue Nana',
      city: 'Hamburg',
      image: 'https://react.dev/images/docs/scientists/Sd1AgUOm.jpg',
    }
  });

  function handleNameChange(e) {
    updatePerson(draft => {
      draft.name = e.target.value;
    });
  }

  function handleTitleChange(e) {
    updatePerson(draft => {
      draft.artwork.title = e.target.value;
    });
  }

  function handleCityChange(e) {
    updatePerson(draft => {
      draft.artwork.city = e.target.value;
    });
  }

  function handleImageChange(e) {
    updatePerson(draft => {
      draft.artwork.image = e.target.value;
    });
  }

  return (
    <>
      <label>
        Name:
        <input
          value={person.name}
          onChange={handleNameChange}
        />
      </label>
      <label>
        Title:
        <input
          value={person.artwork.title}
          onChange={handleTitleChange}
        />
      </label>
      <label>
        City:
        <input
          value={person.artwork.city}
          onChange={handleCityChange}
        />
      </label>
      <label>
        Image:
        <input
          value={person.artwork.image}
          onChange={handleImageChange}
        />
      </label>
      <p>
        <i>{person.artwork.title}</i>
        {' by '}
        {person.name}
        <br />
        (located in {person.artwork.city})
      </p>
      <img
        src={person.artwork.image}
        alt={person.artwork.title}
      />
    </>
  );
}
```

```json package.json
{
  "dependencies": {
    "immer": "1.7.3",
    "react": "latest",
    "react-dom": "latest",
    "react-scripts": "latest",
    "use-immer": "0.5.1"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test --env=jsdom",
    "eject": "react-scripts eject"
  }
}
```

```css
label { display: block; }
input { margin-left: 5px; margin-bottom: 5px; }
img { width: 200px; height: 200px; }
```

</Sandpack>

لاحظ كيف أصبحت معالجات الأحداث أكثر اختصارًا. يمكنك الجمع بين `useState` و`useImmer` في المكوّن نفسه كما تشاء. تُعد Immer طريقة رائعة لإبقاء معالجات التحديث مختصرة، خاصةً عندما تحتوي الحالة على كائنات متداخلة ويؤدي نسخ الكائنات إلى تكرار الشيفرة.

<DeepDive>

#### لماذا لا يُنصح بتعديل الحالة مباشرةً في React؟ {/*why-is-mutating-state-not-recommended-in-react*/}

هناك عدة أسباب لذلك:

* **تصحيح الأخطاء (Debugging):** إذا استخدمت `console.log` ولم تعدّل الحالة مباشرةً، فلن تتأثر السجلات السابقة بالتغييرات الأحدث في الحالة. وبذلك يمكنك رؤية كيفية تغيّر الحالة بوضوح بين عمليات التصيير.
* **التحسينات (Optimizations):** تعتمد [استراتيجيات التحسين](/reference/react/memo) الشائعة في React على تخطي العمل عندما تكون الخصائص (props) أو الحالة السابقة مطابقة للقيم الجديدة. إذا لم تعدّل الحالة مباشرةً، فسيكون التحقق من وجود تغييرات سريعًا جدًا. فإذا كانت `prevObj === obj`، يمكنك التأكد من عدم حدوث أي تغيير داخل الكائن.
* **الميزات الجديدة (New Features):** تعتمد ميزات React الجديدة التي نعمل على تطويرها على [التعامل مع الحالة باعتبارها لقطة.](/learn/state-as-a-snapshot) إذا كنت تعدّل نسخًا سابقة من الحالة، فقد يمنعك ذلك من استخدام هذه الميزات.
* **تغيّر المتطلبات (Requirement Changes):** يسهل تنفيذ بعض ميزات التطبيق، مثل التراجع/الإعادة (Undo/Redo)، أو عرض سجل التغييرات، أو السماح للمستخدم بإعادة النموذج إلى قيم سابقة، عندما لا تُعدّل الحالة مباشرةً. ويرجع ذلك إلى إمكانية الاحتفاظ بنسخ سابقة من الحالة في الذاكرة وإعادة استخدامها عند الحاجة. أما إذا بدأت بأسلوب يعتمد على التعديل المباشر، فقد يصبح من الصعب إضافة ميزات كهذه لاحقًا.
* **بساطة التنفيذ (Simpler Implementation):** بما أن React لا يعتمد على التعديل المباشر، فلا يحتاج إلى القيام بأي شيء خاص بكائناتك. فهو لا يحتاج إلى اعتراض خصائصها، أو تغليفها دائمًا بكائنات Proxy، أو تنفيذ أعمال إضافية عند التهيئة كما تفعل كثير من الحلول «التفاعلية» (reactive). وهذا أيضًا هو سبب سماح React بوضع أي كائن في الحالة، مهما كان حجمه، دون التسبب في مشكلات إضافية في الأداء أو صحة السلوك.

عمليًا، قد تتمكن أحيانًا من تعديل الحالة مباشرةً في React دون ملاحظة مشكلة، لكننا ننصحك بشدة بعدم فعل ذلك، حتى تتمكن من استخدام ميزات React الجديدة التي صُممت مع مراعاة هذا الأسلوب. وسيشكرك المساهمون الذين سيأتون بعدك، وربما أنت نفسك في المستقبل!

</DeepDive>

<Recap>

* تعامل مع جميع الحالات في React على أنها غير قابلة للتغيير.
* عندما تخزّن كائنات في الحالة، فإن تعديلها مباشرةً لن يؤدي إلى تشغيل عمليات تصيير، وسيغيّر الحالة في «لقطات» التصيير السابقة.
* بدلًا من تعديل كائن مباشرةً، أنشئ نسخة *جديدة* منه، وشغّل إعادة التصيير من خلال ضبط الحالة عليها.
* يمكنك استخدام صياغة انتشار الكائنات `{...obj, something: 'newValue'}` لإنشاء نسخ من الكائنات.
* تنفّذ صياغة الانتشار نسخًا سطحيًا؛ فهي تنسخ مستوى واحدًا فقط.
* لتحديث كائن متداخل، عليك إنشاء نسخ جديدة لجميع الكائنات الواقعة في المسار من موضع التحديث حتى الكائن الأعلى.
* لتقليل تكرار شيفرة النسخ، استخدم Immer.

</Recap>



<Challenges>

#### أصلح تحديثات الحالة غير الصحيحة {/*fix-incorrect-state-updates*/}

يحتوي هذا النموذج على بعض الأخطاء. انقر عدة مرات على الزر الذي يزيد النتيجة. لاحظ أن النتيجة لا تزداد. ثم عدّل الاسم الأول، ولاحظ أن النتيجة «لحقت» فجأة بالتغييرات التي أجريتها. أخيرًا، عدّل اسم العائلة، ولاحظ أن النتيجة اختفت تمامًا.

مهمتك هي إصلاح جميع هذه الأخطاء. وأثناء إصلاحها، اشرح سبب حدوث كل واحد منها.

<Sandpack>

```js {expectedErrors: {'react-compiler': [11]}}
import { useState } from 'react';

export default function Scoreboard() {
  const [player, setPlayer] = useState({
    firstName: 'Ranjani',
    lastName: 'Shettar',
    score: 10,
  });

  function handlePlusClick() {
    player.score++;
  }

  function handleFirstNameChange(e) {
    setPlayer({
      ...player,
      firstName: e.target.value,
    });
  }

  function handleLastNameChange(e) {
    setPlayer({
      lastName: e.target.value
    });
  }

  return (
    <>
      <label>
        Score: <b>{player.score}</b>
        {' '}
        <button onClick={handlePlusClick}>
          +1
        </button>
      </label>
      <label>
        First name:
        <input
          value={player.firstName}
          onChange={handleFirstNameChange}
        />
      </label>
      <label>
        Last name:
        <input
          value={player.lastName}
          onChange={handleLastNameChange}
        />
      </label>
    </>
  );
}
```

```css
label { display: block; margin-bottom: 10px; }
input { margin-left: 5px; margin-bottom: 5px; }
```

</Sandpack>

<Solution>

إليك نسخة تم فيها إصلاح الخطأين:

<Sandpack>

```js
import { useState } from 'react';

export default function Scoreboard() {
  const [player, setPlayer] = useState({
    firstName: 'Ranjani',
    lastName: 'Shettar',
    score: 10,
  });

  function handlePlusClick() {
    setPlayer({
      ...player,
      score: player.score + 1,
    });
  }

  function handleFirstNameChange(e) {
    setPlayer({
      ...player,
      firstName: e.target.value,
    });
  }

  function handleLastNameChange(e) {
    setPlayer({
      ...player,
      lastName: e.target.value
    });
  }

  return (
    <>
      <label>
        Score: <b>{player.score}</b>
        {' '}
        <button onClick={handlePlusClick}>
          +1
        </button>
      </label>
      <label>
        First name:
        <input
          value={player.firstName}
          onChange={handleFirstNameChange}
        />
      </label>
      <label>
        Last name:
        <input
          value={player.lastName}
          onChange={handleLastNameChange}
        />
      </label>
    </>
  );
}
```

```css
label { display: block; }
input { margin-left: 5px; margin-bottom: 5px; }
```

</Sandpack>

كانت المشكلة في `handlePlusClick` أنه عدّل الكائن `player` مباشرةً. ونتيجة لذلك، لم يعرف React أن هناك سببًا لإعادة التصيير، فلم يحدّث النتيجة على الشاشة. لهذا السبب، عندما عدّلت الاسم الأول، تحدّثت الحالة، مما أدى إلى إعادة التصيير، وهو ما حدّث النتيجة على الشاشة _أيضًا_.

كانت المشكلة في `handleLastNameChange` أنه لم ينسخ الحقول الموجودة في `...player` إلى الكائن الجديد. ولهذا فُقدت النتيجة بعد تعديل اسم العائلة.

</Solution>

#### اعثر على التعديل المباشر وأصلحه {/*find-and-fix-the-mutation*/}

يوجد مربع قابل للسحب فوق خلفية ثابتة. يمكنك تغيير لون المربع باستخدام حقل الاختيار.

لكن يوجد خطأ. إذا حرّكت المربع أولًا ثم غيّرت لونه، فستنتقل الخلفية (التي يُفترض ألا تتحرك!) فجأة إلى موضع المربع. لكن لا ينبغي أن يحدث ذلك؛ إذ إن الخاصية `position` للمكوّن `Background` مضبوطة على `initialPosition`، وقيمتها `{ x: 0, y: 0 }`. فلماذا تتحرك الخلفية بعد تغيير اللون؟

اعثر على الخطأ وأصلحه.

<Hint>

إذا تغيّر شيء على نحو غير متوقع، فهناك تعديل مباشر. اعثر على موضع التعديل في `App.js` وأصلحه.

</Hint>

<Sandpack>

```js {expectedErrors: {'react-compiler': [17]}} src/App.js
import { useState } from 'react';
import Background from './Background.js';
import Box from './Box.js';

const initialPosition = {
  x: 0,
  y: 0
};

export default function Canvas() {
  const [shape, setShape] = useState({
    color: 'orange',
    position: initialPosition
  });

  function handleMove(dx, dy) {
    shape.position.x += dx;
    shape.position.y += dy;
  }

  function handleColorChange(e) {
    setShape({
      ...shape,
      color: e.target.value
    });
  }

  return (
    <>
      <select
        value={shape.color}
        onChange={handleColorChange}
      >
        <option value="orange">orange</option>
        <option value="lightpink">lightpink</option>
        <option value="aliceblue">aliceblue</option>
      </select>
      <Background
        position={initialPosition}
      />
      <Box
        color={shape.color}
        position={shape.position}
        onMove={handleMove}
      >
        Drag me!
      </Box>
    </>
  );
}
```

```js src/Box.js
import { useState } from 'react';

export default function Box({
  children,
  color,
  position,
  onMove
}) {
  const [
    lastCoordinates,
    setLastCoordinates
  ] = useState(null);

  function handlePointerDown(e) {
    e.target.setPointerCapture(e.pointerId);
    setLastCoordinates({
      x: e.clientX,
      y: e.clientY,
    });
  }

  function handlePointerMove(e) {
    if (lastCoordinates) {
      setLastCoordinates({
        x: e.clientX,
        y: e.clientY,
      });
      const dx = e.clientX - lastCoordinates.x;
      const dy = e.clientY - lastCoordinates.y;
      onMove(dx, dy);
    }
  }

  function handlePointerUp(e) {
    setLastCoordinates(null);
  }

  return (
    <div
      onPointerDown={handlePointerDown}
      onPointerMove={handlePointerMove}
      onPointerUp={handlePointerUp}
      style={{
        width: 100,
        height: 100,
        cursor: 'grab',
        backgroundColor: color,
        position: 'absolute',
        border: '1px solid black',
        display: 'flex',
        justifyContent: 'center',
        alignItems: 'center',
        transform: `translate(
          ${position.x}px,
          ${position.y}px
        )`,
      }}
    >{children}</div>
  );
}
```

```js src/Background.js
export default function Background({
  position
}) {
  return (
    <div style={{
      position: 'absolute',
      transform: `translate(
        ${position.x}px,
        ${position.y}px
      )`,
      width: 250,
      height: 250,
      backgroundColor: 'rgba(200, 200, 0, 0.2)',
    }} />
  );
};
```

```css
body { height: 280px; }
select { margin-bottom: 10px; }
```

</Sandpack>

<Solution>

كانت المشكلة في التعديل المباشر داخل `handleMove`. فقد عدّل `shape.position`، لكنه يشير إلى الكائن نفسه الذي تشير إليه `initialPosition`. ولهذا يتحرك كل من الشكل والخلفية. (إنه تعديل مباشر، لذلك لا يظهر التغيير على الشاشة إلا عندما يؤدي تحديث آخر غير مرتبط به — وهو تغيير اللون — إلى تشغيل إعادة التصيير.)

يكمن الإصلاح في إزالة التعديل المباشر من `handleMove`، واستخدام صياغة الانتشار لإنشاء نسخة من الشكل. لاحظ أن العامل `+=` يغيّر القيمة مباشرةً، لذلك عليك إعادة كتابة التعبير لاستخدام عملية الجمع العادية `+`.

<Sandpack>

```js src/App.js
import { useState } from 'react';
import Background from './Background.js';
import Box from './Box.js';

const initialPosition = {
  x: 0,
  y: 0
};

export default function Canvas() {
  const [shape, setShape] = useState({
    color: 'orange',
    position: initialPosition
  });

  function handleMove(dx, dy) {
    setShape({
      ...shape,
      position: {
        x: shape.position.x + dx,
        y: shape.position.y + dy,
      }
    });
  }

  function handleColorChange(e) {
    setShape({
      ...shape,
      color: e.target.value
    });
  }

  return (
    <>
      <select
        value={shape.color}
        onChange={handleColorChange}
      >
        <option value="orange">orange</option>
        <option value="lightpink">lightpink</option>
        <option value="aliceblue">aliceblue</option>
      </select>
      <Background
        position={initialPosition}
      />
      <Box
        color={shape.color}
        position={shape.position}
        onMove={handleMove}
      >
        Drag me!
      </Box>
    </>
  );
}
```

```js src/Box.js
import { useState } from 'react';

export default function Box({
  children,
  color,
  position,
  onMove
}) {
  const [
    lastCoordinates,
    setLastCoordinates
  ] = useState(null);

  function handlePointerDown(e) {
    e.target.setPointerCapture(e.pointerId);
    setLastCoordinates({
      x: e.clientX,
      y: e.clientY,
    });
  }

  function handlePointerMove(e) {
    if (lastCoordinates) {
      setLastCoordinates({
        x: e.clientX,
        y: e.clientY,
      });
      const dx = e.clientX - lastCoordinates.x;
      const dy = e.clientY - lastCoordinates.y;
      onMove(dx, dy);
    }
  }

  function handlePointerUp(e) {
    setLastCoordinates(null);
  }

  return (
    <div
      onPointerDown={handlePointerDown}
      onPointerMove={handlePointerMove}
      onPointerUp={handlePointerUp}
      style={{
        width: 100,
        height: 100,
        cursor: 'grab',
        backgroundColor: color,
        position: 'absolute',
        border: '1px solid black',
        display: 'flex',
        justifyContent: 'center',
        alignItems: 'center',
        transform: `translate(
          ${position.x}px,
          ${position.y}px
        )`,
      }}
    >{children}</div>
  );
}
```

```js src/Background.js
export default function Background({
  position
}) {
  return (
    <div style={{
      position: 'absolute',
      transform: `translate(
        ${position.x}px,
        ${position.y}px
      )`,
      width: 250,
      height: 250,
      backgroundColor: 'rgba(200, 200, 0, 0.2)',
    }} />
  );
};
```

```css
body { height: 280px; }
select { margin-bottom: 10px; }
```

</Sandpack>

</Solution>

#### حدّث كائنًا باستخدام Immer {/*update-an-object-with-immer*/}

هذا هو المثال الذي يحتوي على الأخطاء نفسه من التحدي السابق. لكن هذه المرة، أصلح التعديل المباشر باستخدام Immer. لتسهيل المهمة عليك، استوردت `useImmer` مسبقًا؛ لذا ما عليك سوى تغيير متغير الحالة `shape` لاستخدامها.

<Sandpack>

```js {expectedErrors: {'react-compiler': [18]}} src/App.js
import { useState } from 'react';
import { useImmer } from 'use-immer';
import Background from './Background.js';
import Box from './Box.js';

const initialPosition = {
  x: 0,
  y: 0
};

export default function Canvas() {
  const [shape, setShape] = useState({
    color: 'orange',
    position: initialPosition
  });

  function handleMove(dx, dy) {
    shape.position.x += dx;
    shape.position.y += dy;
  }

  function handleColorChange(e) {
    setShape({
      ...shape,
      color: e.target.value
    });
  }

  return (
    <>
      <select
        value={shape.color}
        onChange={handleColorChange}
      >
        <option value="orange">orange</option>
        <option value="lightpink">lightpink</option>
        <option value="aliceblue">aliceblue</option>
      </select>
      <Background
        position={initialPosition}
      />
      <Box
        color={shape.color}
        position={shape.position}
        onMove={handleMove}
      >
        Drag me!
      </Box>
    </>
  );
}
```

```js src/Box.js
import { useState } from 'react';

export default function Box({
  children,
  color,
  position,
  onMove
}) {
  const [
    lastCoordinates,
    setLastCoordinates
  ] = useState(null);

  function handlePointerDown(e) {
    e.target.setPointerCapture(e.pointerId);
    setLastCoordinates({
      x: e.clientX,
      y: e.clientY,
    });
  }

  function handlePointerMove(e) {
    if (lastCoordinates) {
      setLastCoordinates({
        x: e.clientX,
        y: e.clientY,
      });
      const dx = e.clientX - lastCoordinates.x;
      const dy = e.clientY - lastCoordinates.y;
      onMove(dx, dy);
    }
  }

  function handlePointerUp(e) {
    setLastCoordinates(null);
  }

  return (
    <div
      onPointerDown={handlePointerDown}
      onPointerMove={handlePointerMove}
      onPointerUp={handlePointerUp}
      style={{
        width: 100,
        height: 100,
        cursor: 'grab',
        backgroundColor: color,
        position: 'absolute',
        border: '1px solid black',
        display: 'flex',
        justifyContent: 'center',
        alignItems: 'center',
        transform: `translate(
          ${position.x}px,
          ${position.y}px
        )`,
      }}
    >{children}</div>
  );
}
```

```js src/Background.js
export default function Background({
  position
}) {
  return (
    <div style={{
      position: 'absolute',
      transform: `translate(
        ${position.x}px,
        ${position.y}px
      )`,
      width: 250,
      height: 250,
      backgroundColor: 'rgba(200, 200, 0, 0.2)',
    }} />
  );
};
```

```css
body { height: 280px; }
select { margin-bottom: 10px; }
```

```json package.json
{
  "dependencies": {
    "immer": "1.7.3",
    "react": "latest",
    "react-dom": "latest",
    "react-scripts": "latest",
    "use-immer": "0.5.1"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test --env=jsdom",
    "eject": "react-scripts eject"
  }
}
```

</Sandpack>

<Solution>

هذا هو الحل بعد إعادة كتابته باستخدام Immer. لاحظ أن معالجات الأحداث مكتوبة بأسلوب يبدو وكأنه يعدّل الكائنات مباشرةً، لكن الخطأ لا يحدث. والسبب هو أن Immer لا تعدّل الكائنات الموجودة مسبقًا فعليًا في الخلفية.

<Sandpack>

```js src/App.js
import { useImmer } from 'use-immer';
import Background from './Background.js';
import Box from './Box.js';

const initialPosition = {
  x: 0,
  y: 0
};

export default function Canvas() {
  const [shape, updateShape] = useImmer({
    color: 'orange',
    position: initialPosition
  });

  function handleMove(dx, dy) {
    updateShape(draft => {
      draft.position.x += dx;
      draft.position.y += dy;
    });
  }

  function handleColorChange(e) {
    updateShape(draft => {
      draft.color = e.target.value;
    });
  }

  return (
    <>
      <select
        value={shape.color}
        onChange={handleColorChange}
      >
        <option value="orange">orange</option>
        <option value="lightpink">lightpink</option>
        <option value="aliceblue">aliceblue</option>
      </select>
      <Background
        position={initialPosition}
      />
      <Box
        color={shape.color}
        position={shape.position}
        onMove={handleMove}
      >
        Drag me!
      </Box>
    </>
  );
}
```

```js src/Box.js
import { useState } from 'react';

export default function Box({
  children,
  color,
  position,
  onMove
}) {
  const [
    lastCoordinates,
    setLastCoordinates
  ] = useState(null);

  function handlePointerDown(e) {
    e.target.setPointerCapture(e.pointerId);
    setLastCoordinates({
      x: e.clientX,
      y: e.clientY,
    });
  }

  function handlePointerMove(e) {
    if (lastCoordinates) {
      setLastCoordinates({
        x: e.clientX,
        y: e.clientY,
      });
      const dx = e.clientX - lastCoordinates.x;
      const dy = e.clientY - lastCoordinates.y;
      onMove(dx, dy);
    }
  }

  function handlePointerUp(e) {
    setLastCoordinates(null);
  }

  return (
    <div
      onPointerDown={handlePointerDown}
      onPointerMove={handlePointerMove}
      onPointerUp={handlePointerUp}
      style={{
        width: 100,
        height: 100,
        cursor: 'grab',
        backgroundColor: color,
        position: 'absolute',
        border: '1px solid black',
        display: 'flex',
        justifyContent: 'center',
        alignItems: 'center',
        transform: `translate(
          ${position.x}px,
          ${position.y}px
        )`,
      }}
    >{children}</div>
  );
}
```

```js src/Background.js
export default function Background({
  position
}) {
  return (
    <div style={{
      position: 'absolute',
      transform: `translate(
        ${position.x}px,
        ${position.y}px
      )`,
      width: 250,
      height: 250,
      backgroundColor: 'rgba(200, 200, 0, 0.2)',
    }} />
  );
};
```

```css
body { height: 280px; }
select { margin-bottom: 10px; }
```

```json package.json
{
  "dependencies": {
    "immer": "1.7.3",
    "react": "latest",
    "react-dom": "latest",
    "react-scripts": "latest",
    "use-immer": "0.5.1"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test --env=jsdom",
    "eject": "react-scripts eject"
  }
}
```

</Sandpack>

</Solution>

</Challenges>
