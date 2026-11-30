# LLM-RAG

**Gemini ও MongoDB Atlas Vector Search দিয়ে buyer তথ্যের ওপর ভিত্তি করে উত্তর তৈরি করার একটি RAG (Retrieval-Augmented Generation) prototype।**

ইউজারের প্রশ্ন অনুযায়ী buyer records খোঁজা হয়, প্রাসঙ্গিক তথ্য Gemini-কে দেওয়া হয়, তারপর সেই তথ্যের ভিত্তিতে উত্তর তৈরি করা হয়। ডেটাবেজে উত্তর না থাকলে অনুমান না করে তা জানানোই এর উদ্দেশ্য।

## কীভাবে কাজ করে

1. Buyer record থেকে company, contact, address এবং notes-সহ searchable text তৈরি হয়।
2. Gemini Embedding API সেই text-কে 768-dimension vector-এ রূপান্তর করে; script এটি MongoDB-তে সংরক্ষণ করে।
3. Chat service প্রশ্নের embedding তৈরি করে MongoDB Atlas-এর `vector_index` দিয়ে প্রাসঙ্গিক buyer খোঁজে।
4. Vector search ফল না দিলে keyword search fallback হিসেবে চলে।
5. পাওয়া context Gemini chat model-এ পাঠিয়ে উত্তর তৈরি করা হয়। একাধিক model চেষ্টা করা হয়, যাতে সাময়িক overload বা model error হলে fallback সম্ভব হয়।

## Repository structure

| ফাইল | কাজ |
| --- | --- |
| `LLM` | Buyer context খোঁজা, vector/keyword search চালানো এবং Gemini দিয়ে উত্তর তৈরির chat service। |
| `Vector (embedding) script` | Buyer records-এর searchable text ও embedding তৈরি/আপডেট করা; প্রয়োজন হলে Atlas vector index তৈরি করার চেষ্টা করে। |
| `README.md` | প্রকল্পের পরিচিতি, কাঠামো ও সেটআপ নির্দেশনা। |

## প্রয়োজনীয়তা

- Node.js ও TypeScript চালানোর উপযোগী host application
- MongoDB Atlas cluster এবং `buyers` collection
- Gemini API key ও Gemini API access
- Host application-এ ব্যবহৃত `mongoose` এবং buyer model/import path

> এই repository snapshot-এ `package.json` বা সম্পূর্ণ host application নেই। তাই script-গুলো একা চালানোর বদলে যে application-এ buyer model ও প্রয়োজনীয় dependencies আছে, সেখান থেকে যুক্ত করতে হবে।

## সেটআপের ধারণা

1. Host application-এ প্রয়োজনীয় dependencies এবং buyer model/import path নিশ্চিত করুন।
2. Gemini API key `GEMINI_API_KEY` environment variable-এ দিন।
3. Embedding script চালানোর আগে MongoDB connection string-টি নিরাপদ environment variable থেকে পড়ার ব্যবস্থা করুন। Script-এ connection string সরাসরি লেখা আছে—এভাবে চালানো বা শেয়ার করা নিরাপদ নয়।
4. Atlas-এ `buyers` collection-এর `embedding` field-এর জন্য `vector_index` প্রস্তুত রাখুন। প্রত্যাশিত সেটিংস: **768 dimensions** এবং **cosine similarity**। Script index তৈরি করার চেষ্টা করে, তবে query চালানোর আগে index ready হয়েছে কি না নিশ্চিত করুন।
5. Embedding script চালিয়ে buyer records-এ `searchableText` ও `embedding` তৈরি করুন; তারপর host application থেকে chat service ব্যবহার করুন।

## নিরাপত্তা

API key বা database credential source code, README, commit কিংবা log-এ রাখবেন না। Repository-তে আগে থেকে কোনো credential commit হয়ে থাকলে সেটি অবিলম্বে rotate/revoke করে environment variable বা secret manager ব্যবহার করুন।

## সীমাবদ্ধতা

- Vector search এবং Gemini API ব্যবহারে network access ও সঠিক Atlas/Gemini configuration প্রয়োজন।
- Vector search ব্যর্থ হলে service keyword fallback ব্যবহার করে; এতে semantic matching-এর নির্ভুলতা কম হতে পারে।
- উত্তর নির্ভর করে retrieval-এ পাওয়া buyer তথ্যের ওপর; source data অসম্পূর্ণ হলে উত্তরও সীমিত হতে পারে।
