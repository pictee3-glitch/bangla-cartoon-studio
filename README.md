# Bangla Cartoon Studio

গল্প থেকে বাংলা 2D কার্টুন ভিডিও বানানোর ফ্রি web studio।

## এটা কী

Browser-এই গল্প লিখে বা AI (Claude / ChatGPT / Gemini) দিয়ে বানানো JSON বসিয়ে
scene সাজানো যায়, বাংলা voice (MP3/WAV) যোগ করা যায়, তারপর MP4/WebM ভিডিও
export করা যায়। কোনো account লাগে না — project ব্যবহারকারীর নিজের
browser-এই save থাকে, server-এ পাঠানো হয় না।

## কীভাবে ব্যবহার করবেন

1. গল্পের নাম, scene সংখ্যা আর প্রতি scene-এর সেকেন্ড ঠিক করুন।
   চাইলে **Prompt তৈরি করো** চেপে prompt copy করে AI থেকে গল্পের JSON আনুন।
2. গল্প লিখুন অথবা JSON বসিয়ে **Scene বানাও** চাপুন।
   প্রথমবার **Sample গল্প চালাও** দিয়ে test করুন।
3. Preview দেখুন, দরকার হলে scene/character বদলান, voice file যোগ করুন।
4. **Video Export** করুন। Export-এ ভিডিওর সমান সময় লাগে, tab বন্ধ করবেন না।
   Browser support করলে MP4, না হলে WebM হবে।

## Live site

GitHub Pages চালু হলে live site-এর link এখানে যোগ করা হবে।

## প্রযুক্তি

একটাই `index.html` file — HTML, CSS আর JavaScript। কোনো server, database
বা বাইরের CDN লাগে না। Canvas দিয়ে scene আঁকা হয়, MediaRecorder দিয়ে
ভিডিও export হয়, project browser-এর localStorage-এ auto-save থাকে।
