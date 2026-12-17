---
title: "<progress>"
---

<Intro>

[বিল্ট-ইন ব্রাউজার `<progress>` কম্পোনেন্ট](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/progress) আপনাকে একটি প্রগ্রেস ইন্ডিকেটর রেন্ডার করতে দেয়।

```js
<progress value={0.5} />
```

</Intro>

<InlineToc />

---

## রেফারেন্স {/*reference*/}

### `<progress>` {/*progress*/}

একটি প্রগ্রেস ইন্ডিকেটর দেখাতে [বিল্ট-ইন ব্রাউজার `<progress>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/progress) কম্পোনেন্ট রেন্ডার করুন।

```js
<progress value={0.5} />
```

[নিচে আরও উদাহরণ দেখুন।](#usage)

#### প্রপস {/*props*/}

`<progress>` সকল [সাধারণ এলিমেন্ট প্রপ](/reference/react-dom/components/common#common-props) সাপোর্ট করে।

অতিরিক্তভাবে, `<progress>` এই প্রপগুলো সাপোর্ট করে:

* [`max`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/progress#max): একটি সংখ্যা। সর্বোচ্চ `value` নির্ধারণ করে। ডিফল্টভাবে এর ভ্যালু `1`।
* [`value`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/progress#value): `0` থেকে `max`-এর মধ্যে একটি সংখ্যা, অথবা অনির্দিষ্ট (indeterminate) প্রগ্রেসের জন্য `null`। কতটুকু কাজ সম্পন্ন হয়েছে তা নির্দেশ করে।

---

## Usage {/*usage*/}

### Controlling a progress indicator {/*controlling-a-progress-indicator*/}

To display a progress indicator, render a `<progress>` component. You can pass a number `value` between `0` and the `max` value you specify. If you don't pass a `max` value, it will assumed to be `1` by default.

If the operation is not ongoing, pass `value={null}` to put the progress indicator into an indeterminate state.

<Sandpack>

```js
export default function App() {
  return (
    <>
      <progress value={0} />
      <progress value={0.5} />
      <progress value={0.7} />
      <progress value={75} max={100} />
      <progress value={1} />
      <progress value={null} />
    </>
  );
}
```

```css
progress { display: block; }
```

</Sandpack>
