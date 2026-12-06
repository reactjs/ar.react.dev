---
title: مشاركة الحالة بين المكونات
---

<Intro>

أحيانًا، تريد أن تتغير حالة مكوّنين دائمًا معًا. لتحقيق ذلك، أزِل الحالة من كليهما، وانقلها إلى أقرب مكوّن أب مشترك لهما، ثم مرّرها إليهما عبر الخصائص (props). يُعرف هذا بـ *رفع الحالة لمستوى أعلى (lifting state up)*، وهو من أكثر الأمور شيوعًا التي ستفعلها عند كتابة كود React.

</Intro>

<YouWillLearn>

- كيفية مشاركة الحالة بين المكونات عن طريق رفعها لأعلى
- ما المقصود بالمكوّنات المُتحكَّم فيها (controlled) وغير المُتحكَّم فيها (uncontrolled)

</YouWillLearn>

## رفع الحالة لمستوى أعلى: مثال {/*lifting-state-up-by-example*/}

في هذا المثال، يعرض المكوّن الأب `Accordion` لوحتين منفصلتين `Panel`:

* `Accordion`
  - `Panel`
  - `Panel`

لكل مكوّن `Panel` حالة منطقية `isActive` تحدد ما إذا كان محتواه ظاهرًا.

اضغط على زر "إظهار" في اللوحتين:

<Sandpack>

```js
import { useState } from 'react';

function Panel({ title, children }) {
  const [isActive, setIsActive] = useState(false);
  return (
    <section className="panel">
      <h3>{title}</h3>
      {isActive ? (
        <p>{children}</p>
      ) : (
        <button onClick={() => setIsActive(true)}>
          إظهار
        </button>
      )}
    </section>
  );
}

export default function Accordion() {
  return (
    <>
      <h2>ألماتي، كازاخستان</h2>
      <Panel title="نبذة">
        يبلغ عدد سكانها نحو 2 مليون نسمة، وهي أكبر مدن كازاخستان. وكانت عاصمة البلاد من عام 1929 حتى عام 1997.
      </Panel>
      <Panel title="أصل الكلمة">
        الاسم مأخوذ من <span lang="kk-KZ">алма</span>، وهي كلمة كازاخية تعني "تفاحة"، وكثيرًا ما تُترجم بمعنى "مليئة بالتفاح". والمنطقة المحيطة بألماتي يُعتقد أنها الموطن الأصلي للتفاح، ويُعدّ النوع البري <i lang="la">Malus sieversii</i> من أرجح أسلاف التفاح المنزلي الحديث.
      </Panel>
    </>
  );
}
```

```css
body { direction: rtl; }
h3, p { margin: 5px 0px; }
.panel {
  padding: 10px;
  border: 1px solid #aaa;
}
```

</Sandpack>

لاحظ أن الضغط على زر لوحة لا يؤثر على اللوحة الأخرى، فهما مستقلتان.

<DiagramGroup>

<Diagram name="sharing_state_child" height={367} width={477} alt="مخطط يوضح شجرة من ثلاثة مكونات: مكوّن أب بعنوان Accordion ومكوّنان ابنان بعنوان Panel. يحتوي كلا المكوّنين Panel على isActive بقيمة false.">

في البداية، حالة `isActive` لكل `Panel` تساوي `false`، لذا تظهر كلتاهما مطوية

</Diagram>

<Diagram name="sharing_state_child_clicked" height={367} width={480} alt="نفس المخطط السابق، مع تمييز isActive للمكوّن Panel الأول بعد النقر عليه، وأصبحت قيمته true. ما زالت قيمة isActive للمكوّن Panel الثاني false." >

النقر على زر أي `Panel` يحدّث حالة `isActive` الخاصة به فقط

</Diagram>

</DiagramGroup>

**لكن لنفترض الآن أنك تريد تغيير السلوك بحيث تكون لوحة واحدة فقط مفتوحة في أي وقت.** مع هذا التصميم، فتح اللوحة الثانية يجب أن يطوي الأولى. كيف يمكنك فعل ذلك؟

لتنسيق عمل هاتين اللوحتين، تحتاج إلى "رفع حالتهما لمستوى أعلى" إلى مكوّن أب في ثلاث خطوات:

