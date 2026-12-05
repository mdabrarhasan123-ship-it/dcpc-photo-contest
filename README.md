# DCPC Weekly Photo Contest

Dhaka College Photography Club-এর সাপ্তাহিক ছবি জমা, বিচার, বিজয়ী ঘোষণা ও মাসিক লিডারবোর্ডের এক-পেজ সাইট।

## Deploy ও configure

1. GitHub repository-টি Vercel-এ import করে repository root-কে project root হিসেবে ব্যবহার করো।
2. Firebase project-এ Firestore Database এবং Email/Password Authentication চালু করো।
3. Firebase Console → Firestore → Rules-এ firestore.rules-এর content publish করো। Admin email-টি firestore.rules এবং index.html-এর ADMIN_EMAIL-এ একই রাখতে হবে।
4. index.html-এর Firebase configuration অংশে Firebase web app-এর config values বসাও।
5. Cloudinary-তে unsigned image upload preset তৈরি করো। index.html-এ CLOUD_NAME ও PRESET বসাও; preset-এ image formats এবং upload size সীমিত রাখো।
6. Firebase Authentication-এ admin user তৈরি করে /#/admin পেজ থেকে sign in করো।
7. Vercel deployment-এ dc-logo.png, dcpc-logo.png, hero.png ও hero.jpg assets deploy হচ্ছে কি না দেখে নাও।

## Project files

- index.html — landing page, photo submission, weekly winner reveal, leaderboard ও admin panel।
- firestore.rules — submission window, admin-only changes, এবং public winner reads।
- dc-logo.png, dcpc-logo.png, hero.png, hero.jpg — site artwork।

## Weekly schedule

Admin → Settings থেকে week start, end এবং submission close date সেট করো। Submission শুধু configured window-এ গ্রহণ করা হয়। Winner records public leaderboard-এ দেখার জন্য public read আছে; settings, submissions বিচার এবং ফলাফল প্রকাশ admin account দিয়েই করা যায়।
