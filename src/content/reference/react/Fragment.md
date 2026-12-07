---
title: <Fragment> (<>...</>)
---

<Intro>

`<Fragment>`, যেটা বেশিরভাগ সময় `<>...</>` সিনট্যাক্স ব্যবহার করে প্রকাশ করা হয়, আপনাকে একটা wrapper নোড ছাড়াই এলিমেন্ট গ্রুপ করার সুবিধা দেবে।

Fragment-এ ref-ও দেওয়া যায়। এর সাহায্যে কোনো wrapper এলিমেন্ট যোগ না করেই ভেতরের DOM নোডগুলোর সাথে কাজ করা যায়।

```js
<>
  <OneChild />
  <AnotherChild />
</>
```

</Intro>

<InlineToc />

---

## রেফারেন্স {/*reference*/}

### `<Fragment>` {/*fragment*/}

যেসব ক্ষেত্রে আপনার একটি মাত্র এলিমেন্ট লাগবে `<Fragment>` এর মধ্যে একাধিক এলিমেন্ট গ্রুপ করে wrap করে ফেলুন। `Fragment` এর মধ্যে গ্রুপ করা হলে ফলাফলে যে DOM পাওয়া যায় তার উপর কোন প্রভাব পড়ে না; গ্রুপ করা না হলে যেমন হত ঠিক তেমনি ঘটে। বেশিরভাগ ক্ষেত্রে খালি JSX ট্যাগ `<></>` কে `<Fragment></Fragment>` প্রকাশ করতে সংক্ষেপে ব্যবহার করা হয়।

#### Props {/*props*/}

