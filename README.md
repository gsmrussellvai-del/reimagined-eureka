# সহজCalc — GitHub Pages Calculator

একটি responsive বাংলা calculator web app। কোনো build step বা framework প্রয়োজন নেই।

## GitHub Pages-এ প্রকাশ

1. GitHub-এ sign in করে **New repository** তৈরি করো (যেমন `sohoj-calculator`)।
2. এই ZIP-এর ভেতরের `index.html` এবং `README.md` repository-তে upload করো।
3. Repository → **Settings** → **Pages** এ যাও।
4. **Deploy from a branch** নির্বাচন করো।
5. Branch হিসেবে `main`, folder হিসেবে `/ (root)` নির্বাচন করে **Save** করো।
6. কিছুক্ষণ পর `https://YOUR-USERNAME.github.io/sohoj-calculator/` ঠিকানায় সাইট চালু হবে।

## Google AdSense সেটআপ

বিজ্ঞাপন দেখাতে Google AdSense-এর অনুমোদন এবং নিজের ad code লাগবে।

1. https://www.google.com/adsense/ এ গিয়ে account তৈরি/সাইট যোগ করো।
2. সাইট review ও approval পাওয়ার পর AdSense থেকে পাওয়া site verification script-এর `ca-pub-XXXXXXXXXXXXXXXX` অংশ ব্যবহার করো।
3. `index.html`-এর `<head>` অংশে Google যে exact AdSense script দেয় সেটি বসাও।
4. `#adSlot`-এর জায়গায় AdSense-এর **Display ad unit** থেকে পাওয়া exact `<ins class="adsbygoogle"> ... </ins>` code এবং তার push script বসাও।
5. নিজের publisher ID ও ad unit ID ছাড়া অন্য কারও code ব্যবহার কোরো না।

**গুরুত্বপূর্ণ:** এই project-এ বিজ্ঞাপনের placeholder আছে; এটি নিজে থেকে বিজ্ঞাপন বা আয় চালু করে না। AdSense approval নিশ্চিত নয়। সাইটে privacy policy, contact/about তথ্য এবং Google-এর প্রয়োজনীয় নীতিমালা যোগ করে তারপর review-এর জন্য submit করো। নিজের বিজ্ঞাপনে নিজে click কোরো না এবং কাউকে click করতে বলো না।