1. **أزِل** الحالة من المكوّنات الابنة.
2. **مرّر** بيانات ثابتة من المكوّن الأب المشترك.
3. **أضِف** الحالة إلى المكوّن الأب المشترك، ومرّرها لأسفل مع معالجات الأحداث.

هذا سيمكّن المكوّن `Accordion` من تنسيق عمل اللوحتين، وتوسيع لوحة واحدة فقط في كل مرة.

### الخطوة 1: إزالة الحالة من المكوّنات الابنة {/*step-1-remove-state-from-the-child-components*/}

ستمنح التحكم في `isActive` الخاص بـ `Panel` إلى مكوّنه الأب. وهذا يعني أن المكوّن الأب سيمرر `isActive` إلى `Panel` كخاصية بدلًا من ذلك. ابدأ بـ **حذف هذا السطر** من المكوّن `Panel`:

```js
const [isActive, setIsActive] = useState(false);
```

وبدلًا من ذلك، أضِف `isActive` إلى قائمة الخصائص الخاصة بـ `Panel`:

```js
function Panel({ title, children, isActive }) {
```

الآن يمكن للمكوّن الأب أن *يتحكم* في `isActive` عن طريق [تمريره كخاصية.](/learn/passing-props-to-a-component) في المقابل، لم يعد للمكوّن `Panel` *أي تحكم* في قيمة `isActive`، فالأمر أصبح بيد المكوّن الأب!

### الخطوة 2: تمرير بيانات ثابتة من المكوّن الأب المشترك {/*step-2-pass-hardcoded-data-from-the-common-parent*/}

لرفع الحالة لمستوى أعلى، يجب أن تحدد أقرب مكوّن أب مشترك لـ *كلا* المكوّنين الابنين اللذين تريد تنسيق عملهما:

* `Accordion` *(أقرب مكوّن أب مشترك)*
  - `Panel`
  - `Panel`

في هذا المثال، هذا المكوّن هو `Accordion`. بما أنه أعلى من اللوحتين ويستطيع التحكم في خصائصهما، فسيصبح "مصدر الحقيقة" لتحديد اللوحة النشطة حاليًا. اجعل المكوّن `Accordion` يمرر قيمة ثابتة لـ `isActive` (مثلًا `true`) إلى اللوحتين:

<Sandpack>

```js
import { useState } from 'react';

export default function Accordion() {
  return (
    <>
      <h2>ألماتي، كازاخستان</h2>
      <Panel title="نبذة" isActive={true}>
        يبلغ عدد سكانها نحو 2 مليون نسمة، وهي أكبر مدن كازاخستان. وكانت عاصمة البلاد من عام 1929 حتى عام 1997.
      </Panel>
      <Panel title="أصل الكلمة" isActive={true}>
        الاسم مأخوذ من <span lang="kk-KZ">алма</span>، وهي كلمة كازاخية تعني "تفاحة"، وكثيرًا ما تُترجم بمعنى "مليئة بالتفاح". والمنطقة المحيطة بألماتي يُعتقد أنها الموطن الأصلي للتفاح، ويُعدّ النوع البري <i lang="la">Malus sieversii</i> من أرجح أسلاف التفاح المنزلي الحديث.
      </Panel>
    </>
  );
}

function Panel({ title, children, isActive }) {
  return (
    <section className="panel">
      <h3>{title}</h3>
      {isActive ? (
        <p>{children}</p>
      ) : (
        <button onClick={() => setIsActive(true)}>
          إظهار
        </button>
      )}
    </section>
  );
}
```

```css
body { direction: rtl; }
h3, p { margin: 5px 0px; }
.panel {
  padding: 10px;
  border: 1px solid #aaa;
}
```

</Sandpack>

جرّب تعديل القيم الثابتة لـ `isActive` في المكوّن `Accordion`، ولاحظ النتيجة على الشاشة.

### الخطوة 3: إضافة الحالة إلى المكوّن الأب المشترك {/*step-3-add-state-to-the-common-parent*/}

غالبًا ما يغيّر رفع الحالة لمستوى أعلى طبيعة ما تخزنه كحالة.

