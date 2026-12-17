---
title: "<input>"
---

<Intro>

[বিল্ট-ইন ব্রাউজার `<input>` কম্পোনেন্ট](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input) আপনাকে বিভিন্ন ধরনের ফর্ম ইনপুট রেন্ডার করতে দেয়।

```js
<input />
```

</Intro>

<InlineToc />

---

## রেফারেন্স {/*reference*/}

### `<input>` {/*input*/}

একটি ইনপুট দেখাতে [বিল্ট-ইন ব্রাউজার `<input>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input) কম্পোনেন্ট রেন্ডার করুন।

```js
<input name="myInput" />
```

[নিচে আরও উদাহরণ দেখুন।](#usage)

#### প্রপস {/*props*/}

`<input>` সকল [সাধারণ এলিমেন্ট প্রপ](/reference/react-dom/components/common#common-props) সাপোর্ট করে।

- [`formAction`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#formaction): একটি স্ট্রিং অথবা ফাংশন। `type="submit"` এবং `type="image"`-এর জন্য প্যারেন্ট `<form action>`-কে ওভাররাইড করে। `action`-এ কোনো URL পাস করলে ফর্মটি স্ট্যান্ডার্ড HTML ফর্মের মতো আচরণ করবে। `formAction`-এ কোনো ফাংশন পাস করলে সেই ফাংশনটি ফর্ম সাবমিশন হ্যান্ডেল করবে। [`<form action>`](/reference/react-dom/components/form#props) দেখুন।

নিচের প্রপগুলোর যেকোনো একটি পাস করে আপনি [একটি ইনপুটকে নিয়ন্ত্রিত (controlled) করতে পারেন](#controlling-an-input-with-a-state-variable):

* [`checked`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement#checked): একটি বুলিয়ান। চেকবক্স ইনপুট বা রেডিও বাটনের জন্য এটি নির্বাচিত কি না তা নিয়ন্ত্রণ করে।
* [`value`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement#value): একটি স্ট্রিং। টেক্সট ইনপুটের জন্য এর টেক্সট নিয়ন্ত্রণ করে। (রেডিও বাটনের ক্ষেত্রে এর ফর্ম ডেটা নির্ধারণ করে।)

এগুলোর যেকোনো একটি পাস করলে আপনাকে অবশ্যই একটি `onChange` হ্যান্ডলারও পাস করতে হবে, যা পাস করা ভ্যালুটি আপডেট করবে।

`<input>`-এর এই প্রপগুলো কেবল অনিয়ন্ত্রিত (uncontrolled) ইনপুটের জন্য প্রযোজ্য:

* [`defaultChecked`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement#defaultChecked): একটি বুলিয়ান। `type="checkbox"` এবং `type="radio"` ইনপুটের জন্য [প্রাথমিক ভ্যালু](#providing-an-initial-value-for-an-input) নির্ধারণ করে।
* [`defaultValue`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement#defaultValue): একটি স্ট্রিং। টেক্সট ইনপুটের জন্য [প্রাথমিক ভ্যালু](#providing-an-initial-value-for-an-input) নির্ধারণ করে।

`<input>`-এর এই প্রপগুলো অনিয়ন্ত্রিত ও নিয়ন্ত্রিত উভয় ধরনের ইনপুটের জন্যই প্রযোজ্য:

* [`accept`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#accept): একটি স্ট্রিং। `type="file"` ইনপুট কোন ধরনের ফাইল গ্রহণ করবে তা নির্ধারণ করে।
* [`alt`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#alt): একটি স্ট্রিং। `type="image"` ইনপুটের জন্য বিকল্প ইমেজ টেক্সট নির্ধারণ করে।
* [`capture`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#capture): একটি স্ট্রিং। `type="file"` ইনপুট কোন মিডিয়া (মাইক্রোফোন, ভিডিও বা ক্যামেরা) ক্যাপচার করবে তা নির্ধারণ করে।
* [`autoComplete`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#autocomplete): একটি স্ট্রিং। সম্ভাব্য [অটোকমপ্লিট আচরণগুলোর](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/autocomplete#values) একটি নির্ধারণ করে।
* [`autoFocus`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#autofocus): একটি বুলিয়ান। `true` হলে মাউন্ট হওয়ার সময় React এলিমেন্টটিতে ফোকাস করবে।
* [`dirname`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#dirname): একটি স্ট্রিং। এলিমেন্টের টেক্সটের দিকনির্দেশনার (directionality) জন্য ফর্ম ফিল্ডের নাম নির্ধারণ করে।
* [`disabled`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#disabled): একটি বুলিয়ান। `true` হলে ইনপুটটি ইন্টারঅ্যাক্টিভ থাকবে না এবং অনুজ্জ্বল দেখাবে।
* `children`: `<input>` চিলড্রেন গ্রহণ করে না।
* [`form`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#form): একটি স্ট্রিং। এই ইনপুটটি যে `<form>`-এর অংশ, তার `id` নির্ধারণ করে। উল্লেখ না থাকলে এটি নিকটতম প্যারেন্ট ফর্মকে নির্দেশ করে।
* [`formAction`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#formaction): একটি স্ট্রিং। `type="submit"` এবং `type="image"`-এর জন্য প্যারেন্ট `<form action>`-কে ওভাররাইড করে।
* [`formEnctype`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#formenctype): একটি স্ট্রিং। `type="submit"` এবং `type="image"`-এর জন্য প্যারেন্ট `<form enctype>`-কে ওভাররাইড করে।
* [`formMethod`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#formmethod): একটি স্ট্রিং। `type="submit"` এবং `type="image"`-এর জন্য প্যারেন্ট `<form method>`-কে ওভাররাইড করে।
* [`formNoValidate`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#formnovalidate): একটি স্ট্রিং। `type="submit"` এবং `type="image"`-এর জন্য প্যারেন্ট `<form noValidate>`-কে ওভাররাইড করে।
* [`formTarget`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#formtarget): একটি স্ট্রিং। `type="submit"` এবং `type="image"`-এর জন্য প্যারেন্ট `<form target>`-কে ওভাররাইড করে।
* [`height`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#height): একটি স্ট্রিং। `type="image"`-এর জন্য ইমেজের উচ্চতা নির্ধারণ করে।
* [`list`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#list): একটি স্ট্রিং। অটোকমপ্লিট অপশনসহ `<datalist>`-এর `id` নির্ধারণ করে।
* [`max`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#max): একটি সংখ্যা। সংখ্যাসূচক ও তারিখ-সময় (datetime) ইনপুটের সর্বোচ্চ ভ্যালু নির্ধারণ করে।
* [`maxLength`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#maxlength): একটি সংখ্যা। টেক্সট ও অন্যান্য ইনপুটের সর্বোচ্চ দৈর্ঘ্য নির্ধারণ করে।
* [`min`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#min): একটি সংখ্যা। সংখ্যাসূচক ও তারিখ-সময় (datetime) ইনপুটের সর্বনিম্ন ভ্যালু নির্ধারণ করে।
* [`minLength`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#minlength): একটি সংখ্যা। টেক্সট ও অন্যান্য ইনপুটের সর্বনিম্ন দৈর্ঘ্য নির্ধারণ করে।
* [`multiple`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#multiple): একটি বুলিয়ান। `<type="file"` এবং `type="email"`-এর জন্য একাধিক ভ্যালু অনুমোদিত কি না তা নির্ধারণ করে।
* [`name`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#name): একটি স্ট্রিং। এই ইনপুটের নাম নির্ধারণ করে যা [ফর্মের সাথে সাবমিট হয়।](#reading-the-input-values-when-submitting-a-form)
* `onChange`: একটি [`Event` হ্যান্ডলার](/reference/react-dom/components/common#event-handler) ফাংশন। [নিয়ন্ত্রিত ইনপুটের](#controlling-an-input-with-a-state-variable) জন্য বাধ্যতামূলক। ব্যবহারকারী ইনপুটের ভ্যালু পরিবর্তন করলেই সাথে সাথে ফায়ার হয় (উদাহরণস্বরূপ, প্রতিটি কী চাপা মাত্রই ফায়ার হয়)। এটি ব্রাউজারের [`input` ইভেন্টের](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/input_event) মতো আচরণ করে।
* `onChangeCapture`: `onChange`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onInput`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/input_event): একটি [`Event` হ্যান্ডলার](/reference/react-dom/components/common#event-handler) ফাংশন। ব্যবহারকারী ভ্যালু পরিবর্তন করলেই সাথে সাথে ফায়ার হয়। ঐতিহাসিক কারণে React-এ এর বদলে `onChange` ব্যবহার করাই প্রচলিত, যা একইভাবে কাজ করে।
* `onInputCapture`: `onInput`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onInvalid`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement/invalid_event): একটি [`Event` হ্যান্ডলার](/reference/react-dom/components/common#event-handler) ফাংশন। ফর্ম সাবমিটের সময় ইনপুট ভ্যালিডেশনে ব্যর্থ হলে ফায়ার হয়। বিল্ট-ইন `invalid` ইভেন্টের মতো নয়, React-এর `onInvalid` ইভেন্ট বাবল করে।
* `onInvalidCapture`: `onInvalid`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onSelect`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement/select_event): একটি [`Event` হ্যান্ডলার](/reference/react-dom/components/common#event-handler) ফাংশন। `<input>`-এর ভেতরে সিলেকশন পরিবর্তন হলে ফায়ার হয়। React `onSelect` ইভেন্টকে বিস্তৃত করেছে যেন ফাঁকা সিলেকশন এবং এডিটের সময়ও (যা সিলেকশনকে প্রভাবিত করতে পারে) এটি ফায়ার হয়।
* `onSelectCapture`: `onSelect`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`pattern`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#pattern): একটি স্ট্রিং। `value`-কে অবশ্যই যে প্যাটার্নের সাথে মিলতে হবে তা নির্ধারণ করে।
* [`placeholder`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#placeholder): একটি স্ট্রিং। ইনপুটের ভ্যালু ফাঁকা থাকলে অনুজ্জ্বল রঙে দেখানো হয়।
* [`readOnly`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#readonly): একটি বুলিয়ান। `true` হলে ব্যবহারকারী ইনপুটটি এডিট করতে পারবেন না।
* [`required`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#required): একটি বুলিয়ান। `true` হলে ফর্ম সাবমিট করার জন্য অবশ্যই একটি ভ্যালু দিতে হবে।
* [`size`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#size): একটি সংখ্যা। প্রস্থ সেট করার মতোই, তবে এককটি কন্ট্রোলের ধরনের ওপর নির্ভর করে।
* [`src`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#src): একটি স্ট্রিং। `type="image"` ইনপুটের জন্য ইমেজের উৎস নির্ধারণ করে।
* [`step`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#step): একটি ধনাত্মক সংখ্যা অথবা `'any'` স্ট্রিং। বৈধ ভ্যালুগুলোর মধ্যবর্তী ব্যবধান নির্ধারণ করে।
* [`type`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#type): একটি স্ট্রিং। [ইনপুট টাইপগুলোর](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#input_types) একটি।
* [`width`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#width): একটি স্ট্রিং। `type="image"` ইনপুটের জন্য ইমেজের প্রস্থ নির্ধারণ করে।

#### সতর্কতা {/*caveats*/}

- চেকবক্সের জন্য `checked` (অথবা `defaultChecked`) প্রয়োজন, `value` (অথবা `defaultValue`) নয়।
- কোনো টেক্সট ইনপুটে স্ট্রিং `value` প্রপ পাস করা হলে সেটিকে [নিয়ন্ত্রিত হিসেবে গণ্য করা হবে।](#controlling-an-input-with-a-state-variable)
- কোনো চেকবক্স বা রেডিও বাটনে বুলিয়ান `checked` প্রপ পাস করা হলে সেটিকে [নিয়ন্ত্রিত হিসেবে গণ্য করা হবে।](#controlling-an-input-with-a-state-variable)
- একটি ইনপুট একই সাথে নিয়ন্ত্রিত ও অনিয়ন্ত্রিত হতে পারে না।
- একটি ইনপুট তার জীবদ্দশায় নিয়ন্ত্রিত থেকে অনিয়ন্ত্রিত বা অনিয়ন্ত্রিত থেকে নিয়ন্ত্রিত অবস্থায় বদলাতে পারে না।
- প্রতিটি নিয়ন্ত্রিত ইনপুটের জন্য একটি `onChange` ইভেন্ট হ্যান্ডলার প্রয়োজন, যা সিঙ্ক্রোনাসভাবে এর মূল ভ্যালুটি আপডেট করে।

---

## ব্যবহার {/*usage*/}

### বিভিন্ন ধরনের ইনপুট দেখানো {/*displaying-inputs-of-different-types*/}

একটি ইনপুট দেখাতে `<input>` কম্পোনেন্ট রেন্ডার করুন। ডিফল্টভাবে এটি একটি টেক্সট ইনপুট হবে। চেকবক্সের জন্য `type="checkbox"`, রেডিও বাটনের জন্য `type="radio"`, [অথবা অন্যান্য ইনপুট টাইপের যেকোনো একটি](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#input_types) পাস করতে পারেন।

<Sandpack>

```js
export default function MyForm() {
  return (
    <>
      <label>
        Text input: <input name="myInput" />
      </label>
      <hr />
      <label>
        Checkbox: <input type="checkbox" name="myCheckbox" />
      </label>
      <hr />
      <p>
        Radio buttons:
        <label>
          <input type="radio" name="myRadio" value="option1" />
          Option 1
        </label>
        <label>
          <input type="radio" name="myRadio" value="option2" />
          Option 2
        </label>
        <label>
          <input type="radio" name="myRadio" value="option3" />
          Option 3
        </label>
      </p>
    </>
  );
}
```

```css
label { display: block; }
input { margin: 5px; }
```

</Sandpack>

---

### ইনপুটের জন্য লেবেল দেওয়া {/*providing-a-label-for-an-input*/}

সাধারণত আপনি প্রতিটি `<input>`-কে একটি [`<label>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/label) ট্যাগের ভেতরে রাখবেন। এতে ব্রাউজার বুঝতে পারে যে এই লেবেলটি ওই ইনপুটের সাথে যুক্ত। ব্যবহারকারী লেবেলে ক্লিক করলে ব্রাউজার স্বয়ংক্রিয়ভাবে ইনপুটটিতে ফোকাস করবে। অ্যাক্সেসিবিলিটির জন্যও এটি জরুরি: ব্যবহারকারী সংশ্লিষ্ট ইনপুটে ফোকাস করলে স্ক্রিন রিডার লেবেলের লেখাটি পড়ে শোনাবে।

আপনি যদি `<input>`-কে `<label>`-এর ভেতরে নেস্ট করতে না পারেন, তবে `<input id>` এবং [`<label htmlFor>`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLLabelElement/htmlFor)-এ একই ID পাস করে সেগুলোকে যুক্ত করুন। একটি কম্পোনেন্টের একাধিক ইনস্ট্যান্সের মধ্যে সংঘাত এড়াতে [`useId`](/reference/react/useId) দিয়ে এমন ID তৈরি করুন।

<Sandpack>

```js
import { useId } from 'react';

export default function Form() {
  const ageInputId = useId();
  return (
    <>
      <label>
        Your first name:
        <input name="firstName" />
      </label>
      <hr />
      <label htmlFor={ageInputId}>Your age:</label>
      <input id={ageInputId} name="age" type="number" />
    </>
  );
}
```

```css
input { margin: 5px; }
```

</Sandpack>

---

### ইনপুটের জন্য প্রাথমিক ভ্যালু দেওয়া {/*providing-an-initial-value-for-an-input*/}

আপনি চাইলে যেকোনো ইনপুটের জন্য প্রাথমিক ভ্যালু নির্ধারণ করতে পারেন। টেক্সট ইনপুটের জন্য এটি `defaultValue` স্ট্রিং হিসেবে পাস করুন। চেকবক্স এবং রেডিও বাটনের ক্ষেত্রে এর বদলে `defaultChecked` বুলিয়ান দিয়ে প্রাথমিক ভ্যালু নির্ধারণ করা উচিত।

<Sandpack>

```js
export default function MyForm() {
  return (
    <>
      <label>
        Text input: <input name="myInput" defaultValue="Some initial value" />
      </label>
      <hr />
      <label>
        Checkbox: <input type="checkbox" name="myCheckbox" defaultChecked={true} />
      </label>
      <hr />
      <p>
        Radio buttons:
        <label>
          <input type="radio" name="myRadio" value="option1" />
          Option 1
        </label>
        <label>
          <input
            type="radio"
            name="myRadio"
            value="option2"
            defaultChecked={true}
          />
          Option 2
        </label>
        <label>
          <input type="radio" name="myRadio" value="option3" />
          Option 3
        </label>
      </p>
    </>
  );
}
```

```css
label { display: block; }
input { margin: 5px; }
```

</Sandpack>

---

### ফর্ম সাবমিটের সময় ইনপুটের ভ্যালু পড়া {/*reading-the-input-values-when-submitting-a-form*/}

আপনার ইনপুটগুলোর চারপাশে একটি [`<form>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form) যোগ করুন এবং এর ভেতরে একটি [`<button type="submit">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/button) রাখুন। এটি আপনার `<form onSubmit>` ইভেন্ট হ্যান্ডলার কল করবে। ডিফল্টভাবে ব্রাউজার ফর্মের ডেটা বর্তমান URL-এ পাঠিয়ে পেইজটি রিফ্রেশ করে। আপনি `e.preventDefault()` কল করে সেই আচরণ বদলাতে পারেন। [`new FormData(e.target)`](https://developer.mozilla.org/en-US/docs/Web/API/FormData) দিয়ে ফর্মের ডেটা পড়ুন।
<Sandpack>

```js
export default function MyForm() {
  function handleSubmit(e) {
    // Prevent the browser from reloading the page
    e.preventDefault();

    // Read the form data
    const form = e.target;
    const formData = new FormData(form);

    // You can pass formData as a fetch body directly:
    fetch('/some-api', { method: form.method, body: formData });

    // Or you can work with it as a plain object:
    const formJson = Object.fromEntries(formData.entries());
    console.log(formJson);
  }

  return (
    <form method="post" onSubmit={handleSubmit}>
      <label>
        Text input: <input name="myInput" defaultValue="Some initial value" />
      </label>
      <hr />
      <label>
        Checkbox: <input type="checkbox" name="myCheckbox" defaultChecked={true} />
      </label>
      <hr />
      <p>
        Radio buttons:
        <label><input type="radio" name="myRadio" value="option1" /> Option 1</label>
        <label><input type="radio" name="myRadio" value="option2" defaultChecked={true} /> Option 2</label>
        <label><input type="radio" name="myRadio" value="option3" /> Option 3</label>
      </p>
      <hr />
      <button type="reset">Reset form</button>
      <button type="submit">Submit form</button>
    </form>
  );
}
```

```css
label { display: block; }
input { margin: 5px; }
```

</Sandpack>

<Note>

প্রতিটি `<input>`-এ একটি `name` দিন, যেমন `<input name="firstName" defaultValue="Taylor" />`। আপনার দেওয়া `name`-টি ফর্ম ডেটায় কী (key) হিসেবে ব্যবহৃত হবে, উদাহরণস্বরূপ `{ firstName: "Taylor" }`।

</Note>

<Pitfall>

ডিফল্টভাবে `type` অ্যাট্রিবিউট ছাড়া একটি `<form>`-এর ভেতরের কোনো `<button>` ফর্মটি সাবমিট করে দেয়। এটি অপ্রত্যাশিত হতে পারে! আপনার নিজের কাস্টম `Button` React কম্পোনেন্ট থাকলে (`type` ছাড়া) `<button>`-এর বদলে [`<button type="button">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/button) ব্যবহার করার কথা বিবেচনা করুন। এরপর যে বাটনগুলো আসলেই ফর্ম সাবমিট করার কথা, সেগুলোর জন্য স্পষ্টভাবে `<button type="submit">` ব্যবহার করুন।

</Pitfall>

---

### একটি স্টেট ভ্যারিয়েবল দিয়ে ইনপুট নিয়ন্ত্রণ করা {/*controlling-an-input-with-a-state-variable*/}

`<input />`-এর মতো একটি ইনপুট *অনিয়ন্ত্রিত (uncontrolled)*। আপনি `<input defaultValue="Initial text" />`-এর মতো [প্রাথমিক ভ্যালু পাস করলেও](#providing-an-initial-value-for-an-input), আপনার JSX কেবল শুরুর ভ্যালুটি নির্ধারণ করে। এই মুহূর্তে ভ্যালু কী হবে তা এটি নিয়ন্ত্রণ করে না।

**একটি _নিয়ন্ত্রিত (controlled)_ ইনপুট রেন্ডার করতে এতে `value` প্রপ পাস করুন (অথবা চেকবক্স ও রেডিওর জন্য `checked`)।** React ইনপুটটিকে সবসময় আপনার পাস করা `value` ধরে রাখতে বাধ্য করবে। সাধারণত একটি [স্টেট ভ্যারিয়েবল](/reference/react/useState) ডিক্লেয়ার করে আপনি এটি করবেন:

```js {2,6,7}
function Form() {
  const [firstName, setFirstName] = useState(''); // Declare a state variable...
  // ...
  return (
    <input
      value={firstName} // ...force the input's value to match the state variable...
      onChange={e => setFirstName(e.target.value)} // ... and update the state variable on any edits!
    />
  );
}
```

আপনার যদি এমনিতেই স্টেট প্রয়োজন হয়—উদাহরণস্বরূপ, প্রতিটি এডিটে আপনার UI রি-রেন্ডার করার জন্য—তবে নিয়ন্ত্রিত ইনপুট ব্যবহার করা যুক্তিসংগত:

```js {2,9}
function Form() {
  const [firstName, setFirstName] = useState('');
  return (
    <>
      <label>
        First name:
        <input value={firstName} onChange={e => setFirstName(e.target.value)} />
      </label>
      {firstName !== '' && <p>Your name is {firstName}.</p>}
      ...
```

আপনি যদি ইনপুটের স্টেট বদলানোর একাধিক উপায় দিতে চান (যেমন একটি বাটনে ক্লিক করে), তবে এটি তখনও কাজে আসে:

```js {3-4,10-11,14}
function Form() {
  // ...
  const [age, setAge] = useState('');
  const ageAsNumber = Number(age);
  return (
    <>
      <label>
        Age:
        <input
          value={age}
          onChange={e => setAge(e.target.value)}
          type="number"
        />
        <button onClick={() => setAge(ageAsNumber + 10)}>
          Add 10 years
        </button>
```

নিয়ন্ত্রিত কম্পোনেন্টে আপনার পাস করা `value` যেন `undefined` বা `null` না হয়। প্রাথমিক ভ্যালু ফাঁকা রাখতে চাইলে (যেমন নিচের `firstName` ফিল্ডে), আপনার স্টেট ভ্যারিয়েবলটি ফাঁকা স্ট্রিং (`''`) দিয়ে শুরু করুন।

<Sandpack>

```js
import { useState } from 'react';

export default function Form() {
  const [firstName, setFirstName] = useState('');
  const [age, setAge] = useState('20');
  const ageAsNumber = Number(age);
  return (
    <>
      <label>
        First name:
        <input
          value={firstName}
          onChange={e => setFirstName(e.target.value)}
        />
      </label>
      <label>
        Age:
        <input
          value={age}
          onChange={e => setAge(e.target.value)}
          type="number"
        />
        <button onClick={() => setAge(ageAsNumber + 10)}>
          Add 10 years
        </button>
      </label>
      {firstName !== '' &&
        <p>Your name is {firstName}.</p>
      }
      {ageAsNumber > 0 &&
        <p>Your age is {ageAsNumber}.</p>
      }
    </>
  );
}
```

```css
label { display: block; }
input { margin: 5px; }
p { font-weight: bold; }
```

</Sandpack>

<Pitfall>

**আপনি যদি `onChange` ছাড়া `value` পাস করেন, তবে ইনপুটে টাইপ করা অসম্ভব হয়ে পড়বে।** কোনো `value` পাস করে যখন আপনি ইনপুট নিয়ন্ত্রণ করেন, তখন আপনি এটিকে সবসময় ওই ভ্যালু ধরে রাখতে *বাধ্য* করেন। তাই আপনি যদি কোনো স্টেট ভ্যারিয়েবলকে `value` হিসেবে পাস করেন কিন্তু `onChange` ইভেন্ট হ্যান্ডলারের ভেতরে সিঙ্ক্রোনাসভাবে সেই স্টেট ভ্যারিয়েবল আপডেট করতে ভুলে যান, তবে প্রতিটি কী চাপার পর React ইনপুটটিকে আপনার নির্ধারিত `value`-এ ফিরিয়ে দেবে।

</Pitfall>

---

### প্রতিটি কী চাপায় রি-রেন্ডারিং অপটিমাইজ করা {/*optimizing-re-rendering-on-every-keystroke*/}

নিয়ন্ত্রিত ইনপুট ব্যবহার করলে আপনি প্রতিটি কী চাপায় স্টেট সেট করেন। আপনার স্টেট থাকা কম্পোনেন্টটি যদি বড় কোনো ট্রি রি-রেন্ডার করে, তবে এটি ধীর হয়ে যেতে পারে। রি-রেন্ডারিং পারফরম্যান্স অপটিমাইজ করার কয়েকটি উপায় আছে।

উদাহরণস্বরূপ, ধরুন আপনি এমন একটি ফর্ম দিয়ে শুরু করলেন যা প্রতিটি কী চাপায় পুরো পেইজের কনটেন্ট রি-রেন্ডার করে:

```js {5-8}
function App() {
  const [firstName, setFirstName] = useState('');
  return (
    <>
      <form>
        <input value={firstName} onChange={e => setFirstName(e.target.value)} />
      </form>
      <PageContent />
    </>
  );
}
```

যেহেতু `<PageContent />` ইনপুটের স্টেটের ওপর নির্ভর করে না, তাই আপনি ইনপুটের স্টেটটিকে তার নিজস্ব কম্পোনেন্টে সরিয়ে নিতে পারেন:

```js {4,10-17}
function App() {
  return (
    <>
      <SignupForm />
      <PageContent />
    </>
  );
}

function SignupForm() {
  const [firstName, setFirstName] = useState('');
  return (
    <form>
      <input value={firstName} onChange={e => setFirstName(e.target.value)} />
    </form>
  );
}
```

এতে পারফরম্যান্স উল্লেখযোগ্যভাবে ভালো হয়, কারণ এখন প্রতিটি কী চাপায় কেবল `SignupForm` রি-রেন্ডার হয়।

রি-রেন্ডারিং এড়ানোর কোনো উপায় না থাকলে (উদাহরণস্বরূপ, `PageContent` যদি সার্চ ইনপুটের ভ্যালুর ওপর নির্ভর করে), বড় রি-রেন্ডারের মাঝখানেও নিয়ন্ত্রিত ইনপুটকে রেসপনসিভ রাখতে [`useDeferredValue`](/reference/react/useDeferredValue#deferring-re-rendering-for-a-part-of-the-ui) সাহায্য করে।

---

## সমস্যা সমাধান {/*troubleshooting*/}

### আমি টাইপ করলে আমার টেক্সট ইনপুট আপডেট হচ্ছে না {/*my-text-input-doesnt-update-when-i-type-into-it*/}

আপনি যদি `onChange` ছাড়াই `value` দিয়ে একটি ইনপুট রেন্ডার করেন, তবে কনসোলে একটি এরর দেখতে পাবেন:

```js
// 🔴 Bug: controlled text input with no onChange handler
<input value={something} />
```

<ConsoleBlock level="error">

You provided a `value` prop to a form field without an `onChange` handler. This will render a read-only field. If the field should be mutable use `defaultValue`. Otherwise, set either `onChange` or `readOnly`.

</ConsoleBlock>

এরর মেসেজটি যেমন বলছে, আপনি যদি শুধু [*প্রাথমিক* ভ্যালু নির্ধারণ করতে চান](#providing-an-initial-value-for-an-input), তবে এর বদলে `defaultValue` পাস করুন:

```js
// ✅ Good: uncontrolled input with an initial value
<input defaultValue={something} />
```

আপনি যদি [একটি স্টেট ভ্যারিয়েবল দিয়ে এই ইনপুট নিয়ন্ত্রণ করতে চান](#controlling-an-input-with-a-state-variable), তবে একটি `onChange` হ্যান্ডলার দিন:

```js
// ✅ Good: controlled input with onChange
<input value={something} onChange={e => setSomething(e.target.value)} />
```

ভ্যালুটি যদি ইচ্ছাকৃতভাবে শুধু পড়ার জন্য (read-only) হয়ে থাকে, তবে এররটি বন্ধ করতে একটি `readOnly` প্রপ যোগ করুন:

```js
// ✅ Good: readonly controlled input without on change
<input value={something} readOnly={true} />
```

---

### আমি ক্লিক করলে আমার চেকবক্স আপডেট হচ্ছে না {/*my-checkbox-doesnt-update-when-i-click-on-it*/}

আপনি যদি `onChange` ছাড়াই `checked` দিয়ে একটি চেকবক্স রেন্ডার করেন, তবে কনসোলে একটি এরর দেখতে পাবেন:

```js
// 🔴 Bug: controlled checkbox with no onChange handler
<input type="checkbox" checked={something} />
```

<ConsoleBlock level="error">

You provided a `checked` prop to a form field without an `onChange` handler. This will render a read-only field. If the field should be mutable use `defaultChecked`. Otherwise, set either `onChange` or `readOnly`.

</ConsoleBlock>

এরর মেসেজটি যেমন বলছে, আপনি যদি শুধু [*প্রাথমিক* ভ্যালু নির্ধারণ করতে চান](#providing-an-initial-value-for-an-input), তবে এর বদলে `defaultChecked` পাস করুন:

```js
// ✅ Good: uncontrolled checkbox with an initial value
<input type="checkbox" defaultChecked={something} />
```

আপনি যদি [একটি স্টেট ভ্যারিয়েবল দিয়ে এই চেকবক্স নিয়ন্ত্রণ করতে চান](#controlling-an-input-with-a-state-variable), তবে একটি `onChange` হ্যান্ডলার দিন:

```js
// ✅ Good: controlled checkbox with onChange
<input type="checkbox" checked={something} onChange={e => setSomething(e.target.checked)} />
```

<Pitfall>

চেকবক্সের জন্য আপনাকে `e.target.value`-এর বদলে `e.target.checked` পড়তে হবে।

</Pitfall>

চেকবক্সটি যদি ইচ্ছাকৃতভাবে শুধু পড়ার জন্য (read-only) হয়ে থাকে, তবে এররটি বন্ধ করতে একটি `readOnly` প্রপ যোগ করুন:

```js
// ✅ Good: readonly controlled input without on change
<input type="checkbox" checked={something} readOnly={true} />
```

---

### প্রতিটি কী চাপলে আমার ইনপুটের কার্সর শুরুতে চলে যাচ্ছে {/*my-input-caret-jumps-to-the-beginning-on-every-keystroke*/}

আপনি যদি [একটি ইনপুট নিয়ন্ত্রণ করেন](#controlling-an-input-with-a-state-variable), তবে `onChange` চলাকালে DOM থেকে পাওয়া ইনপুটের ভ্যালু দিয়ে অবশ্যই এর স্টেট ভ্যারিয়েবল আপডেট করতে হবে।

`e.target.value` (অথবা চেকবক্সের জন্য `e.target.checked`) ছাড়া অন্য কিছু দিয়ে আপনি এটি আপডেট করতে পারবেন না:

```js
function handleChange(e) {
  // 🔴 Bug: updating an input to something other than e.target.value
  setFirstName(e.target.value.toUpperCase());
}
```

আপনি এটি অ্যাসিঙ্ক্রোনাসভাবেও আপডেট করতে পারবেন না:

```js
function handleChange(e) {
  // 🔴 Bug: updating an input asynchronously
  setTimeout(() => {
    setFirstName(e.target.value);
  }, 100);
}
```

আপনার কোড ঠিক করতে `e.target.value` দিয়ে সিঙ্ক্রোনাসভাবে এটি আপডেট করুন:

```js
function handleChange(e) {
  // ✅ Updating a controlled input to e.target.value synchronously
  setFirstName(e.target.value);
}
```

এতেও সমস্যা না মিটলে এমন হতে পারে যে প্রতিটি কী চাপায় ইনপুটটি DOM থেকে সরে গিয়ে আবার যুক্ত হচ্ছে। আপনি যদি ভুলবশত প্রতিটি রি-রেন্ডারে [স্টেট রিসেট](/learn/preserving-and-resetting-state) করে ফেলেন, তবে এমনটা ঘটতে পারে—উদাহরণস্বরূপ, ইনপুট বা এর কোনো প্যারেন্ট প্রতিবার ভিন্ন `key` অ্যাট্রিবিউট পেলে, অথবা আপনি যদি কম্পোনেন্টের ভেতরে আরেকটি কম্পোনেন্ট ফাংশন ডিফাইন করেন (যা সাপোর্ট করে না এবং এর ফলে ভেতরের কম্পোনেন্টটি সবসময় আলাদা ট্রি হিসেবে গণ্য হয়)।

---

### আমি একটি এরর পাচ্ছি: "A component is changing an uncontrolled input to be controlled" {/*im-getting-an-error-a-component-is-changing-an-uncontrolled-input-to-be-controlled*/}


আপনি কম্পোনেন্টে একটি `value` দিলে এর পুরো জীবদ্দশাজুড়ে সেটিকে অবশ্যই স্ট্রিং থাকতে হবে।

আপনি প্রথমে `value={undefined}` এবং পরে `value="some string"` পাস করতে পারবেন না, কারণ React বুঝতে পারবে না আপনি কম্পোনেন্টটিকে অনিয়ন্ত্রিত না কি নিয়ন্ত্রিত রাখতে চান। একটি নিয়ন্ত্রিত কম্পোনেন্টে সবসময় স্ট্রিং `value` দিতে হয়, `null` বা `undefined` নয়।

আপনার `value` যদি কোনো API বা স্টেট ভ্যারিয়েবল থেকে আসে, তবে শুরুতে এটি `null` বা `undefined` থাকতে পারে। সেক্ষেত্রে শুরুতে এটিকে ফাঁকা স্ট্রিং (`''`) হিসেবে সেট করুন, অথবা `value` যেন স্ট্রিং হয় তা নিশ্চিত করতে `value={someValue ?? ''}` পাস করুন।

একইভাবে, কোনো চেকবক্সে `checked` পাস করলে নিশ্চিত করুন যে এটি সবসময় একটি বুলিয়ান।
