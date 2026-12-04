<!DOCTYPE html>  
<html lang="bn" class="dark">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Men of Fajr | رجال الفجر</title>  
    <!-- Tailwind CSS CDN -->  
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>  
    <!-- FontAwesome Icons -->  
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">  
    <meta name="theme-color" content="#090d16">  
</head>  
<body class="bg-slate-950 text-slate-100 font-sans antialiased min-h-screen flex flex-col selection:bg-emerald-500 selection:text-white pb-20">  
  
    <!-- Header / Navbar -->  
    <header class="sticky top-0 z-50 bg-slate-900/80 backdrop-blur-md border-b border-slate-800 px-4 py-3 flex justify-between items-center">  
        <div class="flex items-center space-x-2">  
            <div class="w-9 h-9 bg-emerald-500/10 border border-emerald-500/20 rounded-xl flex items-center justify-center text-emerald-400 font-bold">  
                <i class="fa-solid fa-mosque"></i>  
            </div>  
            <div>  
                <h1 class="font-bold text-sm text-slate-100 leading-tight">Men of Fajr</h1>  
                <span class="text-[10px] text-emerald-400 font-medium">رجال الفجر • France Community</span>  
            </div>  
        </div>  
        <div class="flex items-center space-x-2">  
            <span class="relative flex h-2.5 w-2.5">  
              <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>  
              <span class="relative inline-flex rounded-full h-2.5 w-2.5 bg-emerald-500"></span>  
            </span>  
            <span class="text-xs text-slate-400">Live</span>  
        </div>  
    </header>  
  
    <!-- Main Container -->  
    <main class="flex-1 max-w-md w-full mx-auto p-4 space-y-4">  
  
        <!-- Daily Prayer Times Card (Aladhan API Integration) -->  
        <div id="prayerTimesCard" class="bg-slate-900 border border-slate-800 rounded-2xl p-4 space-y-3 shadow-lg">  
            <div class="flex justify-between items-center border-b border-slate-800 pb-2">  
                <h3 class="font-semibold text-xs text-emerald-400 flex items-center space-x-2">  
                    <i class="fa-solid fa-clock"></i>  
                    <span>আজকের নামাজের সময় (ফ্রান্স / প্যারিস)</span>  
                </h3>  
                <span id="hijriDate" class="text-[10px] text-slate-400">লোড হচ্ছে...</span>  
            </div>  
            <div id="prayerTimesList" class="grid grid-cols-5 gap-1.5 text-center text-xs">  
                <div class="bg-slate-950 p-2 rounded-xl border border-slate-800">  
                    <span class="block text-slate-400 text-[10px]">ফজর</span>  
                    <span id="time-Fajr" class="font-bold text-emerald-400 text-xs">--:--</span>  
                </div>  
                <div class="bg-slate-950 p-2 rounded-xl border border-slate-800">  
                    <span class="block text-slate-400 text-[10px]">যোহর</span>  
                    <span id="time-Dhuhr" class="font-bold text-slate-200 text-xs">--:--</span>  
                </div>  
                <div class="bg-slate-950 p-2 rounded-xl border border-slate-800">  
                    <span class="block text-slate-400 text-[10px]">আসর</span>  
                    <span id="time-Asr" class="font-bold text-slate-200 text-xs">--:--</span>  
                </div>  
                <div class="bg-slate-950 p-2 rounded-xl border border-slate-800">  
                    <span class="block text-slate-400 text-[10px]">মাগরিব</span>  
                    <span id="time-Maghrib" class="font-bold text-slate-200 text-xs">--:--</span>  
                </div>  
                <div class="bg-slate-950 p-2 rounded-xl border border-slate-800">  
                    <span class="block text-slate-400 text-[10px]">এশা</span>  
                    <span id="time-Isha" class="font-bold text-slate-200 text-xs">--:--</span>  
                </div>  
            </div>  
        </div>  
  
        <!-- Tab 1: Radar & Beacon -->  
        <section id="tab-radar" class="space-y-4">  
            <div class="bg-gradient-to-b from-slate-900 to-slate-900/50 border border-slate-800 rounded-2xl p-5 text-center relative overflow-hidden">  
                <div class="absolute inset-0 bg-[radial-gradient(circle_at_center,rgba(16,185,129,0.08)_0,transparent_70%)]"></div>  
                <div class="relative z-10 space-y-3">  
                    <span class="inline-block px-3 py-1 bg-emerald-500/10 border border-emerald-500/20 text-emerald-400 text-xs font-semibold rounded-full">  
                        ফজরের রাডার (১০ কিমি রেঞ্জ)  
                    </span>  
                    <h2 class="text-xl font-bold">কাছাকাছি ভাইদের সাথে যুক্ত হোন</h2>  
                    <p class="text-xs text-slate-400 max-w-xs mx-auto">ফজর নামাজের জন্য একে অপরকে সজাগ করতে এবং জামাতের আপডেট শেয়ার করতে নিচে ট্যাপ করুন।</p>  
                      
                    <div class="pt-2 flex flex-col gap-2.5">  
                        <button onclick="triggerBeacon()" class="w-full py-3 bg-emerald-600 hover:bg-emerald-500 text-white font-semibold rounded-xl text-sm transition shadow-lg shadow-emerald-900/40 flex items-center justify-center space-x-2">  
                            <i class="fa-solid fa-bell-concierge"></i>  
                            <span>ফজরের নক পাঠান (Fajr Beacon)</span>  
                        </button>  
                        <button onclick="toggleCheckIn()" id="checkinBtn" class="w-full py-2.5 bg-slate-800 hover:bg-slate-700 text-slate-200 font-medium rounded-xl text-xs transition border border-slate-700 flex items-center justify-center space-x-2">  
                            <i class="fa-solid fa-person-walking-arrow-right"></i>  
                            <span id="checkinText">আমি মসজিদে যাচ্ছি (Check-in)</span>  
                        </button>  
                    </div>  
                </div>  
            </div>  
        </section>  
  
        <!-- Tab 2: Community Feed -->  
        <section id="tab-feed" class="hidden space-y-3">  
            <h2 class="text-sm font-semibold text-slate-400 px-1">পাবলিক ব্রডকাস্ট ফিড</h2>  
            <div class="bg-slate-900 border border-slate-800 rounded-2xl p-4 space-y-3">  
                <textarea id="postInput" placeholder="আপনার এলাকার ভাইদের কিছু জানান..." class="w-full bg-slate-950 border border-slate-800 rounded-xl p-3 text-xs text-slate-200 focus:outline-none focus:border-emerald-500 resize-none h-20"></textarea>  
                <div class="flex justify-between items-center">  
                    <span class="text-[10px] text-slate-500">পরিচ্ছন্ন ভাষা বজায় রাখুন</span>  
                    <button onclick="addPost()" class="px-4 py-2 bg-emerald-600 hover:bg-emerald-500 text-white font-medium rounded-xl text-xs transition">পোস্ট করুন</button>  
                </div>  
            </div>  
            <div id="feedList" class="space-y-2">  
                <div class="bg-slate-900 border border-slate-800 rounded-2xl p-3.5 space-y-1">  
                    <div class="flex justify-between items-center text-[10px] text-slate-400">  
                        <span class="font-semibold text-emerald-400">তারেক (প্যারিস ১৫)</span>  
                        <span>১০ মিনিট আগে</span>  
                    </div>  
                    <p class="text-xs text-slate-300">আলহামদুলিল্লাহ, আজকের ফজর জামাতে উপস্থিতি চমৎকার ছিল। আল্লাহ আমাদের কবুল করুন।</p>  
                </div>  
            </div>  
        </section>  
  
        <!-- Tab 3: Tools (Guide, Zikr & Qibla) -->  
        <section id="tab-tools" class="hidden space-y-4">  
            <!-- Digital Zikr Counter -->  
            <div class="bg-slate-900 border border-slate-800 rounded-2xl p-4 text-center space-y-3">  
                <h3 class="text-xs font-semibold text-emerald-400">ডিজিটাল তাসবিহ কাউন্টার</h3>  
                <div class="text-4xl font-extrabold text-slate-100" id="zikrCount">0</div>  
                <div class="flex justify-center space-x-2">  
                    <button onclick="incrementZikr()" class="px-6 py-2.5 bg-emerald-600 hover:bg-emerald-500 text-white font-bold rounded-xl text-xs transition">গণনা করুন (Tasbih)</button>  
                    <button onclick="resetZikr()" class="px-3 py-2.5 bg-slate-800 hover:bg-slate-700 text-slate-400 rounded-xl text-xs transition"><i class="fa-solid fa-rotate-right"></i></button>  
                </div>  
            </div>  
  
            <!-- Islamic Guide & Salah Tracker -->  
            <div class="bg-slate-900 border border-slate-800 rounded-2xl p-4 space-y-3">  
                <h3 class="text-xs font-semibold text-emerald-400">আজকের সালাত ট্র্যাকার</h3>  
                <div class="grid grid-cols-5 gap-1.5 text-center text-xs">  
                    <div class="bg-slate-950 p-2 rounded-xl border border-slate-800 cursor-pointer" onclick="togglePrayer(this)">  
                        <span class="block text-slate-400 text-[10px]">ফজর</span>  
                        <span class="text-slate-500 text-xs mt-1 block font-bold status">❌</span>  
                    </div>  
                    <div class="bg-slate-950 p-2 rounded-xl border border-slate-800 cursor-pointer" onclick="togglePrayer(this)">  
                        <span class="block text-slate-400 text-[10px]">যোহর</span>  
                        <span class="text-slate-500 text-xs mt-1 block font-bold status">❌</span>  
                    </div>  
                    <div class="bg-slate-950 p-2 rounded-xl border border-slate-800 cursor-pointer" onclick="togglePrayer(this)">  
                        <span class="block text-slate-400 text-[10px]">আসর</span>  
                        <span class="text-slate-500 text-xs mt-1 block font-bold status">❌</span>  
                    </div>  
                    <div class="bg-slate-950 p-2 rounded-xl border border-slate-800 cursor-pointer" onclick="togglePrayer(this)">  
                        <span class="block text-slate-400 text-[10px]">মাগরিব</span>  
                        <span class="text-slate-500 text-xs mt-1 block font-bold status">❌</span>  
                    </div>  
                    <div class="bg-slate-950 p-2 rounded-xl border border-slate-800 cursor-pointer" onclick="togglePrayer(this)">  
                        <span class="block text-slate-400 text-[10px]">এশা</span>  
                        <span class="text-slate-500 text-xs mt-1 block font-bold status">❌</span>  
                    </div>  
                </div>  
            </div>  
        </section>  
  
    </main>  
  
    <!-- Bottom Navigation Bar -->  
    <nav class="fixed bottom-0 left-0 right-0 max-w-md mx-auto bg-slate-900/90 backdrop-blur-md border-t border-slate-800 px-6 py-2.5 flex justify-between items-center z-50">  
        <button onclick="switchTab('radar')" id="nav-radar" class="flex flex-col items-center text-emerald-400 space-y-0.5 transition">  
            <i class="fa-solid fa-radar text-base"></i>  
            <span class="text-[10px]">রাডার</span>  
        </button>  
        <button onclick="switchTab('feed')" id="nav-feed" class="flex flex-col items-center text-slate-400 hover:text-slate-200 space-y-0.5 transition">  
            <i class="fa-solid fa-comments text-base"></i>  
            <span class="text-[10px]">ফিড</span>  
        </button>  
        <button onclick="switchTab('tools')" id="nav-tools" class="flex flex-col items-center text-slate-400 hover:text-slate-200 space-y-0.5 transition">  
            <i class="fa-solid fa-toolbox text-base"></i>  
            <span class="text-[10px]">টুলস</span>  
        </button>  
    </nav>  
  
    <!-- Script Logic -->  
    <script>  
        const APP_CONFIG = {  
            maxRadiusKm: 10,  
            features: {  
                radar: true,  
                feed: true,  
                tools: true,  
                prayerTimes: true  
            }  
        };  
  
        // Tab Switching Logic  
        function switchTab(tabName) {  
            ['radar', 'feed', 'tools'].forEach(t => {  
                document.getElementById(`tab-${t}`).classList.add('hidden');  
                document.getElementById(`nav-${t}`).classList.remove('text-emerald-400');  
                document.getElementById(`nav-${t}`).classList.add('text-slate-400');  
            });  
            document.getElementById(`tab-${tabName}`).classList.remove('hidden');  
            document.getElementById(`nav-${tabName}`).classList.remove('text-slate-400');  
            document.getElementById(`nav-${tabName}`).classList.add('text-emerald-400');  
        }  
  
        // Aladhan Prayer Times Fetcher (Paris, France)  
        async function loadPrayerTimes() {  
            if (!APP_CONFIG.features.prayerTimes) return;  
            try {  
                const response = await fetch('https://api.aladhan.com/v1/timingsByCity?city=Paris&country=France&method=12');  
                const result = await response.json();  
                const timings = result.data.timings;  
                const hijri = result.data.date.hijri;  
  
                document.getElementById('time-Fajr').innerText = timings.Fajr;  
                document.getElementById('time-Dhuhr').innerText = timings.Dhuhr;  
                document.getElementById('time-Asr').innerText = timings.Asr;  
                document.getElementById('time-Maghrib').innerText = timings.Maghrib;  
                document.getElementById('time-Isha').innerText = timings.Isha;  
                document.getElementById('hijriDate').innerText = `${hijri.day} ${hijri.month.en} ${hijri.year}`;  
            } catch (error) {  
                document.getElementById('hijriDate').innerText = 'সময় লোড হয়নি';  
            }  
        }  
        loadPrayerTimes();  
  
        // Beacon Trigger  
        function triggerBeacon() {  
            alert('আলহামদুলিল্লাহ! আপনার এলাকার ভাইদের কাছে ফজরের নক (Beacon) পাঠানো হয়েছে।');  
        }  
  
        // Check-in Toggle  
        let isCheckedIn = false;  
        function toggleCheckIn() {  
            isCheckedIn = !isCheckedIn;  
            const btnText = document.getElementById('checkinText');  
            const btn = document.getElementById('checkinBtn');  
            if (isCheckedIn) {  
                btnText.innerText = "আপনি মসজিদে যাচ্ছেন (Active)";  
                btn.classList.add('border-emerald-500', 'text-emerald-400');  
            } else {  
                btnText.innerText = "আমি মসজিদে যাচ্ছি (Check-in)";  
                btn.classList.remove('border-emerald-500', 'text-emerald-400');  
            }  
        }  
  
        // Zikr Counter  
        let count = 0;  
        function incrementZikr() {  
            count++;  
            document.getElementById('zikrCount').innerText = count;  
        }  
        function resetZikr() {  
            count = 0;  
            document.getElementById('zikrCount').innerText = count;  
        }  
  
        // Feed Post Add  
        function addPost() {  
            const input = document.getElementById('postInput');  
            if (!input.value.trim()) return;  
            const feedList = document.getElementById('feedList');  
            const newPost = document.createElement('div');  
            newPost.className = "bg-slate-900 border border-slate-800 rounded-2xl p-3.5 space-y-1 animate-pulse";  
            newPost.innerHTML = `  
                <div class="flex justify-between items-center text-[10px] text-slate-400">  
                    <span class="font-semibold text-emerald-400">আপনি (ফ্রেঞ্চ প্রবাসী)</span>  
                    <span>এইমাত্র</span>  
                </div>  
                <p class="text-xs text-slate-300">${input.value}</p>  
            `;  
            feedList.prepend(newPost);  
            input.value = '';  
        }  
  
        // Salah Toggle  
        function togglePrayer(el) {  
            const status = el.querySelector('.status');  
            if (status.innerText === '❌') {  
                status.innerText = '✅';  
                status.classList.remove('text-slate-500');  
                status.classList.add('text-emerald-400');  
            } else {  
                status.innerText = '❌';  
                status.classList.add('text-slate-500');  
                status.classList.remove('text-emerald-400');  
            }  
        }  
    </script>  
</body>  
</html>  
