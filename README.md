# JOY VAN Flutter starter

এটি JOY VAN DLS Tournament অ্যাপের প্রথম Flutter UI starter।

## অন্তর্ভুক্ত
- বাংলা ভাষার Black + Gold Home Page
- নমুনা টুর্নামেন্ট কার্ড
- ইমেইল/মোবাইল লগইন ফর্মের UI
- পাসওয়ার্ডের ন্যূনতম দৈর্ঘ্য যাচাই (শুধু লোকাল ডেমো)
- টুর্নামেন্ট আবেদন বাটন থেকে Login পেজে যাওয়া

## এখনো যুক্ত হয়নি
- বাস্তব OTP / ইমেইল authentication
- DLS Player ID-সহ পূর্ণ রেজিস্ট্রেশন
- ডেটাবেস ও সার্ভার
- অ্যাডমিন অনুমোদন
- পেমেন্ট গেটওয়ে
- ম্যাচ ড্র, ফলাফল ও নোটিফিকেশন
- Google Play release build

## চালানোর নিয়ম
1. Flutter SDK ইনস্টল করুন।
2. এই ফোল্ডারে টার্মিনাল খুলুন।
3. `flutter pub get`
4. `flutter run`

Android APK বানাতে:
`flutter build apk --release`

Google Play-এর জন্য:
`flutter build appbundle --release`

প্রকাশের আগে Android package name, signing key, privacy policy, data safety form, account deletion ব্যবস্থা, এবং Play Console-এর বর্তমান নীতিমালা সম্পন্ন করতে হবে।

## গুরুত্বপূর্ণ নিরাপত্তা
- কোনো Supabase secret বা service-role key অ্যাপে রাখবেন না।
- Admin role সার্ভার-side access control দিয়ে নির্ধারণ করতে হবে; অ্যাপের UI-তে লুকিয়ে রাখাই যথেষ্ট নয়।
- পেমেন্ট যাচাই ও আর্থিক ব্যবস্থাপনা প্রাপ্তবয়স্ক অভিভাবকের তত্ত্বাবধানে এবং প্রযোজ্য আইন/Play policy মেনে করতে হবে।
- এই starter কোনো live payment বা real authentication করে না।
