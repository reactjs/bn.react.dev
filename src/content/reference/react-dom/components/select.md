---
title: "<select>"
---

<Intro>

[বিল্ট-ইন ব্রাউজার `<select>` কম্পোনেন্ট](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/select) আপনাকে অপশনসহ একটি সিলেক্ট বক্স রেন্ডার করতে দেয়।

```js
<select>
  <option value="someOption">Some option</option>
  <option value="otherOption">Other option</option>
</select>
```

</Intro>

<InlineToc />

---

## রেফারেন্স {/*reference*/}

### `<select>` {/*select*/}

একটি সিলেক্ট বক্স দেখাতে [বিল্ট-ইন ব্রাউজার `<select>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/select) কম্পোনেন্ট রেন্ডার করুন।

```js
<select>
  <option value="someOption">Some option</option>
  <option value="otherOption">Other option</option>
</select>
```

[নিচে আরও উদাহরণ দেখুন।](#usage)

#### প্রপস {/*props*/}

`<select>` সকল [সাধারণ এলিমেন্ট প্রপ](/reference/react-dom/components/common#common-props) সাপোর্ট করে।

একটি `value` প্রপ পাস করে আপনি [সিলেক্ট বক্সকে নিয়ন্ত্রিত (controlled) করতে পারেন](#controlling-a-select-box-with-a-state-variable):

* `value`: একটি স্ট্রিং (অথবা [`multiple={true}`](#enabling-multiple-selection)-এর জন্য স্ট্রিংয়ের অ্যারে)। কোন অপশনটি নির্বাচিত আছে তা নিয়ন্ত্রণ করে। প্রতিটি ভ্যালু স্ট্রিং `<select>`-এর ভেতরে নেস্ট করা কোনো `<option>`-এর `value`-এর সাথে মিলতে হবে।

`value` পাস করলে আপনাকে অবশ্যই একটি `onChange` হ্যান্ডলারও দিতে হবে, যা ওই ভ্যালুটি আপডেট করবে।

আপনার `<select>` যদি অনিয়ন্ত্রিত (uncontrolled) হয়, তবে এর বদলে `defaultValue` প্রপ পাস করতে পারেন:

* `defaultValue`: একটি স্ট্রিং (অথবা [`multiple={true}`](#enabling-multiple-selection)-এর জন্য স্ট্রিংয়ের অ্যারে)। [প্রাথমিকভাবে নির্বাচিত অপশনটি](#providing-an-initially-selected-option) নির্ধারণ করে।

`<select>`-এর এই প্রপগুলো অনিয়ন্ত্রিত ও নিয়ন্ত্রিত উভয় ধরনের সিলেক্ট বক্সের জন্যই প্রযোজ্য:

* [`autoComplete`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/select#autocomplete): একটি স্ট্রিং। সম্ভাব্য [অটোকমপ্লিট আচরণগুলোর](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/autocomplete#values) একটি নির্ধারণ করে।
* [`autoFocus`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/select#autofocus): একটি বুলিয়ান। `true` হলে মাউন্ট হওয়ার সময় React এলিমেন্টটিতে ফোকাস করবে।
* `children`: `<select>` চিলড্রেন হিসেবে [`<option>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/option), [`<optgroup>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/optgroup), এবং [`<datalist>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/datalist) কম্পোনেন্ট গ্রহণ করে। আপনি নিজের তৈরি কম্পোনেন্টও পাস করতে পারেন, যদি সেগুলো শেষ পর্যন্ত অনুমোদিত কম্পোনেন্টগুলোর কোনো একটি রেন্ডার করে। আপনি যদি এমন নিজস্ব কম্পোনেন্ট পাস করেন যা শেষ পর্যন্ত `<option>` ট্যাগ রেন্ডার করে, তবে রেন্ডার করা প্রতিটি `<option>`-এ অবশ্যই একটি `value` থাকতে হবে।
* [`disabled`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/select#disabled): একটি বুলিয়ান। `true` হলে সিলেক্ট বক্সটি ইন্টারঅ্যাক্টিভ থাকবে না এবং অনুজ্জ্বল দেখাবে।
* [`form`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/select#form): একটি স্ট্রিং। এই সিলেক্ট বক্সটি যে `<form>`-এর অংশ, তার `id` নির্ধারণ করে। উল্লেখ না থাকলে এটি নিকটতম প্যারেন্ট ফর্মকে নির্দেশ করে।
* [`multiple`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/select#multiple): একটি বুলিয়ান। `true` হলে ব্রাউজার [একাধিক অপশন নির্বাচনের](#enabling-multiple-selection) অনুমতি দেয়।
* [`name`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/select#name): একটি স্ট্রিং। এই সিলেক্ট বক্সের নাম নির্ধারণ করে যা [ফর্মের সাথে সাবমিট হয়।](#reading-the-select-box-value-when-submitting-a-form)
* `onChange`: একটি [`Event` হ্যান্ডলার](/reference/react-dom/components/common#event-handler) ফাংশন। [নিয়ন্ত্রিত সিলেক্ট বক্সের](#controlling-a-select-box-with-a-state-variable) জন্য বাধ্যতামূলক। ব্যবহারকারী ভিন্ন কোনো অপশন বেছে নিলেই সাথে সাথে ফায়ার হয়। এটি ব্রাউজারের [`input` ইভেন্টের](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/input_event) মতো আচরণ করে।
* `onChangeCapture`: `onChange`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onInput`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/input_event): একটি [`Event` হ্যান্ডলার](/reference/react-dom/components/common#event-handler) ফাংশন। ব্যবহারকারী ভ্যালু পরিবর্তন করলেই সাথে সাথে ফায়ার হয়। ঐতিহাসিক কারণে React-এ এর বদলে `onChange` ব্যবহার করাই প্রচলিত, যা একইভাবে কাজ করে।
* `onInputCapture`: `onInput`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onInvalid`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement/invalid_event): একটি [`Event` হ্যান্ডলার](/reference/react-dom/components/common#event-handler) ফাংশন। ফর্ম সাবমিটের সময় ইনপুট ভ্যালিডেশনে ব্যর্থ হলে ফায়ার হয়। বিল্ট-ইন `invalid` ইভেন্টের মতো নয়, React-এর `onInvalid` ইভেন্ট বাবল করে।
* `onInvalidCapture`: `onInvalid`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`required`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/select#required): একটি বুলিয়ান। `true` হলে ফর্ম সাবমিট করার জন্য অবশ্যই একটি ভ্যালু দিতে হবে।
* [`size`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/select#size): একটি সংখ্যা। `multiple={true}` সিলেক্টের ক্ষেত্রে প্রাথমিকভাবে কতটি আইটেম দৃশ্যমান রাখা পছন্দনীয় তা নির্ধারণ করে।

#### সতর্কতা {/*caveats*/}

- HTML-এর মতো নয়, React `<option>`-এ `selected` অ্যাট্রিবিউট পাস করা সাপোর্ট করে না। এর বদলে অনিয়ন্ত্রিত সিলেক্ট বক্সের জন্য [`<select defaultValue>`](#providing-an-initially-selected-option) এবং নিয়ন্ত্রিত সিলেক্ট বক্সের জন্য [`<select value>`](#controlling-a-select-box-with-a-state-variable) ব্যবহার করুন।
- কোনো সিলেক্ট বক্সে `value` প্রপ পাস করা হলে সেটিকে [নিয়ন্ত্রিত হিসেবে গণ্য করা হবে।](#controlling-a-select-box-with-a-state-variable)
- একটি সিলেক্ট বক্স একই সাথে নিয়ন্ত্রিত ও অনিয়ন্ত্রিত হতে পারে না।
- একটি সিলেক্ট বক্স তার জীবদ্দশায় নিয়ন্ত্রিত থেকে অনিয়ন্ত্রিত বা অনিয়ন্ত্রিত থেকে নিয়ন্ত্রিত অবস্থায় বদলাতে পারে না।
- প্রতিটি নিয়ন্ত্রিত সিলেক্ট বক্সের জন্য একটি `onChange` ইভেন্ট হ্যান্ডলার প্রয়োজন, যা সিঙ্ক্রোনাসভাবে এর মূল ভ্যালুটি আপডেট করে।

---

## ব্যবহার {/*usage*/}

### অপশনসহ একটি সিলেক্ট বক্স দেখানো {/*displaying-a-select-box-with-options*/}

একটি সিলেক্ট বক্স দেখাতে ভেতরে `<option>` কম্পোনেন্টের তালিকা দিয়ে `<select>` রেন্ডার করুন। ফর্মের সাথে সাবমিট হওয়া ডেটা নির্দেশ করতে প্রতিটি `<option>`-এ একটি `value` দিন।

<Sandpack>

```js
export default function FruitPicker() {
  return (
    <label>
      Pick a fruit:
      <select name="selectedFruit">
        <option value="apple">Apple</option>
        <option value="banana">Banana</option>
        <option value="orange">Orange</option>
      </select>
    </label>
  );
}
```

```css
select { margin: 5px; }
```

</Sandpack>

---

### সিলেক্ট বক্সের জন্য লেবেল দেওয়া {/*providing-a-label-for-a-select-box*/}

সাধারণত আপনি প্রতিটি `<select>`-কে একটি [`<label>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/label) ট্যাগের ভেতরে রাখবেন। এতে ব্রাউজার বুঝতে পারে যে এই লেবেলটি ওই সিলেক্ট বক্সের সাথে যুক্ত। ব্যবহারকারী লেবেলে ক্লিক করলে ব্রাউজার স্বয়ংক্রিয়ভাবে সিলেক্ট বক্সটিতে ফোকাস করবে। অ্যাক্সেসিবিলিটির জন্যও এটি জরুরি: ব্যবহারকারী সিলেক্ট বক্সে ফোকাস করলে স্ক্রিন রিডার লেবেলের লেখাটি পড়ে শোনাবে।

আপনি যদি `<select>`-কে `<label>`-এর ভেতরে নেস্ট করতে না পারেন, তবে `<select id>` এবং [`<label htmlFor>`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLLabelElement/htmlFor)-এ একই ID পাস করে সেগুলোকে যুক্ত করুন। একটি কম্পোনেন্টের একাধিক ইনস্ট্যান্সের মধ্যে সংঘাত এড়াতে [`useId`](/reference/react/useId) দিয়ে এমন ID তৈরি করুন।

<Sandpack>

```js
import { useId } from 'react';

export default function Form() {
  const vegetableSelectId = useId();
  return (
    <>
      <label>
        Pick a fruit:
        <select name="selectedFruit">
          <option value="apple">Apple</option>
          <option value="banana">Banana</option>
          <option value="orange">Orange</option>
        </select>
      </label>
      <hr />
      <label htmlFor={vegetableSelectId}>
        Pick a vegetable:
      </label>
      <select id={vegetableSelectId} name="selectedVegetable">
        <option value="cucumber">Cucumber</option>
        <option value="corn">Corn</option>
        <option value="tomato">Tomato</option>
      </select>
    </>
  );
}
```

```css
select { margin: 5px; }
```

</Sandpack>


---

### প্রাথমিকভাবে নির্বাচিত অপশন নির্ধারণ করা {/*providing-an-initially-selected-option*/}

ডিফল্টভাবে ব্রাউজার তালিকার প্রথম `<option>`-টি নির্বাচন করে। ডিফল্টভাবে ভিন্ন কোনো অপশন নির্বাচন করতে চাইলে সেই `<option>`-এর `value` `<select>` এলিমেন্টে `defaultValue` হিসেবে পাস করুন।

<Sandpack>

```js
export default function FruitPicker() {
  return (
    <label>
      Pick a fruit:
      <select name="selectedFruit" defaultValue="orange">
        <option value="apple">Apple</option>
        <option value="banana">Banana</option>
        <option value="orange">Orange</option>
      </select>
    </label>
  );
}
```

```css
select { margin: 5px; }
```

</Sandpack>

<Pitfall>

HTML-এর মতো নয়, React আলাদা কোনো `<option>`-এ `selected` অ্যাট্রিবিউট পাস করা সাপোর্ট করে না।

</Pitfall>

---

### একাধিক অপশন নির্বাচন চালু করা {/*enabling-multiple-selection*/}

ব্যবহারকারীকে একাধিক অপশন নির্বাচনের সুযোগ দিতে `<select>`-এ `multiple={true}` পাস করুন। সেক্ষেত্রে প্রাথমিকভাবে নির্বাচিত অপশনগুলো ঠিক করতে আপনি যদি `defaultValue` উল্লেখ করেন, তবে সেটি অবশ্যই একটি অ্যারে হতে হবে।

<Sandpack>

```js
export default function FruitPicker() {
  return (
    <label>
      Pick some fruits:
      <select
        name="selectedFruit"
        defaultValue={['orange', 'banana']}
        multiple={true}
      >
        <option value="apple">Apple</option>
        <option value="banana">Banana</option>
        <option value="orange">Orange</option>
      </select>
    </label>
  );
}
```

```css
select { display: block; margin-top: 10px; width: 200px; }
```

</Sandpack>

---

### ফর্ম সাবমিটের সময় সিলেক্ট বক্সের ভ্যালু পড়া {/*reading-the-select-box-value-when-submitting-a-form*/}

আপনার সিলেক্ট বক্সের চারপাশে একটি [`<form>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form) যোগ করুন এবং এর ভেতরে একটি [`<button type="submit">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/button) রাখুন। এটি আপনার `<form onSubmit>` ইভেন্ট হ্যান্ডলার কল করবে। ডিফল্টভাবে ব্রাউজার ফর্মের ডেটা বর্তমান URL-এ পাঠিয়ে পেইজটি রিফ্রেশ করে। আপনি `e.preventDefault()` কল করে সেই আচরণ বদলাতে পারেন। [`new FormData(e.target)`](https://developer.mozilla.org/en-US/docs/Web/API/FormData) দিয়ে ফর্মের ডেটা পড়ুন।
<Sandpack>

```js
export default function EditPost() {
  function handleSubmit(e) {
    // Prevent the browser from reloading the page
    e.preventDefault();
    // Read the form data
    const form = e.target;
    const formData = new FormData(form);
    // You can pass formData as a fetch body directly:
    fetch('/some-api', { method: form.method, body: formData });
    // You can generate a URL out of it, as the browser does by default:
    console.log(new URLSearchParams(formData).toString());
    // You can work with it as a plain object.
    const formJson = Object.fromEntries(formData.entries());
    console.log(formJson); // (!) This doesn't include multiple select values
    // Or you can get an array of name-value pairs.
    console.log([...formData.entries()]);
  }

  return (
    <form method="post" onSubmit={handleSubmit}>
      <label>
        Pick your favorite fruit:
        <select name="selectedFruit" defaultValue="orange">
          <option value="apple">Apple</option>
          <option value="banana">Banana</option>
          <option value="orange">Orange</option>
        </select>
      </label>
      <label>
        Pick all your favorite vegetables:
        <select
          name="selectedVegetables"
          multiple={true}
          defaultValue={['corn', 'tomato']}
        >
          <option value="cucumber">Cucumber</option>
          <option value="corn">Corn</option>
          <option value="tomato">Tomato</option>
        </select>
      </label>
      <hr />
      <button type="reset">Reset</button>
      <button type="submit">Submit</button>
    </form>
  );
}
```

```css
label, select { display: block; }
label { margin-bottom: 20px; }
```

</Sandpack>

<Note>

আপনার `<select>`-এ একটি `name` দিন, যেমন `<select name="selectedFruit" />`। আপনার দেওয়া `name`-টি ফর্ম ডেটায় কী (key) হিসেবে ব্যবহৃত হবে, উদাহরণস্বরূপ `{ selectedFruit: "orange" }`।

আপনি `<select multiple={true}>` ব্যবহার করলে ফর্ম থেকে পড়া [`FormData`](https://developer.mozilla.org/en-US/docs/Web/API/FormData)-এ প্রতিটি নির্বাচিত ভ্যালু আলাদা নাম-ভ্যালু (name-value) জোড়া হিসেবে থাকবে। উপরের উদাহরণের কনসোল লগগুলো ভালোভাবে লক্ষ করুন।

</Note>

<Pitfall>

ডিফল্টভাবে একটি `<form>`-এর ভেতরের *যেকোনো* `<button>` ফর্মটি সাবমিট করে দেয়। এটি অপ্রত্যাশিত হতে পারে! আপনার নিজের কাস্টম `Button` React কম্পোনেন্ট থাকলে `<button>`-এর বদলে [`<button type="button">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/button) রিটার্ন করার কথা বিবেচনা করুন। এরপর যে বাটনগুলো আসলেই ফর্ম সাবমিট করার কথা, সেগুলোর জন্য স্পষ্টভাবে `<button type="submit">` ব্যবহার করুন।

</Pitfall>

---

### একটি স্টেট ভ্যারিয়েবল দিয়ে সিলেক্ট বক্স নিয়ন্ত্রণ করা {/*controlling-a-select-box-with-a-state-variable*/}

`<select />`-এর মতো একটি সিলেক্ট বক্স *অনিয়ন্ত্রিত (uncontrolled)*। আপনি `<select defaultValue="orange" />`-এর মতো [প্রাথমিকভাবে নির্বাচিত ভ্যালু পাস করলেও](#providing-an-initially-selected-option), আপনার JSX কেবল শুরুর ভ্যালুটি নির্ধারণ করে, এই মুহূর্তের ভ্যালু নয়।

**একটি _নিয়ন্ত্রিত (controlled)_ সিলেক্ট বক্স রেন্ডার করতে এতে `value` প্রপ পাস করুন।** React সিলেক্ট বক্সটিকে সবসময় আপনার পাস করা `value` ধরে রাখতে বাধ্য করবে। সাধারণত একটি [স্টেট ভ্যারিয়েবল](/reference/react/useState) ডিক্লেয়ার করে আপনি সিলেক্ট বক্স নিয়ন্ত্রণ করবেন:

```js {2,6,7}
function FruitPicker() {
  const [selectedFruit, setSelectedFruit] = useState('orange'); // Declare a state variable...
  // ...
  return (
    <select
      value={selectedFruit} // ...force the select's value to match the state variable...
      onChange={e => setSelectedFruit(e.target.value)} // ... and update the state variable on any change!
    >
      <option value="apple">Apple</option>
      <option value="banana">Banana</option>
      <option value="orange">Orange</option>
    </select>
  );
}
```

প্রতিটি নির্বাচনের প্রতিক্রিয়ায় UI-এর কোনো অংশ রি-রেন্ডার করতে চাইলে এটি কাজে আসে।

<Sandpack>

```js
import { useState } from 'react';

export default function FruitPicker() {
  const [selectedFruit, setSelectedFruit] = useState('orange');
  const [selectedVegs, setSelectedVegs] = useState(['corn', 'tomato']);
  return (
    <>
      <label>
        Pick a fruit:
        <select
          value={selectedFruit}
          onChange={e => setSelectedFruit(e.target.value)}
        >
          <option value="apple">Apple</option>
          <option value="banana">Banana</option>
          <option value="orange">Orange</option>
        </select>
      </label>
      <hr />
      <label>
        Pick all your favorite vegetables:
        <select
          multiple={true}
          value={selectedVegs}
          onChange={e => {
            const options = [...e.target.selectedOptions];
            const values = options.map(option => option.value);
            setSelectedVegs(values);
          }}
        >
          <option value="cucumber">Cucumber</option>
          <option value="corn">Corn</option>
          <option value="tomato">Tomato</option>
        </select>
      </label>
      <hr />
      <p>Your favorite fruit: {selectedFruit}</p>
      <p>Your favorite vegetables: {selectedVegs.join(', ')}</p>
    </>
  );
}
```

```css
select { margin-bottom: 10px; display: block; }
```

</Sandpack>

<Pitfall>

**আপনি যদি `onChange` ছাড়া `value` পাস করেন, তবে কোনো অপশন নির্বাচন করা অসম্ভব হয়ে পড়বে।** কোনো `value` পাস করে যখন আপনি সিলেক্ট বক্স নিয়ন্ত্রণ করেন, তখন আপনি এটিকে সবসময় ওই ভ্যালু ধরে রাখতে *বাধ্য* করেন। তাই আপনি যদি কোনো স্টেট ভ্যারিয়েবলকে `value` হিসেবে পাস করেন কিন্তু `onChange` ইভেন্ট হ্যান্ডলারের ভেতরে সিঙ্ক্রোনাসভাবে সেই স্টেট ভ্যারিয়েবল আপডেট করতে ভুলে যান, তবে প্রতিটি পরিবর্তনের পর React সিলেক্ট বক্সটিকে আপনার নির্ধারিত `value`-এ ফিরিয়ে দেবে।

HTML-এর মতো নয়, React আলাদা কোনো `<option>`-এ `selected` অ্যাট্রিবিউট পাস করা সাপোর্ট করে না।

</Pitfall>
