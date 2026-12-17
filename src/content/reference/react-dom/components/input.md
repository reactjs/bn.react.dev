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

## Usage {/*usage*/}

### Displaying inputs of different types {/*displaying-inputs-of-different-types*/}

To display an input, render an `<input>` component. By default, it will be a text input. You can pass `type="checkbox"` for a checkbox, `type="radio"` for a radio button, [or one of the other input types.](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#input_types)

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

### Providing a label for an input {/*providing-a-label-for-an-input*/}

Typically, you will place every `<input>` inside a [`<label>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/label) tag. This tells the browser that this label is associated with that input. When the user clicks the label, the browser will automatically focus the input. It's also essential for accessibility: a screen reader will announce the label caption when the user focuses the associated input.

If you can't nest `<input>` into a `<label>`, associate them by passing the same ID to `<input id>` and [`<label htmlFor>`.](https://developer.mozilla.org/en-US/docs/Web/API/HTMLLabelElement/htmlFor) To avoid conflicts between multiple instances of one component, generate such an ID with [`useId`.](/reference/react/useId)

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

### Providing an initial value for an input {/*providing-an-initial-value-for-an-input*/}

You can optionally specify the initial value for any input. Pass it as the `defaultValue` string for text inputs. Checkboxes and radio buttons should specify the initial value with the `defaultChecked` boolean instead.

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

### Reading the input values when submitting a form {/*reading-the-input-values-when-submitting-a-form*/}

Add a [`<form>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form) around your inputs with a [`<button type="submit">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/button) inside. It will call your `<form onSubmit>` event handler. By default, the browser will send the form data to the current URL and refresh the page. You can override that behavior by calling `e.preventDefault()`. Read the form data with [`new FormData(e.target)`](https://developer.mozilla.org/en-US/docs/Web/API/FormData).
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

Give a `name` to every `<input>`, for example `<input name="firstName" defaultValue="Taylor" />`. The `name` you specified will be used as a key in the form data, for example `{ firstName: "Taylor" }`.

</Note>

<Pitfall>

By default, a `<button>` inside a `<form>` without a `type` attribute will submit it. This can be surprising! If you have your own custom `Button` React component, consider using [`<button type="button">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/button) instead of `<button>` (with no type). Then, to be explicit, use `<button type="submit">` for buttons that *are* supposed to submit the form.

</Pitfall>

---

### Controlling an input with a state variable {/*controlling-an-input-with-a-state-variable*/}

An input like `<input />` is *uncontrolled.* Even if you [pass an initial value](#providing-an-initial-value-for-an-input) like `<input defaultValue="Initial text" />`, your JSX only specifies the initial value. It does not control what the value should be right now.

**To render a _controlled_ input, pass the `value` prop to it (or `checked` for checkboxes and radios).** React will force the input to always have the `value` you passed. Usually, you would do this by declaring a [state variable:](/reference/react/useState)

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

A controlled input makes sense if you needed state anyway--for example, to re-render your UI on every edit:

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

It's also useful if you want to offer multiple ways to adjust the input state (for example, by clicking a button):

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

The `value` you pass to controlled components should not be `undefined` or `null`. If you need the initial value to be empty (such as with the `firstName` field below), initialize your state variable to an empty string (`''`).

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

**If you pass `value` without `onChange`, it will be impossible to type into the input.** When you control an input by passing some `value` to it, you *force* it to always have the value you passed. So if you pass a state variable as a `value` but forget to update that state variable synchronously during the `onChange` event handler, React will revert the input after every keystroke back to the `value` that you specified.

</Pitfall>

---

### Optimizing re-rendering on every keystroke {/*optimizing-re-rendering-on-every-keystroke*/}

When you use a controlled input, you set the state on every keystroke. If the component containing your state re-renders a large tree, this can get slow. There's a few ways you can optimize re-rendering performance.

For example, suppose you start with a form that re-renders all page content on every keystroke:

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

Since `<PageContent />` doesn't rely on the input state, you can move the input state into its own component:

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

This significantly improves performance because now only `SignupForm` re-renders on every keystroke.

If there is no way to avoid re-rendering (for example, if `PageContent` depends on the search input's value), [`useDeferredValue`](/reference/react/useDeferredValue#deferring-re-rendering-for-a-part-of-the-ui) lets you keep the controlled input responsive even in the middle of a large re-render.

---

## Troubleshooting {/*troubleshooting*/}

### My text input doesn't update when I type into it {/*my-text-input-doesnt-update-when-i-type-into-it*/}

If you render an input with `value` but no `onChange`, you will see an error in the console:

```js
// 🔴 Bug: controlled text input with no onChange handler
<input value={something} />
```

<ConsoleBlock level="error">

You provided a `value` prop to a form field without an `onChange` handler. This will render a read-only field. If the field should be mutable use `defaultValue`. Otherwise, set either `onChange` or `readOnly`.

</ConsoleBlock>

As the error message suggests, if you only wanted to [specify the *initial* value,](#providing-an-initial-value-for-an-input) pass `defaultValue` instead:

```js
// ✅ Good: uncontrolled input with an initial value
<input defaultValue={something} />
```

If you want [to control this input with a state variable,](#controlling-an-input-with-a-state-variable) specify an `onChange` handler:

```js
// ✅ Good: controlled input with onChange
<input value={something} onChange={e => setSomething(e.target.value)} />
```

If the value is intentionally read-only, add a `readOnly` prop to suppress the error:

```js
// ✅ Good: readonly controlled input without on change
<input value={something} readOnly={true} />
```

---

### My checkbox doesn't update when I click on it {/*my-checkbox-doesnt-update-when-i-click-on-it*/}

If you render a checkbox with `checked` but no `onChange`, you will see an error in the console:

```js
// 🔴 Bug: controlled checkbox with no onChange handler
<input type="checkbox" checked={something} />
```

<ConsoleBlock level="error">

You provided a `checked` prop to a form field without an `onChange` handler. This will render a read-only field. If the field should be mutable use `defaultChecked`. Otherwise, set either `onChange` or `readOnly`.

</ConsoleBlock>

As the error message suggests, if you only wanted to [specify the *initial* value,](#providing-an-initial-value-for-an-input) pass `defaultChecked` instead:

```js
// ✅ Good: uncontrolled checkbox with an initial value
<input type="checkbox" defaultChecked={something} />
```

If you want [to control this checkbox with a state variable,](#controlling-an-input-with-a-state-variable) specify an `onChange` handler:

```js
// ✅ Good: controlled checkbox with onChange
<input type="checkbox" checked={something} onChange={e => setSomething(e.target.checked)} />
```

<Pitfall>

You need to read `e.target.checked` rather than `e.target.value` for checkboxes.

</Pitfall>

If the checkbox is intentionally read-only, add a `readOnly` prop to suppress the error:

```js
// ✅ Good: readonly controlled input without on change
<input type="checkbox" checked={something} readOnly={true} />
```

---

### My input caret jumps to the beginning on every keystroke {/*my-input-caret-jumps-to-the-beginning-on-every-keystroke*/}

If you [control an input,](#controlling-an-input-with-a-state-variable) you must update its state variable to the input's value from the DOM during `onChange`.

You can't update it to something other than `e.target.value` (or `e.target.checked` for checkboxes):

```js
function handleChange(e) {
  // 🔴 Bug: updating an input to something other than e.target.value
  setFirstName(e.target.value.toUpperCase());
}
```

You also can't update it asynchronously:

```js
function handleChange(e) {
  // 🔴 Bug: updating an input asynchronously
  setTimeout(() => {
    setFirstName(e.target.value);
  }, 100);
}
```

To fix your code, update it synchronously to `e.target.value`:

```js
function handleChange(e) {
  // ✅ Updating a controlled input to e.target.value synchronously
  setFirstName(e.target.value);
}
```

If this doesn't fix the problem, it's possible that the input gets removed and re-added from the DOM on every keystroke. This can happen if you're accidentally [resetting state](/learn/preserving-and-resetting-state) on every re-render, for example if the input or one of its parents always receives a different `key` attribute, or if you nest component function definitions (which is not supported and causes the "inner" component to always be considered a different tree).

---

### I'm getting an error: "A component is changing an uncontrolled input to be controlled" {/*im-getting-an-error-a-component-is-changing-an-uncontrolled-input-to-be-controlled*/}


If you provide a `value` to the component, it must remain a string throughout its lifetime.

You cannot pass `value={undefined}` first and later pass `value="some string"` because React won't know whether you want the component to be uncontrolled or controlled. A controlled component should always receive a string `value`, not `null` or `undefined`.

If your `value` is coming from an API or a state variable, it might be initialized to `null` or `undefined`. In that case, either set it to an empty string (`''`) initially, or pass `value={someValue ?? ''}` to ensure `value` is a string.

Similarly, if you pass `checked` to a checkbox, ensure it's always a boolean.