- **অপশনাল** `key`: যেসব Fragment স্পষ্টভাবে `<Fragment>` সিনট্যাক্স দিয়ে ডিক্লেয়ার করা হয়, তাদের [key](/learn/rendering-lists#keeping-list-items-in-order-with-key) থাকতে পারে।
- **অপশনাল** `ref`: একটি ref অবজেক্ট (যেমন [`useRef`](/reference/react/useRef) থেকে পাওয়া) অথবা [callback ফাংশন](/reference/react-dom/components/common#ref-callback)। React ref-এর মান হিসেবে একটি `FragmentInstance` দেয়, যার মেথডগুলো দিয়ে Fragment-এর মধ্যে থাকা DOM নোডগুলোর সাথে কাজ করা যায়।

#### সতর্কতা {/*caveats*/}

- আপনি যদি একটা ফ্র্যাগমেন্টে `key` পাস করতে চান, আপনি `<>...</>` সিনট্যাক্স ব্যবহার করতে পারবেন না। আপনাকে স্পষ্টভাবে `'react'` থেকে `Fragment` ইমপোর্ট করতে হবে এবং `<Fragment key={yourKey}>...</Fragment>` রেন্ডার করতে হবে।

- যখন আপনি `<><Child /></>` থেকে `[<Child />]` রেন্ডারিং এ চলে যান বা ফিরে আসেন, অথবা `<><Child /></>` থেকে `<Child />` রেন্ডারিং এ যান এবং ফিরে আসেন React [state রিসেট](/learn/preserving-and-resetting-state) করে না। এটা শুধুমাত্র এক স্তর গভীরে কাজ করেঃ উদাহরণস্বরূপ, `<><><Child /></></>` থেকে `<Child />` এ গেলে state রিসেট হয়। সুনির্দিষ্ট semantics দেখুন [এখানে।](https://gist.github.com/clemmy/b3ef00f9507909429d8aa0d3ee4f986b)

* কোনো Fragment-এ `ref` দিতে চাইলে `<>...</>` সিনট্যাক্স ব্যবহার করতে পারবেন না। `'react'` থেকে সরাসরি `Fragment` ইমপোর্ট করে `<Fragment ref={yourRef}>...</Fragment>` রেন্ডার করতে হবে।

---

### `FragmentInstance` {/*fragmentinstance*/}

কোনো Fragment-এ `ref` দিলে React একটি `FragmentInstance` অবজেক্ট দেয়। এর মেথডগুলো দিয়ে Fragment-এর প্রথম স্তরের DOM চাইল্ড নোডগুলোর সাথে কাজ করা যায়।

* [`addEventListener`](#addeventlistener) এবং [`removeEventListener`](#removeeventlistener) প্রথম স্তরের সব DOM চাইল্ড নোডের ইভেন্ট লিসেনার পরিচালনা করে।
* [`dispatchEvent`](#dispatchevent) Fragment-এ একটি ইভেন্ট পাঠায়, যা প্যারেন্ট DOM নোড পর্যন্ত বাবল করতে পারে।
* [`focus`](#focus), [`focusLast`](#focuslast), এবং [`blur`](#blur) সব নেস্টেড চাইল্ড নোডে depth-first ক্রমে ফোকাস পরিচালনা করে।
* [`observeUsing`](#observeusing) এবং [`unobserveUsing`](#unobserveusing) দিয়ে `IntersectionObserver` বা `ResizeObserver` ইনস্ট্যান্স যুক্ত করা বা সরানো যায়।
* [`getClientRects`](#getclientrects) প্রথম স্তরের সব DOM চাইল্ড নোডের সীমানার আয়তক্ষেত্র রিটার্ন করে।
* [`getRootNode`](#getrootnode) Fragment-এর প্যারেন্টের রুট নোড রিটার্ন করে।
* [`compareDocumentPosition`](#comparedocumentposition) অন্য একটি নোডের সাথে Fragment-এর অবস্থান তুলনা করে।
* [`scrollIntoView`](#scrollintoview) Fragment-এর চাইল্ড নোডগুলোকে স্ক্রল করে দৃশ্যমান অংশে আনে।

---

#### `addEventListener(type, listener, options?)` {/*addeventlistener*/}

Fragment-এর প্রথম স্তরের সব DOM চাইল্ড নোডে একটি ইভেন্ট লিসেনার যোগ করে।

```js
fragmentRef.current.addEventListener('click', handleClick);
```

##### প্যারামিটার {/*addeventlistener-parameters*/}

* `type`: যে ধরনের ইভেন্ট শুনবেন, সেটি বোঝানোর একটি স্ট্রিং (যেমন `'click'`, `'focus'`)।
* `listener`: ইভেন্ট হ্যান্ডলার ফাংশন।
* **অপশনাল** `options`: [DOM-এর `addEventListener` API-এর](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener) মতো একটি অপশন অবজেক্ট অথবা capture নির্ধারণের জন্য একটি বুলিয়ান।

##### রিটার্ন {/*addeventlistener-returns*/}

`addEventListener` কিছু রিটার্ন করে না (`undefined`)।

---

#### `removeEventListener(type, listener, options?)` {/*removeeventlistener*/}

Fragment-এর প্রথম স্তরের সব DOM চাইল্ড নোড থেকে একটি ইভেন্ট লিসেনার সরিয়ে দেয়।

```js
fragmentRef.current.removeEventListener('click', handleClick);
```

##### প্যারামিটার {/*removeeventlistener-parameters*/}

* `type`: ইভেন্টের ধরন বোঝানোর স্ট্রিং।
* `listener`: যে ইভেন্ট হ্যান্ডলার ফাংশনটি সরাবেন।
* **অপশনাল** `options`: [DOM-এর `removeEventListener` API-এর](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/removeEventListener) মতো একটি অপশন অবজেক্ট অথবা বুলিয়ান।

##### রিটার্ন {/*removeeventlistener-returns*/}

`removeEventListener` কিছু রিটার্ন করে না (`undefined`)।

---

#### `dispatchEvent(event)` {/*dispatchevent*/}

Fragment-এ একটি ইভেন্ট পাঠায়। এতে যুক্ত ইভেন্ট লিসেনারগুলো কল হয় এবং ইভেন্টটি Fragment-এর প্যারেন্ট DOM নোড পর্যন্ত বাবল করতে পারে।

```js
fragmentRef.current.dispatchEvent(new Event('custom', { bubbles: true }));
```

##### প্যারামিটার {/*dispatchevent-parameters*/}

* `event`: পাঠানোর জন্য একটি [`Event`](https://developer.mozilla.org/en-US/docs/Web/API/Event) অবজেক্ট। `bubbles`-এর মান `true` হলে ইভেন্টটি Fragment-এর প্যারেন্ট DOM নোড পর্যন্ত বাবল করে।

##### রিটার্ন {/*dispatchevent-returns*/}

ইভেন্ট বাতিল না হলে `true`, আর `preventDefault()` কল করা হলে `false`।

---

#### `focus(options?)` {/*focus*/}

Fragment-এ ফোকাস করা যায় এমন প্রথম DOM নোডে ফোকাস করে। কোনো DOM এলিমেন্টে `element.focus()` কল করার মতো নয়; এই মেথডটি উপযুক্ত এলিমেন্ট না পাওয়া পর্যন্ত *সব* নেস্টেড চাইল্ড নোডে depth-first ক্রমে খোঁজে। খোঁজটি এলিমেন্টটি নিজে বা তার সরাসরি চাইল্ড নোডে সীমাবদ্ধ থাকে না।

```js
fragmentRef.current.focus();
```

##### প্যারামিটার {/*focus-parameters*/}

* **অপশনাল** `options`: একটি [`FocusOptions`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/focus#options) অবজেক্ট (যেমন `{ preventScroll: true }`)।

##### রিটার্ন {/*focus-returns*/}

`focus` কিছু রিটার্ন করে না (`undefined`)।

---

#### `focusLast(options?)` {/*focuslast*/}

Fragment-এ ফোকাস করা যায় এমন শেষ DOM নোডে ফোকাস করে। নেস্টেড চাইল্ড নোডগুলো depth-first ক্রমে খুঁজে তারপর বিপরীত ক্রমে দেখে।

```js
fragmentRef.current.focusLast();
```

##### প্যারামিটার {/*focuslast-parameters*/}

* **অপশনাল** `options`: একটি [`FocusOptions`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/focus#options) অবজেক্ট।

##### রিটার্ন {/*focuslast-returns*/}

`focusLast` কিছু রিটার্ন করে না (`undefined`)।

---

#### `blur()` {/*blur*/}

সক্রিয় এলিমেন্টটি Fragment-এর ভেতরে থাকলে সেটি থেকে ফোকাস সরিয়ে দেয়। `document.activeElement` Fragment-এর ভেতরে না থাকলে `blur` কিছুই করে না।

```js
fragmentRef.current.blur();
```

##### রিটার্ন {/*blur-returns*/}

`blur` কিছু রিটার্ন করে না (`undefined`)।

---

#### `observeUsing(observer)` {/*observeusing*/}

দেওয়া observer দিয়ে Fragment-এর প্রথম স্তরের সব DOM চাইল্ড নোড পর্যবেক্ষণ শুরু করে।

```js
const observer = new IntersectionObserver(callback, options);
fragmentRef.current.observeUsing(observer);
```

##### প্যারামিটার {/*observeusing-parameters*/}

* `observer`: একটি [`IntersectionObserver`](https://developer.mozilla.org/en-US/docs/Web/API/IntersectionObserver) বা [`ResizeObserver`](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver) ইনস্ট্যান্স।

##### রিটার্ন {/*observeusing-returns*/}

`observeUsing` কিছু রিটার্ন করে না (`undefined`)।

---

#### `unobserveUsing(observer)` {/*unobserveusing*/}

দেওয়া observer দিয়ে Fragment-এর DOM চাইল্ড নোডগুলো পর্যবেক্ষণ বন্ধ করে।

```js
fragmentRef.current.unobserveUsing(observer);
```

##### প্যারামিটার {/*unobserveusing-parameters*/}

* `observer`: আগে [`observeUsing`](#observeusing)-এ দেওয়া একই `IntersectionObserver` বা `ResizeObserver` ইনস্ট্যান্স।

##### রিটার্ন {/*unobserveusing-returns*/}

`unobserveUsing` কিছু রিটার্ন করে না (`undefined`)।

---

#### `getClientRects()` {/*getclientrects*/}

প্রথম স্তরের সব DOM চাইল্ড নোডের সীমানার আয়তক্ষেত্র বোঝাতে [`DOMRect`](https://developer.mozilla.org/en-US/docs/Web/API/DOMRect) অবজেক্টের একটি ফ্ল্যাট অ্যারে রিটার্ন করে।

```js
const rects = fragmentRef.current.getClientRects();
```

##### রিটার্ন {/*getclientrects-returns*/}

সব চাইল্ড নোডের সীমানার আয়তক্ষেত্র নিয়ে একটি `Array<DOMRect>`।

---

#### `getRootNode(options?)` {/*getrootnode*/}

[`Node.getRootNode()`](https://developer.mozilla.org/en-US/docs/Web/API/Node/getRootNode)-এর মতোই Fragment-এর প্যারেন্ট DOM নোডটি যে রুট নোডের মধ্যে আছে, সেটি রিটার্ন করে।

```js
const root = fragmentRef.current.getRootNode();
```

##### প্যারামিটার {/*getrootnode-parameters*/}

* **অপশনাল** `options`: [DOM-এর `getRootNode` API-এর](https://developer.mozilla.org/en-US/docs/Web/API/Node/getRootNode#options) মতো `composed` নামের একটি বুলিয়ান প্রপার্টিসহ অবজেক্ট।

##### রিটার্ন {/*getrootnode-returns*/}

একটি `Document` বা `ShadowRoot` রিটার্ন করে। প্যারেন্ট DOM নোড না থাকলে `FragmentInstance` নিজেই রিটার্ন হয়।

---

#### `compareDocumentPosition(otherNode)` {/*comparedocumentposition*/}

অন্য একটি নোডের সাথে ডকুমেন্টে Fragment-এর অবস্থান তুলনা করে এবং [`Node.compareDocumentPosition()`](https://developer.mozilla.org/en-US/docs/Web/API/Node/compareDocumentPosition)-এর মতো একটি বিটমাস্ক রিটার্ন করে।

```js
const position = fragmentRef.current.compareDocumentPosition(otherElement);
```

##### প্যারামিটার {/*comparedocumentposition-parameters*/}

* `otherNode`: যে DOM নোডের সাথে তুলনা করবেন।

##### রিটার্ন {/*comparedocumentposition-returns*/}

[অবস্থান নির্দেশক ফ্ল্যাগগুলোর](https://developer.mozilla.org/en-US/docs/Web/API/Node/compareDocumentPosition#return_value) একটি বিটমাস্ক। খালি Fragment এবং যেসব Fragment-এর চাইল্ড নোড [portal](/reference/react-dom/createPortal) দিয়ে রেন্ডার হয়, সেগুলোর ফলাফলে `Node.DOCUMENT_POSITION_IMPLEMENTATION_SPECIFIC` থাকে।

---

#### `scrollIntoView(alignToTop?)` {/*scrollintoview*/}

Fragment-এর চাইল্ড নোডগুলোকে স্ক্রল করে দৃশ্যমান অংশে আনে। `alignToTop`-এর মান `true` হলে বা সেটি বাদ দিলে প্রথম চাইল্ড নোডকে স্ক্রলযোগ্য অ্যানসেস্টর এলিমেন্টের ওপরের প্রান্তে আনে। `alignToTop`-এর মান `false` হলে শেষ চাইল্ড নোডকে নিচের প্রান্তে আনে।

```js
fragmentRef.current.scrollIntoView();
```

##### প্যারামিটার {/*scrollintoview-parameters*/}

* **অপশনাল** `alignToTop`: একটি বুলিয়ান। মান `true` (ডিফল্ট) হলে প্রথম চাইল্ড নোডকে স্ক্রলযোগ্য অংশের ওপরের প্রান্তে আনে। `false` হলে শেষ চাইল্ড নোডকে নিচের প্রান্তে আনে। [`Element.scrollIntoView()`](https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollIntoView)-এর মতো নয়, এই মেথড `ScrollIntoViewOptions` অবজেক্ট গ্রহণ করে না।

##### রিটার্ন {/*scrollintoview-returns*/}

`scrollIntoView` কিছু রিটার্ন করে না (`undefined`)।

##### সতর্কতা {/*scrollintoview-caveats*/}

* `scrollIntoView` কোনো অপশন অবজেক্ট নেয় না। অবজেক্ট দিলে একটি এরর হয়। এর বদলে `alignToTop` বুলিয়ান ব্যবহার করুন।
* Fragment-এর কোনো চাইল্ড নোড না থাকলে `scrollIntoView` বিকল্প হিসেবে সবচেয়ে কাছের সিবলিং বা প্যারেন্ট নোডকে স্ক্রল করে দৃশ্যমান অংশে আনে।

---

#### `FragmentInstance` ব্যবহারে সতর্কতা {/*fragmentinstance-caveats*/}

* চাইল্ড নোডে কাজ করে এমন মেথডগুলো (যেমন `addEventListener`, `observeUsing`, এবং `getClientRects`) Fragment-এর *প্রথম স্তরের হোস্ট (DOM) চাইল্ড নোডগুলোতে* কাজ করে। অন্য কোনো DOM এলিমেন্টের ভেতরে নেস্টেড চাইল্ড নোডে এগুলো সরাসরি কাজ করে না।
* `focus` এবং `focusLast` ফোকাস করা যায় এমন এলিমেন্ট খুঁজতে নেস্টেড চাইল্ড নোডগুলো depth-first ক্রমে দেখে। ইভেন্ট ও observer মেথডগুলো কেবল প্রথম স্তরের হোস্ট চাইল্ড নোডে কাজ করে।
* `observeUsing` টেক্সট নোডে কাজ করে না। Fragment-এর মধ্যে শুধু টেক্সট চাইল্ড নোড থাকলে React ডেভেলপমেন্টে একটি সতর্কতা লগ করে।
* [`<Activity>`](/reference/react/Activity) দিয়ে লুকানো ট্রিতে React `addEventListener` দিয়ে যোগ করা ইভেন্ট লিসেনার প্রয়োগ করে না। কোনো `Activity` বাউন্ডারি লুকানো থেকে দৃশ্যমান হলে লিসেনারগুলো নিজে থেকেই প্রয়োগ হয়।
* `ref` দেওয়া কোনো Fragment-এর প্রথম স্তরের প্রতিটি DOM চাইল্ড নোডে `reactFragments` প্রপার্টি থাকে। এটি একটি `Set<FragmentInstance>`, যেখানে এলিমেন্টটির সাথে যুক্ত সব Fragment ইনস্ট্যান্স থাকে। এভাবে একাধিক Fragment-এর জন্য [একটি শেয়ার করা observer ক্যাশ করে রাখা](#caching-global-intersection-observer) যায়।

---

## ব্যবহার {/*usage*/}

### একাধিক এলিমেন্ট রিটার্নিং {/*returning-multiple-elements*/}

একাধিক এলিমেন্ট গ্রুপ করতে `Fragment` বা সমার্থক `<>...</>` সিনট্যাক্স ব্যবহার করুন। এমন যেকোন জায়গা যেখানে একটি এলিমেন্ট যেতে পারে সেখানে আপনি একাধিক এলিমেন্ট রাখার জন্য এটা ব্যবহার করতে পারেন। উদাহরণস্বরূপ, একটা কম্পোনেন্ট শুধুমাত্র একটি এলিমেন্ট রিটার্ন করতে পারে, কিন্তু ফ্র্যাগমেন্ট ব্যবহার করে আপনি একাধিক এলিমেন্টকে একসাথে করে গ্রুপ হিসেবে রিটার্ন করতে পারেনঃ

```js {3,6}
function Post() {
  return (
    <>
      <PostTitle />
      <PostBody />
    </>
  );
}
```

ফ্র্যাগমেন্ট কাজে লাগে কারণ ফ্র্যাগমেন্টে এলিমেন্ট গ্রুপ করলে সেটা লেআউট বা স্টাইলে কোন প্রভাব ফেলে না, যে সুবিধাটা আপনি DOM এলিমেন্টের মত অন্য একটা কনটেইনারে এলিমেন্টগুলো wrap করলে পেতেন না। আপনি যদি ব্রাউজার টুল ব্যবহার করে এই উদাহরণটি inspect করেন, দেখবেন যে সব `<h1>` এবং `<article>` DOM নোডকে sibling হিসেবে দেখায়। তাদের ঘিরে কোন wrapper দেখবেন নাঃ

<Sandpack>

```js
export default function Blog() {
  return (
    <>
      <Post title="An update" body="It's been a while since I posted..." />
      <Post title="My new blog" body="I am starting a new blog!" />
    </>
  )
}

function Post({ title, body }) {
  return (
    <>
      <PostTitle title={title} />
      <PostBody body={body} />
    </>
  );
}

function PostTitle({ title }) {
  return <h1>{title}</h1>
}

function PostBody({ body }) {
  return (
    <article>
      <p>{body}</p>
    </article>
  );
}
```

</Sandpack>

<DeepDive>

#### বিশেষ সিনট্যাক্স ব্যবহার না করে কীভাবে একটি ফ্র্যাগমেন্ট লিখতে হয়? {/*how-to-write-a-fragment-without-the-special-syntax*/}

উপরের এই উদাহরণটি React থেকে `Fragment` ইমপোর্ট করার মতই কাজ করবেঃ

```js {1,5,8}
import { Fragment } from 'react';

function Post() {
  return (
    <Fragment>
      <PostTitle />
      <PostBody />
    </Fragment>
  );
}
```

সাধারণত আপনার এর দরকার পড়বে না যদি না আপনার [`Fragment` এ একটা `key` পাস করার](#rendering-a-list-of-fragments) প্রয়োজন পড়ে।

</DeepDive>

---

### একটি ভ্যারিয়েবলে একাধিক এলিমেন্ট এসাইনিং {/*assigning-multiple-elements-to-a-variable*/}

অন্য যেকোন এলিমেন্টের মত, আপনি ফ্র্যাগমেন্ট এলিমেন্ট ভ্যারিয়েবলে এসাইন করতে পারবেন, prop হিসেবে পাস করতে পারবেন, এবং আরো যা যা করা যায় করতে পারবেনঃ

```js
function CloseDialog() {
  const buttons = (
    <>
      <OKButton />
      <CancelButton />
    </>
  );
  return (
    <AlertDialog buttons={buttons}>
      Are you sure you want to leave this page?
    </AlertDialog>
  );
}
```

---

### টেক্সটের সাথে এলিমেন্ট এর গ্রুপিং {/*grouping-elements-with-text*/}

আপনি কম্পোনেন্টের সাথে টেক্সট গ্রুপ করতে চাইলে `Fragment` ব্যবহার করতে পারেনঃ

```js
function DateRangePicker({ start, end }) {
  return (
    <>
      From
      <DatePicker date={start} />
      to
      <DatePicker date={end} />
    </>
  );
}
```

---

### ফ্র্যাগমেন্টের একটা তালিকার রেন্ডার {/*rendering-a-list-of-fragments*/}

এখানে এমন একটা অবস্থা দেখা যাচ্ছে যেখানে আপনাকে `<></>` এর জায়গায় স্পষ্টভাবে `Fragment` সিনট্যাক্স ব্যবহার করতে হবে। যখন আপনি [একটা লুপে একাধিক এলিমেন্ট রেন্ডার করছেন](/learn/rendering-lists), আপনাকে প্রতি এলিমেন্টের জন্য একটি `key` ঠিক করে দিতে হবে। যদি লুপের মধ্যকার এলিমেন্টগুলা ফ্র্যাগমেন্ট হয়, আপনাকে `key` এট্রিবিউট দেবার জন্য সাধারণ JSX এলিমেন্ট সিনট্যাক্স ব্যবহার করতে হবেঃ

```js {3,6}
function Blog() {
  return posts.map(post =>
    <Fragment key={post.id}>
      <PostTitle title={post.title} />
      <PostBody body={post.body} />
    </Fragment>
  );
}
```

আপনি DOM এ inspect করে দেখতে পারেন ফ্র্যাগমেন্ট চিলড্রেন এর আসে পাশে কোন wrapper এলিমেন্ট নেইঃ

<Sandpack>

```js
import { Fragment } from 'react';

const posts = [
  { id: 1, title: 'An update', body: "It's been a while since I posted..." },
  { id: 2, title: 'My new blog', body: 'I am starting a new blog!' }
];

export default function Blog() {
  return posts.map(post =>
    <Fragment key={post.id}>
      <PostTitle title={post.title} />
      <PostBody body={post.body} />
    </Fragment>
  );
}

function PostTitle({ title }) {
  return <h1>{title}</h1>
}

function PostBody({ body }) {
  return (
    <article>
      <p>{body}</p>
    </article>
  );
}
```

</Sandpack>

---

### wrapper এলিমেন্ট ছাড়াই ইভেন্ট লিসেনার যোগ করা {/*adding-event-listeners-without-wrapper*/}

Fragment-এর `ref` দিয়ে wrapper DOM নোড যোগ না করেই একদল এলিমেন্টে ইভেন্ট লিসেনার যোগ করা যায়। লিসেনার যোগ করতে এবং পরে সরাতে একটি [ref কলব্যাক](/reference/react-dom/components/common#ref-callback) ব্যবহার করুন:

<Sandpack>

```js
import { Fragment, useState, useRef, useEffect } from 'react';

function ClickableFragment({ children, onClick }) {
  const fragmentRef = useRef(null);
  useEffect(() => {
    const fragmentInstance = fragmentRef.current;
    if (fragmentInstance === null) {
      return;
    }
    fragmentInstance.addEventListener('click', onClick);
    return () => {
      fragmentInstance.removeEventListener(
        'click',
        onClick
      );
    };
  }, [onClick])
  return (
    <Fragment ref={fragmentRef}>
      {children}
    </Fragment>
  );
}

export default function App() {
  const [clicks, setClicks] = useState(0);

  return (
    <>
      <p>Total clicks: {clicks}</p>
      <ClickableFragment onClick={() => {
        setClicks(c => c + 1);
      }}>
        <button>Button A</button>
        <button>Button B</button>
        <button>Button C</button>
      </ClickableFragment>
    </>
  );
}
```

```json package.json hidden
{
  "dependencies": {
    "react": "19.3.0-canary-f1f7ed2a-20260904",
    "react-dom": "19.3.0-canary-f1f7ed2a-20260904",
    "react-scripts": "latest"
  }
}
```

</Sandpack>

`addEventListener` কলটি Fragment-এর প্রথম স্তরের সব DOM চাইল্ড নোডে লিসেনার যোগ করে। চাইল্ড নোড যোগ বা সরানো হলে `FragmentInstance` নিজে থেকেই সেই নোডে লিসেনার যোগ করে বা সরিয়ে দেয়।

<DeepDive>

#### Fragment-এর ref কোন চাইল্ড নোডগুলোতে কাজ করে? {/*which-children-does-a-fragment-ref-target*/}

Fragment-এর **প্রথম স্তরের হোস্ট (DOM) চাইল্ড নোডগুলোতে** একটি `FragmentInstance` কাজ করে। এই ট্রিটি দেখুন:

```js
<Fragment ref={ref}>
  <div id="A" />
  <Wrapper>
    <div id="B">
      <div id="C" />
    </div>
  </Wrapper>
  <div id="D" />
</Fragment>
```

`Wrapper` একটি React কম্পোনেন্ট, তাই `FragmentInstance` এর ভেতরে DOM নোড খোঁজে। এখানে `A`, `B`, এবং `D`-তে কাজ করে। `C`-তে কাজ করে না, কারণ সেটি `B` DOM এলিমেন্টের ভেতরে আছে।

`addEventListener`, `observeUsing`, এবং `getClientRects`-এর মতো মেথডগুলো প্রথম স্তরের এই DOM চাইল্ড নোডগুলোতে কাজ করে। `focus` ও `focusLast` ফোকাস করা যায় এমন এলিমেন্ট খুঁজতে *সব* নেস্টেড চাইল্ড নোড depth-first ক্রমে দেখে।

</DeepDive>

---

### একদল এলিমেন্টের মধ্যে ফোকাস পরিচালনা করা {/*managing-focus-across-elements*/}

Fragment-এর `ref` থেকে `focus`, `focusLast`, এবং `blur` মেথড পাওয়া যায়। এগুলো Fragment-এর ভেতরের সব DOM নোডে কাজ করে:

<Sandpack>

```js
import { Fragment, useRef } from 'react';

function FormFields({ children }) {
  const fragmentRef = useRef(null);

  return (
    <>
      <div className="buttons">
        <button onClick={() => {
          fragmentRef.current.focus();
        }}>
          Focus first
        </button>
        <button onClick={() => {
          fragmentRef.current.focusLast();
        }}>
          Focus last
        </button>
        <button onClick={() => {
          fragmentRef.current.blur();
        }}>
          Blur
        </button>
      </div>
      <Fragment ref={fragmentRef}>
        {children}
      </Fragment>
    </>
  );
}

// Even though the inputs are deeply nested,
// focus() searches depth-first to find them.
export default function App() {
  return (
    <FormFields>
      <fieldset>
        <legend>Shipping</legend>
        <label>
          Street: <input name="street" />
        </label>
        <label>
          City: <input name="city" />
        </label>
      </fieldset>
    </FormFields>
  );
}
```

```css
.buttons {
  display: flex;
  gap: 8px;
  margin-bottom: 10px;
}

label {
  display: inline-block;
}
```

```json package.json hidden
{
  "dependencies": {
    "react": "19.3.0-canary-f1f7ed2a-20260904",
    "react-dom": "19.3.0-canary-f1f7ed2a-20260904",
    "react-scripts": "latest"
  }
}
```

</Sandpack>

`focus()` কল করলে `street` ইনপুটে ফোকাস পড়ে, যদিও সেটি একটি `<fieldset>` ও `<label>`-এর ভেতরে আছে। `focus()` শুধু Fragment-এর সরাসরি চাইল্ড নোডে সীমাবদ্ধ না থেকে সব নেস্টেড চাইল্ড নোড depth-first ক্রমে খোঁজে। `focusLast()` বিপরীত ক্রমে একই কাজ করে। বর্তমানে ফোকাস করা এলিমেন্টটি Fragment-এর ভেতরে থাকলে `blur()` সেটি থেকে ফোকাস সরিয়ে দেয়।

---

### একদল এলিমেন্টকে স্ক্রল করে দৃশ্যমান অংশে আনা {/*scrolling-group-into-view*/}

wrapper এলিমেন্ট ছাড়াই Fragment-এর চাইল্ড নোডগুলোকে স্ক্রল করে দৃশ্যমান অংশে আনতে `scrollIntoView` ব্যবহার করুন। প্রথম চাইল্ড নোডকে ওপরের প্রান্তে আনতে `true` দিন (অথবা আর্গুমেন্টটি বাদ দিন)। শেষ চাইল্ড নোডকে নিচের প্রান্তে আনতে `false` দিন:

<Sandpack>

```js
import { Fragment, useRef } from 'react';

function ScrollableSection({ children }) {
  const fragmentRef = useRef(null);

  return (
    <>
      <div className="buttons">
        <button onClick={() => {
          fragmentRef.current.scrollIntoView();
        }}>
          Scroll to top
        </button>
        <button onClick={() => {
          fragmentRef.current.scrollIntoView(false);
        }}>
          Scroll to bottom
        </button>
      </div>
      <div className="container">
        <Fragment ref={fragmentRef}>
          {children}
        </Fragment>
      </div>
    </>
  );
}

const items = [];
for (let i = 1; i <= 25; i++) {
  items.push('Item ' + i);
}

export default function App() {
  return (
    <ScrollableSection>
      <h3>Section Start</h3>
      {items.map((item) => (
        <p key={item}>{item}</p>
      ))}
      <h3>Section End</h3>
    </ScrollableSection>
  );
}
```

```css
.buttons {
  display: flex;
  gap: 8px;
  margin-bottom: 10px;
}

.container {
  height: 200px;
  overflow-y: auto;
  border: 2px solid #c4c4c4;
  border-radius: 4px;
  padding: 10px;
}

h3 {
  margin: 4px 0;
  /* Padding to handle offset of global sticky nav when scrolling for example */
  padding-top: 4em;
  color: #1a73e8;
}

p {
  margin: 4px 0;
}
```

```json package.json hidden
{
  "dependencies": {
    "react": "19.3.0-canary-f1f7ed2a-20260904",
    "react-dom": "19.3.0-canary-f1f7ed2a-20260904",
    "react-scripts": "latest"
  }
}
```

</Sandpack>

---

### wrapper এলিমেন্ট ছাড়াই দৃশ্যমানতা পর্যবেক্ষণ করা {/*observing-visibility-without-wrapper*/}

Fragment-এর প্রথম স্তরের সব DOM চাইল্ড নোডে একটি `IntersectionObserver` যুক্ত করতে `observeUsing` ব্যবহার করুন। এতে চাইল্ড কম্পোনেন্ট থেকে `ref` প্রকাশ করা বা wrapper এলিমেন্ট যোগ করা ছাড়াই দৃশ্যমানতা পর্যবেক্ষণ করতে পারবেন:

<Sandpack>

```js
import {
  Fragment,
  useRef,
  useLayoutEffect,
  useState,
} from 'react';
import Card from './Card';

function VisibleGroup({ onVisibilityChange, children }) {
  const fragmentRef = useRef(null);

  useLayoutEffect(() => {
    const visibleElements = new Set();
    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach(e => {
          if (e.isIntersecting) {
            visibleElements.add(e.target);
          } else {
            visibleElements.delete(e.target);
          }
        });
        onVisibilityChange(visibleElements.size > 0);
      }
    );
    const fragmentInstance = fragmentRef.current;
    fragmentInstance.observeUsing(observer);
    return () => {
      fragmentInstance.unobserveUsing(observer);
    };
  }, [onVisibilityChange]);

  return (
    <Fragment ref={fragmentRef}>
      {children}
    </Fragment>
  );
}

export default function App() {
  const [isVisible, setIsVisible] = useState(true);

  return (
    <div className={isVisible ? 'page visible' : 'page'}>
      <div className="filler">Scroll down</div>
      <VisibleGroup onVisibilityChange={setIsVisible}>
        <Card title="First section" />
        <Card title="Second section" />
      </VisibleGroup>
      <div className="filler">Scroll up</div>
    </div>
  );
}
```

```css
.page {
  transition: background 0.3s;
}

.page.visible {
  background: #d4edda;
}

.filler {
  height: 500px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #aaa;
  font-size: 14px;
}

.card {
  padding: 16px;
  background: white;
  border: 1px solid #ddd;
  border-radius: 8px;
  margin: 8px 16px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.08);
  font-weight: 600;
  font-size: 14px;
}
```

```js src/Card.js hidden
export default function Card({ title }) {
  return <div className="card">{title}</div>;
}
```

```json package.json hidden
{
  "dependencies": {
    "react": "19.3.0-canary-f1f7ed2a-20260904",
    "react-dom": "19.3.0-canary-f1f7ed2a-20260904",
    "react-scripts": "latest"
  }
}
```

</Sandpack>

---

### একটি গ্লোবাল IntersectionObserver ক্যাশ করে রাখা {/*caching-global-intersection-observer*/}

অনেক observer থাকা সাইটের পারফরম্যান্স উন্নত করার একটি প্রচলিত উপায় হলো প্রতিটি কনফিগারেশনের জন্য একটি IntersectionObserver শেয়ার করা। কোন এলিমেন্টটি intersect করেছে, তার ভিত্তিতে observer-এর এন্ট্রিগুলো সঠিক কলব্যাকে পাঠানো হয়। Fragment-এর `ref`-এ `reactFragments` প্রপার্টি দিয়ে একই পদ্ধতি ব্যবহার করতে পারবেন।

`ref` দেওয়া কোনো Fragment-এর প্রথম স্তরের প্রতিটি DOM চাইল্ড নোডে `reactFragments` প্রপার্টি থাকে। এটি একটি `Set`, যাতে ওই এলিমেন্টটি ধারণ করে এমন `FragmentInstance` অবজেক্টগুলো থাকে। শেয়ার করা observer চালু হলে এখান থেকে খুঁজে নিতে পারবেন, intersect করা এলিমেন্টটি কোন `FragmentInstance`-এর অন্তর্ভুক্ত এবং কোন কলব্যাক চালাতে হবে।

<Sandpack>

```js src/App.js active
import { useState, useCallback } from 'react';
import ObservedGroup from './ObservedGroup';
import Card from './Card';

export default function App() {
  const [bgColor, setBgColor] = useState(null);

  const onGreen = useCallback((entry) => {
    if (entry.isIntersecting) {
      setBgColor('#d4edda');
    }
  }, []);

  const onBlue = useCallback((entry) => {
    if (entry.isIntersecting) {
      setBgColor('#cce5ff');
    }
  }, []);

  return (
    <div className="page" style={{
      background: bgColor || 'white',
    }}>
      <div className="filler">Scroll down</div>
      <ObservedGroup onIntersection={onGreen}>
        <Card title="Green section" className="green" />
      </ObservedGroup>
      <div className="filler" />
      <ObservedGroup onIntersection={onBlue}>
        <Card title="Blue section" className="blue" />
      </ObservedGroup>
      <div className="filler">Scroll up</div>
    </div>
  );
}
```

```js src/ObservedGroup.js
import {
  Fragment,
  useRef,
  useLayoutEffect,
} from 'react';

const callbackMap = new WeakMap();
const observerCache = new Map();

function getOptionsKey(options) {
  const root = options?.root ?? null;
  const rootMargin = options?.rootMargin ?? '0px';
  const threshold = options?.threshold ?? 0;
  return `${rootMargin}|${threshold}`;
}

function getSharedObserver(
  fragmentInstance,
  onIntersection,
  options,
) {
  // Register this callback for the
  // fragment instance.
  const existing =
    callbackMap.get(fragmentInstance);
  callbackMap.set(
    fragmentInstance,
    existing
      ? [...existing, onIntersection]
      : [onIntersection],
  );

  const key = getOptionsKey(options);
  if (observerCache.has(key)) {
    return observerCache.get(key);
  }

  const observer = new IntersectionObserver(
    (entries) => {
      for (const entry of entries) {
        // Look up which FragmentInstances own
        // this element.
        const fragmentInstances =
          entry.target.reactFragments;
        if (fragmentInstances) {
          for (const inst of fragmentInstances) {
            const callbacks =
              callbackMap.get(inst) || [];
            callbacks.forEach(cb => cb(entry));
          }
        }
      }
    },
    options,
  );

  observerCache.set(key, observer);
  return observer;
}

export default function ObservedGroup({
  onIntersection,
  options,
  children,
}) {
  const fragmentRef = useRef(null);

  useLayoutEffect(() => {
    const fragmentInstance = fragmentRef.current;
    const observer = getSharedObserver(
      fragmentInstance,
      onIntersection,
      options,
    );
    fragmentInstance.observeUsing(observer);
    return () => {
      fragmentInstance.unobserveUsing(observer);
      callbackMap.delete(fragmentInstance);
    };
  }, [onIntersection, options]);

  return (
    <Fragment ref={fragmentRef}>
      {children}
    </Fragment>
  );
}
```

```css
.page {
  transition: background 0.3s;
}

.filler {
  height: 500px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #aaa;
  font-size: 14px;
}

.card {
  padding: 16px;
  background: white;
  border: 1px solid #ddd;
  border-radius: 8px;
  margin: 0 16px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.08);
  font-weight: 600;
  font-size: 14px;
}

.card.green {
  border-left: 3px solid #28a745;
}

.card.blue {
  border-left: 3px solid #007bff;
}
```

```js src/Card.js hidden
export default function Card({ title, className }) {
  return <div className={'card' + (className ? ' ' + className : '')}>{title}</div>;
}
```

```json package.json hidden
{
  "dependencies": {
    "react": "19.3.0-canary-f1f7ed2a-20260904",
    "react-dom": "19.3.0-canary-f1f7ed2a-20260904",
    "react-scripts": "latest"
  }
}
```

</Sandpack>

একই অপশন ব্যবহার করা একাধিক `ObservedGroup` কম্পোনেন্ট একটি `IntersectionObserver` শেয়ার করে। যেকোনো সেকশন স্ক্রল করে দৃশ্যমান অংশে এলে শেয়ার করা observer চালু হয় এবং `reactFragments` ব্যবহার করে এন্ট্রিটি সঠিক কলব্যাকে পাঠায়।
