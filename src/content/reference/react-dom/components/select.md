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

`value` পাস করলে আপনাকে অবশ্যই একটি `onChange` হ্যান্ডলারও পাস করতে হবে, যা পাস করা ভ্যালুটি আপডেট করবে।

আপনার `<select>` যদি অনিয়ন্ত্রিত (uncontrolled) হয়, তবে এর বদলে `defaultValue` প্রপ পাস করতে পারেন:

* `defaultValue`: একটি স্ট্রিং (অথবা [`multiple={true}`](#enabling-multiple-selection)-এর জন্য স্ট্রিংয়ের অ্যারে)। [প্রাথমিকভাবে নির্বাচিত অপশনটি](#providing-an-initially-selected-option) নির্ধারণ করে।

`<select>`-এর এই প্রপগুলো অনিয়ন্ত্রিত ও নিয়ন্ত্রিত উভয় ধরনের সিলেক্ট বক্সের জন্যই প্রযোজ্য:

* [`autoComplete`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/select#autocomplete): একটি স্ট্রিং। সম্ভাব্য [অটোকমপ্লিট আচরণগুলোর](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/autocomplete#values) একটি নির্ধারণ করে।
* [`autoFocus`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/select#autofocus): একটি বুলিয়ান। `true` হলে মাউন্ট হওয়ার সময় React এলিমেন্টটিতে ফোকাস করবে।
* `children`: `<select>` চিলড্রেন হিসেবে [`<option>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/option), [`<optgroup>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/optgroup), এবং [`<datalist>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/datalist) কম্পোনেন্ট গ্রহণ করে। আপনি নিজের তৈরি কম্পোনেন্টও পাস করতে পারেন, যতক্ষণ না সেগুলো শেষ পর্যন্ত অনুমোদিত কম্পোনেন্টগুলোর কোনো একটি রেন্ডার করে। আপনি যদি এমন নিজস্ব কম্পোনেন্ট পাস করেন যা শেষ পর্যন্ত `<option>` ট্যাগ রেন্ডার করে, তবে রেন্ডার করা প্রতিটি `<option>`-এ অবশ্যই একটি `value` থাকতে হবে।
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
* [`size`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/select#size): একটি সংখ্যা। `multiple={true}` সিলেক্টের ক্ষেত্রে প্রাথমিকভাবে কতটি আইটেম দৃশ্যমান থাকবে তা নির্ধারণ করে।

#### সতর্কতা {/*caveats*/}

- HTML-এর মতো নয়, `<option>`-এ `selected` অ্যাট্রিবিউট পাস করা সাপোর্ট করে না। এর বদলে অনিয়ন্ত্রিত সিলেক্ট বক্সের জন্য [`<select defaultValue>`](#providing-an-initially-selected-option) এবং নিয়ন্ত্রিত সিলেক্ট বক্সের জন্য [`<select value>`](#controlling-a-select-box-with-a-state-variable) ব্যবহার করুন।
- কোনো সিলেক্ট বক্সে `value` প্রপ পাস করা হলে সেটিকে [নিয়ন্ত্রিত হিসেবে গণ্য করা হবে।](#controlling-a-select-box-with-a-state-variable)
- একটি সিলেক্ট বক্স একই সাথে নিয়ন্ত্রিত ও অনিয়ন্ত্রিত হতে পারে না।
- একটি সিলেক্ট বক্স তার জীবদ্দশায় নিয়ন্ত্রিত থেকে অনিয়ন্ত্রিত বা অনিয়ন্ত্রিত থেকে নিয়ন্ত্রিত অবস্থায় বদলাতে পারে না।
- প্রতিটি নিয়ন্ত্রিত সিলেক্ট বক্সের জন্য একটি `onChange` ইভেন্ট হ্যান্ডলার প্রয়োজন, যা সিঙ্ক্রোনাসভাবে এর মূল ভ্যালুটি আপডেট করে।

---

## Usage {/*usage*/}

### Displaying a select box with options {/*displaying-a-select-box-with-options*/}

Render a `<select>` with a list of `<option>` components inside to display a select box. Give each `<option>` a `value` representing the data to be submitted with the form.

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

### Providing a label for a select box {/*providing-a-label-for-a-select-box*/}

Typically, you will place every `<select>` inside a [`<label>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/label) tag. This tells the browser that this label is associated with that select box. When the user clicks the label, the browser will automatically focus the select box. It's also essential for accessibility: a screen reader will announce the label caption when the user focuses the select box.

If you can't nest `<select>` into a `<label>`, associate them by passing the same ID to `<select id>` and [`<label htmlFor>`.](https://developer.mozilla.org/en-US/docs/Web/API/HTMLLabelElement/htmlFor) To avoid conflicts between multiple instances of one component, generate such an ID with [`useId`.](/reference/react/useId)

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

### Providing an initially selected option {/*providing-an-initially-selected-option*/}

By default, the browser will select the first `<option>` in the list. To select a different option by default, pass that `<option>`'s `value` as the `defaultValue` to the `<select>` element.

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

Unlike in HTML, passing a `selected` attribute to an individual `<option>` is not supported.

</Pitfall>

---

### Enabling multiple selection {/*enabling-multiple-selection*/}

Pass `multiple={true}` to the `<select>` to let the user select multiple options. In that case, if you also specify `defaultValue` to choose the initially selected options, it must be an array.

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

### Reading the select box value when submitting a form {/*reading-the-select-box-value-when-submitting-a-form*/}

Add a [`<form>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form) around your select box with a [`<button type="submit">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/button) inside. It will call your `<form onSubmit>` event handler. By default, the browser will send the form data to the current URL and refresh the page. You can override that behavior by calling `e.preventDefault()`. Read the form data with [`new FormData(e.target)`](https://developer.mozilla.org/en-US/docs/Web/API/FormData).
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

Give a `name` to your `<select>`, for example `<select name="selectedFruit" />`. The `name` you specified will be used as a key in the form data, for example `{ selectedFruit: "orange" }`.

If you use `<select multiple={true}>`, the [`FormData`](https://developer.mozilla.org/en-US/docs/Web/API/FormData) you'll read from the form will include each selected value as a separate name-value pair. Look closely at the console logs in the example above.

</Note>

<Pitfall>

By default, *any* `<button>` inside a `<form>` will submit it. This can be surprising! If you have your own custom `Button` React component, consider returning [`<button type="button">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/button) instead of `<button>`. Then, to be explicit, use `<button type="submit">` for buttons that *are* supposed to submit the form.

</Pitfall>

---

### Controlling a select box with a state variable {/*controlling-a-select-box-with-a-state-variable*/}

A select box like `<select />` is *uncontrolled.* Even if you [pass an initially selected value](#providing-an-initially-selected-option) like `<select defaultValue="orange" />`, your JSX only specifies the initial value, not the value right now.

**To render a _controlled_ select box, pass the `value` prop to it.** React will force the select box to always have the `value` you passed. Typically, you will control a select box by declaring a [state variable:](/reference/react/useState)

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

This is useful if you want to re-render some part of the UI in response to every selection.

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

**If you pass `value` without `onChange`, it will be impossible to select an option.** When you control a select box by passing some `value` to it, you *force* it to always have the value you passed. So if you pass a state variable as a `value` but forget to update that state variable synchronously during the `onChange` event handler, React will revert the select box after every keystroke back to the `value` that you specified.

Unlike in HTML, passing a `selected` attribute to an individual `<option>` is not supported.

</Pitfall>
