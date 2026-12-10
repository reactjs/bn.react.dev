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

এই বিশেষ React প্রপগুলো সকল বিল্ট-ইন কম্পোনেন্টে সাপোর্ট করে:

* `children`: একটি React নোড (একটি এলিমেন্ট, স্ট্রিং, সংখ্যা, [একটি পোর্টাল](/reference/react-dom/createPortal), `null`, `undefined` ও বুলিয়ানের মতো ফাঁকা নোড, অথবা অন্যান্য React নোডের একটি অ্যারে)। এটি কম্পোনেন্টের ভেতরের কনটেন্ট নির্ধারণ করে। JSX ব্যবহার করলে আপনি সাধারণত `<div><span /></div>`-এর মতো ট্যাগ নেস্ট করে পরোক্ষভাবে `children` প্রপ উল্লেখ করেন।

* `dangerouslySetInnerHTML`: `{ __html: '<p>some html</p>' }` আকৃতির একটি অবজেক্ট, যার ভেতরে সরাসরি একটি কাঁচা HTML স্ট্রিং অথবা [`TrustedHTML`](https://developer.mozilla.org/en-US/docs/Web/API/TrustedHTML) ভ্যালু থাকে। এটি DOM নোডের [`innerHTML`](https://developer.mozilla.org/en-US/docs/Web/API/Element/innerHTML) প্রপার্টি ওভাররাইড করে এবং পাস করা HTML ভেতরে দেখায়। এটি অত্যন্ত সতর্কতার সাথে ব্যবহার করা উচিত! ভেতরের HTML বিশ্বস্ত না হলে (উদাহরণস্বরূপ, এটি যদি ব্যবহারকারীর ডেটার ওপর নির্ভর করে), তাহলে আপনার অ্যাপে [XSS](https://en.wikipedia.org/wiki/Cross-site_scripting) নিরাপত্তা ঝুঁকি তৈরি হতে পারে। [`dangerouslySetInnerHTML` ব্যবহার সম্পর্কে আরও পড়ুন।](#dangerously-setting-the-inner-html)

* `ref`: [`useRef`](/reference/react/useRef) বা [`createRef`](/reference/react/createRef) থেকে পাওয়া একটি ref অবজেক্ট, অথবা একটি [`ref` কলব্যাক ফাংশন](#ref-callback), অথবা [লিগ্যাসি ref-এর](https://reactjs.org/docs/refs-and-the-dom.html#legacy-api-string-refs) জন্য একটি স্ট্রিং। আপনার ref-এ এই নোডের DOM এলিমেন্টটি সংরক্ষিত হবে। [Ref দিয়ে DOM ম্যানিপুলেশন সম্পর্কে আরও পড়ুন।](#manipulating-a-dom-node-with-a-ref)

* `suppressContentEditableWarning`: একটি বুলিয়ান। `true` হলে, যেসব এলিমেন্টে `children` এবং `contentEditable={true}` একসাথে থাকে (যেগুলো সাধারণত একসাথে কাজ করে না), সেগুলোর জন্য React যে সতর্কবার্তা দেখায় তা বন্ধ রাখে। আপনি যদি এমন কোনো টেক্সট ইনপুট লাইব্রেরি তৈরি করেন যা `contentEditable` কনটেন্ট নিজে ম্যানুয়ালি পরিচালনা করে, তবে এটি ব্যবহার করুন।

* `suppressHydrationWarning`: একটি বুলিয়ান। আপনি [সার্ভার রেন্ডারিং](/reference/react-dom/server) ব্যবহার করলে সার্ভার ও ক্লায়েন্ট ভিন্ন কনটেন্ট রেন্ডার করলে সাধারণত একটি সতর্কবার্তা দেখা যায়। কিছু বিরল ক্ষেত্রে (যেমন টাইমস্ট্যাম্প), হুবহু মিল নিশ্চিত করা খুব কঠিন বা অসম্ভব হয়। `suppressHydrationWarning` `true` সেট করলে React ওই এলিমেন্টের অ্যাট্রিবিউট ও কনটেন্টের অমিল নিয়ে সতর্কবার্তা দেবে না। এটি কেবল এক লেভেল গভীরে কাজ করে এবং জরুরি বিকল্প (escape hatch) হিসেবে ব্যবহারের জন্য তৈরি। এর অতিরিক্ত ব্যবহার করবেন না। [হাইড্রেশন এরর দমন করা সম্পর্কে পড়ুন।](/reference/react-dom/client/hydrateRoot#suppressing-unavoidable-hydration-mismatch-errors)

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
* [`onTouchStart`](https://developer.mozilla.org/en-US/docs/Web/API/Element/touchstart_event): একটি [`TouchEvent` হ্যান্ডলার](#touchevent-handler) ফাংশন। এক বা একাধিক টাচ পয়েন্ট স্পর্শ করা হলে ফায়ার হয়।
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

These events fire for [`<img>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img), [`<iframe>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe), [`<object>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/object), [`<embed>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/embed), [`<link>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/link), and [SVG `<image>`](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/SVG_Image_Tag) elements. Unlike browser events, they bubble in React:

* `onLoad`: An [`Event` handler](#event-handler) function. Fires when the resource has loaded.
* `onLoadCapture`: A version of `onLoad` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)
* [`onError`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/error_event): An [`Event` handler](#event-handler) function. Fires when the resource could not be loaded.
* `onErrorCapture`: A version of `onError` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)

These events fire for resources like [`<audio>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/audio) and [`<video>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/video). Unlike browser events, they bubble in React:

* [`onAbort`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/abort_event): An [`Event` handler](#event-handler) function. Fires when the resource has not fully loaded, but not due to an error.
* `onAbortCapture`: A version of `onAbort` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)
* [`onCanPlay`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/canplay_event): An [`Event` handler](#event-handler) function. Fires when there's enough data to start playing, but not enough to play to the end without buffering.
* `onCanPlayCapture`: A version of `onCanPlay` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)
* [`onCanPlayThrough`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/canplaythrough_event): An [`Event` handler](#event-handler) function. Fires when there's enough data that it's likely possible to start playing without buffering until the end.
* `onCanPlayThroughCapture`: A version of `onCanPlayThrough` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)
* [`onDurationChange`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/durationchange_event): An [`Event` handler](#event-handler) function. Fires when the media duration has updated.
* `onDurationChangeCapture`: A version of `onDurationChange` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)
* [`onEmptied`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/emptied_event): An [`Event` handler](#event-handler) function. Fires when the media has become empty.
* `onEmptiedCapture`: A version of `onEmptied` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)
* [`onEncrypted`](https://w3c.github.io/encrypted-media/#dom-evt-encrypted): An [`Event` handler](#event-handler) function. Fires when the browser encounters encrypted media.
* `onEncryptedCapture`: A version of `onEncrypted` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)
* [`onEnded`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/ended_event): An [`Event` handler](#event-handler) function. Fires when the playback stops because there's nothing left to play.
* `onEndedCapture`: A version of `onEnded` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)
* [`onError`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/error_event): An [`Event` handler](#event-handler) function. Fires when the resource could not be loaded.
* `onErrorCapture`: A version of `onError` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)
* [`onLoadedData`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/loadeddata_event): An [`Event` handler](#event-handler) function. Fires when the current playback frame has loaded.
* `onLoadedDataCapture`: A version of `onLoadedData` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)
* [`onLoadedMetadata`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/loadedmetadata_event): An [`Event` handler](#event-handler) function. Fires when metadata has loaded.
* `onLoadedMetadataCapture`: A version of `onLoadedMetadata` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)
* [`onLoadStart`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/loadstart_event): An [`Event` handler](#event-handler) function. Fires when the browser started loading the resource.
* `onLoadStartCapture`: A version of `onLoadStart` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)
* [`onPause`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/pause_event): An [`Event` handler](#event-handler) function. Fires when the media was paused.
* `onPauseCapture`: A version of `onPause` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)
* [`onPlay`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/play_event): An [`Event` handler](#event-handler) function. Fires when the media is no longer paused.
* `onPlayCapture`: A version of `onPlay` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)
* [`onPlaying`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/playing_event): An [`Event` handler](#event-handler) function. Fires when the media starts or restarts playing.
* `onPlayingCapture`: A version of `onPlaying` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)
* [`onProgress`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/progress_event): An [`Event` handler](#event-handler) function. Fires periodically while the resource is loading.
* `onProgressCapture`: A version of `onProgress` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)
* [`onRateChange`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/ratechange_event): An [`Event` handler](#event-handler) function. Fires when playback rate changes.
* `onRateChangeCapture`: A version of `onRateChange` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)
* `onResize`: An [`Event` handler](#event-handler) function. Fires when video changes size.
* `onResizeCapture`: A version of `onResize` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)
* [`onSeeked`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/seeked_event): An [`Event` handler](#event-handler) function. Fires when a seek operation completes.
* `onSeekedCapture`: A version of `onSeeked` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)
* [`onSeeking`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/seeking_event): An [`Event` handler](#event-handler) function. Fires when a seek operation starts.
* `onSeekingCapture`: A version of `onSeeking` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)
* [`onStalled`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/stalled_event): An [`Event` handler](#event-handler) function. Fires when the browser is waiting for data but it keeps not loading.
* `onStalledCapture`: A version of `onStalled` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)
* [`onSuspend`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/suspend_event): An [`Event` handler](#event-handler) function. Fires when loading the resource was suspended.
* `onSuspendCapture`: A version of `onSuspend` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)
* [`onTimeUpdate`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/timeupdate_event): An [`Event` handler](#event-handler) function. Fires when the current playback time updates.
* `onTimeUpdateCapture`: A version of `onTimeUpdate` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)
* [`onVolumeChange`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/volumechange_event): An [`Event` handler](#event-handler) function. Fires when the volume has changed.
* `onVolumeChangeCapture`: A version of `onVolumeChange` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)
* [`onWaiting`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/waiting_event): An [`Event` handler](#event-handler) function. Fires when the playback stopped due to temporary lack of data.
* `onWaitingCapture`: A version of `onWaiting` that fires in the [capture phase.](/learn/responding-to-events#capture-phase-events)

#### Caveats {/*common-caveats*/}

- You cannot pass both `children` and `dangerouslySetInnerHTML` at the same time.
- Some events (like `onAbort` and `onLoad`) don't bubble in the browser, but bubble in React.

---

### `ref` callback function {/*ref-callback*/}

Instead of a ref object (like the one returned by [`useRef`](/reference/react/useRef#manipulating-the-dom-with-a-ref)), you may pass a function to the `ref` attribute.

```js
<div ref={(node) => {
  console.log('Attached', node);

  return () => {
    console.log('Clean up', node)
  }
}}>
```

[See an example of using the `ref` callback.](/learn/manipulating-the-dom-with-refs#how-to-manage-a-list-of-refs-using-a-ref-callback)

When the `<div>` DOM node is added to the screen, React will call your `ref` callback with the DOM `node` as the argument. When that `<div>` DOM node is removed, React will call the cleanup function returned from the callback.

React will also call your `ref` callback whenever you pass a *different* `ref` callback. In the above example, `(node) => { ... }` is a different function on every render. When your component re-renders, the cleanup function returned by the *previous* function will be called, and the *next* function will be called with the DOM node. If no cleanup function is returned, the *previous* function will be called with `null` as the argument instead.

#### Parameters {/*ref-callback-parameters*/}

* `node`: A DOM node. React will pass you the DOM node when the ref gets attached. Unless you pass the same function reference for the `ref` callback on every render, the callback will get temporarily cleanup and re-create during every re-render of the component.

<Note>

#### React 19 added cleanup functions for `ref` callbacks. {/*react-19-added-cleanup-functions-for-ref-callbacks*/}

To support backwards compatibility, if a cleanup function is not returned from the `ref` callback, `node` will be called with `null` when the `ref` is detached. This behavior will be removed in a future version.

</Note>

#### Returns {/*returns*/}

* **optional** `cleanup function`: When the `ref` is detached, React will call the cleanup function. If a function is not returned by the `ref` callback, React will call the callback again with `null` as the argument when the `ref` gets detached. This behavior will be removed in a future version.

#### Caveats {/*caveats*/}

* When Strict Mode is on, React will **run one extra development-only setup+cleanup cycle** before the first real setup. This is a stress-test that ensures that your cleanup logic "mirrors" your setup logic and that it stops or undoes whatever the setup is doing. If this causes a problem, implement the cleanup function.
* When you pass a *different* `ref` callback, React will call the *previous* callback's cleanup function if provided. If no cleanup function is defined, the `ref` callback will be called with `null` as the argument. The *next* function will be called with the DOM node.

---

### React event object {/*react-event-object*/}

Your event handlers will receive a *React event object.* It is also sometimes known as a "synthetic event".

```js
<button onClick={e => {
  console.log(e); // React event object
}} />
```

It conforms to the same standard as the underlying DOM events, but fixes some browser inconsistencies.

Some React events do not map directly to the browser's native events. For example in `onMouseLeave`, `e.nativeEvent` will point to a `mouseout` event. The specific mapping is not part of the public API and may change in the future. If you need the underlying browser event for some reason, read it from `e.nativeEvent`.

#### Properties {/*react-event-object-properties*/}

React event objects implement some of the standard [`Event`](https://developer.mozilla.org/en-US/docs/Web/API/Event) properties:

* [`bubbles`](https://developer.mozilla.org/en-US/docs/Web/API/Event/bubbles): A boolean. Returns whether the event bubbles through the DOM.
* [`cancelable`](https://developer.mozilla.org/en-US/docs/Web/API/Event/cancelable): A boolean. Returns whether the event can be canceled.
* [`currentTarget`](https://developer.mozilla.org/en-US/docs/Web/API/Event/currentTarget): A DOM node. Returns the node to which the current handler is attached in the React tree.
* [`defaultPrevented`](https://developer.mozilla.org/en-US/docs/Web/API/Event/defaultPrevented): A boolean. Returns whether `preventDefault` was called.
* [`eventPhase`](https://developer.mozilla.org/en-US/docs/Web/API/Event/eventPhase): A number. Returns which phase the event is currently in.
* [`isTrusted`](https://developer.mozilla.org/en-US/docs/Web/API/Event/isTrusted): A boolean. Returns whether the event was initiated by user.
* [`target`](https://developer.mozilla.org/en-US/docs/Web/API/Event/target): A DOM node. Returns the node on which the event has occurred (which could be a distant child).
* [`timeStamp`](https://developer.mozilla.org/en-US/docs/Web/API/Event/timeStamp): A number. Returns the time when the event occurred.

Additionally, React event objects provide these properties:

* `nativeEvent`: A DOM [`Event`](https://developer.mozilla.org/en-US/docs/Web/API/Event). The original browser event object.

#### Methods {/*react-event-object-methods*/}

React event objects implement some of the standard [`Event`](https://developer.mozilla.org/en-US/docs/Web/API/Event) methods:

* [`preventDefault()`](https://developer.mozilla.org/en-US/docs/Web/API/Event/preventDefault): Prevents the default browser action for the event.
* [`stopPropagation()`](https://developer.mozilla.org/en-US/docs/Web/API/Event/stopPropagation): Stops the event propagation through the React tree.

Additionally, React event objects provide these methods:

* `isDefaultPrevented()`: Returns a boolean value indicating whether `preventDefault` was called.
* `isPropagationStopped()`: Returns a boolean value indicating whether `stopPropagation` was called.
* `persist()`: Not used with React DOM. With React Native, call this to read event's properties after the event.
* `isPersistent()`: Not used with React DOM. With React Native, returns whether `persist` has been called.

#### Caveats {/*react-event-object-caveats*/}

* The values of `currentTarget`, `eventPhase`, `target`, and `type` reflect the values your React code expects. Under the hood, React attaches event handlers at the root, but this is not reflected in React event objects. For example, `e.currentTarget` may not be the same as the underlying `e.nativeEvent.currentTarget`. For polyfilled events, `e.type` (React event type) may differ from `e.nativeEvent.type` (underlying type).

---

### `AnimationEvent` handler function {/*animationevent-handler*/}

An event handler type for the [CSS animation](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Animations/Using_CSS_animations) events.

```js
<div
  onAnimationStart={e => console.log('onAnimationStart')}
  onAnimationIteration={e => console.log('onAnimationIteration')}
  onAnimationEnd={e => console.log('onAnimationEnd')}
/>
```

#### Parameters {/*animationevent-handler-parameters*/}

* `e`: A [React event object](#react-event-object) with these extra [`AnimationEvent`](https://developer.mozilla.org/en-US/docs/Web/API/AnimationEvent) properties:
  * [`animationName`](https://developer.mozilla.org/en-US/docs/Web/API/AnimationEvent/animationName)
  * [`elapsedTime`](https://developer.mozilla.org/en-US/docs/Web/API/AnimationEvent/elapsedTime)
  * [`pseudoElement`](https://developer.mozilla.org/en-US/docs/Web/API/AnimationEvent/pseudoElement)

---

### `ClipboardEvent` handler function {/*clipboadevent-handler*/}

An event handler type for the [Clipboard API](https://developer.mozilla.org/en-US/docs/Web/API/Clipboard_API) events.

```js
<input
  onCopy={e => console.log('onCopy')}
  onCut={e => console.log('onCut')}
  onPaste={e => console.log('onPaste')}
/>
```

#### Parameters {/*clipboadevent-handler-parameters*/}

* `e`: A [React event object](#react-event-object) with these extra [`ClipboardEvent`](https://developer.mozilla.org/en-US/docs/Web/API/ClipboardEvent) properties:

  * [`clipboardData`](https://developer.mozilla.org/en-US/docs/Web/API/ClipboardEvent/clipboardData)

---

### `CompositionEvent` handler function {/*compositionevent-handler*/}

An event handler type for the [input method editor (IME)](https://developer.mozilla.org/en-US/docs/Glossary/Input_method_editor) events.

```js
<input
  onCompositionStart={e => console.log('onCompositionStart')}
  onCompositionUpdate={e => console.log('onCompositionUpdate')}
  onCompositionEnd={e => console.log('onCompositionEnd')}
/>
```

#### Parameters {/*compositionevent-handler-parameters*/}

* `e`: A [React event object](#react-event-object) with these extra [`CompositionEvent`](https://developer.mozilla.org/en-US/docs/Web/API/CompositionEvent) properties:
  * [`data`](https://developer.mozilla.org/en-US/docs/Web/API/CompositionEvent/data)

---

### `DragEvent` handler function {/*dragevent-handler*/}

An event handler type for the [HTML Drag and Drop API](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API) events.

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

#### Parameters {/*dragevent-handler-parameters*/}

* `e`: A [React event object](#react-event-object) with these extra [`DragEvent`](https://developer.mozilla.org/en-US/docs/Web/API/DragEvent) properties:
  * [`dataTransfer`](https://developer.mozilla.org/en-US/docs/Web/API/DragEvent/dataTransfer)

  It also includes the inherited [`MouseEvent`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent) properties:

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

  It also includes the inherited [`UIEvent`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent) properties:

  * [`detail`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/detail)
  * [`view`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/view)

---

### `FocusEvent` handler function {/*focusevent-handler*/}

An event handler type for the focus events.

```js
<input
  onFocus={e => console.log('onFocus')}
  onBlur={e => console.log('onBlur')}
/>
```

[See an example.](#handling-focus-events)

#### Parameters {/*focusevent-handler-parameters*/}

* `e`: A [React event object](#react-event-object) with these extra [`FocusEvent`](https://developer.mozilla.org/en-US/docs/Web/API/FocusEvent) properties:
  * [`relatedTarget`](https://developer.mozilla.org/en-US/docs/Web/API/FocusEvent/relatedTarget)

  It also includes the inherited [`UIEvent`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent) properties:

  * [`detail`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/detail)
  * [`view`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/view)

---

### `Event` handler function {/*event-handler*/}

An event handler type for generic events.

#### Parameters {/*event-handler-parameters*/}

* `e`: A [React event object](#react-event-object) with no additional properties.

---

### `InputEvent` handler function {/*inputevent-handler*/}

An event handler type for the `onBeforeInput` event.

```js
<input onBeforeInput={e => console.log('onBeforeInput')} />
```

#### Parameters {/*inputevent-handler-parameters*/}

* `e`: A [React event object](#react-event-object) with these extra [`InputEvent`](https://developer.mozilla.org/en-US/docs/Web/API/InputEvent) properties:
  * [`data`](https://developer.mozilla.org/en-US/docs/Web/API/InputEvent/data)

---

### `KeyboardEvent` handler function {/*keyboardevent-handler*/}

An event handler type for keyboard events.

```js
<input
  onKeyDown={e => console.log('onKeyDown')}
  onKeyUp={e => console.log('onKeyUp')}
/>
```

[See an example.](#handling-keyboard-events)

#### Parameters {/*keyboardevent-handler-parameters*/}

* `e`: A [React event object](#react-event-object) with these extra [`KeyboardEvent`](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent) properties:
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

  It also includes the inherited [`UIEvent`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent) properties:

  * [`detail`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/detail)
  * [`view`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/view)

---

### `MouseEvent` handler function {/*mouseevent-handler*/}

An event handler type for mouse events.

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

[See an example.](#handling-mouse-events)

#### Parameters {/*mouseevent-handler-parameters*/}

* `e`: A [React event object](#react-event-object) with these extra [`MouseEvent`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent) properties:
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

  It also includes the inherited [`UIEvent`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent) properties:

  * [`detail`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/detail)
  * [`view`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/view)

---

### `PointerEvent` handler function {/*pointerevent-handler*/}

An event handler type for [pointer events.](https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events)

```js
<div
  onPointerEnter={e => console.log('onPointerEnter')}
  onPointerMove={e => console.log('onPointerMove')}
  onPointerDown={e => console.log('onPointerDown')}
  onPointerUp={e => console.log('onPointerUp')}
  onPointerLeave={e => console.log('onPointerLeave')}
/>
```

[See an example.](#handling-pointer-events)

#### Parameters {/*pointerevent-handler-parameters*/}

* `e`: A [React event object](#react-event-object) with these extra [`PointerEvent`](https://developer.mozilla.org/en-US/docs/Web/API/PointerEvent) properties:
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

  It also includes the inherited [`MouseEvent`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent) properties:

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

  It also includes the inherited [`UIEvent`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent) properties:

  * [`detail`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/detail)
  * [`view`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/view)

---

### `TouchEvent` handler function {/*touchevent-handler*/}

An event handler type for [touch events.](https://developer.mozilla.org/en-US/docs/Web/API/Touch_events)

```js
<div
  onTouchStart={e => console.log('onTouchStart')}
  onTouchMove={e => console.log('onTouchMove')}
  onTouchEnd={e => console.log('onTouchEnd')}
  onTouchCancel={e => console.log('onTouchCancel')}
/>
```

#### Parameters {/*touchevent-handler-parameters*/}

* `e`: A [React event object](#react-event-object) with these extra [`TouchEvent`](https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent) properties:
  * [`altKey`](https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent/altKey)
  * [`ctrlKey`](https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent/ctrlKey)
  * [`changedTouches`](https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent/changedTouches)
  * [`getModifierState(key)`](https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent/getModifierState)
  * [`metaKey`](https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent/metaKey)
  * [`shiftKey`](https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent/shiftKey)
  * [`touches`](https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent/touches)
  * [`targetTouches`](https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent/targetTouches)

  It also includes the inherited [`UIEvent`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent) properties:

  * [`detail`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/detail)
  * [`view`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/view)

---

### `TransitionEvent` handler function {/*transitionevent-handler*/}

An event handler type for the CSS transition events.

```js
<div
  onTransitionEnd={e => console.log('onTransitionEnd')}
/>
```

#### Parameters {/*transitionevent-handler-parameters*/}

* `e`: A [React event object](#react-event-object) with these extra [`TransitionEvent`](https://developer.mozilla.org/en-US/docs/Web/API/TransitionEvent) properties:
  * [`elapsedTime`](https://developer.mozilla.org/en-US/docs/Web/API/TransitionEvent/elapsedTime)
  * [`propertyName`](https://developer.mozilla.org/en-US/docs/Web/API/TransitionEvent/propertyName)
  * [`pseudoElement`](https://developer.mozilla.org/en-US/docs/Web/API/TransitionEvent/pseudoElement)

---

### `UIEvent` handler function {/*uievent-handler*/}

An event handler type for generic UI events.

```js
<div
  onScroll={e => console.log('onScroll')}
/>
```

#### Parameters {/*uievent-handler-parameters*/}

* `e`: A [React event object](#react-event-object) with these extra [`UIEvent`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent) properties:
  * [`detail`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/detail)
  * [`view`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/view)

---

### `WheelEvent` handler function {/*wheelevent-handler*/}

An event handler type for the `onWheel` event.

```js
<div
  onWheel={e => console.log('onWheel')}
/>
```

#### Parameters {/*wheelevent-handler-parameters*/}

* `e`: A [React event object](#react-event-object) with these extra [`WheelEvent`](https://developer.mozilla.org/en-US/docs/Web/API/WheelEvent) properties:
  * [`deltaMode`](https://developer.mozilla.org/en-US/docs/Web/API/WheelEvent/deltaMode)
  * [`deltaX`](https://developer.mozilla.org/en-US/docs/Web/API/WheelEvent/deltaX)
  * [`deltaY`](https://developer.mozilla.org/en-US/docs/Web/API/WheelEvent/deltaY)
  * [`deltaZ`](https://developer.mozilla.org/en-US/docs/Web/API/WheelEvent/deltaZ)


  It also includes the inherited [`MouseEvent`](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent) properties:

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

  It also includes the inherited [`UIEvent`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent) properties:

  * [`detail`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/detail)
  * [`view`](https://developer.mozilla.org/en-US/docs/Web/API/UIEvent/view)

---

## Usage {/*usage*/}

### Applying CSS styles {/*applying-css-styles*/}

In React, you specify a CSS class with [`className`.](https://developer.mozilla.org/en-US/docs/Web/API/Element/className) It works like the `class` attribute in HTML:

```js
<img className="avatar" />
```

Then you write the CSS rules for it in a separate CSS file:

```css
/* In your CSS */
.avatar {
  border-radius: 50%;
}
```

React does not prescribe how you add CSS files. In the simplest case, you'll add a [`<link>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/link) tag to your HTML. If you use a build tool or a framework, consult its documentation to learn how to add a CSS file to your project.

Sometimes, the style values depend on data. Use the `style` attribute to pass some styles dynamically:

```js {3-6}
<img
  className="avatar"
  style={{
    width: user.imageSize,
    height: user.imageSize
  }}
/>
```


In the above example, `style={{}}` is not a special syntax, but a regular `{}` object inside the `style={ }` [JSX curly braces.](/learn/javascript-in-jsx-with-curly-braces) We recommend only using the `style` attribute when your styles depend on JavaScript variables.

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

#### How to apply multiple CSS classes conditionally? {/*how-to-apply-multiple-css-classes-conditionally*/}

To apply CSS classes conditionally, you need to produce the `className` string yourself using JavaScript.

For example, `className={'row ' + (isSelected ? 'selected': '')}` will produce either `className="row"` or `className="row selected"` depending on whether `isSelected` is `true`.

To make this more readable, you can use a tiny helper library like [`classnames`:](https://github.com/JedWatson/classnames)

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

It is especially convenient if you have multiple conditional classes:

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

### Manipulating a DOM node with a ref {/*manipulating-a-dom-node-with-a-ref*/}

Sometimes, you'll need to get the browser DOM node associated with a tag in JSX. For example, if you want to focus an `<input>` when a button is clicked, you need to call [`focus()`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/focus) on the browser `<input>` DOM node.

To obtain the browser DOM node for a tag, [declare a ref](/reference/react/useRef) and pass it as the `ref` attribute to that tag:

```js {7}
import { useRef } from 'react';

export default function Form() {
  const inputRef = useRef(null);
  // ...
  return (
    <input ref={inputRef} />
    // ...
```

React will put the DOM node into `inputRef.current` after it's been rendered to the screen.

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

Read more about [manipulating DOM with refs](/learn/manipulating-the-dom-with-refs) and [check out more examples.](/reference/react/useRef#usage)

For more advanced use cases, the `ref` attribute also accepts a [callback function.](#ref-callback)

---

### Dangerously setting the inner HTML {/*dangerously-setting-the-inner-html*/}

You can pass a raw HTML string or a [`TrustedHTML`](https://developer.mozilla.org/en-US/docs/Web/API/TrustedHTML) value to an element like so:

```js
const markup = { __html: '<p>some raw html</p>' };
return <div dangerouslySetInnerHTML={markup} />;
```

**This is dangerous. As with the underlying DOM [`innerHTML`](https://developer.mozilla.org/en-US/docs/Web/API/Element/innerHTML) property, you must exercise extreme caution! Unless the markup is coming from a completely trusted source, it is trivial to introduce an [XSS](https://en.wikipedia.org/wiki/Cross-site_scripting) vulnerability this way.**

If your site enforces [Trusted Types](https://developer.mozilla.org/en-US/docs/Web/API/Trusted_Types_API), pass a `TrustedHTML` value created by your security policy as `__html`. React passes the value to the browser without converting it to a string, allowing the browser to validate it. Your policy must still ensure that any input used to create the value is trusted and sanitized.

For example, if you use a Markdown library that converts Markdown to HTML, you trust that its parser doesn't contain bugs, and the user only sees their own input, you can display the resulting HTML like this:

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

The `{__html}` object should be created as close to where the HTML is generated as possible, like the above example does in the `renderMarkdownToHTML` function. This ensures that all raw HTML being used in your code is explicitly marked as such, and that only variables that you expect to contain HTML are passed to `dangerouslySetInnerHTML`. It is not recommended to create the object inline like `<div dangerouslySetInnerHTML={{__html: markup}} />`.

To see why rendering arbitrary HTML is dangerous, replace the code above with this:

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

The code embedded in the HTML will run. A hacker could use this security hole to steal user information or to perform actions on their behalf. **Only use `dangerouslySetInnerHTML` with trusted and sanitized data.**

---

### Handling mouse events {/*handling-mouse-events*/}

This example shows some common [mouse events](#mouseevent-handler) and when they fire.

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

### Handling pointer events {/*handling-pointer-events*/}

This example shows some common [pointer events](#pointerevent-handler) and when they fire.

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

### Handling focus events {/*handling-focus-events*/}

In React, [focus events](#focusevent-handler) bubble. You can use the `currentTarget` and `relatedTarget` to differentiate if the focusing or blurring events originated from outside of the parent element. The example shows how to detect focusing a child, focusing the parent element, and how to detect focus entering or leaving the whole subtree.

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

### Handling keyboard events {/*handling-keyboard-events*/}

This example shows some common [keyboard events](#keyboardevent-handler) and when they fire.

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
