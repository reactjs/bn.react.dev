---
title: একটি React অ্যাপ তৈরি করা
---

<Intro>

আপনি যদি React দিয়ে নতুন কোনো অ্যাপ বা ওয়েবসাইট বানাতে চান, তাহলে একটি framework দিয়ে শুরু করার পরামর্শ দিচ্ছি।

</Intro>

আপনার অ্যাপে যদি এমন কিছু সীমাবদ্ধতা থাকে যেগুলো বিদ্যমান framework-গুলো ভালোভাবে সামলাতে পারে না, কিংবা আপনি যদি নিজের framework নিজেই বানাতে চান, অথবা শুধু একটি React অ্যাপের মূল বিষয়গুলো শিখতে চান, তাহলে আপনি [শুরু থেকে একটি React অ্যাপ তৈরি করতে পারেন](/learn/build-a-react-app-from-scratch)।

## Full-stack framework {/*full-stack-frameworks*/}

এই সুপারিশকৃত framework-গুলো production-এ আপনার অ্যাপ deploy ও scale করার জন্য প্রয়োজনীয় সব ফিচারই সাপোর্ট করে। এগুলোতে React-এর সর্বশেষ ফিচারগুলো যুক্ত আছে এবং এগুলো React-এর architecture-এর সুবিধা নেয়।

<Note>

#### Full-stack framework-এর জন্য সার্ভার লাগে না। {/*react-frameworks-do-not-require-a-server*/}

