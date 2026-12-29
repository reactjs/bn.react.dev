---
title: শর্তসাপেক্ষ রেন্ডারিং
---

<Intro>

আপনার কম্পোনেন্টগুলোকে প্রায়ই ভিন্ন ভিন্ন শর্তের উপর নির্ভর করে আলাদা আলাদা জিনিস দেখাতে হয়। React-এ আপনি `if` স্টেটমেন্ট, `&&`, এবং `? :` অপারেটরের মতো জাভাস্ক্রিপ্ট সিনট্যাক্স ব্যবহার করে শর্তসাপেক্ষে JSX রেন্ডার করতে পারেন।

</Intro>

<YouWillLearn>

* কোনো শর্তের উপর নির্ভর করে কীভাবে ভিন্ন JSX রিটার্ন করতে হয়
* কীভাবে শর্তসাপেক্ষে JSX-এর কোনো অংশ অন্তর্ভুক্ত বা বাদ দিতে হয়
* React কোডবেইজে সাধারণত ব্যবহৃত শর্তসাপেক্ষ সিনট্যাক্স শর্টকাটগুলো

</YouWillLearn>

## শর্তসাপেক্ষে JSX রিটার্ন করা {/*conditionally-returning-jsx*/}

ধরুন আপনার একটি `PackingList` কম্পোনেন্ট আছে যা কয়েকটি `Item` রেন্ডার করে, যেগুলো প্যাক করা হয়েছে কি না তা চিহ্নিত করা যায়:

<Sandpack>

```js
function Item({ name, isPacked }) {
  return <li className="item">{name}</li>;
}

export default function PackingList() {
  return (
    <section>
      <h1>Sally Ride's Packing List</h1>
      <ul>
        <Item
          isPacked={true}
          name="Space suit"
        />
        <Item
          isPacked={true}
          name="Helmet with a golden leaf"
        />
        <Item
          isPacked={false}
          name="Photo of Tam"
        />
      </ul>
    </section>
  );
}
```

</Sandpack>

খেয়াল করুন, কিছু `Item` কম্পোনেন্টের `isPacked` প্রপটি `false`-এর বদলে `true` সেট করা আছে। আপনি চান যে `isPacked={true}` হলে প্যাক করা আইটেমগুলোর সাথে একটি টিকচিহ্ন (✅) যোগ হোক।

আপনি এটিকে এভাবে একটি [`if`/`else` স্টেটমেন্ট](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/if...else) হিসেবে লিখতে পারেন:

```js
if (isPacked) {
  return <li className="item">{name} ✅</li>;
}
return <li className="item">{name}</li>;
```

`isPacked` প্রপটি `true` হলে এই কোডটি **একটি ভিন্ন JSX ট্রি রিটার্ন করে।** এই পরিবর্তনের ফলে কিছু আইটেমের শেষে একটি টিকচিহ্ন যুক্ত হয়:

<Sandpack>

```js
function Item({ name, isPacked }) {
  if (isPacked) {
    return <li className="item">{name} ✅</li>;
  }
  return <li className="item">{name}</li>;
}

export default function PackingList() {
  return (
    <section>
      <h1>Sally Ride's Packing List</h1>
      <ul>
        <Item
          isPacked={true}
          name="Space suit"
        />
        <Item
          isPacked={true}
          name="Helmet with a golden leaf"
        />
        <Item
          isPacked={false}
          name="Photo of Tam"
        />
      </ul>
    </section>
  );
}
```

</Sandpack>

দুটি ক্ষেত্রে কী রিটার্ন হচ্ছে তা পরিবর্তন করে দেখুন, আর ফলাফল কীভাবে বদলায় তা লক্ষ করুন!

খেয়াল করুন কীভাবে আপনি জাভাস্ক্রিপ্টের `if` ও `return` স্টেটমেন্ট দিয়ে ব্রাঞ্চিং লজিক তৈরি করছেন। React-এ কন্ট্রোল ফ্লো (যেমন শর্ত) জাভাস্ক্রিপ্টের মাধ্যমেই নিয়ন্ত্রিত হয়।

### `null` দিয়ে শর্তসাপেক্ষে কিছু রিটার্ন না করা {/*conditionally-returning-nothing-with-null*/}

