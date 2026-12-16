---
title: "সাধারণ কম্পোনেন্ট (যেমন <div>)"
---

<Intro>

সকল বিল্ট-ইন ব্রাউজার কম্পোনেন্ট, যেমন [`<div>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/div), কিছু সাধারণ প্রপ ও ইভেন্ট সাপোর্ট করে।

</Intro>

<InlineToc />

---

## রেফারেন্স {/*reference*/}

### সাধারণ কম্পোনেন্ট (যেমন `<div>`) {/*common*/}

```js
<div className="wrapper">Some content</div>
```

[নিচে আরও উদাহরণ দেখুন।](#usage)

#### প্রপস {/*common-props*/}

সকল বিল্ট-ইন কম্পোনেন্ট এই বিশেষ React প্রপগুলো সাপোর্ট করে:

* `children`: একটি React নোড (একটি এলিমেন্ট, স্ট্রিং, সংখ্যা, [একটি পোর্টাল](/reference/react-dom/createPortal), `null`, `undefined` ও বুলিয়ানের মতো ফাঁকা নোড, অথবা অন্যান্য React নোডের একটি অ্যারে)। এটি কম্পোনেন্টের ভেতরের কনটেন্ট নির্ধারণ করে। JSX ব্যবহার করলে আপনি সাধারণত `<div><span /></div>`-এর মতো ট্যাগ নেস্ট করে পরোক্ষভাবে `children` প্রপ উল্লেখ করেন।

* `dangerouslySetInnerHTML`: `{ __html: '<p>some html</p>' }` আকৃতির একটি অবজেক্ট, যার ভেতরে সরাসরি একটি কাঁচা HTML স্ট্রিং অথবা [`TrustedHTML`](https://developer.mozilla.org/en-US/docs/Web/API/TrustedHTML) ভ্যালু থাকে। এটি DOM নোডের [`innerHTML`](https://developer.mozilla.org/en-US/docs/Web/API/Element/innerHTML) প্রপার্টি ওভাররাইড করে এবং পাস করা HTML ভেতরে দেখায়। এটি অত্যন্ত সতর্কতার সাথে ব্যবহার করা উচিত! ভেতরের HTML বিশ্বস্ত না হলে (উদাহরণস্বরূপ, এটি যদি ব্যবহারকারীর ডেটার ওপর নির্ভর করে), তাহলে আপনার অ্যাপে [XSS](https://en.wikipedia.org/wiki/Cross-site_scripting) নিরাপত্তা ঝুঁকি তৈরি হতে পারে। [`dangerouslySetInnerHTML` ব্যবহার সম্পর্কে আরও পড়ুন।](#dangerously-setting-the-inner-html)

* `ref`: [`useRef`](/reference/react/useRef) বা [`createRef`](/reference/react/createRef) থেকে পাওয়া একটি ref অবজেক্ট, অথবা একটি [`ref` কলব্যাক ফাংশন](#ref-callback), অথবা [লিগ্যাসি ref-এর](https://reactjs.org/docs/refs-and-the-dom.html#legacy-api-string-refs) জন্য একটি স্ট্রিং। আপনার ref-এ এই নোডের DOM এলিমেন্টটি সংরক্ষিত হবে। [Ref দিয়ে DOM ম্যানিপুলেশন সম্পর্কে আরও পড়ুন।](#manipulating-a-dom-node-with-a-ref)

* `suppressContentEditableWarning`: একটি বুলিয়ান। `true` হলে, যেসব এলিমেন্টে `children` এবং `contentEditable={true}` একসাথে থাকে (যেগুলো সাধারণত একসাথে কাজ করে না), সেগুলোর জন্য React যে সতর্কবার্তা দেখায় তা বন্ধ রাখে। আপনি যদি এমন কোনো টেক্সট ইনপুট লাইব্রেরি তৈরি করেন যা `contentEditable` কনটেন্ট নিজে ম্যানুয়ালি পরিচালনা করে, তবে এটি ব্যবহার করুন।

* `suppressHydrationWarning`: একটি বুলিয়ান। আপনি যদি [সার্ভার রেন্ডারিং](/reference/react-dom/server) ব্যবহার করেন, তাহলে সার্ভার ও ক্লায়েন্ট ভিন্ন কনটেন্ট রেন্ডার করলে সাধারণত একটি সতর্কবার্তা দেখা যায়। কিছু বিরল ক্ষেত্রে (যেমন টাইমস্ট্যাম্প), হুবহু মিল নিশ্চিত করা খুব কঠিন বা অসম্ভব হয়। `suppressHydrationWarning` `true` সেট করলে React ওই এলিমেন্টের অ্যাট্রিবিউট ও কনটেন্টের অমিল নিয়ে সতর্কবার্তা দেবে না। এটি কেবল এক লেভেল গভীরে কাজ করে এবং জরুরি বিকল্প (escape hatch) হিসেবে ব্যবহারের জন্য তৈরি। এর অতিরিক্ত ব্যবহার করবেন না। [হাইড্রেশন এরর দমন করা সম্পর্কে পড়ুন।](/reference/react-dom/client/hydrateRoot#suppressing-unavoidable-hydration-mismatch-errors)

* `style`: CSS স্টাইলসহ একটি অবজেক্ট, উদাহরণস্বরূপ `{ fontWeight: 'bold', margin: 20 }`। DOM-এর [`style`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/style) প্রপার্টির মতোই CSS প্রপার্টির নামগুলো `camelCase`-এ লিখতে হয়, যেমন `font-weight`-এর জায়গায় `fontWeight`। ভ্যালু হিসেবে আপনি স্ট্রিং বা সংখ্যা পাস করতে পারেন। আপনি যদি `width: 100`-এর মতো সংখ্যা পাস করেন, তাহলে [এককবিহীন প্রপার্টি](https://github.com/react/react/blob/81d4ee9ca5c405dce62f64e61506b8e155f38d8d/packages/react-dom-bindings/src/shared/CSSProperty.js#L8-L57) না হলে React স্বয়ংক্রিয়ভাবে ভ্যালুটির শেষে `px` (পিক্সেল) যোগ করে দেয়। আগে থেকে স্টাইলের মান জানা না থাকলে শুধু সেই ডায়নামিক স্টাইলগুলোর জন্যই `style` ব্যবহার করার পরামর্শ দেওয়া হয়। অন্য ক্ষেত্রে `className` দিয়ে সাধারণ CSS ক্লাস প্রয়োগ করা বেশি কার্যকর। [`className` এবং `style` সম্পর্কে আরও পড়ুন।](#applying-css-styles)

এই স্ট্যান্ডার্ড DOM প্রপগুলোও সকল বিল্ট-ইন কম্পোনেন্টে সাপোর্ট করে:

* [`accessKey`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/accesskey): একটি স্ট্রিং। এলিমেন্টের জন্য একটি কীবোর্ড শর্টকাট নির্ধারণ করে। [সাধারণত এটি ব্যবহারের পরামর্শ দেওয়া হয় না।](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/accesskey#accessibility_concerns)
* [`aria-*`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes): ARIA অ্যাট্রিবিউটগুলো আপনাকে এই এলিমেন্টের জন্য অ্যাক্সেসিবিলিটি ট্রির তথ্য নির্ধারণ করতে দেয়। সম্পূর্ণ রেফারেন্সের জন্য [ARIA অ্যাট্রিবিউট](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes) দেখুন। React-এ সকল ARIA অ্যাট্রিবিউটের নাম HTML-এর সাথে হুবহু এক।
* [`autoCapitalize`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/autocapitalize): একটি স্ট্রিং। ব্যবহারকারীর ইনপুট বড় হাতের অক্ষরে রূপান্তরিত হবে কি না এবং কীভাবে হবে তা নির্ধারণ করে।
* [`className`](https://developer.mozilla.org/en-US/docs/Web/API/Element/className): একটি স্ট্রিং। এলিমেন্টের CSS ক্লাসের নাম নির্ধারণ করে। [CSS স্টাইল প্রয়োগ সম্পর্কে আরও পড়ুন।](#applying-css-styles)
* [`contentEditable`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/contenteditable): একটি বুলিয়ান। `true` হলে ব্রাউজার ব্যবহারকারীকে রেন্ডার করা এলিমেন্টটি সরাসরি এডিট করতে দেয়। এটি [Lexical](https://lexical.dev/)-এর মতো রিচ টেক্সট ইনপুট লাইব্রেরি তৈরিতে ব্যবহৃত হয়। `contentEditable={true}` থাকা কোনো এলিমেন্টে React children পাস করার চেষ্টা করলে React সতর্কবার্তা দেয়, কারণ ব্যবহারকারী এডিট করার পর React আর এর কনটেন্ট আপডেট করতে পারবে না।
* [`data-*`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/data-*): ডেটা অ্যাট্রিবিউটগুলো আপনাকে এলিমেন্টের সাথে কিছু স্ট্রিং ডেটা যুক্ত করতে দেয়, যেমন `data-fruit="banana"`। React-এ এগুলো সাধারণত খুব কম ব্যবহৃত হয়, কারণ এর বদলে আপনি সাধারণত props বা state থেকে ডেটা পড়েন।
* [`dir`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/dir): `'ltr'` অথবা `'rtl'`। এলিমেন্টের টেক্সটের দিক নির্ধারণ করে।
* [`draggable`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/draggable): একটি বুলিয়ান। এলিমেন্টটি ড্র্যাগ করা যাবে কি না তা নির্ধারণ করে। এটি [HTML Drag and Drop API](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API)-এর অংশ।
* [`enterKeyHint`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/enterKeyHint): একটি স্ট্রিং। ভার্চুয়াল কীবোর্ডে Enter কী-এর জন্য কোন অ্যাকশন দেখানো হবে তা নির্ধারণ করে।
* [`htmlFor`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLLabelElement/htmlFor): একটি স্ট্রিং। [`<label>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/label) এবং [`<output>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/output)-এর জন্য এটি আপনাকে [কোনো কন্ট্রোলের সাথে লেবেল যুক্ত করতে দেয়।](/reference/react-dom/components/input#providing-a-label-for-an-input) এটি HTML-এর [`for` অ্যাট্রিবিউটের](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/for) মতোই। React HTML অ্যাট্রিবিউটের নামের বদলে স্ট্যান্ডার্ড DOM প্রপার্টির নাম (`htmlFor`) ব্যবহার করে।
* [`hidden`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/hidden): একটি বুলিয়ান অথবা স্ট্রিং। এলিমেন্টটি লুকানো থাকবে কি না তা নির্ধারণ করে।
* [`id`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/id): একটি স্ট্রিং। এই এলিমেন্টের জন্য একটি ইউনিক আইডেন্টিফায়ার নির্ধারণ করে, যা পরে এটিকে খুঁজে পেতে বা অন্য এলিমেন্টের সাথে যুক্ত করতে ব্যবহার করা যায়। একই কম্পোনেন্টের একাধিক ইনস্ট্যান্সের মধ্যে সংঘাত এড়াতে [`useId`](/reference/react/useId) দিয়ে এটি তৈরি করুন।
* [`is`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/is): একটি স্ট্রিং। এটি উল্লেখ করা হলে কম্পোনেন্টটি একটি [কাস্টম এলিমেন্টের](/reference/react-dom/components#custom-html-elements) মতো আচরণ করবে।
* [`inputMode`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/inputmode): একটি স্ট্রিং। কী ধরনের কীবোর্ড দেখানো হবে তা নির্ধারণ করে (যেমন text, number বা telephone)।
* [`itemProp`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/itemprop): একটি স্ট্রিং। স্ট্রাকচার্ড ডেটা ক্রলারের জন্য এলিমেন্টটি কোন প্রপার্টি নির্দেশ করছে তা নির্ধারণ করে।
* [`lang`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/lang): একটি স্ট্রিং। এলিমেন্টটির ভাষা নির্ধারণ করে।
* [`onAnimationEnd`](https://developer.mozilla.org/en-US/docs/Web/API/Element/animationend_event): একটি [`AnimationEvent` হ্যান্ডলার](#animationevent-handler) ফাংশন। কোনো CSS অ্যানিমেশন সম্পন্ন হলে ফায়ার হয়।
* `onAnimationEndCapture`: `onAnimationEnd`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onAnimationIteration`](https://developer.mozilla.org/en-US/docs/Web/API/Element/animationiteration_event): একটি [`AnimationEvent` হ্যান্ডলার](#animationevent-handler) ফাংশন। CSS অ্যানিমেশনের একটি পুনরাবৃত্তি শেষ হয়ে আরেকটি শুরু হলে ফায়ার হয়।
* `onAnimationIterationCapture`: `onAnimationIteration`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onAnimationStart`](https://developer.mozilla.org/en-US/docs/Web/API/Element/animationstart_event): একটি [`AnimationEvent` হ্যান্ডলার](#animationevent-handler) ফাংশন। কোনো CSS অ্যানিমেশন শুরু হলে ফায়ার হয়।
* `onAnimationStartCapture`: `onAnimationStart`-এর মতোই, তবে [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onAuxClick`](https://developer.mozilla.org/en-US/docs/Web/API/Element/auxclick_event): একটি [`MouseEvent` হ্যান্ডলার](#mouseevent-handler) ফাংশন। প্রাইমারি নয় এমন কোনো পয়েন্টার বাটনে ক্লিক করা হলে ফায়ার হয়।
* `onAuxClickCapture`: `onAuxClick`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* `onBeforeInput`: একটি [`InputEvent` হ্যান্ডলার](#inputevent-handler) ফাংশন। কোনো এডিটযোগ্য এলিমেন্টের ভ্যালু পরিবর্তন হওয়ার আগে ফায়ার হয়। React এখনো নেটিভ [`beforeinput`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/beforeinput_event) ইভেন্ট ব্যবহার করে *না*, বরং অন্যান্য ইভেন্ট ব্যবহার করে এটি পলিফিল করার চেষ্টা করে।
* `onBeforeInputCapture`: `onBeforeInput`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* `onBlur`: একটি [`FocusEvent` হ্যান্ডলার](#focusevent-handler) ফাংশন। কোনো এলিমেন্ট ফোকাস হারালে ফায়ার হয়। বিল্ট-ইন ব্রাউজার [`blur`](https://developer.mozilla.org/en-US/docs/Web/API/Element/blur_event) ইভেন্টের চেয়ে ভিন্নভাবে, React-এ `onBlur` ইভেন্ট বাবল করে।
* `onBlurCapture`: `onBlur`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onClick`](https://developer.mozilla.org/en-US/docs/Web/API/Element/click_event): একটি [`MouseEvent` হ্যান্ডলার](#mouseevent-handler) ফাংশন। পয়েন্টিং ডিভাইসের প্রাইমারি বাটনে ক্লিক করা হলে ফায়ার হয়।
* `onClickCapture`: `onClick`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onCompositionStart`](https://developer.mozilla.org/en-US/docs/Web/API/Element/compositionstart_event): একটি [`CompositionEvent` হ্যান্ডলার](#compositionevent-handler) ফাংশন। কোনো [ইনপুট মেথড এডিটর](https://developer.mozilla.org/en-US/docs/Glossary/Input_method_editor) নতুন কম্পোজিশন সেশন শুরু করলে ফায়ার হয়।
* `onCompositionStartCapture`: `onCompositionStart`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onCompositionEnd`](https://developer.mozilla.org/en-US/docs/Web/API/Element/compositionend_event): একটি [`CompositionEvent` হ্যান্ডলার](#compositionevent-handler) ফাংশন। কোনো [ইনপুট মেথড এডিটর](https://developer.mozilla.org/en-US/docs/Glossary/Input_method_editor) কম্পোজিশন সেশন সম্পন্ন বা বাতিল করলে ফায়ার হয়।
* `onCompositionEndCapture`: `onCompositionEnd`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onCompositionUpdate`](https://developer.mozilla.org/en-US/docs/Web/API/Element/compositionupdate_event): একটি [`CompositionEvent` হ্যান্ডলার](#compositionevent-handler) ফাংশন। কোনো [ইনপুট মেথড এডিটর](https://developer.mozilla.org/en-US/docs/Glossary/Input_method_editor) নতুন কোনো অক্ষর পেলে ফায়ার হয়।
* `onCompositionUpdateCapture`: `onCompositionUpdate`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onContextMenu`](https://developer.mozilla.org/en-US/docs/Web/API/Element/contextmenu_event): একটি [`MouseEvent` হ্যান্ডলার](#mouseevent-handler) ফাংশন। ব্যবহারকারী কনটেক্সট মেনু খোলার চেষ্টা করলে ফায়ার হয়।
* `onContextMenuCapture`: `onContextMenu`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onCopy`](https://developer.mozilla.org/en-US/docs/Web/API/Element/copy_event): একটি [`ClipboardEvent` হ্যান্ডলার](#clipboardevent-handler) ফাংশন। ব্যবহারকারী ক্লিপবোর্ডে কিছু কপি করার চেষ্টা করলে ফায়ার হয়।
* `onCopyCapture`: `onCopy`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onCut`](https://developer.mozilla.org/en-US/docs/Web/API/Element/cut_event): একটি [`ClipboardEvent` হ্যান্ডলার](#clipboardevent-handler) ফাংশন। ব্যবহারকারী ক্লিপবোর্ডে কিছু কাট করার চেষ্টা করলে ফায়ার হয়।
* `onCutCapture`: `onCut`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* `onDoubleClick`: একটি [`MouseEvent` হ্যান্ডলার](#mouseevent-handler) ফাংশন। ব্যবহারকারী পরপর দুইবার ক্লিক করলে ফায়ার হয়। এটি ব্রাউজারের [`dblclick` ইভেন্টের](https://developer.mozilla.org/en-US/docs/Web/API/Element/dblclick_event) সমতুল্য।
* `onDoubleClickCapture`: `onDoubleClick`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onDrag`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/drag_event): একটি [`DragEvent` হ্যান্ডলার](#dragevent-handler) ফাংশন। ব্যবহারকারী কিছু ড্র্যাগ করার সময় ফায়ার হয়।
* `onDragCapture`: `onDrag`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onDragEnd`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/dragend_event): একটি [`DragEvent` হ্যান্ডলার](#dragevent-handler) ফাংশন। ব্যবহারকারী কিছু ড্র্যাগ করা বন্ধ করলে ফায়ার হয়।
* `onDragEndCapture`: `onDragEnd`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onDragEnter`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/dragenter_event): একটি [`DragEvent` হ্যান্ডলার](#dragevent-handler) ফাংশন। ড্র্যাগ করা কনটেন্ট কোনো বৈধ ড্রপ টার্গেটে প্রবেশ করলে ফায়ার হয়।
* `onDragEnterCapture`: `onDragEnter`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onDragOver`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/dragover_event): একটি [`DragEvent` হ্যান্ডলার](#dragevent-handler) ফাংশন। ড্র্যাগ করা কনটেন্ট কোনো বৈধ ড্রপ টার্গেটের ওপর দিয়ে যাওয়ার সময় ফায়ার হয়। ড্রপ করার অনুমতি দিতে এখানে আপনাকে অবশ্যই `e.preventDefault()` কল করতে হবে।
* `onDragOverCapture`: `onDragOver`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onDragStart`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/dragstart_event): একটি [`DragEvent` হ্যান্ডলার](#dragevent-handler) ফাংশন। ব্যবহারকারী কোনো এলিমেন্ট ড্র্যাগ করা শুরু করলে ফায়ার হয়।
* `onDragStartCapture`: `onDragStart`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onDrop`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/drop_event): একটি [`DragEvent` হ্যান্ডলার](#dragevent-handler) ফাংশন। কোনো বৈধ ড্রপ টার্গেটে কিছু ড্রপ করা হলে ফায়ার হয়।
* `onDropCapture`: `onDrop`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* `onFocus`: একটি [`FocusEvent` হ্যান্ডলার](#focusevent-handler) ফাংশন। কোনো এলিমেন্ট ফোকাস পেলে ফায়ার হয়। বিল্ট-ইন ব্রাউজার [`focus`](https://developer.mozilla.org/en-US/docs/Web/API/Element/focus_event) ইভেন্টের চেয়ে ভিন্নভাবে, React-এ `onFocus` ইভেন্ট বাবল করে।
* `onFocusCapture`: `onFocus`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onGotPointerCapture`](https://developer.mozilla.org/en-US/docs/Web/API/Element/gotpointercapture_event): একটি [`PointerEvent` হ্যান্ডলার](#pointerevent-handler) ফাংশন। কোনো এলিমেন্ট প্রোগ্রাম্যাটিকভাবে পয়েন্টার ক্যাপচার করলে ফায়ার হয়।
* `onGotPointerCaptureCapture`: `onGotPointerCapture`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onKeyDown`](https://developer.mozilla.org/en-US/docs/Web/API/Element/keydown_event): একটি [`KeyboardEvent` হ্যান্ডলার](#keyboardevent-handler) ফাংশন। কোনো কী চাপা হলে ফায়ার হয়।
* `onKeyDownCapture`: `onKeyDown`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onKeyPress`](https://developer.mozilla.org/en-US/docs/Web/API/Element/keypress_event): একটি [`KeyboardEvent` হ্যান্ডলার](#keyboardevent-handler) ফাংশন। এটি ডেপ্রিকেটেড। এর বদলে `onKeyDown` বা `onBeforeInput` ব্যবহার করুন।
* `onKeyPressCapture`: `onKeyPress`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onKeyUp`](https://developer.mozilla.org/en-US/docs/Web/API/Element/keyup_event): একটি [`KeyboardEvent` হ্যান্ডলার](#keyboardevent-handler) ফাংশন। কোনো কী ছেড়ে দেওয়া হলে ফায়ার হয়।
* `onKeyUpCapture`: `onKeyUp`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onLostPointerCapture`](https://developer.mozilla.org/en-US/docs/Web/API/Element/lostpointercapture_event): একটি [`PointerEvent` হ্যান্ডলার](#pointerevent-handler) ফাংশন। কোনো এলিমেন্ট পয়েন্টার ক্যাপচার করা বন্ধ করলে ফায়ার হয়।
* `onLostPointerCaptureCapture`: `onLostPointerCapture`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onMouseDown`](https://developer.mozilla.org/en-US/docs/Web/API/Element/mousedown_event): একটি [`MouseEvent` হ্যান্ডলার](#mouseevent-handler) ফাংশন। পয়েন্টার নিচে চাপা হলে ফায়ার হয়।
* `onMouseDownCapture`: `onMouseDown`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onMouseEnter`](https://developer.mozilla.org/en-US/docs/Web/API/Element/mouseenter_event): একটি [`MouseEvent` হ্যান্ডলার](#mouseevent-handler) ফাংশন। পয়েন্টার কোনো এলিমেন্টের ভেতরে ঢুকলে ফায়ার হয়। এর কোনো ক্যাপচার ফেজ নেই। এর বদলে `onMouseLeave` এবং `onMouseEnter` যে এলিমেন্ট ছেড়ে যাওয়া হচ্ছে সেখান থেকে যে এলিমেন্টে প্রবেশ করা হচ্ছে সেদিকে প্রোপাগেট করে।
* [`onMouseLeave`](https://developer.mozilla.org/en-US/docs/Web/API/Element/mouseleave_event): একটি [`MouseEvent` হ্যান্ডলার](#mouseevent-handler) ফাংশন। পয়েন্টার কোনো এলিমেন্টের বাইরে গেলে ফায়ার হয়। এর কোনো ক্যাপচার ফেজ নেই। এর বদলে `onMouseLeave` এবং `onMouseEnter` যে এলিমেন্ট ছেড়ে যাওয়া হচ্ছে সেখান থেকে যে এলিমেন্টে প্রবেশ করা হচ্ছে সেদিকে প্রোপাগেট করে।
* [`onMouseMove`](https://developer.mozilla.org/en-US/docs/Web/API/Element/mousemove_event): একটি [`MouseEvent` হ্যান্ডলার](#mouseevent-handler) ফাংশন। পয়েন্টারের স্থানাঙ্ক (coordinates) পরিবর্তন হলে ফায়ার হয়।
* `onMouseMoveCapture`: `onMouseMove`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onMouseOut`](https://developer.mozilla.org/en-US/docs/Web/API/Element/mouseout_event): একটি [`MouseEvent` হ্যান্ডলার](#mouseevent-handler) ফাংশন। পয়েন্টার কোনো এলিমেন্টের বাইরে গেলে অথবা কোনো চাইল্ড এলিমেন্টের ভেতরে চলে গেলে ফায়ার হয়।
* `onMouseOutCapture`: `onMouseOut`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onMouseUp`](https://developer.mozilla.org/en-US/docs/Web/API/Element/mouseup_event): একটি [`MouseEvent` হ্যান্ডলার](#mouseevent-handler) ফাংশন। পয়েন্টার ছেড়ে দেওয়া হলে ফায়ার হয়।
* `onMouseUpCapture`: `onMouseUp`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onPointerCancel`](https://developer.mozilla.org/en-US/docs/Web/API/Element/pointercancel_event): একটি [`PointerEvent` হ্যান্ডলার](#pointerevent-handler) ফাংশন। ব্রাউজার কোনো পয়েন্টার ইন্টারঅ্যাকশন বাতিল করলে ফায়ার হয়।
* `onPointerCancelCapture`: `onPointerCancel`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onPointerDown`](https://developer.mozilla.org/en-US/docs/Web/API/Element/pointerdown_event): একটি [`PointerEvent` হ্যান্ডলার](#pointerevent-handler) ফাংশন। কোনো পয়েন্টার সক্রিয় হলে ফায়ার হয়।
* `onPointerDownCapture`: `onPointerDown`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onPointerEnter`](https://developer.mozilla.org/en-US/docs/Web/API/Element/pointerenter_event): একটি [`PointerEvent` হ্যান্ডলার](#pointerevent-handler) ফাংশন। পয়েন্টার কোনো এলিমেন্টের ভেতরে ঢুকলে ফায়ার হয়। এর কোনো ক্যাপচার ফেজ নেই। এর বদলে `onPointerLeave` এবং `onPointerEnter` যে এলিমেন্ট ছেড়ে যাওয়া হচ্ছে সেখান থেকে যে এলিমেন্টে প্রবেশ করা হচ্ছে সেদিকে প্রোপাগেট করে।
* [`onPointerLeave`](https://developer.mozilla.org/en-US/docs/Web/API/Element/pointerleave_event): একটি [`PointerEvent` হ্যান্ডলার](#pointerevent-handler) ফাংশন। পয়েন্টার কোনো এলিমেন্টের বাইরে গেলে ফায়ার হয়। এর কোনো ক্যাপচার ফেজ নেই। এর বদলে `onPointerLeave` এবং `onPointerEnter` যে এলিমেন্ট ছেড়ে যাওয়া হচ্ছে সেখান থেকে যে এলিমেন্টে প্রবেশ করা হচ্ছে সেদিকে প্রোপাগেট করে।
* [`onPointerMove`](https://developer.mozilla.org/en-US/docs/Web/API/Element/pointermove_event): একটি [`PointerEvent` হ্যান্ডলার](#pointerevent-handler) ফাংশন। পয়েন্টারের স্থানাঙ্ক পরিবর্তন হলে ফায়ার হয়।
* `onPointerMoveCapture`: `onPointerMove`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onPointerOut`](https://developer.mozilla.org/en-US/docs/Web/API/Element/pointerout_event): একটি [`PointerEvent` হ্যান্ডলার](#pointerevent-handler) ফাংশন। পয়েন্টার কোনো এলিমেন্টের বাইরে গেলে, পয়েন্টার ইন্টারঅ্যাকশন বাতিল হলে এবং [আরও কয়েকটি কারণে](https://developer.mozilla.org/en-US/docs/Web/API/Element/pointerout_event) ফায়ার হয়।
* `onPointerOutCapture`: `onPointerOut`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onPointerUp`](https://developer.mozilla.org/en-US/docs/Web/API/Element/pointerup_event): একটি [`PointerEvent` হ্যান্ডলার](#pointerevent-handler) ফাংশন। পয়েন্টার আর সক্রিয় না থাকলে ফায়ার হয়।
* `onPointerUpCapture`: `onPointerUp`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onPaste`](https://developer.mozilla.org/en-US/docs/Web/API/Element/paste_event): একটি [`ClipboardEvent` হ্যান্ডলার](#clipboardevent-handler) ফাংশন। ব্যবহারকারী ক্লিপবোর্ড থেকে কিছু পেস্ট করার চেষ্টা করলে ফায়ার হয়।
* `onPasteCapture`: `onPaste`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onScroll`](https://developer.mozilla.org/en-US/docs/Web/API/Element/scroll_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। কোনো এলিমেন্ট স্ক্রল করা হলে ফায়ার হয়। এই ইভেন্ট বাবল করে না।
* `onScrollCapture`: `onScroll`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onSelect`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLInputElement/select_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। ইনপুটের মতো কোনো এডিটযোগ্য এলিমেন্টের ভেতরে সিলেকশন পরিবর্তন হলে ফায়ার হয়। React `onSelect` ইভেন্টকে বিস্তৃত করেছে যেন এটি `contentEditable={true}` এলিমেন্টের ক্ষেত্রেও কাজ করে। পাশাপাশি ফাঁকা সিলেকশন এবং এডিটের সময়ও (যা সিলেকশনকে প্রভাবিত করতে পারে) যেন এটি ফায়ার হয়, React সেটিও যুক্ত করেছে।
* `onSelectCapture`: `onSelect`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onTouchCancel`](https://developer.mozilla.org/en-US/docs/Web/API/Element/touchcancel_event): একটি [`TouchEvent` হ্যান্ডলার](#touchevent-handler) ফাংশন। ব্রাউজার কোনো টাচ ইন্টারঅ্যাকশন বাতিল করলে ফায়ার হয়।
* `onTouchCancelCapture`: `onTouchCancel`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onTouchEnd`](https://developer.mozilla.org/en-US/docs/Web/API/Element/touchend_event): একটি [`TouchEvent` হ্যান্ডলার](#touchevent-handler) ফাংশন। এক বা একাধিক টাচ পয়েন্ট সরিয়ে নেওয়া হলে ফায়ার হয়।
* `onTouchEndCapture`: `onTouchEnd`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onTouchMove`](https://developer.mozilla.org/en-US/docs/Web/API/Element/touchmove_event): একটি [`TouchEvent` হ্যান্ডলার](#touchevent-handler) ফাংশন। এক বা একাধিক টাচ পয়েন্ট সরানো হলে ফায়ার হয়।
* `onTouchMoveCapture`: `onTouchMove`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onTouchStart`](https://developer.mozilla.org/en-US/docs/Web/API/Element/touchstart_event): একটি [`TouchEvent` হ্যান্ডলার](#touchevent-handler) ফাংশন। এক বা একাধিক টাচ পয়েন্ট স্ক্রিনে রাখা হলে ফায়ার হয়।
* `onTouchStartCapture`: `onTouchStart`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onTransitionEnd`](https://developer.mozilla.org/en-US/docs/Web/API/Element/transitionend_event): একটি [`TransitionEvent` হ্যান্ডলার](#transitionevent-handler) ফাংশন। কোনো CSS ট্রানজিশন সম্পন্ন হলে ফায়ার হয়।
* `onTransitionEndCapture`: `onTransitionEnd`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onWheel`](https://developer.mozilla.org/en-US/docs/Web/API/Element/wheel_event): একটি [`WheelEvent` হ্যান্ডলার](#wheelevent-handler) ফাংশন। ব্যবহারকারী হুইল বাটন ঘোরালে ফায়ার হয়।
* `onWheelCapture`: `onWheel`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`role`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles): একটি স্ট্রিং। সহায়ক প্রযুক্তির (assistive technologies) জন্য এলিমেন্টের রোল স্পষ্টভাবে নির্ধারণ করে।
* [`slot`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles): একটি স্ট্রিং। Shadow DOM ব্যবহারের সময় স্লটের নাম নির্ধারণ করে। React-এ এর সমতুল্য প্যাটার্ন সাধারণত প্রপ হিসেবে JSX পাস করে করা হয়, যেমন `<Layout left={<Sidebar />} right={<Content />} />`।
* [`spellCheck`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/spellcheck): একটি বুলিয়ান অথবা `null`। স্পষ্টভাবে `true` বা `false` সেট করা হলে বানান পরীক্ষা চালু বা বন্ধ করে।
* [`tabIndex`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/tabindex): একটি সংখ্যা। Tab বাটনের ডিফল্ট আচরণ ওভাররাইড করে। [`-1` এবং `0` ছাড়া অন্য মান ব্যবহার এড়িয়ে চলুন।](https://www.tpgi.com/using-the-tabindex-attribute/)
* [`title`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/title): একটি স্ট্রিং। এলিমেন্টের জন্য টুলটিপ টেক্সট নির্ধারণ করে।
* [`translate`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/translate): `'yes'` অথবা `'no'`। `'no'` পাস করলে এলিমেন্টের কনটেন্ট অনুবাদ হওয়া থেকে বাদ থাকে।

আপনি প্রপ হিসেবে কাস্টম অ্যাট্রিবিউটও পাস করতে পারেন, উদাহরণস্বরূপ `mycustomprop="someValue"`। থার্ড-পার্টি লাইব্রেরির সাথে ইন্টিগ্রেট করার সময় এটি কাজে আসতে পারে। কাস্টম অ্যাট্রিবিউটের নাম অবশ্যই ছোট হাতের অক্ষরে হতে হবে এবং `on` দিয়ে শুরু হওয়া যাবে না। এর ভ্যালু স্ট্রিংয়ে রূপান্তরিত হবে। আপনি `null` বা `undefined` পাস করলে কাস্টম অ্যাট্রিবিউটটি সরিয়ে ফেলা হবে।

এই ইভেন্টগুলো কেবল [`<form>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form) এলিমেন্টের জন্য ফায়ার হয়:

* [`onReset`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLFormElement/reset_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। কোনো ফর্ম রিসেট হলে ফায়ার হয়।
* `onResetCapture`: `onReset`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onSubmit`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLFormElement/submit_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। কোনো ফর্ম সাবমিট হলে ফায়ার হয়।
* `onSubmitCapture`: `onSubmit`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।

এই ইভেন্টগুলো কেবল [`<dialog>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog) এলিমেন্টের জন্য ফায়ার হয়। ব্রাউজার ইভেন্টের চেয়ে ভিন্নভাবে, React-এ এগুলো বাবল করে:

* [`onCancel`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLDialogElement/cancel_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। ব্যবহারকারী ডায়ালগ বন্ধ করার চেষ্টা করলে ফায়ার হয়।
* `onCancelCapture`: `onCancel`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onClose`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLDialogElement/close_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। কোনো ডায়ালগ বন্ধ হয়ে গেলে ফায়ার হয়।
* `onCloseCapture`: `onClose`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।

এই ইভেন্টগুলো কেবল [`<details>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/details) এলিমেন্টের জন্য ফায়ার হয়। ব্রাউজার ইভেন্টের চেয়ে ভিন্নভাবে, React-এ এগুলো বাবল করে:

* [`onToggle`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLDetailsElement/toggle_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। ব্যবহারকারী ডিটেইলস টগল করলে ফায়ার হয়।
* `onToggleCapture`: `onToggle`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।

এই ইভেন্টগুলো [`<img>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img), [`<iframe>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe), [`<object>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/object), [`<embed>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/embed), [`<link>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/link), এবং [SVG `<image>`](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/SVG_Image_Tag) এলিমেন্টের জন্য ফায়ার হয়। ব্রাউজার ইভেন্টের চেয়ে ভিন্নভাবে, React-এ এগুলো বাবল করে:

* `onLoad`: একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। রিসোর্স লোড হয়ে গেলে ফায়ার হয়।
* `onLoadCapture`: `onLoad`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onError`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/error_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। রিসোর্স লোড করা না গেলে ফায়ার হয়।
* `onErrorCapture`: `onError`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।

এই ইভেন্টগুলো [`<audio>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/audio) এবং [`<video>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/video)-এর মতো রিসোর্সের জন্য ফায়ার হয়। ব্রাউজার ইভেন্টের চেয়ে ভিন্নভাবে, React-এ এগুলো বাবল করে:

* [`onAbort`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/abort_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। কোনো এরর ছাড়াই রিসোর্স পুরোপুরি লোড না হলে ফায়ার হয়।
* `onAbortCapture`: `onAbort`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onCanPlay`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/canplay_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। প্লে শুরু করার মতো পর্যাপ্ত ডেটা থাকলে, তবে বাফারিং ছাড়া শেষ পর্যন্ত চালানোর মতো ডেটা না থাকলে ফায়ার হয়।
* `onCanPlayCapture`: `onCanPlay`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onCanPlayThrough`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/canplaythrough_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। বাফারিং ছাড়াই শেষ পর্যন্ত চালানো সম্ভব হতে পারে—এমন পর্যাপ্ত ডেটা থাকলে ফায়ার হয়।
* `onCanPlayThroughCapture`: `onCanPlayThrough`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onDurationChange`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/durationchange_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। মিডিয়ার সময়কাল (duration) আপডেট হলে ফায়ার হয়।
* `onDurationChangeCapture`: `onDurationChange`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onEmptied`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/emptied_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। মিডিয়া খালি হয়ে গেলে ফায়ার হয়।
* `onEmptiedCapture`: `onEmptied`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onEncrypted`](https://w3c.github.io/encrypted-media/#dom-evt-encrypted): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। ব্রাউজার এনক্রিপ্টেড মিডিয়ার মুখোমুখি হলে ফায়ার হয়।
* `onEncryptedCapture`: `onEncrypted`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onEnded`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/ended_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। প্লে করার মতো আর কিছু বাকি না থাকায় প্লেব্যাক থেমে গেলে ফায়ার হয়।
* `onEndedCapture`: `onEnded`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onError`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/error_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। রিসোর্স লোড করা না গেলে ফায়ার হয়।
* `onErrorCapture`: `onError`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onLoadedData`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/loadeddata_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। বর্তমান প্লেব্যাক ফ্রেম লোড হয়ে গেলে ফায়ার হয়।
* `onLoadedDataCapture`: `onLoadedData`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onLoadedMetadata`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/loadedmetadata_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। মেটাডেটা লোড হয়ে গেলে ফায়ার হয়।
* `onLoadedMetadataCapture`: `onLoadedMetadata`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onLoadStart`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/loadstart_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। ব্রাউজার রিসোর্স লোড করা শুরু করলে ফায়ার হয়।
* `onLoadStartCapture`: `onLoadStart`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onPause`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/pause_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। মিডিয়া পজ করা হলে ফায়ার হয়।
* `onPauseCapture`: `onPause`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onPlay`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/play_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। মিডিয়া আর পজ অবস্থায় না থাকলে ফায়ার হয়।
* `onPlayCapture`: `onPlay`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onPlaying`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/playing_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। মিডিয়া চলা শুরু করলে বা পুনরায় শুরু হলে ফায়ার হয়।
* `onPlayingCapture`: `onPlaying`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onProgress`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/progress_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। রিসোর্স লোড হওয়ার সময় নিয়মিত বিরতিতে ফায়ার হয়।
* `onProgressCapture`: `onProgress`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onRateChange`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/ratechange_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। প্লেব্যাকের গতি পরিবর্তন হলে ফায়ার হয়।
* `onRateChangeCapture`: `onRateChange`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* `onResize`: একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। ভিডিওর আকার পরিবর্তন হলে ফায়ার হয়।
* `onResizeCapture`: `onResize`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onSeeked`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/seeked_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। কোনো সিক (seek) অপারেশন সম্পন্ন হলে ফায়ার হয়।
* `onSeekedCapture`: `onSeeked`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onSeeking`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/seeking_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। কোনো সিক (seek) অপারেশন শুরু হলে ফায়ার হয়।
* `onSeekingCapture`: `onSeeking`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onStalled`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/stalled_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। ব্রাউজার ডেটার জন্য অপেক্ষা করতে থাকলেও ডেটা লোড না হলে ফায়ার হয়।
* `onStalledCapture`: `onStalled`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onSuspend`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/suspend_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। রিসোর্স লোড হওয়া স্থগিত হলে ফায়ার হয়।
* `onSuspendCapture`: `onSuspend`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onTimeUpdate`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/timeupdate_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। বর্তমান প্লেব্যাক সময় আপডেট হলে ফায়ার হয়।
* `onTimeUpdateCapture`: `onTimeUpdate`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onVolumeChange`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/volumechange_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। ভলিউম পরিবর্তন হলে ফায়ার হয়।
* `onVolumeChangeCapture`: `onVolumeChange`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।
* [`onWaiting`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/waiting_event): একটি [`Event` হ্যান্ডলার](#event-handler) ফাংশন। সাময়িকভাবে ডেটার অভাবে প্লেব্যাক থেমে গেলে ফায়ার হয়।
* `onWaitingCapture`: `onWaiting`-এর একটি ভার্সন যা [ক্যাপচার ফেজে](/learn/responding-to-events#capture-phase-events) ফায়ার হয়।

#### সতর্কতা {/*common-caveats*/}

- আপনি একই সাথে `children` এবং `dangerouslySetInnerHTML` উভয়ই পাস করতে পারবেন না।
- কিছু ইভেন্ট (যেমন `onAbort` এবং `onLoad`) ব্রাউজারে বাবল করে না, কিন্তু React-এ বাবল করে।

---

### `ref` কলব্যাক ফাংশন {/*ref-callback*/}

একটি ref অবজেক্টের ([`useRef`](/reference/react/useRef#manipulating-the-dom-with-a-ref) থেকে রিটার্ন হওয়া অবজেক্টের মতো) বদলে আপনি `ref` অ্যাট্রিবিউটে একটি ফাংশন পাস করতে পারেন।

```js
<div ref={(node) => {
  console.log('Attached', node);

  return () => {
    console.log('Clean up', node)
  }
}}>
```

[`ref` কলব্যাক ব্যবহারের একটি উদাহরণ দেখুন।](/learn/manipulating-the-dom-with-refs#how-to-manage-a-list-of-refs-using-a-ref-callback)

`<div>` DOM নোডটি স্ক্রিনে যুক্ত হলে React আর্গুমেন্ট হিসেবে DOM `node` দিয়ে আপনার `ref` কলব্যাক কল করবে। সেই `<div>` DOM নোডটি সরিয়ে ফেলা হলে React কলব্যাক থেকে রিটার্ন করা ক্লিনআপ ফাংশনটি কল করবে।

আপনি যখনই একটি *ভিন্ন* `ref` কলব্যাক পাস করবেন, তখনও React আপনার `ref` কলব্যাক কল করবে। উপরের উদাহরণে প্রতিটি রেন্ডারে `(node) => { ... }` একটি ভিন্ন ফাংশন। আপনার কম্পোনেন্ট রি-রেন্ডার হলে *আগের* ফাংশন থেকে রিটার্ন করা ক্লিনআপ ফাংশনটি কল হবে এবং *পরের* ফাংশনটি DOM নোডসহ কল হবে। কোনো ক্লিনআপ ফাংশন রিটার্ন না করা হলে, এর বদলে *আগের* ফাংশনটি আর্গুমেন্ট হিসেবে `null` দিয়ে কল হবে।

#### প্যারামিটারস {/*ref-callback-parameters*/}

* `node`: একটি DOM নোড। ref যুক্ত হলে React আপনাকে DOM নোডটি পাস করবে। আপনি যদি প্রতিটি রেন্ডারে `ref` কলব্যাকের জন্য একই ফাংশন রেফারেন্স পাস না করেন, তবে কম্পোনেন্টের প্রতিটি রি-রেন্ডারের সময় কলব্যাকটি সাময়িকভাবে ক্লিনআপ হয়ে আবার তৈরি হবে।

<Note>

#### React 19 `ref` কলব্যাকের জন্য ক্লিনআপ ফাংশন যুক্ত করেছে। {/*react-19-added-cleanup-functions-for-ref-callbacks*/}

ব্যাকওয়ার্ডস কম্প্যাটিবিলিটি বজায় রাখার জন্য `ref` কলব্যাক থেকে কোনো ক্লিনআপ ফাংশন রিটার্ন না করা হলে `ref` বিচ্ছিন্ন হওয়ার সময় `node`-কে `null` দিয়ে কল করা হবে। ভবিষ্যতের কোনো ভার্সনে এই আচরণ সরিয়ে ফেলা হবে।

</Note>

#### রিটার্নস {/*returns*/}

* **optional** `cleanup function`: `ref` বিচ্ছিন্ন হলে React এই ক্লিনআপ ফাংশনটি কল করবে। `ref` কলব্যাক কোনো ফাংশন রিটার্ন না করলে, `ref` বিচ্ছিন্ন হওয়ার সময় React কলব্যাকটিকে আবার আর্গুমেন্ট হিসেবে `null` দিয়ে কল করবে। ভবিষ্যতের কোনো ভার্সনে এই আচরণ সরিয়ে ফেলা হবে।

#### সতর্কতা {/*caveats*/}

* Strict Mode চালু থাকলে প্রথম আসল সেটআপের আগে React **শুধু ডেভেলপমেন্টে একটি অতিরিক্ত setup+cleanup চক্র চালাবে**। এটি একটি স্ট্রেস-টেস্ট যা নিশ্চিত করে যে আপনার ক্লিনআপ লজিক সেটআপ লজিককে "প্রতিফলিত করে" এবং সেটআপ যা করছে তা থামিয়ে দেয় বা আগের অবস্থায় ফিরিয়ে আনে। এতে কোনো সমস্যা হলে ক্লিনআপ ফাংশন বাস্তবায়ন করুন।
* আপনি যখন একটি *ভিন্ন* `ref` কলব্যাক পাস করেন, তখন দেওয়া থাকলে React *আগের* কলব্যাকের ক্লিনআপ ফাংশনটি কল করবে। কোনো ক্লিনআপ ফাংশন নির্ধারিত না থাকলে `ref` কলব্যাকটি আর্গুমেন্ট হিসেবে `null` দিয়ে কল হবে। এরপর *পরের* ফাংশনটি DOM নোডসহ কল হবে।

---

### React ইভেন্ট অবজেক্ট {/*react-event-object*/}

আপনার ইভেন্ট হ্যান্ডলারগুলো একটি *React ইভেন্ট অবজেক্ট* পাবে। এটি কখনো কখনো "synthetic event" নামেও পরিচিত।

```js
<button onClick={e => {
  console.log(e); // React event object
}} />
```

এটি অন্তর্নিহিত DOM ইভেন্টের মতো একই স্ট্যান্ডার্ড অনুসরণ করে, তবে ব্রাউজারভেদে কিছু অসামঞ্জস্য ঠিক করে দেয়।

কিছু React ইভেন্ট সরাসরি ব্রাউজারের নেটিভ ইভেন্টের সাথে ম্যাপ করে না। উদাহরণস্বরূপ, `onMouseLeave`-এ `e.nativeEvent` একটি `mouseout` ইভেন্টকে নির্দেশ করে। এই নির্দিষ্ট ম্যাপিং পাবলিক API-এর অংশ নয় এবং ভবিষ্যতে পরিবর্তন হতে পারে। কোনো কারণে অন্তর্নিহিত ব্রাউজার ইভেন্টের প্রয়োজন হলে তা `e.nativeEvent` থেকে পড়ুন।

#### প্রপার্টি {/*react-event-object-properties*/}

React ইভেন্ট অবজেক্টগুলো স্ট্যান্ডার্ড [`Event`](https://developer.mozilla.org/en-US/docs/Web/API/Event)-এর কিছু প্রপার্টি বাস্তবায়ন করে:

* [`bubbles`](https://developer.mozilla.org/en-US/docs/Web/API/Event/bubbles): একটি বুলিয়ান। ইভেন্টটি DOM-এর মধ্য দিয়ে বাবল করে কি না তা রিটার্ন করে।
* [`cancelable`](https://developer.mozilla.org/en-US/docs/Web/API/Event/cancelable): একটি বুলিয়ান। ইভেন্টটি বাতিল (cancel) করা যাবে কি না তা রিটার্ন করে।
* [`currentTarget`](https://developer.mozilla.org/en-US/docs/Web/API/Event/currentTarget): একটি DOM নোড। React ট্রিতে বর্তমান হ্যান্ডলারটি যে নোডের সাথে যুক্ত আছে তা রিটার্ন করে।
* [`defaultPrevented`](https://developer.mozilla.org/en-US/docs/Web/API/Event/defaultPrevented): একটি বুলিয়ান। `preventDefault` কল করা হয়েছে কি না তা রিটার্ন করে।
* [`eventPhase`](https://developer.mozilla.org/en-US/docs/Web/API/Event/eventPhase): একটি সংখ্যা। ইভেন্টটি বর্তমানে কোন ফেজে আছে তা রিটার্ন করে।
* [`isTrusted`](https://developer.mozilla.org/en-US/docs/Web/API/Event/isTrusted): একটি বুলিয়ান। ইভেন্টটি ব্যবহারকারীর মাধ্যমে শুরু হয়েছে কি না তা রিটার্ন করে।
* [`target`](https://developer.mozilla.org/en-US/docs/Web/API/Event/target): একটি DOM নোড। যে নোডে ইভেন্টটি ঘটেছে (যা দূরের কোনো চাইল্ডও হতে পারে) তা রিটার্ন করে।
* [`timeStamp`](https://developer.mozilla.org/en-US/docs/Web/API/Event/timeStamp): একটি সংখ্যা। ইভেন্টটি কখন ঘটেছে সেই সময় রিটার্ন করে।

অতিরিক্তভাবে, React ইভেন্ট অবজেক্টগুলো এই প্রপার্টিগুলো প্রদান করে:

* `nativeEvent`: একটি DOM [`Event`](https://developer.mozilla.org/en-US/docs/Web/API/Event)। আসল ব্রাউজার ইভেন্ট অবজেক্ট।

#### মেথড {/*react-event-object-methods*/}

React ইভেন্ট অবজেক্টগুলো স্ট্যান্ডার্ড [`Event`](https://developer.mozilla.org/en-US/docs/Web/API/Event)-এর কিছু মেথড বাস্তবায়ন করে:

* [`preventDefault()`](https://developer.mozilla.org/en-US/docs/Web/API/Event/preventDefault): ইভেন্টটির জন্য ব্রাউজারের ডিফল্ট অ্যাকশন আটকে দেয়।
* [`stopPropagation()`](https://developer.mozilla.org/en-US/docs/Web/API/Event/stopPropagation): React ট্রির মধ্য দিয়ে ইভেন্টের প্রোপাগেশন থামিয়ে দেয়।

অতিরিক্তভাবে, React ইভেন্ট অবজেক্টগুলো এই মেথডগুলো প্রদান করে:

* `isDefaultPrevented()`: `preventDefault` কল করা হয়েছে কি না তা নির্দেশ করে একটি বুলিয়ান ভ্যালু রিটার্ন করে।
* `isPropagationStopped()`: `stopPropagation` কল করা হয়েছে কি না তা নির্দেশ করে একটি বুলিয়ান ভ্যালু রিটার্ন করে।
* `persist()`: React DOM-এর সাথে ব্যবহৃত হয় না। React Native-এ ইভেন্ট শেষ হওয়ার পর ইভেন্টের প্রপার্টিগুলো পড়তে এটি কল করুন।
* `isPersistent()`: React DOM-এর সাথে ব্যবহৃত হয় না। React Native-এ `persist` কল করা হয়েছে কি না তা রিটার্ন করে।

#### সতর্কতা {/*react-event-object-caveats*/}

* `currentTarget`, `eventPhase`, `target`, এবং `type`-এর মানগুলো আপনার React কোডের প্রত্যাশিত মানই প্রতিফলিত করে। ভেতরে React ইভেন্ট হ্যান্ডলারগুলো রুটে যুক্ত করে, তবে তা React ইভেন্ট অবজেক্টে প্রতিফলিত হয় না। উদাহরণস্বরূপ, `e.currentTarget` এবং অন্তর্নিহিত `e.nativeEvent.currentTarget` এক নাও হতে পারে। পলিফিল করা ইভেন্টের ক্ষেত্রে `e.type` (React ইভেন্ট টাইপ) অন্তর্নিহিত `e.nativeEvent.type` থেকে ভিন্ন হতে পারে।

---

### `AnimationEvent` হ্যান্ডলার ফাংশন {/*animationevent-handler*/}

[CSS অ্যানিমেশন](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Animations/Using_CSS_animations) ইভেন্টগুলোর জন্য একটি ইভেন্ট হ্যান্ডলার টাইপ।

```js
<div
  onAnimationStart={e => console.log('onAnimationStart')}
  onAnimationIteration={e => console.log('onAnimationIteration')}
  onAnimationEnd={e => console.log('onAnimationEnd')}
/>
```

#### প্যারামিটারস {/*animationevent-handler-parameters*/}

* `e`: একটি [React ইভেন্ট অবজেক্ট](#react-event-object), যাতে এই অতিরিক্ত [`AnimationEvent`](https://developer.mozilla.org/en-US/docs/Web/API/AnimationEvent) প্রপার্টিগুলো থাকে:
  * [`animationName`](https://developer.mozilla.org/en-US/docs/Web/API/AnimationEvent/animationName)
  * [`elapsedTime`](https://developer.mozilla.org/en-US/docs/Web/API/AnimationEvent/elapsedTime)
  * [`pseudoElement`](https://developer.mozilla.org/en-US/docs/Web/API/AnimationEvent/pseudoElement)

---

### `ClipboardEvent` হ্যান্ডলার ফাংশন {/*clipboadevent-handler*/}

[Clipboard API](https://developer.mozilla.org/en-US/docs/Web/API/Clipboard_API) ইভেন্টগুলোর জন্য একটি ইভেন্ট হ্যান্ডলার টাইপ।

```js
<input
  onCopy={e => console.log('onCopy')}
  onCut={e => console.log('onCut')}
  onPaste={e => console.log('onPaste')}
/>
```

#### প্যারামিটারস {/*clipboadevent-handler-parameters*/}

* `e`: একটি [React ইভেন্ট অবজেক্ট](#react-event-object), যাতে এই অতিরিক্ত [`ClipboardEvent`](https://developer.mozilla.org/en-US/docs/Web/API/ClipboardEvent) প্রপার্টিগুলো থাকে:

  * [`clipboardData`](https://developer.mozilla.org/en-US/docs/Web/API/ClipboardEvent/clipboardData)

---

### `CompositionEvent` হ্যান্ডলার ফাংশন {/*compositionevent-handler*/}

[ইনপুট মেথড এডিটর (IME)](https://developer.mozilla.org/en-US/docs/Glossary/Input_method_editor) ইভেন্টগুলোর জন্য একটি ইভেন্ট হ্যান্ডলার টাইপ।

```js
<input
  onCompositionStart={e => console.log('onCompositionStart')}
  onCompositionUpdate={e => console.log('onCompositionUpdate')}
  onCompositionEnd={e => console.log('onCompositionEnd')}
/>
```

#### প্যারামিটারস {/*compositionevent-handler-parameters*/}

* `e`: একটি [React ইভেন্ট অবজেক্ট](#react-event-object), যাতে এই অতিরিক্ত [`CompositionEvent`](https://developer.mozilla.org/en-US/docs/Web/API/CompositionEvent) প্রপার্টিগুলো থাকে:
  * [`data`](https://developer.mozilla.org/en-US/docs/Web/API/CompositionEvent/data)

---

### `DragEvent` হ্যান্ডলার ফাংশন {/*dragevent-handler*/}

[HTML Drag and Drop API](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API) ইভেন্টগুলোর জন্য একটি ইভেন্ট হ্যান্ডলার টাইপ।

```js
<>
  <div
    draggable={true}
    onDragStart={e => console.log('onDragStart')}
    onDragEnd={e => console.log('onDragEnd')}
  >
    Drag source
  </div>

  <div
    onDragEnter={e => console.log('onDragEnter')}
    onDragLeave={e => console.log('onDragLeave')}
    onDragOver={e => { e.preventDefault(); console.log('onDragOver'); }}
    onDrop={e => console.log('onDrop')}
  >
    Drop target
  </div>
</>
```

#### প্যারামিটারস {/*dragevent-handler-parameters*/}

* `e`: একটি [React ইভেন্ট অবজেক্ট](#react-event-object), যাতে এই অতিরিক্ত [`DragEvent`](https://developer.mozilla.org/en-US/docs/Web/API/DragEvent) প্রপার্টিগুলো থাকে:
  * [`dataTransfer`](https://developer.mozilla.org/en-US/docs/Web/API/DragEvent/dataTransfer)

  এতে ইনহেরিট করা [`MouseEvent`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent) প্রপার্টিগুলোও থাকে:

  * [`altKey`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/altKey)
  * [`button`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/button)
  * [`buttons`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/buttons)
  * [`ctrlKey`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/ctrlKey)
  * [`clientX`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/clientX)
  * [`clientY`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/clientY)
  * [`getModifierState(key)`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/getModifierState)
  * [`metaKey`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/metaKey)
  * [`movementX`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/movementX)
  * [`movementY`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/movementY)
  * [`pageX`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/pageX)
  * [`pageY`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/pageY)
  * [`relatedTarget`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/relatedTarget)
  * [`screenX`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/screenX)
  * [`screenY`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/screenY)
  * [`shiftKey`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/shiftKey)

  এতে ইনহেরিট করা [`UIEvent`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent) প্রপার্টিগুলোও থাকে:

  * [`detail`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/detail)
  * [`view`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/view)

---

### `FocusEvent` হ্যান্ডলার ফাংশন {/*focusevent-handler*/}

ফোকাস ইভেন্টগুলোর জন্য একটি ইভেন্ট হ্যান্ডলার টাইপ।

```js
<input
  onFocus={e => console.log('onFocus')}
  onBlur={e => console.log('onBlur')}
/>
```

[একটি উদাহরণ দেখুন।](#handling-focus-events)

#### প্যারামিটারস {/*focusevent-handler-parameters*/}

* `e`: একটি [React ইভেন্ট অবজেক্ট](#react-event-object), যাতে এই অতিরিক্ত [`FocusEvent`](https://developer.mozilla.org/en-US/docs/Web/API/FocusEvent) প্রপার্টিগুলো থাকে:
  * [`relatedTarget`](https://developer.mozilla.org/en-US/docs/Web/API/FocusEvent/relatedTarget)

  এতে ইনহেরিট করা [`UIEvent`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent) প্রপার্টিগুলোও থাকে:

  * [`detail`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/detail)
  * [`view`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/view)

---

### `Event` হ্যান্ডলার ফাংশন {/*event-handler*/}

সাধারণ ইভেন্টগুলোর জন্য একটি ইভেন্ট হ্যান্ডলার টাইপ।

#### প্যারামিটারস {/*event-handler-parameters*/}

* `e`: কোনো অতিরিক্ত প্রপার্টি ছাড়া একটি [React ইভেন্ট অবজেক্ট](#react-event-object)।

---

### `InputEvent` হ্যান্ডলার ফাংশন {/*inputevent-handler*/}

`onBeforeInput` ইভেন্টের জন্য একটি ইভেন্ট হ্যান্ডলার টাইপ।

```js
<input onBeforeInput={e => console.log('onBeforeInput')} />
```

#### প্যারামিটারস {/*inputevent-handler-parameters*/}

* `e`: একটি [React ইভেন্ট অবজেক্ট](#react-event-object), যাতে এই অতিরিক্ত [`InputEvent`](https://developer.mozilla.org/en-US/docs/Web/API/InputEvent) প্রপার্টিগুলো থাকে:
  * [`data`](https://developer.mozilla.org/en-US/docs/Web/API/InputEvent/data)

---

### `KeyboardEvent` হ্যান্ডলার ফাংশন {/*keyboardevent-handler*/}

কীবোর্ড ইভেন্টগুলোর জন্য একটি ইভেন্ট হ্যান্ডলার টাইপ।

```js
<input
  onKeyDown={e => console.log('onKeyDown')}
  onKeyUp={e => console.log('onKeyUp')}
/>
```

[একটি উদাহরণ দেখুন।](#handling-keyboard-events)

#### প্যারামিটারস {/*keyboardevent-handler-parameters*/}

* `e`: একটি [React ইভেন্ট অবজেক্ট](#react-event-object), যাতে এই অতিরিক্ত [`KeyboardEvent`](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent) প্রপার্টিগুলো থাকে:
  * [`altKey`](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/altKey)
  * [`charCode`](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/charCode)
  * [`code`](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/code)
  * [`ctrlKey`](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/ctrlKey)
  * [`getModifierState(key)`](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/getModifierState)
  * [`key`](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/key)
  * [`keyCode`](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/keyCode)
  * [`locale`](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/locale)
  * [`metaKey`](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/metaKey)
  * [`location`](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/location)
  * [`repeat`](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/repeat)
  * [`shiftKey`](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/shiftKey)
  * [`which`](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/which)

  এতে ইনহেরিট করা [`UIEvent`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent) প্রপার্টিগুলোও থাকে:

  * [`detail`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/detail)
  * [`view`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/view)

---

### `MouseEvent` হ্যান্ডলার ফাংশন {/*mouseevent-handler*/}

মাউস ইভেন্টগুলোর জন্য একটি ইভেন্ট হ্যান্ডলার টাইপ।

```js
<div
  onClick={e => console.log('onClick')}
  onMouseEnter={e => console.log('onMouseEnter')}
  onMouseOver={e => console.log('onMouseOver')}
  onMouseDown={e => console.log('onMouseDown')}
  onMouseUp={e => console.log('onMouseUp')}
  onMouseLeave={e => console.log('onMouseLeave')}
/>
```

[একটি উদাহরণ দেখুন।](#handling-mouse-events)

#### প্যারামিটারস {/*mouseevent-handler-parameters*/}

* `e`: একটি [React ইভেন্ট অবজেক্ট](#react-event-object), যাতে এই অতিরিক্ত [`MouseEvent`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent) প্রপার্টিগুলো থাকে:
  * [`altKey`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/altKey)
  * [`button`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/button)
  * [`buttons`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/buttons)
  * [`ctrlKey`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/ctrlKey)
  * [`clientX`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/clientX)
  * [`clientY`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/clientY)
  * [`getModifierState(key)`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/getModifierState)
  * [`metaKey`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/metaKey)
  * [`movementX`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/movementX)
  * [`movementY`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/movementY)
  * [`pageX`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/pageX)
  * [`pageY`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/pageY)
  * [`relatedTarget`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/relatedTarget)
  * [`screenX`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/screenX)
  * [`screenY`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/screenY)
  * [`shiftKey`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/shiftKey)

  এতে ইনহেরিট করা [`UIEvent`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent) প্রপার্টিগুলোও থাকে:

  * [`detail`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/detail)
  * [`view`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/view)

---

### `PointerEvent` হ্যান্ডলার ফাংশন {/*pointerevent-handler*/}

[পয়েন্টার ইভেন্টগুলোর](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events) জন্য একটি ইভেন্ট হ্যান্ডলার টাইপ।

```js
<div
  onPointerEnter={e => console.log('onPointerEnter')}
  onPointerMove={e => console.log('onPointerMove')}
  onPointerDown={e => console.log('onPointerDown')}
  onPointerUp={e => console.log('onPointerUp')}
  onPointerLeave={e => console.log('onPointerLeave')}
/>
```

[একটি উদাহরণ দেখুন।](#handling-pointer-events)

#### প্যারামিটারস {/*pointerevent-handler-parameters*/}

* `e`: একটি [React ইভেন্ট অবজেক্ট](#react-event-object), যাতে এই অতিরিক্ত [`PointerEvent`](https://developer.mozilla.org/en-US/docs/Web/API/PointerEvent) প্রপার্টিগুলো থাকে:
  * [`height`](https://developer.mozilla.org/en-US/docs/Web/API/PointerEvent/height)
  * [`isPrimary`](https://developer.mozilla.org/en-US/docs/Web/API/PointerEvent/isPrimary)
  * [`pointerId`](https://developer.mozilla.org/en-US/docs/Web/API/PointerEvent/pointerId)
  * [`pointerType`](https://developer.mozilla.org/en-US/docs/Web/API/PointerEvent/pointerType)
  * [`pressure`](https://developer.mozilla.org/en-US/docs/Web/API/PointerEvent/pressure)
  * [`tangentialPressure`](https://developer.mozilla.org/en-US/docs/Web/API/PointerEvent/tangentialPressure)
  * [`tiltX`](https://developer.mozilla.org/en-US/docs/Web/API/PointerEvent/tiltX)
  * [`tiltY`](https://developer.mozilla.org/en-US/docs/Web/API/PointerEvent/tiltY)
  * [`twist`](https://developer.mozilla.org/en-US/docs/Web/API/PointerEvent/twist)
  * [`width`](https://developer.mozilla.org/en-US/docs/Web/API/PointerEvent/width)

  এতে ইনহেরিট করা [`MouseEvent`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent) প্রপার্টিগুলোও থাকে:

  * [`altKey`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/altKey)
  * [`button`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/button)
  * [`buttons`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/buttons)
  * [`ctrlKey`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/ctrlKey)
  * [`clientX`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/clientX)
  * [`clientY`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/clientY)
  * [`getModifierState(key)`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/getModifierState)
  * [`metaKey`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/metaKey)
  * [`movementX`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/movementX)
  * [`movementY`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/movementY)
  * [`pageX`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/pageX)
  * [`pageY`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/pageY)
  * [`relatedTarget`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/relatedTarget)
  * [`screenX`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/screenX)
  * [`screenY`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/screenY)
  * [`shiftKey`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/shiftKey)

  এতে ইনহেরিট করা [`UIEvent`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent) প্রপার্টিগুলোও থাকে:

  * [`detail`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/detail)
  * [`view`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/view)

---

### `TouchEvent` হ্যান্ডলার ফাংশন {/*touchevent-handler*/}

[টাচ ইভেন্টগুলোর](https://developer.mozilla.org/en-US/docs/Web/API/Touch_events) জন্য একটি ইভেন্ট হ্যান্ডলার টাইপ।

```js
<div
  onTouchStart={e => console.log('onTouchStart')}
  onTouchMove={e => console.log('onTouchMove')}
  onTouchEnd={e => console.log('onTouchEnd')}
  onTouchCancel={e => console.log('onTouchCancel')}
/>
```

#### প্যারামিটারস {/*touchevent-handler-parameters*/}

* `e`: একটি [React ইভেন্ট অবজেক্ট](#react-event-object), যাতে এই অতিরিক্ত [`TouchEvent`](https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent) প্রপার্টিগুলো থাকে:
  * [`altKey`](https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent/altKey)
  * [`ctrlKey`](https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent/ctrlKey)
  * [`changedTouches`](https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent/changedTouches)
  * [`getModifierState(key)`](https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent/getModifierState)
  * [`metaKey`](https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent/metaKey)
  * [`shiftKey`](https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent/shiftKey)
  * [`touches`](https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent/touches)
  * [`targetTouches`](https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent/targetTouches)

  এতে ইনহেরিট করা [`UIEvent`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent) প্রপার্টিগুলোও থাকে:

  * [`detail`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/detail)
  * [`view`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/view)

---

### `TransitionEvent` হ্যান্ডলার ফাংশন {/*transitionevent-handler*/}

CSS ট্রানজিশন ইভেন্টগুলোর জন্য একটি ইভেন্ট হ্যান্ডলার টাইপ।

```js
<div
  onTransitionEnd={e => console.log('onTransitionEnd')}
/>
```

#### প্যারামিটারস {/*transitionevent-handler-parameters*/}

* `e`: একটি [React ইভেন্ট অবজেক্ট](#react-event-object), যাতে এই অতিরিক্ত [`TransitionEvent`](https://developer.mozilla.org/en-US/docs/Web/API/TransitionEvent) প্রপার্টিগুলো থাকে:
  * [`elapsedTime`](https://developer.mozilla.org/en-US/docs/Web/API/TransitionEvent/elapsedTime)
  * [`propertyName`](https://developer.mozilla.org/en-US/docs/Web/API/TransitionEvent/propertyName)
  * [`pseudoElement`](https://developer.mozilla.org/en-US/docs/Web/API/TransitionEvent/pseudoElement)

---

### `UIEvent` হ্যান্ডলার ফাংশন {/*uievent-handler*/}

সাধারণ UI ইভেন্টগুলোর জন্য একটি ইভেন্ট হ্যান্ডলার টাইপ।

```js
<div
  onScroll={e => console.log('onScroll')}
/>
```

#### প্যারামিটারস {/*uievent-handler-parameters*/}

* `e`: একটি [React ইভেন্ট অবজেক্ট](#react-event-object), যাতে এই অতিরিক্ত [`UIEvent`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent) প্রপার্টিগুলো থাকে:
  * [`detail`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/detail)
  * [`view`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/view)

---

### `WheelEvent` হ্যান্ডলার ফাংশন {/*wheelevent-handler*/}

`onWheel` ইভেন্টের জন্য একটি ইভেন্ট হ্যান্ডলার টাইপ।

```js
<div
  onWheel={e => console.log('onWheel')}
/>
```

#### প্যারামিটারস {/*wheelevent-handler-parameters*/}

* `e`: একটি [React ইভেন্ট অবজেক্ট](#react-event-object), যাতে এই অতিরিক্ত [`WheelEvent`](https://developer.mozilla.org/en-US/docs/Web/API/WheelEvent) প্রপার্টিগুলো থাকে:
  * [`deltaMode`](https://developer.mozilla.org/en-US/docs/Web/API/WheelEvent/deltaMode)
  * [`deltaX`](https://developer.mozilla.org/en-US/docs/Web/API/WheelEvent/deltaX)
  * [`deltaY`](https://developer.mozilla.org/en-US/docs/Web/API/WheelEvent/deltaY)
  * [`deltaZ`](https://developer.mozilla.org/en-US/docs/Web/API/WheelEvent/deltaZ)


  এতে ইনহেরিট করা [`MouseEvent`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent) প্রপার্টিগুলোও থাকে:

  * [`altKey`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/altKey)
  * [`button`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/button)
  * [`buttons`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/buttons)
  * [`ctrlKey`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/ctrlKey)
  * [`clientX`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/clientX)
  * [`clientY`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/clientY)
  * [`getModifierState(key)`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/getModifierState)
  * [`metaKey`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/metaKey)
  * [`movementX`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/movementX)
  * [`movementY`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/movementY)
  * [`pageX`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/pageX)
  * [`pageY`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/pageY)
  * [`relatedTarget`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/relatedTarget)
  * [`screenX`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/screenX)
  * [`screenY`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/screenY)
  * [`shiftKey`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent/shiftKey)

  এতে ইনহেরিট করা [`UIEvent`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent) প্রপার্টিগুলোও থাকে:

  * [`detail`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/detail)
  * [`view`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/view)

---

## ব্যবহার {/*usage*/}

### CSS স্টাইল প্রয়োগ করা {/*applying-css-styles*/}

React-এ আপনি [`className`](https://developer.mozilla.org/en-US/docs/Web/API/Element/className) দিয়ে একটি CSS ক্লাস নির্ধারণ করেন। এটি HTML-এর `class` অ্যাট্রিবিউটের মতোই কাজ করে:

```js
<img className="avatar" />
```

এরপর আপনি একটি আলাদা CSS ফাইলে এর জন্য CSS নিয়মগুলো লেখেন:

```css
/* In your CSS */
.avatar {
  border-radius: 50%;
}
```

আপনি কীভাবে CSS ফাইল যোগ করবেন তা React নির্ধারণ করে দেয় না। সবচেয়ে সহজ উপায়ে আপনি আপনার HTML-এ একটি [`<link>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/link) ট্যাগ যোগ করবেন। কোনো বিল্ড টুল বা ফ্রেমওয়ার্ক ব্যবহার করলে আপনার প্রজেক্টে কীভাবে CSS ফাইল যোগ করবেন তা জানতে সেটির ডকুমেন্টেশন দেখুন।

কখনো কখনো স্টাইলের মানগুলো ডেটার ওপর নির্ভর করে। ডায়নামিকভাবে কিছু স্টাইল পাস করতে `style` অ্যাট্রিবিউট ব্যবহার করুন:

```js {3-6}
<img
  className="avatar"
  style={{
    width: user.imageSize,
    height: user.imageSize
  }}
/>
```


উপরের উদাহরণে `style={{}}` কোনো বিশেষ সিনট্যাক্স নয়, বরং `style={ }` [JSX কার্লি ব্রেসের](/learn/javascript-in-jsx-with-curly-braces) ভেতরে একটি সাধারণ `{}` অবজেক্ট। কেবল যখন আপনার স্টাইলগুলো জাভাস্ক্রিপ্ট ভ্যারিয়েবলের ওপর নির্ভর করে, তখনই `style` অ্যাট্রিবিউট ব্যবহার করার পরামর্শ দেওয়া হয়।

<Sandpack>

```js src/App.js
import Avatar from './Avatar.js';

const user = {
  name: 'Hedy Lamarr',
  imageUrl: 'https://react.dev/images/docs/scientists/yXOvdOSs.jpg',
  imageSize: 90,
};

export default function App() {
  return <Avatar user={user} />;
}
```

```js src/Avatar.js active
export default function Avatar({ user }) {
  return (
    <img
      src={user.imageUrl}
      alt={'Photo of ' + user.name}
      className="avatar"
      style={{
        width: user.imageSize,
        height: user.imageSize
      }}
    />
  );
}
```

```css src/styles.css
.avatar {
  border-radius: 50%;
}
```

</Sandpack>

<DeepDive>

#### শর্তসাপেক্ষে একাধিক CSS ক্লাস কীভাবে প্রয়োগ করবেন? {/*how-to-apply-multiple-css-classes-conditionally*/}

শর্তসাপেক্ষে CSS ক্লাস প্রয়োগ করতে হলে জাভাস্ক্রিপ্ট ব্যবহার করে আপনাকেই `className` স্ট্রিংটি তৈরি করতে হবে।

উদাহরণস্বরূপ, `isSelected` `true` কি না তার ওপর ভিত্তি করে `className={'row ' + (isSelected ? 'selected': '')}` হয় `className="row"` অথবা `className="row selected"` তৈরি করবে।

এটিকে আরও সহজে পড়ার উপযোগী করতে আপনি [`classnames`](https://github.com/JedWatson/classnames)-এর মতো একটি ছোট হেল্পার লাইব্রেরি ব্যবহার করতে পারেন:

```js
import cn from 'classnames';

function Row({ isSelected }) {
  return (
    <div className={cn('row', isSelected && 'selected')}>
      ...
    </div>
  );
}
```

আপনার যদি একাধিক শর্তসাপেক্ষ ক্লাস থাকে, তবে এটি বিশেষভাবে সুবিধাজনক:

```js
import cn from 'classnames';

function Row({ isSelected, size }) {
  return (
    <div className={cn('row', {
      selected: isSelected,
      large: size === 'large',
      small: size === 'small',
    })}>
      ...
    </div>
  );
}
```

</DeepDive>

---

### Ref দিয়ে একটি DOM নোড ম্যানিপুলেট করা {/*manipulating-a-dom-node-with-a-ref*/}

কখনো কখনো JSX-এর কোনো ট্যাগের সাথে যুক্ত ব্রাউজার DOM নোডটি আপনার পাওয়া প্রয়োজন হতে পারে। উদাহরণস্বরূপ, কোনো বাটনে ক্লিক করলে একটি `<input>`-এ ফোকাস করতে চাইলে ব্রাউজারের `<input>` DOM নোডে [`focus()`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/focus) কল করতে হবে।

কোনো ট্যাগের ব্রাউজার DOM নোড পেতে [একটি ref ডিক্লেয়ার করুন](/reference/react/useRef) এবং সেটি ওই ট্যাগে `ref` অ্যাট্রিবিউট হিসেবে পাস করুন:

```js {7}
import { useRef } from 'react';

export default function Form() {
  const inputRef = useRef(null);
  // ...
  return (
    <input ref={inputRef} />
    // ...
```

স্ক্রিনে রেন্ডার হওয়ার পর React DOM নোডটি `inputRef.current`-এ রেখে দেবে।

<Sandpack>

```js
import { useRef } from 'react';

export default function Form() {
  const inputRef = useRef(null);

  function handleClick() {
    inputRef.current.focus();
  }

  return (
    <>
      <input ref={inputRef} />
      <button onClick={handleClick}>
        Focus the input
      </button>
    </>
  );
}
```

</Sandpack>

[Ref ব্যবহার করে DOM ম্যানিপুলেশন](/learn/manipulating-the-dom-with-refs) সম্পর্কে আরও পড়ুন এবং [আরও উদাহরণ দেখুন।](/reference/react/useRef#usage)

আরও অ্যাডভান্সড ব্যবহারের জন্য `ref` অ্যাট্রিবিউট একটি [কলব্যাক ফাংশনও](#ref-callback) গ্রহণ করে।

---

### ঝুঁকি নিয়ে ভেতরের HTML সেট করা {/*dangerously-setting-the-inner-html*/}

আপনি এভাবে কোনো এলিমেন্টে সরাসরি একটি কাঁচা HTML স্ট্রিং বা [`TrustedHTML`](https://developer.mozilla.org/en-US/docs/Web/API/TrustedHTML) ভ্যালু পাস করতে পারেন:

```js
const markup = { __html: '<p>some raw html</p>' };
return <div dangerouslySetInnerHTML={markup} />;
```

**এটি ঝুঁকিপূর্ণ। অন্তর্নিহিত DOM [`innerHTML`](https://developer.mozilla.org/en-US/docs/Web/API/Element/innerHTML) প্রপার্টির মতোই এখানেও আপনাকে অত্যন্ত সতর্কতা অবলম্বন করতে হবে! মার্কআপটি সম্পূর্ণ বিশ্বস্ত উৎস থেকে না এলে এভাবে খুব সহজেই [XSS](https://en.wikipedia.org/wiki/Cross-site_scripting) নিরাপত্তা ঝুঁকি তৈরি হয়ে যেতে পারে।**

আপনার সাইটে [Trusted Types](https://developer.mozilla.org/en-US/docs/Web/API/Trusted_Types_API) চালু থাকলে আপনার সিকিউরিটি পলিসি দিয়ে তৈরি একটি `TrustedHTML` ভ্যালু `__html` হিসেবে পাস করুন। React ভ্যালুটিকে স্ট্রিংয়ে রূপান্তর না করেই ব্রাউজারে পাঠিয়ে দেয়, ফলে ব্রাউজার তা যাচাই করতে পারে। তবুও ভ্যালুটি তৈরিতে ব্যবহৃত যেকোনো ইনপুট যে বিশ্বস্ত এবং স্যানিটাইজড, তা আপনার পলিসিকেই নিশ্চিত করতে হবে।

উদাহরণস্বরূপ, আপনি যদি এমন একটি Markdown লাইব্রেরি ব্যবহার করেন যা Markdown-কে HTML-এ রূপান্তর করে, আপনি বিশ্বাস করেন যে এর পার্সারে কোনো বাগ নেই, এবং ব্যবহারকারী কেবল নিজের ইনপুটই দেখেন, তবে আপনি পাওয়া HTML এভাবে দেখাতে পারেন:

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

```js src/MarkdownPreview.js active
import { Remarkable } from 'remarkable';

const md = new Remarkable();

function renderMarkdownToHTML(markdown) {
  // This is ONLY safe because the output HTML
  // is shown to the same user, and because you
  // trust this Markdown parser to not have bugs.
  const renderedHTML = md.render(markdown);
  return {__html: renderedHTML};
}

export default function MarkdownPreview({ markdown }) {
  const markup = renderMarkdownToHTML(markdown);
  return <div dangerouslySetInnerHTML={markup} />;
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

`{__html}` অবজেক্টটি যেখানে HTML তৈরি হচ্ছে তার যতটা সম্ভব কাছাকাছি তৈরি করা উচিত, যেমন উপরের উদাহরণে `renderMarkdownToHTML` ফাংশনে করা হয়েছে। এতে নিশ্চিত হয় যে আপনার কোডে ব্যবহৃত সব কাঁচা HTML স্পষ্টভাবে চিহ্নিত আছে এবং কেবল যেসব ভ্যারিয়েবলে HTML থাকার কথা সেগুলোই `dangerouslySetInnerHTML`-এ পাস করা হচ্ছে। `<div dangerouslySetInnerHTML={{__html: markup}} />`-এর মতো ইনলাইনে অবজেক্টটি তৈরি করার পরামর্শ দেওয়া হয় না।

যেকোনো HTML রেন্ডার করা কেন ঝুঁকিপূর্ণ তা দেখতে উপরের কোডের জায়গায় নিচের কোডটি বসিয়ে দেখুন:

```js {1-4,7,8}
const post = {
  // Imagine this content is stored in the database.
  content: `<img src="" onerror='alert("you were hacked")'>`
};

export default function MarkdownPreview() {
  // 🔴 SECURITY HOLE: passing untrusted input to dangerouslySetInnerHTML
  const markup = { __html: post.content };
  return <div dangerouslySetInnerHTML={markup} />;
}
```

HTML-এর ভেতরে থাকা কোডটি রান হয়ে যাবে। একজন হ্যাকার এই নিরাপত্তা দুর্বলতা কাজে লাগিয়ে ব্যবহারকারীর তথ্য চুরি করতে বা ব্যবহারকারীর নামে বিভিন্ন কাজ করে ফেলতে পারে। **কেবল বিশ্বস্ত ও স্যানিটাইজড ডেটার সাথেই `dangerouslySetInnerHTML` ব্যবহার করুন।**

---

### মাউস ইভেন্ট হ্যান্ডেল করা {/*handling-mouse-events*/}

এই উদাহরণে কিছু সাধারণ [মাউস ইভেন্ট](#mouseevent-handler) এবং সেগুলো কখন ফায়ার হয় তা দেখানো হয়েছে।

<Sandpack>

```js
export default function MouseExample() {
  return (
    <div
      onMouseEnter={e => console.log('onMouseEnter (parent)')}
      onMouseLeave={e => console.log('onMouseLeave (parent)')}
    >
      <button
        onClick={e => console.log('onClick (first button)')}
        onMouseDown={e => console.log('onMouseDown (first button)')}
        onMouseEnter={e => console.log('onMouseEnter (first button)')}
        onMouseLeave={e => console.log('onMouseLeave (first button)')}
        onMouseOver={e => console.log('onMouseOver (first button)')}
        onMouseUp={e => console.log('onMouseUp (first button)')}
      >
        First button
      </button>
      <button
        onClick={e => console.log('onClick (second button)')}
        onMouseDown={e => console.log('onMouseDown (second button)')}
        onMouseEnter={e => console.log('onMouseEnter (second button)')}
        onMouseLeave={e => console.log('onMouseLeave (second button)')}
        onMouseOver={e => console.log('onMouseOver (second button)')}
        onMouseUp={e => console.log('onMouseUp (second button)')}
      >
        Second button
      </button>
    </div>
  );
}
```

```css
label { display: block; }
input { margin-left: 10px; }
```

</Sandpack>

---

### পয়েন্টার ইভেন্ট হ্যান্ডেল করা {/*handling-pointer-events*/}

এই উদাহরণে কিছু সাধারণ [পয়েন্টার ইভেন্ট](#pointerevent-handler) এবং সেগুলো কখন ফায়ার হয় তা দেখানো হয়েছে।

<Sandpack>

```js
export default function PointerExample() {
  return (
    <div
      onPointerEnter={e => console.log('onPointerEnter (parent)')}
      onPointerLeave={e => console.log('onPointerLeave (parent)')}
      style={{ padding: 20, backgroundColor: '#ddd' }}
    >
      <div
        onPointerDown={e => console.log('onPointerDown (first child)')}
        onPointerEnter={e => console.log('onPointerEnter (first child)')}
        onPointerLeave={e => console.log('onPointerLeave (first child)')}
        onPointerMove={e => console.log('onPointerMove (first child)')}
        onPointerUp={e => console.log('onPointerUp (first child)')}
        style={{ padding: 20, backgroundColor: 'lightyellow' }}
      >
        First child
      </div>
      <div
        onPointerDown={e => console.log('onPointerDown (second child)')}
        onPointerEnter={e => console.log('onPointerEnter (second child)')}
        onPointerLeave={e => console.log('onPointerLeave (second child)')}
        onPointerMove={e => console.log('onPointerMove (second child)')}
        onPointerUp={e => console.log('onPointerUp (second child)')}
        style={{ padding: 20, backgroundColor: 'lightblue' }}
      >
        Second child
      </div>
    </div>
  );
}
```

```css
label { display: block; }
input { margin-left: 10px; }
```

</Sandpack>

---

### ফোকাস ইভেন্ট হ্যান্ডেল করা {/*handling-focus-events*/}

React-এ [ফোকাস ইভেন্টগুলো](#focusevent-handler) বাবল করে। ফোকাস বা ব্লার ইভেন্ট প্যারেন্ট এলিমেন্টের বাইরে থেকে এসেছে কি না তা আলাদা করতে আপনি `currentTarget` এবং `relatedTarget` ব্যবহার করতে পারেন। এই উদাহরণে দেখানো হয়েছে কীভাবে কোনো চাইল্ডে ফোকাস করা, প্যারেন্ট এলিমেন্টে ফোকাস করা এবং পুরো সাবট্রিতে ফোকাস প্রবেশ করা বা বেরিয়ে যাওয়া শনাক্ত করতে হয়।

<Sandpack>

```js
export default function FocusExample() {
  return (
    <div
      tabIndex={1}
      onFocus={(e) => {
        if (e.currentTarget === e.target) {
          console.log('focused parent');
        } else {
          console.log('focused child', e.target.name);
        }
        if (!e.currentTarget.contains(e.relatedTarget)) {
          // Not triggered when swapping focus between children
          console.log('focus entered parent');
        }
      }}
      onBlur={(e) => {
        if (e.currentTarget === e.target) {
          console.log('unfocused parent');
        } else {
          console.log('unfocused child', e.target.name);
        }
        if (!e.currentTarget.contains(e.relatedTarget)) {
          // Not triggered when swapping focus between children
          console.log('focus left parent');
        }
      }}
    >
      <label>
        First name:
        <input name="firstName" />
      </label>
      <label>
        Last name:
        <input name="lastName" />
      </label>
    </div>
  );
}
```

```css
label { display: block; }
input { margin-left: 10px; }
```

</Sandpack>

---

### কীবোর্ড ইভেন্ট হ্যান্ডেল করা {/*handling-keyboard-events*/}

এই উদাহরণে কিছু সাধারণ [কীবোর্ড ইভেন্ট](#keyboardevent-handler) এবং সেগুলো কখন ফায়ার হয় তা দেখানো হয়েছে।

<Sandpack>

```js
export default function KeyboardExample() {
  return (
    <label>
      First name:
      <input
        name="firstName"
        onKeyDown={e => console.log('onKeyDown:', e.key, e.code)}
        onKeyUp={e => console.log('onKeyUp:', e.key, e.code)}
      />
    </label>
  );
}
```

```css
label { display: block; }
input { margin-left: 10px; }
```

</Sandpack>