এই পৃষ্ঠার সব framework-ই client-side rendering ([CSR](https://developer.mozilla.org/en-US/docs/Glossary/CSR)), single-page অ্যাপ ([SPA](https://developer.mozilla.org/en-US/docs/Glossary/SPA)) এবং static-site generation ([SSG](https://developer.mozilla.org/en-US/docs/Glossary/SSG)) support করে। সার্ভার ছাড়াই এই অ্যাপগুলো [CDN](https://developer.mozilla.org/en-US/docs/Glossary/CDN) বা static hosting service-এ deploy করা যায়। এছাড়াও, এই framework-গুলো দিয়ে আপনি চাইলে নির্দিষ্ট route অনুযায়ী server-side rendering যোগ করতে পারবেন, যখন আপনার কাজের জন্য সেটা যুক্তিযুক্ত হবে।

এর মানে হলো, আপনি একটি ক্লায়েন্ট-অনলি (client-only) অ্যাপ দিয়ে শুরু করতে পারবেন, আর পরে প্রয়োজন বদলে গেলে পুরো অ্যাপ আবার না লিখেই নির্দিষ্ট route-এ সার্ভারের ফিচার চালু করে নিতে পারবেন। আপনার framework-এ rendering strategy কনফিগার করার পদ্ধতি জানতে এর ডকুমেন্টেশন দেখুন।

</Note>

### Next.js (App Router) {/*nextjs-app-router*/}

**[Next.js-এর App Router](https://nextjs.org/docs) একটি React framework, যা full-stack React অ্যাপ বানানোর জন্য React-এর architecture-এর পুরোপুরি সুবিধা নেয়।**

<TerminalBlock>
npx create-next-app@latest
</TerminalBlock>

Next.js-এর রক্ষণাবেক্ষণ করে [Vercel](https://vercel.com/)। আপনি Node.js বা Docker container support করে এমন যেকোনো hosting provider-এ, অথবা নিজের সার্ভারেও [একটি Next.js অ্যাপ deploy করতে পারেন](https://nextjs.org/docs/app/building-your-application/deploying)। Next.js [static export](https://nextjs.org/docs/app/building-your-application/deploying/static-exports)-ও support করে, যার জন্য সার্ভার লাগে না।

### React Router (v7) {/*react-router-v7*/}

**[React Router](https://reactrouter.com/start/framework/installation) হলো React-এর সবচেয়ে জনপ্রিয় routing library, আর Vite-এর সাথে মিলিয়ে এটি দিয়ে একটি full-stack React framework তৈরি করা যায়**। এটি স্ট্যান্ডার্ড Web API-গুলোর উপর জোর দেয় এবং বিভিন্ন জাভাস্ক্রিপ্ট runtime ও platform-এর জন্য [সরাসরি deploy করার উপযোগী বেশ কিছু template](https://github.com/remix-run/react-router-templates) দেয়।

নতুন একটি React Router framework প্রজেক্ট তৈরি করতে এই কমান্ডটি চালান:

<TerminalBlock>
npx create-react-router@latest
</TerminalBlock>

React Router-এর রক্ষণাবেক্ষণ করে [Shopify](https://www.shopify.com)।

### Expo (native অ্যাপের জন্য) {/*expo*/}

**[Expo](https://expo.dev/) একটি React framework, যা দিয়ে সত্যিকারের native UI সহ universal Android, iOS ও ওয়েব অ্যাপ তৈরি করা যায়।** এটি [React Native](https://reactnative.dev/)-এর জন্য একটি SDK দেয়, যা native অংশগুলো ব্যবহার করা সহজ করে তোলে। নতুন একটি Expo প্রজেক্ট তৈরি করতে এই কমান্ডটি চালান:

<TerminalBlock>
npx create-expo-app@latest
</TerminalBlock>

আপনি যদি Expo-তে নতুন হন, তাহলে [Expo টিউটোরিয়ালটি](https://docs.expo.dev/tutorial/introduction/) দেখে নিন।

Expo-এর রক্ষণাবেক্ষণ করে [Expo (কোম্পানিটি)](https://expo.dev/about)। Expo দিয়ে বিনামূল্যেই অ্যাপ বানানো যায়, আর কোনো বাধা ছাড়াই আপনি Google ও Apple-এর app store-এ অ্যাপ জমা দিতে পারবেন। এছাড়াও Expo ঐচ্ছিক (opt-in) পেইড ক্লাউড সার্ভিসও দেয়।


## অন্যান্য framework {/*other-frameworks*/}

আমাদের full-stack React ভাবনার দিকে এগিয়ে যাচ্ছে এমন আরও কিছু নতুন framework রয়েছে:

- [TanStack Start (Beta)](https://tanstack.com/start/): TanStack Start হলো TanStack Router দিয়ে চালিত একটি full-stack React framework। এটি Nitro ও Vite-এর মতো tool ব্যবহার করে full-document SSR, streaming, server function, bundling সহ আরও অনেক কিছু দেয়।
- [RedwoodSDK](https://rwsdk.com/): Redwood হলো অনেক pre-installed package ও configuration সহ একটি full-stack React framework, যা full-stack ওয়েব অ্যাপ্লিকেশন বানানো সহজ করে তোলে।

<DeepDive>

#### React টিমের full-stack architecture ভাবনায় কোন ফিচারগুলো রয়েছে? {/*which-features-make-up-the-react-teams-full-stack-architecture-vision*/}

Next.js-এর App Router bundler অফিসিয়াল [React Server Components specification](https://github.com/reactjs/rfcs/blob/main/text/0188-server-components.md) পুরোপুরি বাস্তবায়ন করে। এর ফলে আপনি একটি React tree-এর মধ্যেই build-time, server-only ও interactive কম্পোনেন্ট মেশাতে পারবেন।

উদাহরণস্বরূপ, আপনি একটি server-only React কম্পোনেন্টকে `async` ফাংশন হিসেবে লিখতে পারবেন, যা ডেটাবেস বা কোনো ফাইল থেকে ডেটা পড়ে। তারপর সেই ডেটা আপনার interactive কম্পোনেন্টগুলোতে পাঠিয়ে দিতে পারবেন:

```js
// এই কম্পোনেন্টটি শুধু সার্ভারেই চলে (অথবা build-এর সময়)।
async function Talks({ confId }) {
  // 1. আপনি সার্ভারে আছেন, তাই আপনার data layer-এর সাথে কথা বলতে পারবেন। API endpoint-এর দরকার নেই।
  const talks = await db.Talks.findAll({ confId });

  // 2. যেকোনো পরিমাণ rendering logic যোগ করুন। এতে আপনার JavaScript bundle বড় হবে না।
  const videos = talks.map(talk => talk.video);

  // 3. ব্রাউজারে চলবে এমন কম্পোনেন্টগুলোতে ডেটা পাঠিয়ে দিন।
  return <SearchableVideoList videos={videos} />;
}
```

Next.js-এর App Router [Suspense দিয়ে data fetching](/blog/2022/03/29/react-v18#suspense-in-data-frameworks)-ও যুক্ত করে। এর ফলে আপনি আপনার UI-এর বিভিন্ন অংশের জন্য সরাসরি React tree-এর মধ্যেই loading state (যেমন একটি skeleton placeholder) নির্দিষ্ট করে দিতে পারবেন:

```js
<Suspense fallback={<TalksLoading />}>
  <Talks confId={conf.id} />
</Suspense>
```

Server Components ও Suspense হলো React-এর ফিচার, Next.js-এর ফিচার নয়। তবে, framework পর্যায়ে এগুলো গ্রহণ করতে হলে সংশ্লিষ্ট framework নির্মাতাদের সমর্থন ও উল্লেখযোগ্য পরিমাণ বাস্তবায়নের কাজ লাগে। এই মুহূর্তে Next.js-এর App Router-ই সবচেয়ে সম্পূর্ণ বাস্তবায়ন। React টিম bundler ডেভেলপারদের সাথে কাজ করছে, যাতে পরবর্তী প্রজন্মের framework-গুলোতে এই ফিচারগুলো বাস্তবায়ন করা সহজ হয়।

</DeepDive>

## শুরু থেকে তৈরি করুন {/*start-from-scratch*/}

আপনার অ্যাপে যদি এমন কিছু সীমাবদ্ধতা থাকে যেগুলো বিদ্যমান framework-গুলো ভালোভাবে সামলাতে পারে না, কিংবা আপনি যদি নিজের framework নিজেই বানাতে চান, অথবা শুধু একটি React অ্যাপের মূল বিষয়গুলো শিখতে চান, তাহলে শুরু থেকে একটি React প্রজেক্ট তৈরি করার জন্য আরও কিছু বিকল্প রয়েছে।

শুরু থেকে তৈরি করলে আপনি বেশি স্বাধীনতা পাবেন, তবে routing, data fetching ও অন্যান্য সাধারণ কাজের জন্য কোন টুল ব্যবহার করবেন, সেই সিদ্ধান্তগুলো আপনাকেই নিতে হবে। এটা অনেকটা বিদ্যমান একটি framework ব্যবহার না করে নিজের framework নিজে বানানোর মতোই। [আমরা যেসব framework-এর পরামর্শ দিই](#full-stack-frameworks), সেগুলোতে এই সমস্যাগুলোর বিল্ট-ইন সমাধান থাকে।

আপনি যদি নিজের সমাধান নিজেই বানাতে চান, তাহলে [Vite](https://vite.dev/), [Parcel](https://parceljs.org/) বা [RSbuild](https://rsbuild.dev/)-এর মতো একটি build tool দিয়ে নতুন React প্রজেক্ট সেটআপ করার নির্দেশনার জন্য আমাদের [শুরু থেকে একটি React অ্যাপ তৈরি করার](/learn/build-a-react-app-from-scratch) গাইডটি দেখুন।

-----

_আপনি যদি কোনো framework-এর নির্মাতা হন এবং এই পৃষ্ঠায় আপনার framework-টি যুক্ত করতে আগ্রহী হন, তাহলে [আমাদের জানান](https://github.com/reactjs/react.dev/issues/new?assignees=&labels=type%3A+framework&projects=&template=3-framework.yml&title=%5BFramework%5D%3A+)।_