কিছু পরিস্থিতিতে আপনি হয়তো একেবারেই কিছু রেন্ডার করতে চাইবেন না। উদাহরণস্বরূপ, ধরুন আপনি প্যাক করা আইটেমগুলো মোটেও দেখাতে চান না। একটি কম্পোনেন্টকে অবশ্যই কিছু না কিছু রিটার্ন করতে হয়। সেক্ষেত্রে আপনি `null` রিটার্ন করতে পারেন:

```js
if (isPacked) {
  return null;
}
return <li className="item">{name}</li>;
```

`isPacked` যদি true হয়, তবে কম্পোনেন্টটি কিছুই রিটার্ন করবে না—অর্থাৎ `null` রিটার্ন করবে। অন্যথায়, রেন্ডার করার জন্য JSX রিটার্ন করবে।

<Sandpack>

```js
function Item({ name, isPacked }) {
  if (isPacked) {
    return null;
  }
  return <li className="item">{name}</li>;
}

export default function PackingList() {
  return (
    <section>
      <h1>Sally Ride's Packing List</h1>
      <ul>
        <Item
          isPacked={true}
          name="Space suit"
        />
        <Item
          isPacked={true}
          name="Helmet with a golden leaf"
        />
        <Item
          isPacked={false}
          name="Photo of Tam"
        />
      </ul>
    </section>
  );
}
```

</Sandpack>

বাস্তবে, কোনো কম্পোনেন্ট থেকে `null` রিটার্ন করা খুব একটা প্রচলিত নয়, কারণ যে ডেভেলপার এটি রেন্ডার করার চেষ্টা করছেন তিনি এতে অবাক হতে পারেন। বরং বেশিরভাগ সময় আপনি প্যারেন্ট কম্পোনেন্টের JSX-এ শর্তসাপেক্ষে কম্পোনেন্টটি অন্তর্ভুক্ত বা বাদ দেবেন। চলুন দেখা যাক কীভাবে তা করতে হয়!

## শর্তসাপেক্ষে JSX অন্তর্ভুক্ত করা {/*conditionally-including-jsx*/}

আগের উদাহরণে আপনি নিয়ন্ত্রণ করেছেন কম্পোনেন্টটি কোন JSX ট্রি (যদি আদৌ কোনোটি রিটার্ন করে!) রিটার্ন করবে। রেন্ডার আউটপুটে আপনি হয়তো ইতিমধ্যেই কিছু পুনরাবৃত্তি লক্ষ করেছেন:

```js
<li className="item">{name} ✅</li>
```

এর সাথে নিচের লাইনটির অনেকটাই মিল রয়েছে:

```js
<li className="item">{name}</li>
```

দুটি শর্তসাপেক্ষ শাখাই `<li className="item">...</li>` রিটার্ন করে:

```js
if (isPacked) {
  return <li className="item">{name} ✅</li>;
}
return <li className="item">{name}</li>;
```

এই পুনরাবৃত্তি ক্ষতিকর না হলেও এটি আপনার কোড রক্ষণাবেক্ষণ করা কঠিন করে তুলতে পারে। ধরুন আপনি `className` পরিবর্তন করতে চান—তখন কোডের দুটি জায়গায় তা বদলাতে হবে! এমন পরিস্থিতিতে আপনি কোডকে আরও [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself) রাখতে শর্তসাপেক্ষে অল্প একটু JSX অন্তর্ভুক্ত করতে পারেন।

### শর্তসাপেক্ষ (টার্নারি) অপারেটর (`? :`) {/*conditional-ternary-operator--*/}

শর্তসাপেক্ষ এক্সপ্রেশন লেখার জন্য জাভাস্ক্রিপ্টে একটি সংক্ষিপ্ত সিনট্যাক্স রয়েছে—[শর্তসাপেক্ষ অপারেটর](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Conditional_Operator) বা "টার্নারি অপারেটর"।

এটির পরিবর্তে:

```js
if (isPacked) {
  return <li className="item">{name} ✅</li>;
}
return <li className="item">{name}</li>;
```

আপনি এটি লিখতে পারেন:

```js
return (
  <li className="item">
    {isPacked ? name + ' ✅' : name}
  </li>
);
```

