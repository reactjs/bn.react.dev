---
title: "<textarea>"
---

<Intro>

[বিল্ট-ইন ব্রাউজার `<textarea>` কম্পোনেন্ট](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea) আপনাকে একাধিক লাইনের টেক্সট ইনপুট রেন্ডার করতে দেয়।

```js
<textarea />
```

</Intro>

<InlineToc />

---

## রেফারেন্স {/*reference*/}

### `<textarea>` {/*textarea*/}

একটি টেক্সট এরিয়া দেখাতে [বিল্ট-ইন ব্রাউজার `<textarea>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea) কম্পোনেন্ট রেন্ডার করুন।

```js
<textarea name="postContent" />
```

[নিচে আরও উদাহরণ দেখুন।](#usage)

#### প্রপস {/*props*/}

`<textarea>` সকল [সাধারণ এলিমেন্ট প্রপ](/reference/react-dom/components/common#common-props) সাপোর্ট করে।

একটি `value` প্রপ পাস করে আপনি [টেক্সট এরিয়াকে নিয়ন্ত্রিত (controlled) করতে পারেন](#controlling-a-text-area-with-a-state-variable):

* `value`: একটি স্ট্রিং। টেক্সট এরিয়ার ভেতরের টেক্সট নিয়ন্ত্রণ করে।

`value` পাস করলে আপনাকে অবশ্যই একটি `onChange` হ্যান্ডলারও পাস করতে হবে, যা পাস করা ভ্যালুটি আপডেট করবে।

আপনার `<textarea>` যদি অনিয়ন্ত্রিত (uncontrolled) হয়, তবে এর বদলে `defaultValue` প্রপ পাস করতে পারেন:

* `defaultValue`: একটি স্ট্রিং। টেক্সট এরিয়ার জন্য [প্রাথমিক ভ্যালু](#providing-an-initial-value-for-a-text-area) নির্ধারণ করে।

`<textarea>`-এর এই প্রপগুলো অনিয়ন্ত্রিত ও নিয়ন্ত্রিত উভয় ধরনের টেক্সট এরিয়ার জন্যই প্রযোজ্য:

* [`autoComplete`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea#autocomplete): `'on'` অথবা `'off'`। অটোকমপ্লিট আচরণ নির্ধারণ করে।
* [`autoFocus`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea#autofocus): একটি বুলিয়ান। `true` হলে মাউন্ট হওয়ার সময় React এলিমেন্টটিতে ফোকাস করবে।
* `children`: `<textarea>` চিলড্রেন গ্রহণ করে না। প্রাথমিক ভ্যালু সেট করতে `defaultValue` ব্যবহার করুন।
* [`cols`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea#cols): একটি সংখ্যা। অক্ষরের গড় প্রস্থের হিসাবে ডিফল্ট প্রস্থ নির্ধারণ করে। ডিফল্টভাবে এটি `20`।
* [`disabled`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea#disabled): একটি বুলিয়ান। `true` হলে ইনপুটটি ইন্টারঅ্যাক্টিভ থাকবে না এবং অনুজ্জ্বল দেখাবে।
* [`form`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea#form): একটি স্ট্রিং। এই ইনপুটটি যে `<form>`-এর অংশ, তার `id` নির্ধারণ করে। উল্লেখ না থাকলে এটি নিকটতম প্যারেন্ট ফর্মকে নির্দেশ করে।
* [`maxLength`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea#maxlength): একটি সংখ্যা। টেক্সটের সর্বোচ্চ দৈর্ঘ্য নির্ধারণ করে।
* [`minLength`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea#minlength): একটি সংখ্যা। টেক্সটের সর্বনিম্ন দৈর্ঘ্য নির্ধারণ করে।
* [`name`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input#name): একটি স্ট্রিং। এই ইনপুটের নাম নির্ধারণ করে যা [ফর্মের সাথে সাবমিট হয়।](#reading-the-textarea-value-when-submitting-a-form)
* `onChange`: একটি [`Event` হ্যান্ডলার](/reference/react-dom/components/common#event-handler) ফাংশন। [নিয়ন্ত্রিত টেক্সট এরিয়ার](#controlling-a-text-area-with-a-state-variable) জন্য বাধ্যতামূলক। ব্যবহারকারী ইনপুটের ভ্যালু পরিবর্তন করলেই সাথে সাথে ফায়ার হয় (উদাহরণস্বরূপ, প্রতিটি কী চাপা মাত্রই ফায়ার হয়)। এটি ব্রাউজারের [`input` ইভেন্টের](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/input_event) মতো আচরণ করে।
* `onChangeCapture`: `onChange`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onInput`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/input_event): একটি [`Event` হ্যান্ডলার](/reference/react-dom/components/common#event-handler) ফাংশন। ব্যবহারকারী ভ্যালু পরিবর্তন করলেই সাথে সাথে ফায়ার হয়। ঐতিহাসিক কারণে React-এ এর বদলে `onChange` ব্যবহার করাই প্রচলিত, যা একইভাবে কাজ করে।
* `onInputCapture`: `onInput`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onInvalid`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement/invalid_event): একটি [`Event` হ্যান্ডলার](/reference/react-dom/components/common#event-handler) ফাংশন। ফর্ম সাবমিটের সময় ইনপুট ভ্যালিডেশনে ব্যর্থ হলে ফায়ার হয়। বিল্ট-ইন `invalid` ইভেন্টের মতো নয়, React-এর `onInvalid` ইভেন্ট বাবল করে।
* `onInvalidCapture`: `onInvalid`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onSelect`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLTextAreaElement/select_event): একটি [`Event` হ্যান্ডলার](/reference/react-dom/components/common#event-handler) ফাংশন। `<textarea>`-এর ভেতরে সিলেকশন পরিবর্তন হলে ফায়ার হয়। React `onSelect` ইভেন্টকে বিস্তৃত করেছে যেন ফাঁকা সিলেকশন এবং এডিটের সময়ও (যা সিলেকশনকে প্রভাবিত করতে পারে) এটি ফায়ার হয়।
* `onSelectCapture`: `onSelect`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`placeholder`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea#placeholder): একটি স্ট্রিং। টেক্সট এরিয়ার ভ্যালু ফাঁকা থাকলে অনুজ্জ্বল রঙে দেখানো হয়।
* [`readOnly`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea#readonly): একটি বুলিয়ান। `true` হলে ব্যবহারকারী টেক্সট এরিয়াটি এডিট করতে পারবেন না।
* [`required`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea#required): একটি বুলিয়ান। `true` হলে ফর্ম সাবমিট করার জন্য অবশ্যই একটি ভ্যালু দিতে হবে।
* [`rows`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea#rows): একটি সংখ্যা। অক্ষরের গড় উচ্চতার হিসাবে ডিফল্ট উচ্চতা নির্ধারণ করে। ডিফল্টভাবে এটি `2`।
* [`wrap`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea#wrap): `'hard'`, `'soft'`, অথবা `'off'`। ফর্ম সাবমিটের সময় টেক্সট কীভাবে র‍্যাপ হবে তা নির্ধারণ করে।

#### সতর্কতা {/*caveats*/}

- `<textarea>something</textarea>`-এর মতো চিলড্রেন পাস করা অনুমোদিত নয়। [প্রাথমিক কনটেন্টের জন্য `defaultValue` ব্যবহার করুন।](#providing-an-initial-value-for-a-text-area)
- কোনো টেক্সট এরিয়ায় স্ট্রিং `value` প্রপ পাস করা হলে সেটিকে [নিয়ন্ত্রিত হিসেবে গণ্য করা হবে।](#controlling-a-text-area-with-a-state-variable)
- একটি টেক্সট এরিয়া একই সাথে নিয়ন্ত্রিত ও অনিয়ন্ত্রিত হতে পারে না।
- একটি টেক্সট এরিয়া তার জীবদ্দশায় নিয়ন্ত্রিত থেকে অনিয়ন্ত্রিত বা অনিয়ন্ত্রিত থেকে নিয়ন্ত্রিত অবস্থায় বদলাতে পারে না।
- প্রতিটি নিয়ন্ত্রিত টেক্সট এরিয়ার জন্য একটি `onChange` ইভেন্ট হ্যান্ডলার প্রয়োজন, যা সিঙ্ক্রোনাসভাবে এর মূল ভ্যালুটি আপডেট করে।

---

## ব্যবহার {/*usage*/}

### একটি টেক্সট এরিয়া দেখানো {/*displaying-a-text-area*/}

একটি টেক্সট এরিয়া দেখাতে `<textarea>` রেন্ডার করুন। আপনি [`rows`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea#rows) এবং [`cols`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea#cols) অ্যাট্রিবিউট দিয়ে এর ডিফল্ট আকার নির্ধারণ করতে পারেন, তবে ডিফল্টভাবে ব্যবহারকারী এর আকার পরিবর্তন করতে পারবেন। রিসাইজ করা বন্ধ করতে চাইলে CSS-এ `resize: none` নির্ধারণ করতে পারেন।

<Sandpack>

```js
export default function NewPost() {
  return (
    <label>
      Write your post:
      <textarea name="postContent" rows={4} cols={40} />
    </label>
  );
}
```

```css
input { margin-left: 5px; }
textarea { margin-top: 10px; }
label { margin: 10px; }
label, textarea { display: block; }
```

</Sandpack>

---

### টেক্সট এরিয়ার জন্য লেবেল দেওয়া {/*providing-a-label-for-a-text-area*/}

সাধারণত আপনি প্রতিটি `<textarea>`-কে একটি [`<label>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/label) ট্যাগের ভেতরে রাখবেন। এতে ব্রাউজার বুঝতে পারে যে এই লেবেলটি ওই টেক্সট এরিয়ার সাথে যুক্ত। ব্যবহারকারী লেবেলে ক্লিক করলে ব্রাউজার টেক্সট এরিয়াটিতে ফোকাস করবে। অ্যাক্সেসিবিলিটির জন্যও এটি জরুরি: ব্যবহারকারী টেক্সট এরিয়ায় ফোকাস করলে স্ক্রিন রিডার লেবেলের লেখাটি পড়ে শোনাবে।

আপনি যদি `<textarea>`-কে `<label>`-এর ভেতরে নেস্ট করতে না পারেন, তবে `<textarea id>` এবং [`<label htmlFor>`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLLabelElement/htmlFor)-এ একই ID পাস করে সেগুলোকে যুক্ত করুন। একটি কম্পোনেন্টের একাধিক ইনস্ট্যান্সের মধ্যে সংঘাত এড়াতে [`useId`](/reference/react/useId) দিয়ে এমন ID তৈরি করুন।

<Sandpack>

```js
import { useId } from 'react';

export default function Form() {
  const postTextAreaId = useId();
  return (
    <>
      <label htmlFor={postTextAreaId}>
        Write your post:
      </label>
      <textarea
        id={postTextAreaId}
        name="postContent"
        rows={4}
        cols={40}
      />
    </>
  );
}
```

```css
input { margin: 5px; }
```

</Sandpack>

---

### টেক্সট এরিয়ার জন্য প্রাথমিক ভ্যালু দেওয়া {/*providing-an-initial-value-for-a-text-area*/}

আপনি চাইলে টেক্সট এরিয়ার জন্য প্রাথমিক ভ্যালু নির্ধারণ করতে পারেন। এটি `defaultValue` স্ট্রিং হিসেবে পাস করুন।

<Sandpack>

```js
export default function EditPost() {
  return (
    <label>
      Edit your post:
      <textarea
        name="postContent"
        defaultValue="I really enjoyed biking yesterday!"
        rows={4}
        cols={40}
      />
    </label>
  );
}
```

```css
input { margin-left: 5px; }
textarea { margin-top: 10px; }
label { margin: 10px; }
label, textarea { display: block; }
```

</Sandpack>

<Pitfall>

HTML-এর মতো নয়, `<textarea>Some content</textarea>`-এর মতো প্রাথমিক টেক্সট পাস করা সাপোর্ট করে না।

</Pitfall>

---

### ফর্ম সাবমিটের সময় টেক্সট এরিয়ার ভ্যালু পড়া {/*reading-the-text-area-value-when-submitting-a-form*/}

আপনার টেক্সট এরিয়ার চারপাশে একটি [`<form>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form) যোগ করুন এবং এর ভেতরে একটি [`<button type="submit">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/button) রাখুন। এটি আপনার `<form onSubmit>` ইভেন্ট হ্যান্ডলার কল করবে। ডিফল্টভাবে ব্রাউজার ফর্মের ডেটা বর্তমান URL-এ পাঠিয়ে পেইজটি রিফ্রেশ করে। আপনি `e.preventDefault()` কল করে সেই আচরণ বদলাতে পারেন। [`new FormData(e.target)`](https://developer.mozilla.org/en-US/docs/Web/API/FormData) দিয়ে ফর্মের ডেটা পড়ুন।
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

    // Or you can work with it as a plain object:
    const formJson = Object.fromEntries(formData.entries());
    console.log(formJson);
  }

  return (
    <form method="post" onSubmit={handleSubmit}>
      <label>
        Post title: <input name="postTitle" defaultValue="Biking" />
      </label>
      <label>
        Edit your post:
        <textarea
          name="postContent"
          defaultValue="I really enjoyed biking yesterday!"
          rows={4}
          cols={40}
        />
      </label>
      <hr />
      <button type="reset">Reset edits</button>
      <button type="submit">Save post</button>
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

আপনার `<textarea>`-এ একটি `name` দিন, যেমন `<textarea name="postContent" />`। আপনার দেওয়া `name`-টি ফর্ম ডেটায় কী (key) হিসেবে ব্যবহৃত হবে, উদাহরণস্বরূপ `{ postContent: "Your post" }`।

</Note>

<Pitfall>

ডিফল্টভাবে একটি `<form>`-এর ভেতরের *যেকোনো* `<button>` ফর্মটি সাবমিট করে দেয়। এটি অপ্রত্যাশিত হতে পারে! আপনার নিজের কাস্টম `Button` React কম্পোনেন্ট থাকলে `<button>`-এর বদলে [`<button type="button">`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/button) রিটার্ন করার কথা বিবেচনা করুন। এরপর যে বাটনগুলো আসলেই ফর্ম সাবমিট করার কথা, সেগুলোর জন্য স্পষ্টভাবে `<button type="submit">` ব্যবহার করুন।

</Pitfall>

---

### একটি স্টেট ভ্যারিয়েবল দিয়ে টেক্সট এরিয়া নিয়ন্ত্রণ করা {/*controlling-a-text-area-with-a-state-variable*/}

`<textarea />`-এর মতো একটি টেক্সট এরিয়া *অনিয়ন্ত্রিত (uncontrolled)*। আপনি `<textarea defaultValue="Initial text" />`-এর মতো [প্রাথমিক ভ্যালু পাস করলেও](#providing-an-initial-value-for-a-text-area), আপনার JSX কেবল শুরুর ভ্যালুটি নির্ধারণ করে, এই মুহূর্তের ভ্যালু নয়।

**একটি _নিয়ন্ত্রিত (controlled)_ টেক্সট এরিয়া রেন্ডার করতে এতে `value` প্রপ পাস করুন।** React টেক্সট এরিয়াটিকে সবসময় আপনার পাস করা `value` ধরে রাখতে বাধ্য করবে। সাধারণত একটি [স্টেট ভ্যারিয়েবল](/reference/react/useState) ডিক্লেয়ার করে আপনি টেক্সট এরিয়া নিয়ন্ত্রণ করবেন:

```js {2,6,7}
function NewPost() {
  const [postContent, setPostContent] = useState(''); // Declare a state variable...
  // ...
  return (
    <textarea
      value={postContent} // ...force the input's value to match the state variable...
      onChange={e => setPostContent(e.target.value)} // ... and update the state variable on any edits!
    />
  );
}
```

প্রতিটি কী চাপার প্রতিক্রিয়ায় UI-এর কোনো অংশ রি-রেন্ডার করতে চাইলে এটি কাজে আসে।

<Sandpack>

```js
import { useState } from 'react';
import MarkdownPreview from './MarkdownPreview.js';

export default function MarkdownEditor() {
  const [postContent, setPostContent] = useState('_Hello,_ **Markdown**!');
  return (
    <>
      <label>
        Enter some markdown:
        <textarea
          value={postContent}
          onChange={e => setPostContent(e.target.value)}
        />
      </label>
      <hr />
      <MarkdownPreview markdown={postContent} />
    </>
  );
}
```

```js src/MarkdownPreview.js
import { Remarkable } from 'remarkable';

const md = new Remarkable();

export default function MarkdownPreview({ markdown }) {
  const renderedHTML = md.render(markdown);
  return <div dangerouslySetInnerHTML={{__html: renderedHTML}} />;
}
```

```json package.json
{
  "dependencies": {
    "react": "latest",
    "react-dom": "latest",
    "react-scripts": "latest",
    "remarkable": "2.0.1"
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
textarea { display: block; margin-top: 5px; margin-bottom: 10px; }
```

</Sandpack>

<Pitfall>

**আপনি যদি `onChange` ছাড়া `value` পাস করেন, তবে টেক্সট এরিয়ায় টাইপ করা অসম্ভব হয়ে পড়বে।** কোনো `value` পাস করে যখন আপনি টেক্সট এরিয়া নিয়ন্ত্রণ করেন, তখন আপনি এটিকে সবসময় ওই ভ্যালু ধরে রাখতে *বাধ্য* করেন। তাই আপনি যদি কোনো স্টেট ভ্যারিয়েবলকে `value` হিসেবে পাস করেন কিন্তু `onChange` ইভেন্ট হ্যান্ডলারের ভেতরে সিঙ্ক্রোনাসভাবে সেই স্টেট ভ্যারিয়েবল আপডেট করতে ভুলে যান, তবে প্রতিটি কী চাপার পর React টেক্সট এরিয়াটিকে আপনার নির্ধারিত `value`-এ ফিরিয়ে দেবে।

</Pitfall>

---

## সমস্যা সমাধান {/*troubleshooting*/}

### আমি টাইপ করলে আমার টেক্সট এরিয়া আপডেট হচ্ছে না {/*my-text-area-doesnt-update-when-i-type-into-it*/}

আপনি যদি `onChange` ছাড়াই `value` দিয়ে একটি টেক্সট এরিয়া রেন্ডার করেন, তবে কনসোলে একটি এরর দেখতে পাবেন:

```js
// 🔴 Bug: controlled text area with no onChange handler
<textarea value={something} />
```

<ConsoleBlock level="error">

You provided a `value` prop to a form field without an `onChange` handler. This will render a read-only field. If the field should be mutable use `defaultValue`. Otherwise, set either `onChange` or `readOnly`.

</ConsoleBlock>

এরর মেসেজটি যেমন বলছে, আপনি যদি শুধু [*প্রাথমিক* ভ্যালু নির্ধারণ করতে চান](#providing-an-initial-value-for-a-text-area), তবে এর বদলে `defaultValue` পাস করুন:

```js
// ✅ Good: uncontrolled text area with an initial value
<textarea defaultValue={something} />
```

আপনি যদি [একটি স্টেট ভ্যারিয়েবল দিয়ে এই টেক্সট এরিয়া নিয়ন্ত্রণ করতে চান](#controlling-a-text-area-with-a-state-variable), তবে একটি `onChange` হ্যান্ডলার দিন:

```js
// ✅ Good: controlled text area with onChange
<textarea value={something} onChange={e => setSomething(e.target.value)} />
```

ভ্যালুটি যদি ইচ্ছাকৃতভাবে শুধু পড়ার জন্য (read-only) হয়ে থাকে, তবে এররটি বন্ধ করতে একটি `readOnly` প্রপ যোগ করুন:

```js
// ✅ Good: readonly controlled text area without on change
<textarea value={something} readOnly={true} />
```

---

### প্রতিটি কী চাপলে আমার টেক্সট এরিয়ার কার্সর শুরুতে চলে যাচ্ছে {/*my-text-area-caret-jumps-to-the-beginning-on-every-keystroke*/}

আপনি যদি [একটি টেক্সট এরিয়া নিয়ন্ত্রণ করেন](#controlling-a-text-area-with-a-state-variable), তবে `onChange` চলাকালে DOM থেকে পাওয়া টেক্সট এরিয়ার ভ্যালু দিয়ে অবশ্যই এর স্টেট ভ্যারিয়েবল আপডেট করতে হবে।

`e.target.value` ছাড়া অন্য কিছু দিয়ে আপনি এটি আপডেট করতে পারবেন না:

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

এতেও সমস্যা না মিটলে এমন হতে পারে যে প্রতিটি কী চাপায় টেক্সট এরিয়াটি DOM থেকে সরে গিয়ে আবার যুক্ত হচ্ছে। আপনি যদি ভুলবশত প্রতিটি রি-রেন্ডারে [স্টেট রিসেট](/learn/preserving-and-resetting-state) করে ফেলেন, তবে এমনটা ঘটতে পারে। উদাহরণস্বরূপ, টেক্সট এরিয়া বা এর কোনো প্যারেন্ট প্রতিবার ভিন্ন `key` অ্যাট্রিবিউট পেলে, অথবা আপনি যদি কম্পোনেন্টের ভেতরে আরেকটি কম্পোনেন্ট ডিফাইন করেন (যা React-এ অনুমোদিত নয় এবং প্রতিটি রেন্ডারে ভেতরের কম্পোনেন্টটিকে নতুন করে মাউন্ট করায়), তবে এটি হতে পারে।

---

### আমি একটি এরর পাচ্ছি: "A component is changing an uncontrolled input to be controlled" {/*im-getting-an-error-a-component-is-changing-an-uncontrolled-input-to-be-controlled*/}


আপনি কম্পোনেন্টে একটি `value` দিলে এর পুরো জীবদ্দশাজুড়ে সেটিকে অবশ্যই স্ট্রিং থাকতে হবে।

আপনি প্রথমে `value={undefined}` এবং পরে `value="some string"` পাস করতে পারবেন না, কারণ React বুঝতে পারবে না আপনি কম্পোনেন্টটিকে অনিয়ন্ত্রিত না কি নিয়ন্ত্রিত রাখতে চান। একটি নিয়ন্ত্রিত কম্পোনেন্টে সবসময় স্ট্রিং `value` দিতে হয়, `null` বা `undefined` নয়।

আপনার `value` যদি কোনো API বা স্টেট ভ্যারিয়েবল থেকে আসে, তবে শুরুতে এটি `null` বা `undefined` থাকতে পারে। সেক্ষেত্রে শুরুতে এটিকে ফাঁকা স্ট্রিং (`''`) হিসেবে সেট করুন, অথবা `value` যেন স্ট্রিং হয় তা নিশ্চিত করতে `value={someValue ?? ''}` পাস করুন।