في هذه الحالة، ينبغي أن تكون لوحة واحدة فقط نشطة في كل مرة. وهذا يعني أن المكوّن الأب المشترك `Accordion` يحتاج إلى تتبّع *أي* لوحة هي النشطة. وبدلًا من قيمة منطقية (`boolean`)، يمكنه استخدام رقم كفهرس (index) للوحة النشطة في متغير الحالة:

```js
const [activeIndex, setActiveIndex] = useState(0);
```

عندما تكون `activeIndex` تساوي `0`، تكون اللوحة الأولى نشطة، وعندما تساوي `1`، تكون اللوحة الثانية نشطة.

النقر على زر "إظهار" في أي من مكوّنات `Panel` يجب أن يغيّر الفهرس النشط في `Accordion`. لا يستطيع `Panel` تعيين `activeIndex` مباشرة لأنها معرّفة داخل `Accordion`. لذلك يجب أن يسمح المكوّن `Accordion` *صراحةً* للمكوّن `Panel` بتغيير حالته، وذلك بـ [تمرير معالج حدث كخاصية](/learn/responding-to-events#passing-event-handlers-as-props):

```js
<>
  <Panel
    isActive={activeIndex === 0}
    onShow={() => setActiveIndex(0)}
  >
    ...
  </Panel>
  <Panel
    isActive={activeIndex === 1}
    onShow={() => setActiveIndex(1)}
  >
    ...
  </Panel>
</>
```

سيستخدم الزر `<button>` داخل `Panel` الآن الخاصية `onShow` كمعالج لحدث النقر:

<Sandpack>

```js
import { useState } from 'react';

export default function Accordion() {
  const [activeIndex, setActiveIndex] = useState(0);
  return (
    <>
      <h2>ألماتي، كازاخستان</h2>
      <Panel
        title="نبذة"
        isActive={activeIndex === 0}
        onShow={() => setActiveIndex(0)}
      >
        يبلغ عدد سكانها نحو 2 مليون نسمة، وهي أكبر مدن كازاخستان. وكانت عاصمة البلاد من عام 1929 حتى عام 1997.
      </Panel>
      <Panel
        title="أصل الكلمة"
        isActive={activeIndex === 1}
        onShow={() => setActiveIndex(1)}
      >
        الاسم مأخوذ من <span lang="kk-KZ">алма</span>، وهي كلمة كازاخية تعني "تفاحة"، وكثيرًا ما تُترجم بمعنى "مليئة بالتفاح". والمنطقة المحيطة بألماتي يُعتقد أنها الموطن الأصلي للتفاح، ويُعدّ النوع البري <i lang="la">Malus sieversii</i> من أرجح أسلاف التفاح المنزلي الحديث.
      </Panel>
    </>
  );
}

function Panel({
  title,
  children,
  isActive,
  onShow
}) {
  return (
    <section className="panel">
      <h3>{title}</h3>
      {isActive ? (
        <p>{children}</p>
      ) : (
        <button onClick={onShow}>
          إظهار
        </button>
      )}
    </section>
  );
}
```

```css
body { direction: rtl; }
h3, p { margin: 5px 0px; }
.panel {
  padding: 10px;
  border: 1px solid #aaa;
}
```

</Sandpack>

بهذا تكتمل عملية رفع الحالة لمستوى أعلى! نقل الحالة إلى المكوّن الأب المشترك مكّننا من تنسيق عمل اللوحتين. واستخدام الفهرس النشط بدلًا من علامتين منفصلتين "معروضة" ضمن أن تكون لوحة واحدة فقط نشطة في أي وقت. وتمرير معالج الحدث إلى المكوّن الابن أتاح له تغيير حالة المكوّن الأب.

<DiagramGroup>

<Diagram name="sharing_state_parent" height={385} width={487} alt="مخطط يوضح شجرة من ثلاثة مكونات: مكوّن أب بعنوان Accordion ومكوّنان ابنان بعنوان Panel. يحتوي Accordion على قيمة activeIndex تساوي صفرًا، تتحول إلى قيمة isActive تساوي true تُمرَّر إلى المكوّن Panel الأول، وقيمة isActive تساوي false تُمرَّر إلى المكوّن Panel الثاني." >

في البداية، قيمة `activeIndex` في `Accordion` هي `0`، لذا يستقبل المكوّن `Panel` الأول القيمة `isActive = true`

</Diagram>

<Diagram name="sharing_state_parent_clicked" height={385} width={521} alt="نفس المخطط السابق، مع تمييز activeIndex في المكوّن الأب Accordion بعد النقر، وتغيّرت قيمته إلى واحد. مسار التدفق إلى المكوّنين الابنين Panel مميّز أيضًا، وتغيّرت قيمة isActive المُمرَّرة إلى كل منهما إلى عكسها: false للمكوّن Panel الأول، وtrue للمكوّن الثاني." >

عندما تتغير حالة `activeIndex` في `Accordion` إلى `1`، يستقبل المكوّن `Panel` الثاني القيمة `isActive = true` بدلًا من ذلك

</Diagram>

</DiagramGroup>

<DeepDive>

#### المكوّنات المُتحكَّم فيها وغير المُتحكَّم فيها {/*controlled-and-uncontrolled-components*/}

من الشائع أن نصف مكوّنًا يملك بعض الحالة المحلية بأنه "غير مُتحكَّم فيه" (uncontrolled). فعلى سبيل المثال، المكوّن `Panel` الأصلي الذي يملك متغير الحالة `isActive` غير مُتحكَّم فيه، لأن مكوّنه الأب لا يستطيع التأثير في ما إذا كانت اللوحة نشطة أم لا.

في المقابل، يمكن أن نقول إن المكوّن "مُتحكَّم فيه" عندما تكون المعلومات المهمة فيه مدفوعة بالخصائص (props) وليس بحالته المحلية. وهذا يتيح للمكوّن الأب تحديد سلوكه بالكامل. فالمكوّن `Panel` النهائي الذي يملك الخاصية `isActive` مُتحكَّم فيه من قِبل المكوّن `Accordion`.

المكوّنات غير المُتحكَّم فيها أسهل في الاستخدام داخل مكوّناتها الأب لأنها تحتاج إلى إعداد أقل، لكنها أقل مرونة عندما تريد تنسيق عملها معًا. أما المكوّنات المُتحكَّم فيها فهي الأكثر مرونة، لكنها تتطلب من المكوّنات الأب ضبطها بالكامل عبر الخصائص.

في الممارسة العملية، "مُتحكَّم فيه" و"غير مُتحكَّم فيه" ليسا مصطلحين تقنيين صارمين، فكل مكوّن يحمل عادةً مزيجًا من الحالة المحلية والخصائص. لكنها طريقة مفيدة للحديث عن تصميم المكوّنات والإمكانات التي تقدمها.

عند كتابة مكوّن، فكّر في المعلومات التي ينبغي أن تكون مُتحكَّمًا فيها (عبر الخصائص)، والمعلومات التي ينبغي أن تكون غير مُتحكَّم فيها (عبر الحالة). ويمكنك دائمًا أن تغيّر رأيك وتعيد الهيكلة لاحقًا.

</DeepDive>

## مصدر حقيقة واحد لكل حالة {/*a-single-source-of-truth-for-each-state*/}

في تطبيق React، سيكون لكثير من المكوّنات حالتها الخاصة. قد تعيش بعض الحالة قريبةً من المكوّنات الورقية (المكوّنات الموجودة في أسفل الشجرة) مثل حقول الإدخال. بينما قد تعيش حالات أخرى أقرب إلى أعلى التطبيق. فعلى سبيل المثال، تُنفَّذ مكتبات التوجيه (routing) من جهة العميل عادةً عن طريق تخزين المسار الحالي في حالة React، ثم تمريره عبر الخصائص!

**لكل قطعة من الحالة، ستختار المكوّن الذي "يملكها".** يُعرف هذا المبدأ أيضًا باسم [«مصدر الحقيقة الوحيد» (single source of truth).](https://en.wikipedia.org/wiki/Single_source_of_truth) وهذا لا يعني أن كل الحالة يجب أن تعيش في مكان واحد، بل أن لكل قطعة من الحالة مكوّنًا *محددًا* يحمل تلك المعلومة. فبدلًا من تكرار الحالة المشتركة بين المكوّنات، *ارفعها لأعلى* إلى أقرب مكوّن أب مشترك، و*مرّرها لأسفل* إلى المكوّنات الابنة التي تحتاجها.

سيتغير تطبيقك أثناء العمل عليه. ومن الشائع أن تنقل الحالة لأسفل أو لأعلى مرة أخرى أثناء محاولتك معرفة المكان الذي "تعيش" فيه كل قطعة من الحالة. وكل هذا جزء من العملية!

لترى كيف يبدو ذلك عمليًا مع عدد أكبر من المكوّنات، اقرأ [التفكير في React.](/learn/thinking-in-react)

<Recap>

* عندما تريد تنسيق عمل مكوّنين، انقل حالتهما إلى أقرب مكوّن أب مشترك لهما.
* ثم مرّر المعلومات لأسفل عبر الخصائص من المكوّن الأب المشترك.
* أخيرًا، مرّر معالجات الأحداث لأسفل حتى تتمكن المكوّنات الابنة من تغيير حالة المكوّن الأب.
* من المفيد اعتبار المكوّنات "مُتحكَّمًا فيها" (مدفوعة بالخصائص) أو "غير مُتحكَّم فيها" (مدفوعة بالحالة).

</Recap>

<Challenges>

#### مدخلات متزامنة {/*synced-inputs*/}

هذان الحقلان مستقلان. اجعلهما متزامنين: تعديل أحدهما يجب أن يحدّث الآخر بالنص نفسه، والعكس بالعكس.

<Hint>

ستحتاج إلى رفع حالتهما لمستوى أعلى إلى المكوّن الأب.

</Hint>

<Sandpack>

```js
import { useState } from 'react';

export default function SyncedInputs() {
  return (
    <>
      <Input label="الإدخال الأول" />
      <Input label="الإدخال الثاني" />
    </>
  );
}

function Input({ label }) {
  const [text, setText] = useState('');

  function handleChange(e) {
    setText(e.target.value);
  }

  return (
    <label>
      {label}
      {' '}
      <input
        value={text}
        onChange={handleChange}
      />
    </label>
  );
}
```

```css
body { direction: rtl; }
input { margin: 5px; }
label { display: block; }
```

</Sandpack>

<Solution>

انقل متغير الحالة `text` مع المعالج `handleChange` إلى المكوّن الأب، ثم مرّرهما كخصائص إلى كلا المكوّنين `Input`. بهذا سيبقى الحقلان متزامنين.

<Sandpack>

```js
import { useState } from 'react';

export default function SyncedInputs() {
  const [text, setText] = useState('');

  function handleChange(e) {
    setText(e.target.value);
  }

  return (
    <>
      <Input
        label="الإدخال الأول"
        value={text}
        onChange={handleChange}
      />
      <Input
        label="الإدخال الثاني"
        value={text}
        onChange={handleChange}
      />
    </>
  );
}

function Input({ label, value, onChange }) {
  return (
    <label>
      {label}
      {' '}
      <input
        value={value}
        onChange={onChange}
      />
    </label>
  );
}
```

```css
body { direction: rtl; }
input { margin: 5px; }
label { display: block; }
```

</Sandpack>

</Solution>

#### تصفية قائمة {/*filtering-a-list*/}

في هذا المثال، يملك المكوّن `SearchBar` حالته الخاصة `query` التي تتحكم في حقل النص. أما مكوّنه الأب `FilterableList` فيعرض مكوّن `List` من العناصر، لكنه لا يأخذ استعلام البحث في الاعتبار.

استخدم الدالة `filterItems(foods, query)` لتصفية القائمة حسب استعلام البحث. وللتحقق من تغييراتك، تأكد من أن كتابة الحرف "s" في الحقل تُصفّي القائمة إلى "Sushi" و"Shish kebab" و"Dim sum".

لاحظ أن `filterItems` منفّذة ومستوردة مسبقًا، لذا لا تحتاج إلى كتابتها بنفسك!

<Hint>

ستحتاج إلى حذف حالة `query` ومعالج `handleChange` من `SearchBar`، ونقلهما إلى `FilterableList`. ثم مرّرهما إلى `SearchBar` كخاصيتين باسم `query` و`onChange`.

</Hint>

<Sandpack>

```js
import { useState } from 'react';
import { foods, filterItems } from './data.js';

export default function FilterableList() {
  return (
    <>
      <SearchBar />
      <hr />
      <List items={foods} />
    </>
  );
}

function SearchBar() {
  const [query, setQuery] = useState('');

  function handleChange(e) {
    setQuery(e.target.value);
  }

  return (
    <label>
      بحث:{' '}
      <input
        value={query}
        onChange={handleChange}
      />
    </label>
  );
}

function List({ items }) {
  return (
    <table>
      <tbody>
        {items.map(food => (
          <tr key={food.id}>
            <td>{food.name}</td>
            <td>{food.description}</td>
          </tr>
        ))}
      </tbody>
    </table>
  );
}
```

```js src/data.js
export function filterItems(items, query) {
  query = query.toLowerCase();
  return items.filter(item =>
    item.name.split(' ').some(word =>
      word.toLowerCase().startsWith(query)
    )
  );
}

export const foods = [{
  id: 0,
  name: 'Sushi',
  description: 'Sushi is a traditional Japanese dish of prepared vinegared rice'
}, {
  id: 1,
  name: 'Dal',
  description: 'The most common way of preparing dal is in the form of a soup to which onions, tomatoes and various spices may be added'
}, {
  id: 2,
  name: 'Pierogi',
  description: 'Pierogi are filled dumplings made by wrapping unleavened dough around a savoury or sweet filling and cooking in boiling water'
}, {
  id: 3,
  name: 'Shish kebab',
  description: 'Shish kebab is a popular meal of skewered and grilled cubes of meat.'
}, {
  id: 4,
  name: 'Dim sum',
  description: 'Dim sum is a large range of small dishes that Cantonese people traditionally enjoy in restaurants for breakfast and lunch'
}];
```

```css
body { direction: rtl; }
```

</Sandpack>

<Solution>

ارفع حالة `query` لمستوى أعلى إلى المكوّن `FilterableList`. استدعِ `filterItems(foods, query)` للحصول على القائمة المصفّاة ومرّرها إلى `List`. الآن يعكس تغيير حقل البحث القائمة مباشرةً:

<Sandpack>

```js
import { useState } from 'react';
import { foods, filterItems } from './data.js';

export default function FilterableList() {
  const [query, setQuery] = useState('');
  const results = filterItems(foods, query);

  function handleChange(e) {
    setQuery(e.target.value);
  }

  return (
    <>
      <SearchBar
        query={query}
        onChange={handleChange}
      />
      <hr />
      <List items={results} />
    </>
  );
}

function SearchBar({ query, onChange }) {
  return (
    <label>
      بحث:{' '}
      <input
        value={query}
        onChange={onChange}
      />
    </label>
  );
}

function List({ items }) {
  return (
    <table>
      <tbody>
        {items.map(food => (
          <tr key={food.id}>
            <td>{food.name}</td>
            <td>{food.description}</td>
          </tr>
        ))}
      </tbody>
    </table>
  );
}
```

```js src/data.js
export function filterItems(items, query) {
  query = query.toLowerCase();
  return items.filter(item =>
    item.name.split(' ').some(word =>
      word.toLowerCase().startsWith(query)
    )
  );
}

export const foods = [{
  id: 0,
  name: 'Sushi',
  description: 'Sushi is a traditional Japanese dish of prepared vinegared rice'
}, {
  id: 1,
  name: 'Dal',
  description: 'The most common way of preparing dal is in the form of a soup to which onions, tomatoes and various spices may be added'
}, {
  id: 2,
  name: 'Pierogi',
  description: 'Pierogi are filled dumplings made by wrapping unleavened dough around a savoury or sweet filling and cooking in boiling water'
}, {
  id: 3,
  name: 'Shish kebab',
  description: 'Shish kebab is a popular meal of skewered and grilled cubes of meat.'
}, {
  id: 4,
  name: 'Dim sum',
  description: 'Dim sum is a large range of small dishes that Cantonese people traditionally enjoy in restaurants for breakfast and lunch'
}];
```

```css
body { direction: rtl; }
```

</Sandpack>

</Solution>

</Challenges>
