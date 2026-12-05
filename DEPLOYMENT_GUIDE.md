# CampusBridge প্রকাশ করার পদ্ধতি

## GitHub Desktop ব্যবহার করলে
১. GitHub Desktop-এ File → Add Local Repository দিয়ে CampusBridge_Redesign ফোল্ডারটি বাছুন। এটি মূল PineApple রিপোজিটরির কপি।
২. পরিবর্তনগুলো স্থানীয় কমিটে সংরক্ষিত থাকলে History-তে নতুন redesign কমিটটি দেখবেন। main শাখায় আগের কমিটটিও থাকবে। নিজের অনুমোদিত GitHub অ্যাকাউন্টে সাইন ইন করে Push origin চাপুন। সার্ভারে নতুন কাজ থাকলে আগে Fetch origin এবং Pull origin করুন। কোনো দ্বন্দ্ব দেখালে সেটি যাচাই করুন। Force push প্রয়োজন নেই।
৩. GitHub-এ main শাখায় index.html, assets/, README.md, LICENSE ও DEPLOYMENT_GUIDE.md আছে কি না দেখুন। বিকল্পভাবে মূল রিপোজিটরির Add file → Upload files-এ ZIP খুলে তার ভেতরের সব ফাইল তুলুন এবং Commit changes চাপুন। পুরোনো বুকমার্কের HTML ফাইলগুলো নতুন হোমপেজে নিয়ে যায়। ওয়েব আপলোডে আগের assets/styles.css ও assets/funding-preview.png থেকে গেলে মূল সাইট সেগুলো ব্যবহার করে না, চাইলে আলাদা কমিটে সরান।

## Netlify
১. Netlify-তে বর্তমান CampusBridge প্রজেক্ট খুলুন। Project configuration-এর Git/continuous deployment অংশে Linked repository ও production branch দেখুন।
২. PineApple/main যুক্ত থাকলে main-এ push-এর পর Deploys পাতায় নতুন deploy দেখুন। Build command খালি, base directory খালি, publish directory রিপোজিটরির root (.)।
৩. Git সংযোগ না থাকলে বিদ্যমান প্রজেক্টের Deploys পাতার manual deploy অংশে ZIP খুলে যে ফোল্ডারে index.html আছে সেই ফোল্ডারটি দিন। একই প্রজেক্টে প্রকাশ করলে বর্তমান URL বজায় থাকে।
৪. Published হওয়ার পর Incognito-তে পুরোনো URL খুলুন। প্রথমে Login ও Sign Up, পরে Feed দেখুন। CB-001-এ ৩০ দিনে ২,০৬০ টাকা, এবং ৭ দিনের অনুরোধে অনির্ধারিত মূল্য দেখাচ্ছে কি না যাচাই করুন। প্রোফাইল ও লগআউটও দেখুন।

পুরোনো সংস্করণ Git history-তে আছে। প্রয়োজনে redesign কমিটটি Revert করে সাধারণ push করা যায়।

প্রকাশিত লিংকে Netlify login চাইলে বিচারক সাইট দেখতে পারবেন না। বিদ্যমান প্রজেক্টের visitor access / password protection সেটিং দেখে প্রকাশিত competition demo-টি সবার জন্য উন্মুক্ত করুন এবং signed-out Incognito থেকে আবার পরীক্ষা করুন।