আপনি এটি এভাবে পড়তে পারেন: *"যদি `isPacked` সত্য হয়, তাহলে (`?`) `name + ' ✅'` রেন্ডার করো, অন্যথায় (`:`) `name` রেন্ডার করো"*।

<DeepDive>

#### এই দুটি উদাহরণ কি পুরোপুরি সমতুল্য? {/*are-these-two-examples-fully-equivalent*/}

আপনি যদি অবজেক্ট-অরিয়েন্টেড প্রোগ্রামিং ব্যাকগ্রাউন্ড থেকে আসেন, তবে মনে হতে পারে উপরের দুটি উদাহরণের মধ্যে সূক্ষ্ম পার্থক্য আছে, কারণ একটিতে `<li>`-এর দুটি আলাদা "ইনস্ট্যান্স" তৈরি হতে পারে। কিন্তু JSX এলিমেন্টগুলো "ইনস্ট্যান্স" নয়, কারণ এগুলো কোনো অভ্যন্তরীণ স্টেট ধরে রাখে না এবং এগুলো আসল DOM নোড নয়। এগুলো ব্লুপ্রিন্টের মতো হালকা বিবরণ মাত্র। তাই এই দুটি উদাহরণ আসলে *পুরোপুরিই* সমতুল্য। এটি কীভাবে কাজ করে তা [স্টেট সংরক্ষণ এবং রিসেট করা](/learn/preserving-and-resetting-state) পেইজে বিস্তারিত আলোচনা করা হয়েছে।

</DeepDive>

এবার ধরুন, সম্পন্ন হওয়া আইটেমের টেক্সট কেটে দেওয়ার (strike out) জন্য আপনি সেটি আরেকটি HTML ট্যাগে, যেমন `<del>`-এর ভেতরে মুড়ে দিতে চান। প্রতিটি ক্ষেত্রে আরও JSX নেস্ট করা সহজ করতে আপনি আরও নিউলাইন ও প্রথম বন্ধনী (parentheses) যোগ করতে পারেন:

<Sandpack>

```js
function Item({ name, isPacked }) {
  return (
    <li className="item">
      {isPacked ? (
        <del>
          {name + ' ✅'}
        </del>
      ) : (
        name
      )}
    </li>
  );
}

export default function PackingList() {
  return (
    <section>
      <h1>Sally Ride's Packing List</h1>
      <ul>
        <Item
          isPacked={true}
          name="Space suit"
        />
        <Item
          isPacked={true}
          name="Helmet with a golden leaf"
        />
        <Item
          isPacked={false}
          name="Photo of Tam"
        />
      </ul>
    </section>
  );
}
```

</Sandpack>

সহজ শর্তের জন্য এই ধরনটি বেশ ভালো কাজ করে, তবে এটি পরিমিতভাবে ব্যবহার করুন। অতিরিক্ত নেস্টেড শর্তসাপেক্ষ মার্কআপের কারণে আপনার কম্পোনেন্টগুলো জটিল হয়ে পড়লে কোড পরিচ্ছন্ন রাখতে চাইল্ড কম্পোনেন্ট আলাদা করে নেওয়ার কথা বিবেচনা করুন। React-এ মার্কআপ আপনার কোডেরই অংশ, তাই জটিল এক্সপ্রেশন গুছিয়ে রাখতে আপনি ভ্যারিয়েবল ও ফাংশনের মতো টুল ব্যবহার করতে পারেন।

### লজিক্যাল AND অপারেটর (`&&`) {/*logical-and-operator-*/}

