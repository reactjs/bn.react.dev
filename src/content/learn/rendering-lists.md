---
title: তালিকা রেন্ডার করা
---

<Intro>

আপনি প্রায়ই ডেটার একটি সংগ্রহ থেকে একাধিক অনুরূপ কম্পোনেন্ট দেখাতে চাইবেন। ডেটার কোনো অ্যারে ম্যানিপুলেট করার জন্য আপনি [জাভাস্ক্রিপ্টের অ্যারে মেথডগুলো](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array#) ব্যবহার করতে পারেন। এই পেইজে আপনি React-এর সাথে [`filter()`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/filter) ও [`map()`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/map) ব্যবহার করে আপনার ডেটার অ্যারেকে ফিল্টার ও রূপান্তর করে কম্পোনেন্টের অ্যারেতে পরিণত করবেন।

</Intro>

<YouWillLearn>

* জাভাস্ক্রিপ্টের `map()` ব্যবহার করে একটি অ্যারে থেকে কীভাবে কম্পোনেন্ট রেন্ডার করতে হয়
* জাভাস্ক্রিপ্টের `filter()` ব্যবহার করে কীভাবে কেবল নির্দিষ্ট কম্পোনেন্টগুলো রেন্ডার করতে হয়
* কখন এবং কেন React-এ `key` ব্যবহার করতে হয়

</YouWillLearn>

## অ্যারে থেকে ডেটা রেন্ডার করা {/*rendering-data-from-arrays*/}

ধরুন আপনার কাছে কনটেন্টের একটি তালিকা আছে।

```js
<ul>
  <li>Creola Katherine Johnson: mathematician</li>
  <li>Mario José Molina-Pasquel Henríquez: chemist</li>
  <li>Mohammad Abdus Salam: physicist</li>
  <li>Percy Lavon Julian: chemist</li>
  <li>Subrahmanyan Chandrasekhar: astrophysicist</li>
</ul>
```

এই তালিকা আইটেমগুলোর মধ্যে একমাত্র পার্থক্য হলো এদের কনটেন্ট, অর্থাৎ এদের ডেটা। ইন্টারফেস তৈরি করার সময় আপনাকে প্রায়ই ভিন্ন ভিন্ন ডেটা ব্যবহার করে একই কম্পোনেন্টের একাধিক ইনস্ট্যান্স দেখাতে হয়: কমেন্টের তালিকা থেকে শুরু করে প্রোফাইল ছবির গ্যালারি পর্যন্ত। এমন পরিস্থিতিতে আপনি সেই ডেটা জাভাস্ক্রিপ্ট অবজেক্ট ও অ্যারেতে সংরক্ষণ করতে পারেন এবং সেগুলো থেকে কম্পোনেন্টের তালিকা রেন্ডার করতে [`map()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map) ও [`filter()`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)-এর মতো মেথড ব্যবহার করতে পারেন।

একটি অ্যারে থেকে আইটেমের তালিকা তৈরি করার একটি ছোট উদাহরণ নিচে দেওয়া হলো:

1. ডেটাগুলোকে একটি অ্যারেতে **সরিয়ে নিন**:

```js
const people = [
  'Creola Katherine Johnson: mathematician',
  'Mario José Molina-Pasquel Henríquez: chemist',
  'Mohammad Abdus Salam: physicist',
  'Percy Lavon Julian: chemist',
  'Subrahmanyan Chandrasekhar: astrophysicist'
];
```

2. `people` অ্যারের সদস্যগুলোকে **ম্যাপ (`map`)** করে JSX নোডের একটি নতুন অ্যারে `listItems`-এ রূপান্তর করুন:

```js
const listItems = people.map(person => <li>{person}</li>);
```

3. আপনার কম্পোনেন্ট থেকে `listItems`-কে একটি `<ul>`-এর ভেতরে মুড়ে **রিটার্ন** করুন:

```js
return <ul>{listItems}</ul>;
```

এখানে ফলাফলটি দেখুন:

<Sandpack>

```js
const people = [
  'Creola Katherine Johnson: mathematician',
  'Mario José Molina-Pasquel Henríquez: chemist',
  'Mohammad Abdus Salam: physicist',
  'Percy Lavon Julian: chemist',
  'Subrahmanyan Chandrasekhar: astrophysicist'
];

export default function List() {
  const listItems = people.map(person =>
    <li>{person}</li>
  );
  return <ul>{listItems}</ul>;
}
```

```css
li { margin-bottom: 10px; }
```

</Sandpack>

খেয়াল করুন, উপরের স্যান্ডবক্সটি কনসোলে একটি এরর দেখাচ্ছে:

<ConsoleBlock level="error">

Warning: Each child in a list should have a unique "key" prop.

</ConsoleBlock>

এই পেইজের পরের দিকে আপনি এই এররটি কীভাবে ঠিক করতে হয় তা শিখবেন। সেখানে যাওয়ার আগে চলুন আপনার ডেটাকে কিছুটা গুছিয়ে নিই।

## আইটেমের অ্যারে ফিল্টার করা {/*filtering-arrays-of-items*/}

এই ডেটাকে আরও সুন্দরভাবে গঠন করা যায়।

```js
const people = [{
  id: 0,
  name: 'Creola Katherine Johnson',
  profession: 'mathematician',
}, {
  id: 1,
  name: 'Mario José Molina-Pasquel Henríquez',
  profession: 'chemist',
}, {
  id: 2,
  name: 'Mohammad Abdus Salam',
  profession: 'physicist',
}, {
  id: 3,
  name: 'Percy Lavon Julian',
  profession: 'chemist',
}, {
  id: 4,
  name: 'Subrahmanyan Chandrasekhar',
  profession: 'astrophysicist',
}];
```

ধরুন আপনি কেবল সেই ব্যক্তিদেরই দেখাতে চান যাদের পেশা `'chemist'`। কেবল সেই ব্যক্তিদের রিটার্ন করতে আপনি জাভাস্ক্রিপ্টের `filter()` মেথড ব্যবহার করতে পারেন। এই মেথডটি আইটেমের একটি অ্যারে নেয়, সেগুলোকে একটি "টেস্ট"-এর (এমন একটি ফাংশন যা `true` বা `false` রিটার্ন করে) মধ্য দিয়ে পাঠায়, এবং কেবল যে আইটেমগুলো টেস্টে উত্তীর্ণ হয়েছে (`true` রিটার্ন করেছে) সেগুলো নিয়ে একটি নতুন অ্যারে রিটার্ন করে।

আপনি কেবল সেই আইটেমগুলো চান যেখানে `profession` হলো `'chemist'`। এর জন্য "টেস্ট" ফাংশনটি দেখতে এমন হবে: `(person) => person.profession === 'chemist'`। চলুন দেখি কীভাবে এটি একসাথে সাজাতে হয়:

1. `people` অ্যারের উপর `person.profession === 'chemist'` দিয়ে `filter()` কল করে কেবল "chemist" ব্যক্তিদের নিয়ে `chemists` নামে একটি নতুন অ্যারে **তৈরি করুন**:

```js
const chemists = people.filter(person =>
  person.profession === 'chemist'
);
```

2. এবার `chemists`-এর উপর **ম্যাপ (`map`)** করুন:

```js {1,13}
const listItems = chemists.map(person =>
  <li>
     <img
       src={getImageUrl(person)}
       alt={person.name}
     />
     <p>
       <b>{person.name}:</b>
       {' ' + person.profession + ' '}
       known for {person.accomplishment}
     </p>
  </li>
);
```

3. সবশেষে, আপনার কম্পোনেন্ট থেকে `listItems` **রিটার্ন করুন**:

```js
return <ul>{listItems}</ul>;
```

<Sandpack>

```js src/App.js
import { people } from './data.js';
import { getImageUrl } from './utils.js';

export default function List() {
  const chemists = people.filter(person =>
    person.profession === 'chemist'
  );
  const listItems = chemists.map(person =>
    <li>
      <img
        src={getImageUrl(person)}
        alt={person.name}
      />
      <p>
        <b>{person.name}:</b>
        {' ' + person.profession + ' '}
        known for {person.accomplishment}
      </p>
    </li>
  );
  return <ul>{listItems}</ul>;
}
```

```js src/data.js
export const people = [{
  id: 0,
  name: 'Creola Katherine Johnson',
  profession: 'mathematician',
  accomplishment: 'spaceflight calculations',
  imageId: 'MK3eW3A'
}, {
  id: 1,
  name: 'Mario José Molina-Pasquel Henríquez',
  profession: 'chemist',
  accomplishment: 'discovery of Arctic ozone hole',
  imageId: 'mynHUSa'
}, {
  id: 2,
  name: 'Mohammad Abdus Salam',
  profession: 'physicist',
  accomplishment: 'electromagnetism theory',
  imageId: 'bE7W1ji'
}, {
  id: 3,
  name: 'Percy Lavon Julian',
  profession: 'chemist',
  accomplishment: 'pioneering cortisone drugs, steroids and birth control pills',
  imageId: 'IOjWm71'
}, {
  id: 4,
  name: 'Subrahmanyan Chandrasekhar',
  profession: 'astrophysicist',
  accomplishment: 'white dwarf star mass calculations',
  imageId: 'lrWQx8l'
}];
```

```js src/utils.js
export function getImageUrl(person) {
  return (
    'https://react.dev/images/docs/scientists/' +
    person.imageId +
    's.jpg'
  );
}
```

```css
ul { list-style-type: none; padding: 0px 10px; }
li {
  margin-bottom: 10px;
  display: grid;
  grid-template-columns: auto 1fr;
  gap: 20px;
  align-items: center;
}
img { width: 100px; height: 100px; border-radius: 50%; }
```

</Sandpack>

<Pitfall>

অ্যারো ফাংশন `=>`-এর ঠিক পরের এক্সপ্রেশনটি স্বয়ংক্রিয়ভাবে (implicitly) রিটার্ন করে, তাই এখানে আপনার আলাদা করে `return` স্টেটমেন্ট লেখার প্রয়োজন হয়নি:

```js
const listItems = chemists.map(person =>
  <li>...</li> // ইমপ্লিসিট রিটার্ন!
);
```

তবে, **আপনার `=>`-এর পরে যদি `{` কার্লি ব্রেস থাকে, তবে আপনাকে অবশ্যই স্পষ্টভাবে `return` লিখতে হবে!**

```js
const listItems = chemists.map(person => { // কার্লি ব্রেস
  return <li>...</li>;
});
```

যে অ্যারো ফাংশনগুলোতে `=> {` থাকে, সেগুলোকে ["ব্লক বডি" (block body)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions#function_body) বলা হয়। এগুলো আপনাকে এক লাইনের বেশি কোড লেখার সুযোগ দেয়, তবে আপনাকে নিজেই একটি `return` স্টেটমেন্ট লিখতে *হবে*। এটি লিখতে ভুলে গেলে কিছুই রিটার্ন হবে না!

</Pitfall>

## `key` দিয়ে তালিকার আইটেমগুলোর ক্রম ঠিক রাখা {/*keeping-list-items-in-order-with-key*/}

খেয়াল করুন, উপরের সবকটি স্যান্ডবক্সেই কনসোলে একটি এরর দেখাচ্ছে:

<ConsoleBlock level="error">

Warning: Each child in a list should have a unique "key" prop.

</ConsoleBlock>

অ্যারের প্রতিটি আইটেমকে একটি `key` দিতে হবে—একটি স্ট্রিং বা সংখ্যা যা সেই অ্যারের অন্যান্য আইটেমের মধ্যে সেটিকে অনন্যভাবে শনাক্ত করে:

```js
<li key={person.id}>...</li>
```

<Note>

সরাসরি কোনো `map()` কলের ভেতরে থাকা JSX এলিমেন্টগুলোর জন্য সবসময়ই `key` প্রয়োজন!

</Note>

কোন কম্পোনেন্টটি অ্যারের কোন আইটেমের সাথে সম্পর্কিত তা `key` React-কে জানিয়ে দেয়, যাতে React পরে সেগুলোকে সঠিকভাবে মেলাতে পারে। আপনার অ্যারের আইটেমগুলো যদি স্থান পরিবর্তন করতে পারে (যেমন সর্টিংয়ের কারণে), নতুন আইটেম যুক্ত হতে পারে, বা কোনো আইটেম মুছে ফেলা হতে পারে, তবে এটি অত্যন্ত গুরুত্বপূর্ণ হয়ে ওঠে। সঠিকভাবে বেছে নেওয়া একটি `key` React-কে ঠিক কী ঘটেছে তা বুঝতে এবং DOM ট্রিতে সঠিক আপডেট করতে সাহায্য করে।

তাৎক্ষণিকভাবে `key` তৈরি না করে সেগুলোকে আপনার ডেটার ভেতরেই রাখা উচিত:

<Sandpack>

```js src/App.js
import { people } from './data.js';
import { getImageUrl } from './utils.js';

export default function List() {
  const listItems = people.map(person =>
    <li key={person.id}>
      <img
        src={getImageUrl(person)}
        alt={person.name}
      />
      <p>
        <b>{person.name}</b>
          {' ' + person.profession + ' '}
          known for {person.accomplishment}
      </p>
    </li>
  );
  return <ul>{listItems}</ul>;
}
```

```js src/data.js active
export const people = [{
  id: 0, // JSX-এ key হিসেবে ব্যবহৃত
  name: 'Creola Katherine Johnson',
  profession: 'mathematician',
  accomplishment: 'spaceflight calculations',
  imageId: 'MK3eW3A'
}, {
  id: 1, // JSX-এ key হিসেবে ব্যবহৃত
  name: 'Mario José Molina-Pasquel Henríquez',
  profession: 'chemist',
  accomplishment: 'discovery of Arctic ozone hole',
  imageId: 'mynHUSa'
}, {
  id: 2, // JSX-এ key হিসেবে ব্যবহৃত
  name: 'Mohammad Abdus Salam',
  profession: 'physicist',
  accomplishment: 'electromagnetism theory',
  imageId: 'bE7W1ji'
}, {
  id: 3, // JSX-এ key হিসেবে ব্যবহৃত
  name: 'Percy Lavon Julian',
  profession: 'chemist',
  accomplishment: 'pioneering cortisone drugs, steroids and birth control pills',
  imageId: 'IOjWm71'
}, {
  id: 4, // JSX-এ key হিসেবে ব্যবহৃত
  name: 'Subrahmanyan Chandrasekhar',
  profession: 'astrophysicist',
  accomplishment: 'white dwarf star mass calculations',
  imageId: 'lrWQx8l'
}];
```

```js src/utils.js
export function getImageUrl(person) {
  return (
    'https://react.dev/images/docs/scientists/' +
    person.imageId +
    's.jpg'
  );
}
```

```css
ul { list-style-type: none; padding: 0px 10px; }
li {
  margin-bottom: 10px;
  display: grid;
  grid-template-columns: auto 1fr;
  gap: 20px;
  align-items: center;
}
img { width: 100px; height: 100px; border-radius: 50%; }
```

</Sandpack>

<DeepDive>

#### প্রতিটি তালিকা আইটেমের জন্য একাধিক DOM নোড দেখানো {/*displaying-several-dom-nodes-for-each-list-item*/}

যখন প্রতিটি আইটেমকে একটি নয়, বরং একাধিক DOM নোড রেন্ডার করতে হয়, তখন আপনি কী করবেন?

সংক্ষিপ্ত [`<>...</>` Fragment](/reference/react/Fragment) সিনট্যাক্সে আপনি `key` পাস করতে পারবেন না, তাই আপনাকে হয় সেগুলোকে একটি `<div>`-এর ভেতরে দলবদ্ধ করতে হবে, নাহয় কিছুটা বড় এবং [আরও স্পষ্ট `<Fragment>` সিনট্যাক্স ব্যবহার করতে হবে:](/reference/react/Fragment#rendering-a-list-of-fragments)

```js
import { Fragment } from 'react';

// ...

const listItems = people.map(person =>
  <Fragment key={person.id}>
    <h1>{person.name}</h1>
    <p>{person.bio}</p>
  </Fragment>
);
```

Fragment DOM থেকে অদৃশ্য হয়ে যায়, ফলে এটি `<h1>`, `<p>`, `<h1>`, `<p>` ইত্যাদি নিয়ে একটি সমতল (flat) তালিকা তৈরি করবে।

</DeepDive>

### `key` কোথা থেকে পাবেন {/*where-to-get-your-key*/}

ডেটার বিভিন্ন উৎস থেকে ভিন্ন ভিন্নভাবে `key` পাওয়া যায়:

* **ডেটাবেস থেকে আসা ডেটা:** আপনার ডেটা যদি কোনো ডেটাবেস থেকে আসে, তবে আপনি ডেটাবেসের key বা ID ব্যবহার করতে পারেন, যেগুলো স্বভাবতই অনন্য হয়।
* **স্থানীয়ভাবে তৈরি ডেটা:** আপনার ডেটা যদি স্থানীয়ভাবে তৈরি ও সংরক্ষণ করা হয় (যেমন নোট নেওয়ার অ্যাপে থাকা নোটগুলো), তবে আইটেম তৈরি করার সময় একটি ক্রমবর্ধমান কাউন্টার, [`crypto.randomUUID()`](https://developer.mozilla.org/en-US/docs/Web/API/Crypto/randomUUID), অথবা [`uuid`](https://www.npmjs.com/package/uuid)-এর মতো কোনো প্যাকেজ ব্যবহার করুন।

### `key`-এর নিয়মাবলি {/*rules-of-keys*/}

* **একই প্যারেন্টের অধীনে থাকা (sibling) আইটেমগুলোর মধ্যে `key` অবশ্যই অনন্য হতে হবে।** তবে _ভিন্ন_ অ্যারের JSX নোডগুলোর জন্য একই `key` ব্যবহার করায় কোনো সমস্যা নেই।
* **`key` কখনো পরিবর্তন হওয়া যাবে না**, নাহলে এটির মূল উদ্দেশ্যই ব্যর্থ হয়ে যাবে! রেন্ডার করার সময় `key` তৈরি করবেন না।

### React-এর কেন `key` প্রয়োজন? {/*why-does-react-need-keys*/}

কল্পনা করুন আপনার ডেস্কটপের ফাইলগুলোর কোনো নাম নেই। এর বদলে আপনি সেগুলোকে তাদের ক্রম অনুযায়ী চেনেন—প্রথম ফাইল, দ্বিতীয় ফাইল, ইত্যাদি। এতে আপনি অভ্যস্ত হয়ে যেতে পারেন, কিন্তু কোনো একটি ফাইল মুছে ফেললেই বিভ্রান্তি তৈরি হবে। দ্বিতীয় ফাইলটি হয়ে যাবে প্রথম ফাইল, তৃতীয় ফাইলটি হয়ে যাবে দ্বিতীয় ফাইল, এভাবে চলতে থাকবে।

ফোল্ডারে থাকা ফাইলের নাম এবং অ্যারেতে থাকা JSX `key` একই উদ্দেশ্য পূরণ করে। এগুলো আমাদের একই স্তরের অন্যান্য আইটেমের মধ্যে একটি আইটেমকে অনন্যভাবে শনাক্ত করতে সাহায্য করে। সঠিকভাবে বেছে নেওয়া একটি `key` অ্যারের ভেতরে আইটেমটির অবস্থানের চেয়েও বেশি তথ্য দেয়। পুনর্বিন্যাসের কারণে আইটেমটির _অবস্থান_ বদলে গেলেও, `key`-এর মাধ্যমে React পুরো জীবনচক্র জুড়ে আইটেমটিকে চিনে রাখতে পারে।

<Pitfall>

কোনো আইটেমের অ্যারে ইনডেক্সকে `key` হিসেবে ব্যবহার করার লোভ হতে পারে। আসলে, আপনি কোনো `key` উল্লেখ না করলে React নিজেও সেটিই ব্যবহার করে। কিন্তু কোনো আইটেম যুক্ত করা হলে, মুছে ফেলা হলে, বা অ্যারেটি পুনর্বিন্যাস করা হলে সময়ের সাথে সাথে আইটেমগুলো রেন্ডার হওয়ার ক্রম বদলে যাবে। ইনডেক্সকে `key` হিসেবে ব্যবহার করলে প্রায়ই সূক্ষ্ম ও বিভ্রান্তিকর বাগ তৈরি হয়।

একইভাবে, তাৎক্ষণিকভাবে `key` তৈরি করবেন না, যেমন `key={Math.random()}` ব্যবহার করে। এর ফলে রেন্ডারগুলোর মধ্যে `key` কখনোই মিলবে না, এবং প্রতিবার আপনার সব কম্পোনেন্ট ও DOM নতুন করে তৈরি হবে। এটি শুধু ধীরগতিরই নয়, বরং তালিকার আইটেমগুলোর ভেতরে থাকা ব্যবহারকারীর যেকোনো ইনপুটও হারিয়ে যাবে। এর পরিবর্তে ডেটার উপর ভিত্তি করে একটি স্থায়ী ID ব্যবহার করুন।

খেয়াল রাখবেন, আপনার কম্পোনেন্টগুলো `key`-কে প্রপ হিসেবে পাবে না। এটি কেবল React-এর নিজের ব্যবহারের জন্য একটি ইঙ্গিত (hint) হিসেবে কাজ করে। আপনার কম্পোনেন্টের যদি কোনো ID-এর প্রয়োজন হয়, তবে সেটিকে আলাদা প্রপ হিসেবে পাস করতে হবে: `<Profile key={id} userId={id} />`।

</Pitfall>

<Recap>

এই পেইজে আপনি শিখেছেন:

* কীভাবে কম্পোনেন্টের বাইরে ডেটা সরিয়ে নিয়ে অ্যারে ও অবজেক্টের মতো ডেটা স্ট্রাকচারে রাখতে হয়।
* জাভাস্ক্রিপ্টের `map()` ব্যবহার করে কীভাবে একই ধরনের কম্পোনেন্টের সেট তৈরি করতে হয়।
* জাভাস্ক্রিপ্টের `filter()` ব্যবহার করে কীভাবে ফিল্টার করা আইটেমের অ্যারে তৈরি করতে হয়।
* একটি সংগ্রহের প্রতিটি কম্পোনেন্টে কেন এবং কীভাবে `key` সেট করতে হয়, যাতে তাদের অবস্থান বা ডেটা বদলে গেলেও React প্রতিটি কম্পোনেন্টের হিসাব রাখতে পারে।

</Recap>



<Challenges>

#### একটি তালিকাকে দুই ভাগে ভাগ করা {/*splitting-a-list-in-two*/}

এই উদাহরণটি সকল ব্যক্তির একটি তালিকা দেখায়।

এটিকে এমনভাবে পরিবর্তন করুন যাতে পরপর দুটি আলাদা তালিকা দেখায়: **Chemists** এবং **Everyone Else**। আগের মতোই, `person.profession === 'chemist'` যাচাই করে আপনি নির্ধারণ করতে পারেন কোনো ব্যক্তি রসায়নবিদ (chemist) কি না।

<Sandpack>

```js src/App.js
import { people } from './data.js';
import { getImageUrl } from './utils.js';

export default function List() {
  const listItems = people.map(person =>
    <li key={person.id}>
      <img
        src={getImageUrl(person)}
        alt={person.name}
      />
      <p>
        <b>{person.name}:</b>
        {' ' + person.profession + ' '}
        known for {person.accomplishment}
      </p>
    </li>
  );
  return (
    <article>
      <h1>Scientists</h1>
      <ul>{listItems}</ul>
    </article>
  );
}
```

```js src/data.js
export const people = [{
  id: 0,
  name: 'Creola Katherine Johnson',
  profession: 'mathematician',
  accomplishment: 'spaceflight calculations',
  imageId: 'MK3eW3A'
}, {
  id: 1,
  name: 'Mario José Molina-Pasquel Henríquez',
  profession: 'chemist',
  accomplishment: 'discovery of Arctic ozone hole',
  imageId: 'mynHUSa'
}, {
  id: 2,
  name: 'Mohammad Abdus Salam',
  profession: 'physicist',
  accomplishment: 'electromagnetism theory',
  imageId: 'bE7W1ji'
}, {
  id: 3,
  name: 'Percy Lavon Julian',
  profession: 'chemist',
  accomplishment: 'pioneering cortisone drugs, steroids and birth control pills',
  imageId: 'IOjWm71'
}, {
  id: 4,
  name: 'Subrahmanyan Chandrasekhar',
  profession: 'astrophysicist',
  accomplishment: 'white dwarf star mass calculations',
  imageId: 'lrWQx8l'
}];
```

```js src/utils.js
export function getImageUrl(person) {
  return (
    'https://react.dev/images/docs/scientists/' +
    person.imageId +
    's.jpg'
  );
}
```

```css
ul { list-style-type: none; padding: 0px 10px; }
li {
  margin-bottom: 10px;
  display: grid;
  grid-template-columns: auto 1fr;
  gap: 20px;
  align-items: center;
}
img { width: 100px; height: 100px; border-radius: 50%; }
```

</Sandpack>

<Solution>

আপনি দুবার `filter()` ব্যবহার করে দুটি আলাদা অ্যারে তৈরি করতে পারেন, এবং তারপর দুটির উপরেই `map` চালাতে পারেন:

<Sandpack>

```js src/App.js
import { people } from './data.js';
import { getImageUrl } from './utils.js';

export default function List() {
  const chemists = people.filter(person =>
    person.profession === 'chemist'
  );
  const everyoneElse = people.filter(person =>
    person.profession !== 'chemist'
  );
  return (
    <article>
      <h1>Scientists</h1>
      <h2>Chemists</h2>
      <ul>
        {chemists.map(person =>
          <li key={person.id}>
            <img
              src={getImageUrl(person)}
              alt={person.name}
            />
            <p>
              <b>{person.name}:</b>
              {' ' + person.profession + ' '}
              known for {person.accomplishment}
            </p>
          </li>
        )}
      </ul>
      <h2>Everyone Else</h2>
      <ul>
        {everyoneElse.map(person =>
          <li key={person.id}>
            <img
              src={getImageUrl(person)}
              alt={person.name}
            />
            <p>
              <b>{person.name}:</b>
              {' ' + person.profession + ' '}
              known for {person.accomplishment}
            </p>
          </li>
        )}
      </ul>
    </article>
  );
}
```

```js src/data.js
export const people = [{
  id: 0,
  name: 'Creola Katherine Johnson',
  profession: 'mathematician',
  accomplishment: 'spaceflight calculations',
  imageId: 'MK3eW3A'
}, {
  id: 1,
  name: 'Mario José Molina-Pasquel Henríquez',
  profession: 'chemist',
  accomplishment: 'discovery of Arctic ozone hole',
  imageId: 'mynHUSa'
}, {
  id: 2,
  name: 'Mohammad Abdus Salam',
  profession: 'physicist',
  accomplishment: 'electromagnetism theory',
  imageId: 'bE7W1ji'
}, {
  id: 3,
  name: 'Percy Lavon Julian',
  profession: 'chemist',
  accomplishment: 'pioneering cortisone drugs, steroids and birth control pills',
  imageId: 'IOjWm71'
}, {
  id: 4,
  name: 'Subrahmanyan Chandrasekhar',
  profession: 'astrophysicist',
  accomplishment: 'white dwarf star mass calculations',
  imageId: 'lrWQx8l'
}];
```

```js src/utils.js
export function getImageUrl(person) {
  return (
    'https://react.dev/images/docs/scientists/' +
    person.imageId +
    's.jpg'
  );
}
```

```css
ul { list-style-type: none; padding: 0px 10px; }
li {
  margin-bottom: 10px;
  display: grid;
  grid-template-columns: auto 1fr;
  gap: 20px;
  align-items: center;
}
img { width: 100px; height: 100px; border-radius: 50%; }
```

</Sandpack>

এই সমাধানে `map` কলগুলো সরাসরি প্যারেন্ট `<ul>` এলিমেন্টের ভেতরে ইনলাইনে বসানো হয়েছে, তবে পড়তে বেশি সহজ মনে হলে আপনি এগুলোর জন্য ভ্যারিয়েবলও ব্যবহার করতে পারেন।

রেন্ডার করা তালিকা দুটির মধ্যে এখনো কিছুটা পুনরাবৃত্তি রয়েছে। আপনি আরও এক ধাপ এগিয়ে পুনরাবৃত্ত অংশগুলোকে `<ListSection>` নামে একটি আলাদা কম্পোনেন্টে সরিয়ে নিতে পারেন:

<Sandpack>

```js src/App.js
import { people } from './data.js';
import { getImageUrl } from './utils.js';

function ListSection({ title, people }) {
  return (
    <>
      <h2>{title}</h2>
      <ul>
        {people.map(person =>
          <li key={person.id}>
            <img
              src={getImageUrl(person)}
              alt={person.name}
            />
            <p>
              <b>{person.name}:</b>
              {' ' + person.profession + ' '}
              known for {person.accomplishment}
            </p>
          </li>
        )}
      </ul>
    </>
  );
}

export default function List() {
  const chemists = people.filter(person =>
    person.profession === 'chemist'
  );
  const everyoneElse = people.filter(person =>
    person.profession !== 'chemist'
  );
  return (
    <article>
      <h1>Scientists</h1>
      <ListSection
        title="Chemists"
        people={chemists}
      />
      <ListSection
        title="Everyone Else"
        people={everyoneElse}
      />
    </article>
  );
}
```

```js src/data.js
export const people = [{
  id: 0,
  name: 'Creola Katherine Johnson',
  profession: 'mathematician',
  accomplishment: 'spaceflight calculations',
  imageId: 'MK3eW3A'
}, {
  id: 1,
  name: 'Mario José Molina-Pasquel Henríquez',
  profession: 'chemist',
  accomplishment: 'discovery of Arctic ozone hole',
  imageId: 'mynHUSa'
}, {
  id: 2,
  name: 'Mohammad Abdus Salam',
  profession: 'physicist',
  accomplishment: 'electromagnetism theory',
  imageId: 'bE7W1ji'
}, {
  id: 3,
  name: 'Percy Lavon Julian',
  profession: 'chemist',
  accomplishment: 'pioneering cortisone drugs, steroids and birth control pills',
  imageId: 'IOjWm71'
}, {
  id: 4,
  name: 'Subrahmanyan Chandrasekhar',
  profession: 'astrophysicist',
  accomplishment: 'white dwarf star mass calculations',
  imageId: 'lrWQx8l'
}];
```

```js src/utils.js
export function getImageUrl(person) {
  return (
    'https://react.dev/images/docs/scientists/' +
    person.imageId +
    's.jpg'
  );
}
```

```css
ul { list-style-type: none; padding: 0px 10px; }
li {
  margin-bottom: 10px;
  display: grid;
  grid-template-columns: auto 1fr;
  gap: 20px;
  align-items: center;
}
img { width: 100px; height: 100px; border-radius: 50%; }
```

</Sandpack>

খুব মনোযোগী কোনো পাঠক হয়তো লক্ষ করবেন যে দুবার `filter` কল করার কারণে আমরা প্রতিটি ব্যক্তির পেশা দুবার করে যাচাই করছি। একটি প্রপার্টি যাচাই করা খুব দ্রুত কাজ করে, তাই এই উদাহরণে এতে কোনো সমস্যা নেই। আপনার লজিক যদি এর চেয়ে বেশি ব্যয়বহুল হতো, তবে আপনি `filter` কলের বদলে একটি লুপ ব্যবহার করে নিজেই অ্যারে দুটি তৈরি করতে পারতেন এবং প্রতিটি ব্যক্তিকে একবারই যাচাই করতেন।

বস্তুত, `people` যদি কখনো পরিবর্তন না হয়, তবে আপনি এই কোডটি কম্পোনেন্টের বাইরেও সরিয়ে নিতে পারেন। React-এর দৃষ্টিকোণ থেকে, শেষ পর্যন্ত আপনি সেটিকে JSX নোডের একটি অ্যারে দিচ্ছেন কি না সেটিই একমাত্র বিবেচ্য। আপনি কীভাবে সেই অ্যারেটি তৈরি করছেন তা নিয়ে React মাথা ঘামায় না:

<Sandpack>

```js src/App.js
import { people } from './data.js';
import { getImageUrl } from './utils.js';

let chemists = [];
let everyoneElse = [];
people.forEach(person => {
  if (person.profession === 'chemist') {
    chemists.push(person);
  } else {
    everyoneElse.push(person);
  }
});

function ListSection({ title, people }) {
  return (
    <>
      <h2>{title}</h2>
      <ul>
        {people.map(person =>
          <li key={person.id}>
            <img
              src={getImageUrl(person)}
              alt={person.name}
            />
            <p>
              <b>{person.name}:</b>
              {' ' + person.profession + ' '}
              known for {person.accomplishment}
            </p>
          </li>
        )}
      </ul>
    </>
  );
}

export default function List() {
  return (
    <article>
      <h1>Scientists</h1>
      <ListSection
        title="Chemists"
        people={chemists}
      />
      <ListSection
        title="Everyone Else"
        people={everyoneElse}
      />
    </article>
  );
}
```

```js src/data.js
export const people = [{
  id: 0,
  name: 'Creola Katherine Johnson',
  profession: 'mathematician',
  accomplishment: 'spaceflight calculations',
  imageId: 'MK3eW3A'
}, {
  id: 1,
  name: 'Mario José Molina-Pasquel Henríquez',
  profession: 'chemist',
  accomplishment: 'discovery of Arctic ozone hole',
  imageId: 'mynHUSa'
}, {
  id: 2,
  name: 'Mohammad Abdus Salam',
  profession: 'physicist',
  accomplishment: 'electromagnetism theory',
  imageId: 'bE7W1ji'
}, {
  id: 3,
  name: 'Percy Lavon Julian',
  profession: 'chemist',
  accomplishment: 'pioneering cortisone drugs, steroids and birth control pills',
  imageId: 'IOjWm71'
}, {
  id: 4,
  name: 'Subrahmanyan Chandrasekhar',
  profession: 'astrophysicist',
  accomplishment: 'white dwarf star mass calculations',
  imageId: 'lrWQx8l'
}];
```

```js src/utils.js
export function getImageUrl(person) {
  return (
    'https://react.dev/images/docs/scientists/' +
    person.imageId +
    's.jpg'
  );
}
```

```css
ul { list-style-type: none; padding: 0px 10px; }
li {
  margin-bottom: 10px;
  display: grid;
  grid-template-columns: auto 1fr;
  gap: 20px;
  align-items: center;
}
img { width: 100px; height: 100px; border-radius: 50%; }
```

</Sandpack>

</Solution>

#### একটি কম্পোনেন্টের ভেতরে নেস্টেড তালিকা {/*nested-lists-in-one-component*/}

এই অ্যারেটি থেকে রেসিপির একটি তালিকা তৈরি করুন! অ্যারের প্রতিটি রেসিপির জন্য এর নামটি `<h2>`-এ দেখান এবং এর উপাদানগুলো (ingredients) একটি `<ul>`-এ তালিকাভুক্ত করুন।

<Hint>

এর জন্য দুটি ভিন্ন `map` কলকে নেস্ট করতে হবে।

</Hint>

<Sandpack>

```js src/App.js
import { recipes } from './data.js';

export default function RecipeList() {
  return (
    <div>
      <h1>Recipes</h1>
    </div>
  );
}
```

```js src/data.js
export const recipes = [{
  id: 'greek-salad',
  name: 'Greek Salad',
  ingredients: ['tomatoes', 'cucumber', 'onion', 'olives', 'feta']
}, {
  id: 'hawaiian-pizza',
  name: 'Hawaiian Pizza',
  ingredients: ['pizza crust', 'pizza sauce', 'mozzarella', 'ham', 'pineapple']
}, {
  id: 'hummus',
  name: 'Hummus',
  ingredients: ['chickpeas', 'olive oil', 'garlic cloves', 'lemon', 'tahini']
}];
```

</Sandpack>

<Solution>

এটি করার একটি উপায় নিচে দেওয়া হলো:

<Sandpack>

```js src/App.js
import { recipes } from './data.js';

export default function RecipeList() {
  return (
    <div>
      <h1>Recipes</h1>
      {recipes.map(recipe =>
        <div key={recipe.id}>
          <h2>{recipe.name}</h2>
          <ul>
            {recipe.ingredients.map(ingredient =>
              <li key={ingredient}>
                {ingredient}
              </li>
            )}
          </ul>
        </div>
      )}
    </div>
  );
}
```

```js src/data.js
export const recipes = [{
  id: 'greek-salad',
  name: 'Greek Salad',
  ingredients: ['tomatoes', 'cucumber', 'onion', 'olives', 'feta']
}, {
  id: 'hawaiian-pizza',
  name: 'Hawaiian Pizza',
  ingredients: ['pizza crust', 'pizza sauce', 'mozzarella', 'ham', 'pineapple']
}, {
  id: 'hummus',
  name: 'Hummus',
  ingredients: ['chickpeas', 'olive oil', 'garlic cloves', 'lemon', 'tahini']
}];
```

</Sandpack>

প্রতিটি `recipes` অবজেক্টে আগে থেকেই একটি `id` ফিল্ড রয়েছে, তাই বাইরের লুপটি সেটিকে `key` হিসেবে ব্যবহার করে। উপাদানগুলোর (ingredients) উপর লুপ চালানোর জন্য কোনো ID নেই। তবে এটি ধরে নেওয়া যুক্তিযুক্ত যে একই রেসিপির ভেতরে একই উপাদান দুবার তালিকাভুক্ত থাকবে না, তাই এর নামই `key` হিসেবে কাজ করতে পারে। বিকল্প হিসেবে, আপনি ডেটা স্ট্রাকচার পরিবর্তন করে ID যোগ করতে পারেন, অথবা ইনডেক্সকে `key` হিসেবে ব্যবহার করতে পারেন (এই সতর্কতাসহ যে তখন আপনি নিরাপদে উপাদানগুলোর ক্রম পরিবর্তন করতে পারবেন না)।

</Solution>

#### একটি তালিকা আইটেম কম্পোনেন্ট আলাদা করা {/*extracting-a-list-item-component*/}

এই `RecipeList` কম্পোনেন্টে দুটি নেস্টেড `map` কল রয়েছে। এটি সহজ করার জন্য এর ভেতর থেকে একটি `Recipe` কম্পোনেন্ট আলাদা করুন যা `id`, `name`, ও `ingredients` প্রপস গ্রহণ করবে। বাইরের `key`-টি কোথায় বসাবেন এবং কেন?

<Sandpack>

```js src/App.js
import { recipes } from './data.js';

export default function RecipeList() {
  return (
    <div>
      <h1>Recipes</h1>
      {recipes.map(recipe =>
        <div key={recipe.id}>
          <h2>{recipe.name}</h2>
          <ul>
            {recipe.ingredients.map(ingredient =>
              <li key={ingredient}>
                {ingredient}
              </li>
            )}
          </ul>
        </div>
      )}
    </div>
  );
}
```

```js src/data.js
export const recipes = [{
  id: 'greek-salad',
  name: 'Greek Salad',
  ingredients: ['tomatoes', 'cucumber', 'onion', 'olives', 'feta']
}, {
  id: 'hawaiian-pizza',
  name: 'Hawaiian Pizza',
  ingredients: ['pizza crust', 'pizza sauce', 'mozzarella', 'ham', 'pineapple']
}, {
  id: 'hummus',
  name: 'Hummus',
  ingredients: ['chickpeas', 'olive oil', 'garlic cloves', 'lemon', 'tahini']
}];
```

</Sandpack>

<Solution>

আপনি বাইরের `map` থেকে JSX কপি-পেস্ট করে একটি নতুন `Recipe` কম্পোনেন্টে নিয়ে গিয়ে সেই JSX রিটার্ন করতে পারেন। এরপর `recipe.name`-কে `name`, `recipe.id`-কে `id` ইত্যাদি পরিবর্তন করে সেগুলোকে `Recipe`-এ প্রপ হিসেবে পাস করতে পারেন:

<Sandpack>

```js
import { recipes } from './data.js';

function Recipe({ id, name, ingredients }) {
  return (
    <div>
      <h2>{name}</h2>
      <ul>
        {ingredients.map(ingredient =>
          <li key={ingredient}>
            {ingredient}
          </li>
        )}
      </ul>
    </div>
  );
}

export default function RecipeList() {
  return (
    <div>
      <h1>Recipes</h1>
      {recipes.map(recipe =>
        <Recipe {...recipe} key={recipe.id} />
      )}
    </div>
  );
}
```

```js src/data.js
export const recipes = [{
  id: 'greek-salad',
  name: 'Greek Salad',
  ingredients: ['tomatoes', 'cucumber', 'onion', 'olives', 'feta']
}, {
  id: 'hawaiian-pizza',
  name: 'Hawaiian Pizza',
  ingredients: ['pizza crust', 'pizza sauce', 'mozzarella', 'ham', 'pineapple']
}, {
  id: 'hummus',
  name: 'Hummus',
  ingredients: ['chickpeas', 'olive oil', 'garlic cloves', 'lemon', 'tahini']
}];
```

</Sandpack>

এখানে `<Recipe {...recipe} key={recipe.id} />` হলো একটি সিনট্যাক্স শর্টকাট, যার অর্থ "`recipe` অবজেক্টের সব প্রপার্টি `Recipe` কম্পোনেন্টে প্রপস হিসেবে পাস করো"। আপনি প্রতিটি প্রপ আলাদাভাবেও লিখতে পারেন: `<Recipe id={recipe.id} name={recipe.name} ingredients={recipe.ingredients} key={recipe.id} />`।

**খেয়াল রাখবেন, `key`-টি `Recipe` থেকে রিটার্ন করা রুট `<div>`-এ না বসিয়ে সরাসরি `<Recipe>`-এর উপরেই বসানো হয়েছে।** এর কারণ হলো, এই `key`-টি সরাসরি এর চারপাশের অ্যারের প্রেক্ষাপটে প্রয়োজন। আগে আপনার কাছে `<div>`-এর একটি অ্যারে ছিল তাই সেগুলোর প্রতিটির একটি `key` প্রয়োজন ছিল, কিন্তু এখন আপনার কাছে `<Recipe>`-এর একটি অ্যারে রয়েছে। অন্য কথায়, যখন আপনি কোনো কম্পোনেন্ট আলাদা করেন, তখন কপি-পেস্ট করা JSX-এর বাইরেই `key`-টি রেখে দিতে ভুলবেন না।

</Solution>

#### বিভাজকসহ (separator) তালিকা {/*list-with-a-separator*/}

এই উদাহরণটি তাচিবানা হোকুশির (Tachibana Hokushi) একটি বিখ্যাত হাইকু রেন্ডার করে, যেখানে প্রতিটি লাইন একটি `<p>` ট্যাগে মোড়ানো আছে। আপনার কাজ হলো প্রতিটি অনুচ্ছেদের মাঝে একটি `<hr />` বিভাজক (separator) যোগ করা। আপনার চূড়ান্ত কাঠামোটি দেখতে এমন হওয়া উচিত:

```js
<article>
  <p>I write, erase, rewrite</p>
  <hr />
  <p>Erase again, and then</p>
  <hr />
  <p>A poppy blooms.</p>
</article>
```

একটি হাইকুতে মাত্র তিনটি লাইন থাকে, কিন্তু আপনার সমাধানটি যেকোনো সংখ্যক লাইনের জন্য কাজ করা উচিত। খেয়াল রাখবেন, `<hr />` এলিমেন্টগুলো কেবল `<p>` এলিমেন্টগুলোর *মাঝে* থাকবে, শুরুতে বা শেষে নয়!

<Sandpack>

```js
const poem = {
  lines: [
    'I write, erase, rewrite',
    'Erase again, and then',
    'A poppy blooms.'
  ]
};

export default function Poem() {
  return (
    <article>
      {poem.lines.map((line, index) =>
        <p key={index}>
          {line}
        </p>
      )}
    </article>
  );
}
```

```css
body {
  text-align: center;
}
p {
  font-family: Georgia, serif;
  font-size: 20px;
  font-style: italic;
}
hr {
  margin: 0 120px 0 120px;
  border: 1px dashed #45c3d8;
}
```

</Sandpack>

(এটি এমন একটি বিরল ক্ষেত্র যেখানে ইনডেক্সকে `key` হিসেবে ব্যবহার করা গ্রহণযোগ্য, কারণ একটি কবিতার লাইনগুলোর ক্রম কখনো পরিবর্তন হবে না।)

<Hint>

আপনাকে হয় `map`-কে একটি ম্যানুয়াল লুপে রূপান্তর করতে হবে, নাহয় একটি Fragment ব্যবহার করতে হবে।

</Hint>

<Solution>

আপনি একটি ম্যানুয়াল লুপ লিখে আউটপুট অ্যারেতে ধাপে ধাপে `<hr />` এবং `<p>...</p>` যুক্ত করতে পারেন:

<Sandpack>

```js
const poem = {
  lines: [
    'I write, erase, rewrite',
    'Erase again, and then',
    'A poppy blooms.'
  ]
};

export default function Poem() {
  let output = [];

  // আউটপুট অ্যারেটি পূরণ করুন
  poem.lines.forEach((line, i) => {
    output.push(
      <hr key={i + '-separator'} />
    );
    output.push(
      <p key={i + '-text'}>
        {line}
      </p>
    );
  });
  // প্রথম <hr /> সরিয়ে ফেলুন
  output.shift();

  return (
    <article>
      {output}
    </article>
  );
}
```

```css
body {
  text-align: center;
}
p {
  font-family: Georgia, serif;
  font-size: 20px;
  font-style: italic;
}
hr {
  margin: 0 120px 0 120px;
  border: 1px dashed #45c3d8;
}
```

</Sandpack>

মূল লাইনের ইনডেক্সকে `key` হিসেবে ব্যবহার করলে এখন আর কাজ করবে না, কারণ প্রতিটি বিভাজক ও অনুচ্ছেদ এখন একই অ্যারেতে রয়েছে। তবে আপনি একটি সাফিক্স যোগ করে প্রতিটিকে আলাদা `key` দিতে পারেন, যেমন `key={i + '-text'}`।

বিকল্প হিসেবে, আপনি `<hr />` ও `<p>...</p>` ধারণকারী একাধিক Fragment রেন্ডার করতে পারেন। তবে `<>...</>` সংক্ষিপ্ত সিনট্যাক্সটি `key` পাস করা সাপোর্ট করে না, তাই আপনাকে স্পষ্টভাবে `<Fragment>` লিখতে হবে:

<Sandpack>

```js
import { Fragment } from 'react';

const poem = {
  lines: [
    'I write, erase, rewrite',
    'Erase again, and then',
    'A poppy blooms.'
  ]
};

export default function Poem() {
  return (
    <article>
      {poem.lines.map((line, i) =>
        <Fragment key={i}>
          {i > 0 && <hr />}
          <p>{line}</p>
        </Fragment>
      )}
    </article>
  );
}
```

```css
body {
  text-align: center;
}
p {
  font-family: Georgia, serif;
  font-size: 20px;
  font-style: italic;
}
hr {
  margin: 0 120px 0 120px;
  border: 1px dashed #45c3d8;
}
```

</Sandpack>

মনে রাখবেন, Fragment (প্রায়ই `<> </>` হিসেবে লেখা হয়) আপনাকে অতিরিক্ত `<div>` যোগ না করেই JSX নোডগুলোকে একসাথে দলবদ্ধ করতে দেয়!

</Solution>

</Challenges>
