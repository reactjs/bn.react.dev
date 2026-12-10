---
title: এক নজরে React Reference
---

<Intro>
এই অংশে React নিয়ে কাজ করার জন্য বিস্তারিত রেফারেন্স ডকুমেন্টেশন রয়েছে।
React এর সাথে পরিচিত হবার জন্য [Learn](/learn) অংশ দেখুন।
</Intro>

React reference documentation কয়েকটি ফাংশনাল অংশে ভাগ করা হয়েছেঃ

## React {/*react*/}
Programmatic React ফিচারঃ
* [Hooks](/reference/react/hooks) - আপনার কম্পোনেন্ট থেকে বিভিন্ন React ফিচার ব্যবহার করুন।
* [Components](/reference/react/components) - যেসব বিল্ট-ইন কম্পোনেন্ট আপনার JSX এ ব্যবহার করতে পারেন।
* [APIs](/reference/react/apis) - কম্পোনেন্ট ডিফাইন করার জন্য কার্যকরী API।
* [Directives](/reference/rsc/directives) - সার্ভার কম্পোনেন্টের সাথে যেসব bundlers ব্যবহারোপযোগী তাদের কার্যপ্রণালী।

## React DOM {/*react-dom*/}

React DOM-এ এমন ফিচার আছে, যা শুধু ওয়েব অ্যাপে কাজ করে (যেগুলো ব্রাউজারের DOM এনভায়রনমেন্টে চলে)। এই সেকশনটি নিচের ভাগগুলোতে সাজানো হয়েছে:

* [Hooks](/reference/react-dom/hooks) - ওয়েব এপ্লিকেশনের জন্য hooks যা ব্রাউজারের DOM এনভায়রনমেন্টে চলে।
* [Components](/reference/react-dom/components) - React ব্রাউজারের সকল বিল্ট-ইন HTML এবং SVG কম্পোনেন্ট সাপোর্ট করে।
* [APIs](/reference/react-dom) - `react-dom` প্যাকেজে সেই সব মেথড রয়েছে যার শুধু মাত্র ওয়েব এপ্লিকেশনে সাপোর্ট আছে।
* [Client APIs](/reference/react-dom/client) - `react-dom/client` API গুলো আপনাকে ক্লায়েন্টে (ব্রাউজারে) React কম্পোনেন্ট রেন্ডার করার সুযোগ দেয়।
* [Server APIs](/reference/react-dom/server) - `react-dom/server` API গুলো আপনাকে সার্ভারে React কম্পোনেন্ট থেকে HTML এ রেন্ডারের সুযোগ দেয়।
* [Static APIs](/reference/react-dom/static) - `react-dom/static` API-গুলো আপনাকে রিঅ্যাক্ট কম্পোনেন্ট থেকে স্ট্যাটিক HTML জেনারেট বা তৈরি করার সুবিধা দেয়।

## React Compiler {/*react-compiler*/}

React Compiler হলো বিল্ডের সময় কাজ করা একটি অপ্টিমাইজেশন টুল, যা আপনার React কম্পোনেন্ট এবং ভ্যালু স্বয়ংক্রিয়ভাবে memoize করে:

* [কনফিগারেশন](/reference/react-compiler/configuration) - React Compiler-এর কনফিগারেশন অপশন।
* [ডিরেক্টিভ](/reference/react-compiler/directives) - ফাংশন স্তরে কম্পাইলেশন নিয়ন্ত্রণের ডিরেক্টিভ।
* [লাইব্রেরি কম্পাইল করা](/reference/react-compiler/compiling-libraries) - আগেই কম্পাইল করা লাইব্রেরি কোড প্রকাশের গাইড।

## ESLint Plugin React Hooks {/*eslint-plugin-react-hooks*/}

[React Hooks-এর ESLint প্লাগইন](/reference/eslint-plugin-react-hooks) React-এর নিয়মগুলো মেনে চলতে সাহায্য করে:

* [লিন্ট নিয়ম](/reference/eslint-plugin-react-hooks) - প্রতিটি লিন্ট নিয়মের বিস্তারিত ডকুমেন্টেশন ও উদাহরণ।

## React-এর নিয়ম {/*rules-of-react*/}

React-এর কিছু নিজস্ব রীতি বা নিয়ম আছে। এগুলো মেনে প্যাটার্ন লিখলে কোড সহজে বোঝা যায় এবং ভালো মানের অ্যাপ তৈরি হয়:

* [কম্পোনেন্ট ও হুক পিওর হতে হবে](/reference/rules/components-and-hooks-must-be-pure) – পিওর কোড বোঝা ও ডিবাগ করা সহজ। এতে React আপনার কম্পোনেন্ট ও হুককে স্বয়ংক্রিয়ভাবে সঠিক উপায়ে অপ্টিমাইজ করতে পারে।
* [React কম্পোনেন্ট ও হুক কল করে](/reference/rules/react-calls-components-and-hooks) – ব্যবহারকারীর অভিজ্ঞতা উন্নত করতে প্রয়োজনমতো কম্পোনেন্ট ও হুক রেন্ডার করার দায়িত্ব React-এর।
* [হুকের নিয়ম](/reference/rules/rules-of-hooks) – হুক JavaScript ফাংশন দিয়ে লেখা হয়, কিন্তু এগুলো বিশেষ ধরনের পুনর্ব্যবহারযোগ্য UI লজিক। তাই কোথায় এগুলো কল করা যাবে, তার কিছু সীমা আছে।

## লিগ্যাসি API {/*legacy-apis*/}
* [Legacy APIs](/reference/react/legacy) - React প্যাকেজ থেকে এক্সপোর্ট করা হয়েছে এমন, কিন্তু নতুন কোডে ব্যবহারে নিরুৎসাহিত করা হবে।