আরেকটি প্রচলিত শর্টকাট যা আপনি প্রায়ই দেখবেন তা হলো [জাভাস্ক্রিপ্টের লজিক্যাল AND (`&&`) অপারেটর।](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Logical_AND#:~:text=The%20logical%20AND%20(%20%26%26%20)%20operator,it%20returns%20a%20Boolean%20value.) React কম্পোনেন্টের ভেতরে এটি প্রায়ই ব্যবহৃত হয় যখন আপনি শর্তটি সত্য হলে কিছু JSX রেন্ডার করতে চান, **অথবা অন্যথায় কিছুই রেন্ডার করতে চান না।** `&&` ব্যবহার করে আপনি কেবল `isPacked` `true` হলেই শর্তসাপেক্ষে টিকচিহ্নটি রেন্ডার করতে পারেন:

```js
return (
  <li className="item">
    {name} {isPacked && '✅'}
  </li>
);
```

আপনি এটি এভাবে পড়তে পারেন: *"যদি `isPacked` সত্য হয়, তাহলে (`&&`) টিকচিহ্নটি রেন্ডার করো, অন্যথায় কিছুই রেন্ডার কোরো না"*।

চলুন এর প্রয়োগ দেখা যাক:

<Sandpack>

```js
function Item({ name, isPacked }) {
  return (
    <li className="item">
      {name} {isPacked && '✅'}
    </li>
  );
}

export default function PackingList() {
  return (
    <section>
      <h1>Sally Ride's Packing List</h1>
      <ul>
        <Item
          isPacked={true}
          name="Space suit"
        />
        <Item
          isPacked={true}
          name="Helmet with a golden leaf"
        />
        <Item
          isPacked={false}
          name="Photo of Tam"
        />
      </ul>
    </section>
  );
}
```

</Sandpack>

একটি [জাভাস্ক্রিপ্ট && এক্সপ্রেশন](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Logical_AND) বাম পাশের অংশটি (আমাদের শর্ত) `true` হলে ডান পাশের ভ্যালুটি (আমাদের ক্ষেত্রে টিকচিহ্ন) রিটার্ন করে। কিন্তু শর্তটি `false` হলে পুরো এক্সপ্রেশনটিই `false` হয়ে যায়। React `null` বা `undefined`-এর মতো `false`-কেও JSX ট্রিতে একটি "ফাঁকা জায়গা" (hole) হিসেবে গণ্য করে এবং এর জায়গায় কিছুই রেন্ডার করে না।


<Pitfall>

**`&&`-এর বাম পাশে সংখ্যা বসাবেন না।**

শর্ত যাচাই করার জন্য জাভাস্ক্রিপ্ট বাম পাশের অংশটিকে স্বয়ংক্রিয়ভাবে বুলিয়ানে রূপান্তর করে। তবে বাম পাশের ভ্যালু `0` হলে পুরো এক্সপ্রেশনটির ভ্যালুই `0` হয়ে যায়, আর React তখন কিছুই না দেখানোর বদলে নির্দ্বিধায় `0` রেন্ডার করে দেয়।

উদাহরণস্বরূপ, একটি সাধারণ ভুল হলো `messageCount && <p>New messages</p>`-এর মতো কোড লেখা। সহজেই মনে হতে পারে যে `messageCount` `0` হলে এটি কিছুই রেন্ডার করবে না, কিন্তু এটি আসলে `0` সংখ্যাটিই রেন্ডার করে ফেলে!

এটি ঠিক করতে বাম পাশের অংশটিকে বুলিয়ান করে নিন: `messageCount > 0 && <p>New messages</p>`।

</Pitfall>

### শর্তসাপেক্ষে একটি ভ্যারিয়েবলে JSX অ্যাসাইন করা {/*conditionally-assigning-jsx-to-a-variable*/}

শর্টকাটগুলো যখন সহজবোধ্য কোড লেখার পথে বাধা হয়ে দাঁড়ায়, তখন একটি `if` স্টেটমেন্ট ও একটি ভ্যারিয়েবল ব্যবহার করে দেখুন। [`let`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let) দিয়ে ডিক্লেয়ার করা ভ্যারিয়েবলে নতুন ভ্যালু অ্যাসাইন করা যায়, তাই প্রথমে যে ডিফল্ট কনটেন্টটি দেখাতে চান—অর্থাৎ নামটি—তা দিয়ে শুরু করুন:

```js
let itemContent = name;
```

`isPacked` `true` হলে `itemContent`-এ একটি JSX এক্সপ্রেশন পুনরায় অ্যাসাইন করতে একটি `if` স্টেটমেন্ট ব্যবহার করুন:

```js
if (isPacked) {
  itemContent = name + " ✅";
}
```

[কার্লি ব্রেস "জাভাস্ক্রিপ্টের জগতে জানালা" খুলে দেয়।](/learn/javascript-in-jsx-with-curly-braces#using-curly-braces-a-window-into-the-javascript-world) রিটার্ন করা JSX ট্রিতে কার্লি ব্রেস দিয়ে ভ্যারিয়েবলটি বসিয়ে দিন, ফলে আগে হিসাব করা এক্সপ্রেশনটি JSX-এর ভেতরে যুক্ত হয়ে যাবে:

```js
<li className="item">
  {itemContent}
</li>
```

এই ধরনটি সবচেয়ে বেশি শব্দবহুল, তবে এটি সবচেয়ে নমনীয়ও বটে। চলুন এর প্রয়োগ দেখা যাক:

<Sandpack>

```js
function Item({ name, isPacked }) {
  let itemContent = name;
  if (isPacked) {
    itemContent = name + " ✅";
  }
  return (
    <li className="item">
      {itemContent}
    </li>
  );
}

export default function PackingList() {
  return (
    <section>
      <h1>Sally Ride's Packing List</h1>
      <ul>
        <Item
          isPacked={true}
          name="Space suit"
        />
        <Item
          isPacked={true}
          name="Helmet with a golden leaf"
        />
        <Item
          isPacked={false}
          name="Photo of Tam"
        />
      </ul>
    </section>
  );
}
```

</Sandpack>

আগের মতোই, এটি কেবল টেক্সটের জন্য নয়, যেকোনো JSX-এর ক্ষেত্রেও কাজ করে:

<Sandpack>

```js
function Item({ name, isPacked }) {
  let itemContent = name;
  if (isPacked) {
    itemContent = (
      <del>
        {name + " ✅"}
      </del>
    );
  }
  return (
    <li className="item">
      {itemContent}
    </li>
  );
}

export default function PackingList() {
  return (
    <section>
      <h1>Sally Ride's Packing List</h1>
      <ul>
        <Item
          isPacked={true}
          name="Space suit"
        />
        <Item
          isPacked={true}
          name="Helmet with a golden leaf"
        />
        <Item
          isPacked={false}
          name="Photo of Tam"
        />
      </ul>
    </section>
  );
}
```

</Sandpack>

আপনি যদি জাভাস্ক্রিপ্টের সাথে পরিচিত না হন, তবে শুরুর দিকে এত ধরনের স্টাইল কিছুটা জটিল মনে হতে পারে। তবে এগুলো শিখে নিলে শুধু React কম্পোনেন্টই নয়—যেকোনো জাভাস্ক্রিপ্ট কোড পড়া ও লেখাতেই আপনার সুবিধা হবে! শুরু করার জন্য আপনার পছন্দের যেকোনো একটি বেছে নিন, আর বাকিগুলো কীভাবে কাজ করে তা ভুলে গেলে পরে আবার এই রেফারেন্সটি দেখে নিতে পারবেন।

<Recap>

* React-এ আপনি জাভাস্ক্রিপ্ট দিয়ে ব্রাঞ্চিং লজিক নিয়ন্ত্রণ করেন।
* আপনি `if` স্টেটমেন্ট ব্যবহার করে শর্তসাপেক্ষে একটি JSX এক্সপ্রেশন রিটার্ন করতে পারেন।
* আপনি শর্তসাপেক্ষে কিছু JSX একটি ভ্যারিয়েবলে সংরক্ষণ করে কার্লি ব্রেস ব্যবহার করে অন্য JSX-এর ভেতরে অন্তর্ভুক্ত করতে পারেন।
* JSX-এ `{cond ? <A /> : <B />}`-এর অর্থ হলো *"যদি `cond` সত্য হয়, তবে `<A />` রেন্ডার করো, অন্যথায় `<B />`"*।
* JSX-এ `{cond && <A />}`-এর অর্থ হলো *"যদি `cond` সত্য হয়, তবে `<A />` রেন্ডার করো, অন্যথায় কিছুই নয়"*।
* এই শর্টকাটগুলো বেশ প্রচলিত, তবে আপনি সহজ `if` পছন্দ করলে এগুলো ব্যবহার না করলেও চলবে।

</Recap>



<Challenges>

#### `? :` দিয়ে অসম্পূর্ণ আইটেমের জন্য একটি আইকন দেখান {/*show-an-icon-for-incomplete-items-with--*/}

`isPacked` যদি `true` না হয় তবে ❌ রেন্ডার করতে শর্তসাপেক্ষ অপারেটর (`cond ? a : b`) ব্যবহার করুন।

<Sandpack>

```js
function Item({ name, isPacked }) {
  return (
    <li className="item">
      {name} {isPacked && '✅'}
    </li>
  );
}

export default function PackingList() {
  return (
    <section>
      <h1>Sally Ride's Packing List</h1>
      <ul>
        <Item
          isPacked={true}
          name="Space suit"
        />
        <Item
          isPacked={true}
          name="Helmet with a golden leaf"
        />
        <Item
          isPacked={false}
          name="Photo of Tam"
        />
      </ul>
    </section>
  );
}
```

</Sandpack>

<Solution>

<Sandpack>

```js
function Item({ name, isPacked }) {
  return (
    <li className="item">
      {name} {isPacked ? '✅' : '❌'}
    </li>
  );
}

export default function PackingList() {
  return (
    <section>
      <h1>Sally Ride's Packing List</h1>
      <ul>
        <Item
          isPacked={true}
          name="Space suit"
        />
        <Item
          isPacked={true}
          name="Helmet with a golden leaf"
        />
        <Item
          isPacked={false}
          name="Photo of Tam"
        />
      </ul>
    </section>
  );
}
```

</Sandpack>

</Solution>

#### `&&` দিয়ে আইটেমের গুরুত্ব দেখান {/*show-the-item-importance-with-*/}

এই উদাহরণে প্রতিটি `Item` একটি সংখ্যাসূচক `importance` প্রপ পায়। যে আইটেমগুলোর গুরুত্ব শূন্য নয়, কেবল সেগুলোর ক্ষেত্রেই ইটালিক ফন্টে "_(Importance: X)_" রেন্ডার করতে `&&` অপারেটর ব্যবহার করুন। আপনার আইটেম তালিকাটি শেষ পর্যন্ত দেখতে এমন হওয়া উচিত:

* Space suit _(Importance: 9)_
* Helmet with a golden leaf
* Photo of Tam _(Importance: 6)_

দুটি লেবেলের মাঝে একটি স্পেস যোগ করতে ভুলবেন না!

<Sandpack>

```js
function Item({ name, importance }) {
  return (
    <li className="item">
      {name}
    </li>
  );
}

export default function PackingList() {
  return (
    <section>
      <h1>Sally Ride's Packing List</h1>
      <ul>
        <Item
          importance={9}
          name="Space suit"
        />
        <Item
          importance={0}
          name="Helmet with a golden leaf"
        />
        <Item
          importance={6}
          name="Photo of Tam"
        />
      </ul>
    </section>
  );
}
```

</Sandpack>

<Solution>

এটি কাজ করবে:

<Sandpack>

```js
function Item({ name, importance }) {
  return (
    <li className="item">
      {name}
      {importance > 0 && ' '}
      {importance > 0 &&
        <i>(Importance: {importance})</i>
      }
    </li>
  );
}

export default function PackingList() {
  return (
    <section>
      <h1>Sally Ride's Packing List</h1>
      <ul>
        <Item
          importance={9}
          name="Space suit"
        />
        <Item
          importance={0}
          name="Helmet with a golden leaf"
        />
        <Item
          importance={6}
          name="Photo of Tam"
        />
      </ul>
    </section>
  );
}
```

</Sandpack>

খেয়াল রাখবেন, `importance && ...`-এর বদলে অবশ্যই `importance > 0 && ...` লিখতে হবে, যেন `importance` `0` হলে ফলাফল হিসেবে `0` রেন্ডার না হয়ে যায়!

এই সমাধানে নাম ও গুরুত্বের লেবেলের মাঝে একটি স্পেস বসাতে দুটি আলাদা শর্ত ব্যবহার করা হয়েছে। বিকল্প হিসেবে আপনি শুরুতে স্পেসসহ একটি Fragment ব্যবহার করতে পারেন: `importance > 0 && <> <i>...</i></>`, অথবা সরাসরি `<i>`-এর ভেতরেই শুরুতে একটি স্পেস যোগ করতে পারেন: `importance > 0 && <i> ...</i>`।

</Solution>

#### একগুচ্ছ `? :`-কে `if` ও ভ্যারিয়েবলে রিফ্যাক্টর করুন {/*refactor-a-series-of---to-if-and-variables*/}

এই `Drink` কম্পোনেন্টটি `name` প্রপ `"tea"` না `"coffee"` তার উপর নির্ভর করে ভিন্ন তথ্য দেখাতে একগুচ্ছ `? :` শর্ত ব্যবহার করে। সমস্যা হলো, প্রতিটি পানীয়ের তথ্য একাধিক শর্তের মধ্যে ছড়িয়ে আছে। তিনটি `? :` শর্তের বদলে একটিমাত্র `if` স্টেটমেন্ট ব্যবহার করে কোডটি রিফ্যাক্টর করুন।

<Sandpack>

```js
function Drink({ name }) {
  return (
    <section>
      <h1>{name}</h1>
      <dl>
        <dt>Part of plant</dt>
        <dd>{name === 'tea' ? 'leaf' : 'bean'}</dd>
        <dt>Caffeine content</dt>
        <dd>{name === 'tea' ? '15–70 mg/cup' : '80–185 mg/cup'}</dd>
        <dt>Age</dt>
        <dd>{name === 'tea' ? '4,000+ years' : '1,000+ years'}</dd>
      </dl>
    </section>
  );
}

export default function DrinkList() {
  return (
    <div>
      <Drink name="tea" />
      <Drink name="coffee" />
    </div>
  );
}
```

</Sandpack>

`if` ব্যবহার করে কোডটি রিফ্যাক্টর করার পর, এটিকে আরও সহজ করার কোনো উপায় কি আপনার মাথায় আসছে?

<Solution>

এটি করার একাধিক উপায় আছে, তবে এখানে একটি শুরুর উপায় দেওয়া হলো:

<Sandpack>

```js
function Drink({ name }) {
  let part, caffeine, age;
  if (name === 'tea') {
    part = 'leaf';
    caffeine = '15–70 mg/cup';
    age = '4,000+ years';
  } else if (name === 'coffee') {
    part = 'bean';
    caffeine = '80–185 mg/cup';
    age = '1,000+ years';
  }
  return (
    <section>
      <h1>{name}</h1>
      <dl>
        <dt>Part of plant</dt>
        <dd>{part}</dd>
        <dt>Caffeine content</dt>
        <dd>{caffeine}</dd>
        <dt>Age</dt>
        <dd>{age}</dd>
      </dl>
    </section>
  );
}

export default function DrinkList() {
  return (
    <div>
      <Drink name="tea" />
      <Drink name="coffee" />
    </div>
  );
}
```

</Sandpack>

এখানে প্রতিটি পানীয়ের তথ্য একাধিক শর্তে ছড়িয়ে না রেখে একসাথে গুছিয়ে রাখা হয়েছে। এর ফলে ভবিষ্যতে নতুন পানীয় যোগ করা সহজ হবে।

আরেকটি সমাধান হলো, তথ্যগুলোকে অবজেক্টের ভেতরে সরিয়ে নিয়ে শর্তটি পুরোপুরি বাদ দেওয়া:

<Sandpack>

```js
const drinks = {
  tea: {
    part: 'leaf',
    caffeine: '15–70 mg/cup',
    age: '4,000+ years'
  },
  coffee: {
    part: 'bean',
    caffeine: '80–185 mg/cup',
    age: '1,000+ years'
  }
};

function Drink({ name }) {
  const info = drinks[name];
  return (
    <section>
      <h1>{name}</h1>
      <dl>
        <dt>Part of plant</dt>
        <dd>{info.part}</dd>
        <dt>Caffeine content</dt>
        <dd>{info.caffeine}</dd>
        <dt>Age</dt>
        <dd>{info.age}</dd>
      </dl>
    </section>
  );
}

export default function DrinkList() {
  return (
    <div>
      <Drink name="tea" />
      <Drink name="coffee" />
    </div>
  );
}
```

</Sandpack>

</Solution>

</Challenges>
