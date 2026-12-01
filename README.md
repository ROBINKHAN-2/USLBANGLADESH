<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ultimate Soccer League (USL) — Official Tournament Portal</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Modern Sports Typography -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@500;600;700;800;900&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                        display: ['"Outfit"', 'sans-serif'],
                    },
                    colors: {
                        uslNavy: '#06183A',
                        uslNavyLight: '#0C2554',
                        uslTurf: '#0D6E48',
                        uslTurfLight: '#10B981',
                        uslGold: '#F5B818',
                        uslSky: '#1FB6FF',
                        pitchBg: '#F1F5F3',
                    }
                }
            }
        }
    </script>

    <style>
        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            background-color: #F1F5F3;
            background-image:
                linear-gradient(to right, rgba(13, 110, 72, 0.04) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(13, 110, 72, 0.04) 1px, transparent 1px);
            background-size: 40px 40px;
            color: #0F172A;
            overflow-x: hidden;
        }
        h1, h2, h3, .font-sport {
            font-family: 'Outfit', sans-serif;
        }
        .page-section {
            display: none;
            animation: fadeSlide 0.22s ease-out;
        }
        .page-section.active {
            display: block;
        }
        @keyframes fadeSlide {
            from { opacity: 0; transform: translateY(6px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .nav-link.active {
            background-color: #0C2554;
            color: #F5B818;
            border-bottom: 3px solid #10B981;
        }
        .stadium-banner {
            background: linear-gradient(135deg, #06183A 0%, #0A2552 55%, #0B3B38 100%);
            position: relative;
            overflow: hidden;
        }
        .pitch-grass-strip {
            background: repeating-linear-gradient(
                90deg,
                #0D6E48,
                #0D6E48 28px,
                #0B603F 28px,
                #0B603F 56px
            );
        }
        @keyframes modalShake {
            0%, 100% { transform: translateX(0); }
            20%, 60% { transform: translateX(-8px); }
            40%, 80% { transform: translateX(8px); }
        }
        .animate-shake {
            animation: modalShake 0.35s ease-in-out;
        }
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: #E2E8F0; }
        ::-webkit-scrollbar-thumb { background: #94A3B8; border-radius: 9999px; }
    </style>
</head>
<body class="min-h-screen flex flex-col">

    <!-- Toast Notification Container -->
    <div id="toast-container" class="fixed bottom-4 right-4 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- Private Owner Security PIN Lock Modal (Hidden from regular visitors) -->
    <div id="owner-pin-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-950/80 backdrop-blur-xs px-4">
        <div id="owner-pin-card" class="w-full max-w-sm bg-uslNavy text-white rounded-2xl border-2 border-uslGold/60 p-6 shadow-2xl space-y-4">
            <div class="flex items-center gap-3">
                <div class="w-11 h-11 rounded-xl bg-uslNavyLight border border-uslGold/40 flex items-center justify-center text-uslGold text-lg shrink-0">
                    <i class="fa-solid fa-key"></i>
                </div>
                <div>
                    <span class="text-[10px] font-extrabold uppercase tracking-widest text-emerald-300">Restricted Access</span>
                    <h2 class="font-sport text-xl font-black text-white">Owner Security Lock</h2>
                </div>
            </div>
            <p class="text-xs text-slate-300 leading-relaxed">
                Enter your private Owner Secret PIN to unlock the USL Control Panel.
            </p>
            <form onsubmit="submitOwnerPinUnlock(event)" class="space-y-3">
                <div>
                    <label for="owner-pin-input" class="block text-[11px] font-bold uppercase tracking-wider text-uslGold mb-1">Owner Secret PIN</label>
                    <input type="password" id="owner-pin-input" autocomplete="off" required placeholder="••••" class="w-full bg-uslNavyLight border border-white/20 focus:border-uslGold rounded-xl px-4 py-2.5 text-center font-sport text-lg tracking-[0.35em] text-white placeholder-slate-400 focus:outline-none">
                </div>
                <div class="grid grid-cols-2 gap-2.5 pt-1">
                    <button type="button" onclick="closeOwnerPinModal()" class="py-2.5 rounded-xl text-xs font-bold bg-white/10 hover:bg-white/20 text-slate-200 transition cursor-pointer">
                        Cancel
                    </button>
                    <button type="submit" class="py-2.5 rounded-xl text-xs font-extrabold bg-uslGold hover:bg-amber-400 text-uslNavy shadow-sm transition cursor-pointer">
                        Unlock Panel
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- Top Navigation Bar -->
    <header class="sticky top-0 z-40 bg-uslNavy text-white shadow-md border-b-2 border-uslTurf">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <!-- Brand & Secret 5-Click Admin Trigger on Logo -->
            <div class="flex items-center gap-3 select-none">
                <div id="nav-logo-wrapper" onclick="handleSecretLogoClick()" title="Ultimate Soccer League" class="w-11 h-11 rounded-xl bg-uslNavyLight border border-white/15 p-1 flex items-center justify-center overflow-hidden shrink-0 cursor-pointer active:scale-95 transition"></div>
                <div onclick="navigateTo('home')" class="cursor-pointer">
                    <div class="flex items-center gap-2">
                        <span class="font-sport font-black text-xl tracking-tight text-white">USL</span>
                        <span id="nav-season-badge" class="text-[10px] font-extrabold uppercase px-2 py-0.5 rounded bg-uslGold text-uslNavy">Season 20</span>
                    </div>
                    <p class="text-[11px] text-emerald-300/90 font-medium hidden sm:block">Ultimate Soccer League • 10 Clubs</p>
                </div>
            </div>

            <!-- Public Navigation Links -->
            <nav class="hidden lg:flex items-center gap-1">
                <button onclick="navigateTo('home')" data-page="home" class="nav-link active px-2.5 py-2 rounded-t-lg text-xs font-bold text-slate-200 hover:text-white transition cursor-pointer">Home</button>
                <button onclick="navigateTo('schedule')" data-page="schedule" class="nav-link px-2.5 py-2 rounded-t-lg text-xs font-bold text-slate-200 hover:text-white transition cursor-pointer">Schedule</button>
                <button onclick="navigateTo('standings')" data-page="standings" class="nav-link px-2.5 py-2 rounded-t-lg text-xs font-bold text-slate-200 hover:text-white transition cursor-pointer">Standings</button>
                <button onclick="navigateTo('top5')" data-page="top5" class="nav-link px-2.5 py-2 rounded-t-lg text-xs font-bold text-slate-200 hover:text-white transition cursor-pointer">Top 5</button>
                <button onclick="navigateTo('best')" data-page="best" class="nav-link px-2.5 py-2 rounded-t-lg text-xs font-bold text-slate-200 hover:text-white transition cursor-pointer">Best Players</button>
                <button onclick="navigateTo('owners')" data-page="owners" class="nav-link px-2.5 py-2 rounded-t-lg text-xs font-bold text-slate-200 hover:text-white transition cursor-pointer">Owners</button>
                <button onclick="navigateTo('admins')" data-page="admins" class="nav-link px-2.5 py-2 rounded-t-lg text-xs font-bold text-slate-200 hover:text-white transition cursor-pointer">Admins</button>
                <button onclick="navigateTo('prizepool')" data-page="prizepool" class="nav-link px-2.5 py-2 rounded-t-lg text-xs font-bold text-slate-200 hover:text-white transition cursor-pointer">Prizepool</button>
                <button onclick="navigateTo('history')" data-page="history" class="nav-link px-2.5 py-2 rounded-t-lg text-xs font-bold text-emerald-300 hover:text-white transition cursor-pointer">USL History</button>
                <button onclick="navigateTo('register')" data-page="register" class="nav-link px-2.5 py-2 rounded-t-lg text-xs font-bold text-uslGold hover:text-amber-300 transition cursor-pointer">Register</button>
            </nav>

            <!-- Right Side: Owner Panel Pill + Mobile Menu Toggle -->
            <div class="flex items-center gap-2">
                <button id="secret-admin-pill" onclick="navigateTo('admin')" class="hidden px-3 py-1.5 rounded-lg text-xs font-extrabold bg-uslTurfLight text-uslNavy shadow-sm items-center gap-1.5 cursor-pointer">
                    <i class="fa-solid fa-shield-halved"></i>
                    <span>Owner Panel</span>
                </button>
                <button onclick="toggleMobileMenu()" class="lg:hidden p-2 rounded-lg bg-uslNavyLight text-slate-200 hover:text-white cursor-pointer" aria-label="Menu">
                    <i class="fa-solid fa-bars text-lg"></i>
                </button>
            </div>
        </div>

        <!-- Mobile Public Navigation Menu -->
        <div id="mobile-menu" class="hidden lg:hidden bg-uslNavyLight border-t border-white/10 px-4 py-3">
            <div class="grid grid-cols-2 sm:grid-cols-3 gap-2">
                <button onclick="navigateTo('home')" data-page="home" class="nav-link active text-left px-3 py-2 rounded-lg text-xs font-bold text-white">Home</button>
                <button onclick="navigateTo('schedule')" data-page="schedule" class="nav-link text-left px-3 py-2 rounded-lg text-xs font-bold text-slate-200">Schedule</button>
                <button onclick="navigateTo('standings')" data-page="standings" class="nav-link text-left px-3 py-2 rounded-lg text-xs font-bold text-slate-200">Standings</button>
                <button onclick="navigateTo('top5')" data-page="top5" class="nav-link text-left px-3 py-2 rounded-lg text-xs font-bold text-slate-200">Top 5</button>
                <button onclick="navigateTo('best')" data-page="best" class="nav-link text-left px-3 py-2 rounded-lg text-xs font-bold text-slate-200">Best Players</button>
                <button onclick="navigateTo('owners')" data-page="owners" class="nav-link text-left px-3 py-2 rounded-lg text-xs font-bold text-slate-200">Owners</button>
                <button onclick="navigateTo('admins')" data-page="admins" class="nav-link text-left px-3 py-2 rounded-lg text-xs font-bold text-slate-200">Admins</button>
                <button onclick="navigateTo('prizepool')" data-page="prizepool" class="nav-link text-left px-3 py-2 rounded-lg text-xs font-bold text-slate-200">Prizepool</button>
                <button onclick="navigateTo('history')" data-page="history" class="nav-link text-left px-3 py-2 rounded-lg text-xs font-bold text-emerald-300">USL History</button>
                <button onclick="navigateTo('register')" data-page="register" class="nav-link text-left px-3 py-2 rounded-lg text-xs font-bold text-uslGold">Register</button>
            </div>
        </div>
    </header>

    <!-- MAIN CONTENT CONTAINER -->
    <main class="flex-grow max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8">

        <!-- ==================== 1. HOME PAGE ==================== -->
        <section id="page-home" class="page-section active space-y-6">
            <div class="stadium-banner text-white rounded-2xl p-6 sm:p-8 shadow-md border border-slate-800">
                <svg class="absolute inset-0 w-full h-full opacity-[0.07] pointer-events-none" viewBox="0 0 800 320" preserveAspectRatio="none">
                    <rect x="20" y="16" width="760" height="288" fill="none" stroke="#FFFFFF" stroke-width="3"/>
                    <line x1="400" y1="16" x2="400" y2="304" stroke="#FFFFFF" stroke-width="3"/>
                    <circle cx="400" cy="160" r="56" fill="none" stroke="#FFFFFF" stroke-width="3"/>
                    <rect x="20" y="85" width="90" height="150" fill="none" stroke="#FFFFFF" stroke-width="3"/>
                    <rect x="690" y="85" width="90" height="150" fill="none" stroke="#FFFFFF" stroke-width="3"/>
                </svg>

                <div class="relative z-10 grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                    <div class="lg:col-span-7 flex flex-col sm:flex-row items-center sm:items-start text-center sm:text-left gap-5">
                        <div id="hero-logo-wrapper" class="w-28 h-28 sm:w-32 sm:h-32 rounded-2xl bg-uslNavyLight/90 border-2 border-uslGold/50 p-2 flex items-center justify-center shrink-0 shadow-lg overflow-hidden"></div>
                        <div class="space-y-2">
                            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full text-xs font-bold uppercase tracking-wider bg-uslTurf/40 text-emerald-300 border border-emerald-400/30">
                                <i class="fa-solid fa-futbol text-uslGold"></i>
                                <span>Official 10-Club Championship</span>
                            </div>
                            <h1 id="hero-title" class="text-3xl sm:text-4xl font-black tracking-tight text-white">
                                Ultimate Soccer League
                            </h1>
                            <p id="hero-subtitle" class="text-sm text-slate-200 max-w-xl leading-relaxed">
                                Official tournament hub for matchday schedules, live league standings, Top 5 Gold &amp; Silver rankings, USL History, and squad registrations.
                            </p>
                            <div class="pt-2 flex flex-wrap justify-center sm:justify-start gap-3">
                                <button onclick="navigateTo('register')" class="px-5 py-2.5 rounded-xl text-xs font-extrabold bg-uslGold hover:bg-amber-400 text-uslNavy shadow-sm transition cursor-pointer">
                                    Join Tournament
                                </button>
                                <button onclick="navigateTo('history')" class="px-5 py-2.5 rounded-xl text-xs font-bold bg-uslTurf/70 hover:bg-uslTurf text-white border border-emerald-400/30 transition cursor-pointer">
                                    USL History
                                </button>
                                <button onclick="navigateTo('schedule')" class="px-5 py-2.5 rounded-xl text-xs font-bold bg-white/10 hover:bg-white/20 text-white border border-white/15 transition cursor-pointer">
                                    Matchday Schedule
                                </button>
                            </div>
                        </div>
                    </div>

                    <!-- Countdown -->
                    <div class="lg:col-span-5 bg-uslNavy/80 backdrop-blur-xs rounded-2xl p-5 border border-white/15 text-center shadow-inner">
                        <div class="flex items-center justify-center gap-1.5 text-xs font-extrabold uppercase tracking-wider text-uslGold mb-1">
                            <i class="fa-regular fa-clock"></i>
                            <span>Kickoff Day Count</span>
                        </div>
                        <div class="text-xs text-slate-300 mb-4" id="cd-date-display">Loading kickoff schedule...</div>

                        <div class="grid grid-cols-4 gap-2.5">
                            <div class="bg-uslNavyLight rounded-xl p-3 border border-white/10">
                                <div id="cd-days" class="font-sport text-2xl sm:text-3xl font-black text-uslGold">00</div>
                                <div class="text-[10px] font-bold uppercase text-slate-300 mt-1">Days</div>
                            </div>
                            <div class="bg-uslNavyLight rounded-xl p-3 border border-white/10">
                                <div id="cd-hours" class="font-sport text-2xl sm:text-3xl font-black text-white">00</div>
                                <div class="text-[10px] font-bold uppercase text-slate-300 mt-1">Hours</div>
                            </div>
                            <div class="bg-uslNavyLight rounded-xl p-3 border border-white/10">
                                <div id="cd-mins" class="font-sport text-2xl sm:text-3xl font-black text-white">00</div>
                                <div class="text-[10px] font-bold uppercase text-slate-300 mt-1">Mins</div>
                            </div>
                            <div class="bg-uslNavyLight rounded-xl p-3 border border-white/10">
                                <div id="cd-secs" class="font-sport text-2xl sm:text-3xl font-black text-emerald-400">00</div>
                                <div class="text-[10px] font-bold uppercase text-slate-300 mt-1">Secs</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- 4 Pitch Stat Cards -->
            <div class="grid grid-cols-2 lg:grid-cols-4 gap-4">
                <div class="bg-white rounded-xl p-5 border border-slate-200/90 border-t-4 border-t-uslNavy shadow-xs">
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-bold uppercase text-slate-500">Clubs</span>
                        <i class="fa-solid fa-shield text-uslNavy/40"></i>
                    </div>
                    <div id="stat-teams-count" class="font-sport text-2xl sm:text-3xl font-black text-uslNavy mt-1">10</div>
                    <div class="text-xs text-slate-500 mt-1">Single-Table League</div>
                </div>
                <div class="bg-white rounded-xl p-5 border border-slate-200/90 border-t-4 border-t-uslTurf shadow-xs">
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-bold uppercase text-slate-500">Matchdays</span>
                        <i class="fa-solid fa-calendar-days text-uslTurf/50"></i>
                    </div>
                    <div class="font-sport text-2xl sm:text-3xl font-black text-uslTurf mt-1">9</div>
                    <div class="text-xs text-slate-500 mt-1">45 Total Matches</div>
                </div>
                <div class="bg-white rounded-xl p-5 border border-slate-200/90 border-t-4 border-t-uslGold shadow-xs">
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-bold uppercase text-slate-500">Prizepool</span>
                        <i class="fa-solid fa-trophy text-amber-500/60"></i>
                    </div>
                    <div id="stat-prize-total" class="font-sport text-2xl sm:text-3xl font-black text-amber-600 mt-1">৳30,000</div>
                    <div class="text-xs text-slate-500 mt-1">Cash, Trophies &amp; Medals</div>
                </div>
                <div onclick="navigateTo('standings')" class="bg-white rounded-xl p-5 border border-slate-200/90 border-t-4 border-t-uslSky shadow-xs hover:shadow-md cursor-pointer transition">
                    <div class="flex items-center justify-between">
                        <span class="text-xs font-bold uppercase text-uslSky">Table Leader</span>
                        <i class="fa-solid fa-crown text-uslGold"></i>
                    </div>
                    <div id="stat-top-team" class="font-sport text-lg sm:text-xl font-black text-uslNavy mt-1 truncate">Galactico Heritage</div>
                    <div class="text-xs text-slate-500 mt-1">Full Standings →</div>
                </div>
            </div>

            <!-- Featured Match & Top 6 Standings Snapshot -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                <div class="lg:col-span-6 bg-white rounded-2xl border border-slate-200 p-6 shadow-xs flex flex-col justify-between">
                    <div class="flex items-center justify-between border-b border-slate-100 pb-3 mb-4">
                        <div class="flex items-center gap-2">
                            <span class="w-2.5 h-2.5 rounded-full bg-uslTurfLight"></span>
                            <h2 class="text-base font-extrabold text-uslNavy">Featured Matchday Clash</h2>
                        </div>
                        <button onclick="navigateTo('schedule')" class="text-xs font-bold text-uslTurf hover:underline cursor-pointer">Full Fixtures →</button>
                    </div>
                    <div id="home-featured-match"></div>
                </div>

                <div class="lg:col-span-6 bg-white rounded-2xl border border-slate-200 p-6 shadow-xs">
                    <div class="flex items-center justify-between border-b border-slate-100 pb-3 mb-3">
                        <div class="flex items-center gap-2">
                            <i class="fa-solid fa-ranking-star text-uslTurf"></i>
                            <h2 class="text-base font-extrabold text-uslNavy">Top 6 Standings Snapshot</h2>
                        </div>
                        <button onclick="navigateTo('standings')" class="text-xs font-bold text-uslTurf hover:underline cursor-pointer">All 10 Clubs →</button>
                    </div>
                    <div id="home-mini-standings" class="divide-y divide-slate-100"></div>
                </div>
            </div>
        </section>

        <!-- ==================== 2. SCHEDULE PAGE ==================== -->
        <section id="page-schedule" class="page-section space-y-6">
            <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 flex flex-col md:flex-row md:items-center justify-between gap-4 shadow-xs">
                <div>
                    <h1 class="text-2xl font-black text-uslNavy">Full Season Matchday Schedule</h1>
                    <p class="text-xs sm:text-sm text-slate-500">9-matchday single-table schedule for all 10 clubs. Update scores live inside the Owner Panel.</p>
                </div>
                <div class="flex flex-wrap items-center gap-3">
                    <select id="filter-matchday" onchange="renderSchedulePage()" class="bg-slate-50 border border-slate-300 rounded-xl px-3.5 py-2 text-xs font-bold text-slate-700 focus:outline-none focus:border-uslTurf">
                        <option value="all">All Matchdays (1–9)</option>
                    </select>
                    <select id="filter-team" onchange="renderSchedulePage()" class="bg-slate-50 border border-slate-300 rounded-xl px-3.5 py-2 text-xs font-bold text-slate-700 focus:outline-none focus:border-uslTurf">
                        <option value="all">All 10 Clubs</option>
                    </select>
                </div>
            </div>

            <div id="schedule-list-container" class="space-y-6"></div>
        </section>

        <!-- ==================== 3. STANDINGS PAGE ==================== -->
        <section id="page-standings" class="page-section space-y-6">
            <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 flex flex-col sm:flex-row sm:items-center justify-between gap-3 shadow-xs">
                <div>
                    <h1 class="text-2xl font-black text-uslNavy">League Standings</h1>
                    <p class="text-xs sm:text-sm text-slate-500">Live 10-team single-table standings automatically synced with match results &amp; admin edits.</p>
                </div>
                <div class="flex flex-wrap items-center gap-4 text-xs font-bold text-slate-600">
                    <div class="flex items-center gap-1.5">
                        <span class="w-3 h-3 rounded-xs bg-uslTurfLight inline-block"></span>
                        <span>Top 4 Semifinal Zone</span>
                    </div>
                    <div class="flex items-center gap-1.5">
                        <span class="w-3 h-3 rounded-xs bg-uslGold inline-block"></span>
                        <span>5th–6th Playoff Zone</span>
                    </div>
                </div>
            </div>

            <div class="bg-white rounded-2xl border border-slate-200 shadow-xs overflow-hidden">
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse">
                        <thead>
                            <tr class="pitch-grass-strip text-white text-xs font-extrabold uppercase tracking-wider">
                                <th class="py-3.5 px-4 text-center w-14">Pos</th>
                                <th class="py-3.5 px-4">Club</th>
                                <th class="py-3.5 px-3 text-center">MP</th>
                                <th class="py-3.5 px-3 text-center">W</th>
                                <th class="py-3.5 px-3 text-center">D</th>
                                <th class="py-3.5 px-3 text-center">L</th>
                                <th class="py-3.5 px-3 text-center hidden sm:table-cell">GF</th>
                                <th class="py-3.5 px-3 text-center hidden sm:table-cell">GA</th>
                                <th class="py-3.5 px-3 text-center">GD</th>
                                <th class="py-3.5 px-4 text-center text-uslGold">PTS</th>
                            </tr>
                        </thead>
                        <tbody id="standings-tbody" class="divide-y divide-slate-100 text-sm"></tbody>
                    </table>
                </div>
            </div>
        </section>

        <!-- ==================== 4. TOP 5 SILVER & GOLD LISTS ==================== -->
        <section id="page-top5" class="page-section space-y-6">
            <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-xs">
                <h1 class="text-2xl font-black text-uslNavy">Top 5 Gold &amp; Silver Lists</h1>
                <p class="text-xs sm:text-sm text-slate-500">Official top-ranked players in the Gold and Silver tiers.</p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                <div class="bg-white rounded-2xl border-2 border-uslGold/70 shadow-xs overflow-hidden">
                    <div class="bg-uslNavy px-5 py-4 flex items-center justify-between">
                        <div class="flex items-center gap-2.5">
                            <span class="w-8 h-8 rounded-lg bg-uslGold text-uslNavy flex items-center justify-center font-bold">
                                <i class="fa-solid fa-crown"></i>
                            </span>
                            <h2 class="text-base font-extrabold text-white">Top 5 Gold List</h2>
                        </div>
                        <span class="text-[11px] font-extrabold uppercase px-2.5 py-0.5 rounded bg-uslGold text-uslNavy">Gold Tier</span>
                    </div>
                    <div id="top5-gold-container" class="divide-y divide-slate-100"></div>
                </div>

                <div class="bg-white rounded-2xl border-2 border-slate-300 shadow-xs overflow-hidden">
                    <div class="bg-slate-800 px-5 py-4 flex items-center justify-between">
                        <div class="flex items-center gap-2.5">
                            <span class="w-8 h-8 rounded-lg bg-slate-200 text-slate-900 flex items-center justify-center font-bold">
                                <i class="fa-solid fa-medal"></i>
                            </span>
                            <h2 class="text-base font-extrabold text-white">Top 5 Silver List</h2>
                        </div>
                        <span class="text-[11px] font-extrabold uppercase px-2.5 py-0.5 rounded bg-slate-200 text-slate-900">Silver Tier</span>
                    </div>
                    <div id="top5-silver-container" class="divide-y divide-slate-100"></div>
                </div>
            </div>
        </section>

        <!-- ==================== 5. BEST PLAYERS PAGE ==================== -->
        <section id="page-best" class="page-section space-y-6">
            <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-xs">
                <h1 class="text-2xl font-black text-uslNavy">Best Player List &amp; Individual Leaders</h1>
                <p class="text-xs sm:text-sm text-slate-500">Season award leaders for Golden Boot, Playmaker, Golden Glove, and MVP.</p>
            </div>
            <div id="best-players-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5"></div>
        </section>

        <!-- ==================== 6. OWNER FRAME PAGE (10 OWNERS) ==================== -->
        <section id="page-owners" class="page-section space-y-6">
            <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 flex flex-col sm:flex-row sm:items-center justify-between gap-3 shadow-xs">
                <div>
                    <h1 class="text-2xl font-black text-uslNavy">Owner Frame (10 Club Owners)</h1>
                    <p class="text-xs sm:text-sm text-slate-500">Official franchise owners of the 10 competing USL clubs.</p>
                </div>
                <button onclick="navigateTo('register'); switchRegTab('owner');" class="px-4 py-2 rounded-xl text-xs font-extrabold bg-uslTurf text-white hover:bg-emerald-700 transition cursor-pointer">
                    + Owner Registration
                </button>
            </div>
            <div id="owners-grid" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-4"></div>
        </section>

        <!-- ==================== 7. ADMIN FRAME PAGE ==================== -->
        <section id="page-admins" class="page-section space-y-6">
            <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-xs">
                <h1 class="text-2xl font-black text-uslNavy">Admin Frame &amp; Tournament Committee</h1>
                <p class="text-xs sm:text-sm text-slate-500">Official tournament organizers, referees, and committee members.</p>
            </div>
            <div id="admins-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5"></div>
        </section>

        <!-- ==================== 8. PRIZEPOOL PAGE ==================== -->
        <section id="page-prizepool" class="page-section space-y-6">
            <div class="stadium-banner text-white rounded-2xl p-6 sm:p-8 text-center shadow-md">
                <span class="text-xs font-extrabold uppercase tracking-wider text-emerald-300">Season Rewards</span>
                <h1 class="text-2xl sm:text-3xl font-black mt-1">Official Tournament Prizepool</h1>
                <div id="prizepool-banner-total" class="font-sport text-4xl sm:text-5xl font-black text-uslGold mt-3">৳30,000 BDT</div>
            </div>

            <div id="prizepool-main-cards" class="grid grid-cols-1 md:grid-cols-3 gap-5"></div>
        </section>

        <!-- ==================== 9. USL HISTORY PAGE ==================== -->
        <section id="page-history" class="page-section space-y-6">
            <div class="stadium-banner text-white rounded-2xl p-6 sm:p-8 shadow-md">
                <span class="text-xs font-extrabold uppercase tracking-wider text-uslGold">Archives &amp; Legacy</span>
                <h1 class="text-2xl sm:text-3xl font-black mt-1">USL History &amp; Hall of Records</h1>
                <p class="text-sm text-slate-200 mt-1 max-w-2xl">
                    Chronicle of Ultimate Soccer League seasons, championship eras, special tournaments, and club milestones.
                </p>
            </div>

            <div id="usl-history-timeline" class="space-y-4"></div>
        </section>

        <!-- ==================== 10. REGISTRATION PAGE ==================== -->
        <section id="page-register" class="page-section">
            <div class="max-w-2xl mx-auto space-y-5">
                <div class="bg-white rounded-2xl border border-slate-200 p-6 text-center shadow-xs">
                    <h1 class="text-2xl font-black text-uslNavy">Tournament Registration</h1>
                    <p class="text-xs sm:text-sm text-slate-500 mt-1">Choose Player Registration or Owner Registration below. Submissions save directly to USL records.</p>

                    <div class="inline-flex rounded-xl bg-slate-100 p-1 mt-5">
                        <button id="tab-btn-player" onclick="switchRegTab('player')" class="px-5 py-2 rounded-lg text-xs font-extrabold bg-uslNavy text-white transition cursor-pointer">
                            Player Registration
                        </button>
                        <button id="tab-btn-owner" onclick="switchRegTab('owner')" class="px-5 py-2 rounded-lg text-xs font-extrabold text-slate-600 hover:text-uslNavy transition cursor-pointer">
                            Owner Registration
                        </button>
                    </div>
                </div>

                <!-- Player Form -->
                <form id="form-player-reg" onsubmit="handlePlayerRegistration(event)" class="bg-white rounded-2xl border border-slate-200 p-6 space-y-4 shadow-xs">
                    <h2 class="text-lg font-extrabold text-uslNavy border-b border-slate-100 pb-3">Player Registration Form</h2>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">Full Name *</label>
                            <input type="text" id="reg-p-name" required placeholder="Enter full name" class="w-full border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:border-uslTurf">
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">In-Game / Player Tag *</label>
                            <input type="text" id="reg-p-tag" required placeholder="e.g. Striker_BD" class="w-full border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:border-uslTurf">
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">Tier</label>
                            <select id="reg-p-tier" class="w-full border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm bg-slate-50">
                                <option value="Gold">Gold Tier</option>
                                <option value="Silver">Silver Tier</option>
                            </select>
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">Primary Position</label>
                            <select id="reg-p-pos" class="w-full border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm bg-slate-50">
                                <option value="ST / Forward">ST / Forward</option>
                                <option value="CAM / Winger">CAM / Winger</option>
                                <option value="CM / CDM">CM / CDM</option>
                                <option value="CB / Fullback">CB / Fullback</option>
                                <option value="GK">Goalkeeper (GK)</option>
                            </select>
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">Preferred Club</label>
                            <select id="reg-p-club" class="w-full border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm bg-slate-50"></select>
                        </div>
                    </div>

                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Contact / Discord / WhatsApp *</label>
                        <input type="text" id="reg-p-contact" required placeholder="Phone or Discord username" class="w-full border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:border-uslTurf">
                    </div>

                    <button type="submit" class="w-full py-3 rounded-xl text-sm font-extrabold bg-uslTurf hover:bg-emerald-700 text-white shadow-xs transition cursor-pointer">
                        Submit Player Registration
                    </button>
                </form>

                <!-- Owner Form -->
                <form id="form-owner-reg" onsubmit="handleOwnerRegistration(event)" class="hidden bg-white rounded-2xl border border-slate-200 p-6 space-y-4 shadow-xs">
                    <h2 class="text-lg font-extrabold text-uslNavy border-b border-slate-100 pb-3">Club Owner Registration Form</h2>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">Owner Name *</label>
                            <input type="text" id="reg-o-name" required placeholder="Your full name" class="w-full border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:border-uslTurf">
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">Club Name *</label>
                            <input type="text" id="reg-o-club" required placeholder="e.g. Dhaka United" class="w-full border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:border-uslTurf">
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">Club Short Code (3 Letters) *</label>
                            <input type="text" id="reg-o-code" maxlength="3" required placeholder="e.g. DKU" class="w-full border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm uppercase focus:outline-none focus:border-uslTurf">
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">Contact / WhatsApp *</label>
                            <input type="text" id="reg-o-contact" required placeholder="Phone or Discord" class="w-full border border-slate-300 rounded-xl px-3.5 py-2.5 text-sm focus:outline-none focus:border-uslTurf">
                        </div>
                    </div>

                    <button type="submit" class="w-full py-3 rounded-xl text-sm font-extrabold bg-uslNavy hover:bg-uslNavyLight text-uslGold shadow-xs transition cursor-pointer">
                        Submit Owner Registration
                    </button>
                </form>
            </div>
        </section>

        <!-- ==================== 11. SECRET OWNER PANEL ==================== -->
        <section id="page-admin" class="page-section space-y-6">
            <div class="bg-uslNavy text-white rounded-2xl p-5 sm:p-6 flex flex-col sm:flex-row sm:items-center justify-between gap-4 border border-uslTurf">
                <div>
                    <div class="inline-flex items-center gap-2 text-xs font-extrabold uppercase text-uslTurfLight">
                        <i class="fa-solid fa-lock-open"></i>
                        <span>Persistent Storage Active (localStorage)</span>
                    </div>
                    <h1 class="text-2xl font-black mt-0.5">USL Owner Control Panel</h1>
                    <p class="text-xs text-slate-300">Every save updates live views and stays saved across reloads.</p>
                </div>
                <div class="flex flex-wrap gap-2">
                    <button onclick="exportUSLData()" class="px-3.5 py-2 rounded-xl text-xs font-bold bg-white/10 hover:bg-white/20 text-white cursor-pointer">
                        <i class="fa-solid fa-download mr-1"></i> Backup JSON
                    </button>
                    <button onclick="triggerRestoreFilePicker()" class="px-3.5 py-2 rounded-xl text-xs font-bold bg-emerald-500/20 hover:bg-emerald-500/30 text-emerald-200 border border-emerald-400/30 cursor-pointer">
                        <i class="fa-solid fa-upload mr-1"></i> Restore JSON
                    </button>
                    <input type="file" id="restore-json-file-input" accept=".json,application/json" onchange="handleRestoreFileChange(event)" class="hidden">
                    <button onclick="resetToDefaultUSLData()" class="px-3.5 py-2 rounded-xl text-xs font-bold bg-rose-600/90 hover:bg-rose-600 text-white cursor-pointer">
                        <i class="fa-solid fa-rotate-left mr-1"></i> Reset Defaults
                    </button>
                    <button onclick="lockOwnerPanel()" class="px-3.5 py-2 rounded-xl text-xs font-extrabold bg-uslGold text-uslNavy cursor-pointer">
                        Lock Panel
                    </button>
                </div>
            </div>

            <!-- Quick JSON Backup / Restore Drawer Box -->
            <div class="bg-white rounded-2xl border border-slate-200 p-4 sm:p-5 space-y-3">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                    <div>
                        <h2 class="text-xs font-extrabold uppercase tracking-wider text-uslNavy">Instant JSON Snapshot &amp; Restore</h2>
                        <p class="text-xs text-slate-500">Upload a `.json` backup or paste/edit JSON below and click <strong>Apply JSON Now</strong> to recover your saved clubs, history, and scores.</p>
                    </div>
                    <div class="flex gap-2">
                        <button onclick="loadCurrentStateIntoJsonBox()" class="px-3 py-1.5 rounded-lg text-xs font-bold bg-slate-100 hover:bg-slate-200 text-slate-700 cursor-pointer">
                            Load Current JSON
                        </button>
                        <button onclick="applyJsonFromTextarea()" class="px-3.5 py-1.5 rounded-lg text-xs font-extrabold bg-uslTurf hover:bg-emerald-700 text-white cursor-pointer">
                            Apply JSON Now
                        </button>
                    </div>
                </div>
                <textarea id="admin-json-editor" rows="4" placeholder='Paste exported USL JSON backup here or click "Load Current JSON"...' class="w-full font-mono text-xs border border-slate-300 rounded-xl p-3 bg-slate-50 focus:bg-white focus:outline-none focus:border-uslTurf"></textarea>
            </div>

            <!-- Admin Sub-Tabs -->
            <div class="flex flex-wrap gap-2 bg-white p-2 rounded-2xl border border-slate-200">
                <button onclick="switchAdminTab('general')" id="admintab-general" class="admin-tab-btn px-4 py-2 rounded-xl text-xs font-extrabold bg-uslNavy text-white cursor-pointer">Season &amp; Kickoff</button>
                <button onclick="switchAdminTab('teams')" id="admintab-teams" class="admin-tab-btn px-4 py-2 rounded-xl text-xs font-bold text-slate-600 hover:bg-slate-100 cursor-pointer">10 Clubs &amp; Standings</button>
                <button onclick="switchAdminTab('matches')" id="admintab-matches" class="admin-tab-btn px-4 py-2 rounded-xl text-xs font-bold text-slate-600 hover:bg-slate-100 cursor-pointer">Match Scores</button>
                <button onclick="switchAdminTab('history')" id="admintab-history" class="admin-tab-btn px-4 py-2 rounded-xl text-xs font-bold text-slate-600 hover:bg-slate-100 cursor-pointer">USL History</button>
                <button onclick="switchAdminTab('admins')" id="admintab-admins" class="admin-tab-btn px-4 py-2 rounded-xl text-xs font-bold text-slate-600 hover:bg-slate-100 cursor-pointer">Admins &amp; Awards</button>
                <button onclick="switchAdminTab('regs')" id="admintab-regs" class="admin-tab-btn px-4 py-2 rounded-xl text-xs font-bold text-slate-600 hover:bg-slate-100 cursor-pointer">Registrations</button>
            </div>

            <!-- Tab 1: General & Kickoff -->
            <div id="admin-panel-general" class="admin-panel bg-white rounded-2xl border border-slate-200 p-6 space-y-4">
                <h2 class="text-base font-extrabold text-uslNavy">Season, League Title, Kickoff Countdown, Prizepool &amp; Security PIN</h2>
                <div class="grid grid-cols-1 sm:grid-cols-4 gap-4">
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Season Badge</label>
                        <input type="text" id="adm-season" class="w-full border border-slate-300 rounded-xl px-3 py-2 text-sm">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">League Title</label>
                        <input type="text" id="adm-title" class="w-full border border-slate-300 rounded-xl px-3 py-2 text-sm">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Kickoff Date &amp; Time</label>
                        <input type="datetime-local" id="adm-kickoff" class="w-full border border-slate-300 rounded-xl px-3 py-2 text-sm">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-amber-700 mb-1"><i class="fa-solid fa-lock mr-1"></i>Change Owner Secret PIN</label>
                        <input type="text" id="adm-owner-pin" required placeholder="e.g. 2020" class="w-full border border-amber-300 bg-amber-50/40 rounded-xl px-3 py-2 text-sm font-bold text-uslNavy focus:outline-none focus:border-uslTurf">
                    </div>
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-4 gap-4">
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Total Prizepool (৳)</label>
                        <input type="number" id="adm-prize-total" class="w-full border border-slate-300 rounded-xl px-3 py-2 text-sm">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Champion Prize (৳)</label>
                        <input type="number" id="adm-prize-1st" class="w-full border border-slate-300 rounded-xl px-3 py-2 text-sm">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Runner-Up Prize (৳)</label>
                        <input type="number" id="adm-prize-2nd" class="w-full border border-slate-300 rounded-xl px-3 py-2 text-sm">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">3rd Place Prize (৳)</label>
                        <input type="number" id="adm-prize-3rd" class="w-full border border-slate-300 rounded-xl px-3 py-2 text-sm">
                    </div>
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Champion Breakdown</label>
                        <input type="text" id="adm-prize-1st-note" class="w-full border border-slate-300 rounded-xl px-3 py-2 text-sm">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Runner-Up Breakdown</label>
                        <input type="text" id="adm-prize-2nd-note" class="w-full border border-slate-300 rounded-xl px-3 py-2 text-sm">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">3rd Place Breakdown</label>
                        <input type="text" id="adm-prize-3rd-note" class="w-full border border-slate-300 rounded-xl px-3 py-2 text-sm">
                    </div>
                </div>
                <button onclick="saveGeneralAdminSettings()" class="px-5 py-2.5 rounded-xl text-xs font-extrabold bg-uslTurf hover:bg-emerald-700 text-white cursor-pointer">
                    Save &amp; Persist Changes
                </button>
            </div>

            <!-- Tab 2: 10 Clubs & Standings -->
            <div id="admin-panel-teams" class="admin-panel hidden bg-white rounded-2xl border border-slate-200 p-6 space-y-4">
                <div class="flex items-center justify-between">
                    <h2 class="text-base font-extrabold text-uslNavy">Edit 10 Clubs, Owners &amp; Stats</h2>
                    <button onclick="saveTeamsFromAdmin()" class="px-4 py-2 rounded-xl text-xs font-extrabold bg-uslTurf hover:bg-emerald-700 text-white cursor-pointer">
                        Save All Club Changes
                    </button>
                </div>
                <div id="admin-teams-list" class="space-y-3"></div>
            </div>

            <!-- Tab 3: Match Scores -->
            <div id="admin-panel-matches" class="admin-panel hidden bg-white rounded-2xl border border-slate-200 p-6 space-y-4">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <h2 class="text-base font-extrabold text-uslNavy">Update Matchday Scores (Auto-Calculates Standings)</h2>
                    <select id="admin-matchday-select" onchange="renderAdminMatches()" class="border border-slate-300 rounded-xl px-3 py-2 text-xs font-bold bg-slate-50"></select>
                </div>
                <div id="admin-matches-list" class="space-y-2.5"></div>
            </div>

            <!-- Tab 4: USL History -->
            <div id="admin-panel-history" class="admin-panel hidden bg-white rounded-2xl border border-slate-200 p-6 space-y-5">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                    <div>
                        <h2 class="text-base font-extrabold text-uslNavy">Add, Edit, or Manage USL History Entries</h2>
                        <p class="text-xs text-slate-500">Edit any existing USL History milestone inline and click <strong>Save</strong>, or add a new record below.</p>
                    </div>
                </div>
                <form onsubmit="handleAddHistoryEntry(event)" class="grid grid-cols-1 sm:grid-cols-4 gap-3 bg-slate-50 p-4 rounded-xl border border-slate-200">
                    <input type="text" id="hist-era" required placeholder="Season / Era (e.g. Season 19)" class="border border-slate-300 rounded-xl px-3 py-2 text-sm bg-white">
                    <input type="text" id="hist-title" required placeholder="Title (e.g. Championship Final)" class="border border-slate-300 rounded-xl px-3 py-2 text-sm bg-white">
                    <input type="text" id="hist-champion" required placeholder="Winner / Highlight" class="border border-slate-300 rounded-xl px-3 py-2 text-sm bg-white">
                    <button type="submit" class="px-4 py-2 rounded-xl text-xs font-extrabold bg-uslNavy text-uslGold cursor-pointer">+ Add to USL History</button>
                    <textarea id="hist-desc" rows="2" required placeholder="Brief summary of this season or event..." class="sm:col-span-4 border border-slate-300 rounded-xl px-3 py-2 text-sm bg-white"></textarea>
                </form>
                <div id="admin-history-list" class="space-y-3"></div>
            </div>

            <!-- Tab 5: Admins & Awards Editor -->
            <div id="admin-panel-admins" class="admin-panel hidden bg-white rounded-2xl border border-slate-200 p-6 space-y-6">
                <!-- Admin Frame & Committee Editor -->
                <div class="space-y-3">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                        <div>
                            <h2 class="text-base font-extrabold text-uslNavy">Edit Admin Frame &amp; Tournament Committee</h2>
                            <p class="text-xs text-slate-500">Modify existing committee members, add new admins, or remove entries.</p>
                        </div>
                        <button onclick="saveAdminsFromAdmin()" class="px-4 py-2 rounded-xl text-xs font-extrabold bg-uslTurf hover:bg-emerald-700 text-white cursor-pointer">
                            Save All Admins
                        </button>
                    </div>

                    <form onsubmit="handleAddAdminMember(event)" class="grid grid-cols-1 sm:grid-cols-4 gap-2.5 bg-slate-50 p-3.5 rounded-xl border border-slate-200">
                        <input type="text" id="new-adm-name" required placeholder="Admin Name" class="border border-slate-300 rounded-xl px-3 py-2 text-xs bg-white">
                        <input type="text" id="new-adm-role" required placeholder="Role / Responsibility" class="border border-slate-300 rounded-xl px-3 py-2 text-xs bg-white">
                        <input type="text" id="new-adm-badge" required placeholder="Badge (e.g. MODERATOR)" class="border border-slate-300 rounded-xl px-3 py-2 text-xs uppercase bg-white">
                        <button type="submit" class="px-3.5 py-2 rounded-xl text-xs font-extrabold bg-uslNavy text-uslGold cursor-pointer">+ Add Admin Member</button>
                    </form>

                    <div id="admin-committee-list" class="space-y-2.5"></div>
                </div>

                <!-- Best Players & Top 5 Quick Editor -->
                <div class="pt-5 border-t border-slate-200 space-y-4">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                        <div>
                            <h2 class="text-base font-extrabold text-uslNavy">Edit Best Players &amp; Top 5 Gold / Silver Lists</h2>
                            <p class="text-xs text-slate-500">Leave as <code>--</code> or blank while pending, or update once finalized.</p>
                        </div>
                        <button onclick="saveAwardsAndTop5FromAdmin()" class="px-4 py-2 rounded-xl text-xs font-extrabold bg-uslTurf hover:bg-emerald-700 text-white cursor-pointer">
                            Save Awards &amp; Top 5
                        </button>
                    </div>

                    <div class="space-y-2">
                        <h3 class="text-xs font-extrabold uppercase tracking-wider text-slate-500">Individual Best Players</h3>
                        <div id="admin-best-players-list" class="grid grid-cols-1 sm:grid-cols-2 gap-2.5"></div>
                    </div>

                    <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
                        <div class="space-y-2">
                            <h3 class="text-xs font-extrabold uppercase tracking-wider text-amber-700">Top 5 Gold Tier</h3>
                            <div id="admin-top5-gold-list" class="space-y-2"></div>
                        </div>
                        <div class="space-y-2">
                            <h3 class="text-xs font-extrabold uppercase tracking-wider text-slate-600">Top 5 Silver Tier</h3>
                            <div id="admin-top5-silver-list" class="space-y-2"></div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Tab 6: Registrations -->
            <div id="admin-panel-regs" class="admin-panel hidden bg-white rounded-2xl border border-slate-200 p-6 space-y-4">
                <h2 class="text-base font-extrabold text-uslNavy">Submitted Player &amp; Owner Registrations</h2>
                <div id="admin-regs-list" class="space-y-3"></div>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="bg-uslNavy text-slate-300 border-t border-white/10 mt-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs">
            <div class="font-bold text-white">Ultimate Soccer League (USL) • Official Tournament Portal</div>
            <div class="text-slate-400">© 2026 Ultimate Soccer League • All Rights Reserved</div>
        </div>
    </footer>

    <script>
        const STORAGE_KEY = 'USL_PORTAL_STATE_V2';
        const ADMIN_UNLOCK_KEY = 'USL_OWNER_UNLOCKED';
        const DEFAULT_OWNER_PIN = '2020';
        /**
         * Generates an inline SVG shield crest encoded as a data URI so every club and USL
         * has a crisp, self-contained emblem without external image dependencies.
         */
        function defaultLogoSvg(code, bg1 = '#06183A', bg2 = '#0D6E48', accent = '#F5B818') {
            if (String(code).toUpperCase() === 'USL') {
                return `data:image/svg+xml;utf8,${encodeURIComponent(`
                    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 240 260">
                        <defs>
                            <linearGradient id="uslNavyBg" x1="0" y1="0" x2="0" y2="1">
                                <stop offset="0%" stop-color="#051636"/>
                                <stop offset="100%" stop-color="#030E24"/>
                            </linearGradient>
                            <linearGradient id="uslSilverShield" x1="0" y1="0" x2="1" y2="1">
                                <stop offset="0%" stop-color="#E2E8F0"/>
                                <stop offset="55%" stop-color="#94A3B8"/>
                                <stop offset="100%" stop-color="#CBD5E1"/>
                            </linearGradient>
                            <linearGradient id="uslGoldCup" x1="0" y1="0" x2="1" y2="1">
                                <stop offset="0%" stop-color="#FDE047"/>
                                <stop offset="55%" stop-color="#F5B818"/>
                                <stop offset="100%" stop-color="#D97706"/>
                            </linearGradient>
                            <linearGradient id="uslSoccerGrad" x1="0" y1="0" x2="0" y2="1">
                                <stop offset="0%" stop-color="#FFFFFF"/>
                                <stop offset="70%" stop-color="#F1F5F9"/>
                                <stop offset="100%" stop-color="#CBD5E1"/>
                            </linearGradient>
                        </defs>

                        <!-- Deep Navy Shield Base -->
                        <rect width="240" height="260" rx="22" fill="url(#uslNavyBg)"/>

                        <!-- Outer Angular Shield Frame -->
                        <path d="M120 14 L184 34 L178 68 L216 84 L198 118 L214 146 L176 168 L174 202 L120 246 L66 202 L64 168 L26 146 L42 118 L24 84 L62 68 L56 34 Z" fill="#071C44" stroke="url(#uslSilverShield)" stroke-width="6.5" stroke-linejoin="round"/>

                        <!-- Inner Silver Bracket Lines -->
                        <path d="M74 46 L120 32 L166 46 L160 88" fill="none" stroke="#CBD5E1" stroke-width="5.5" stroke-linecap="round" stroke-linejoin="round"/>
                        <path d="M74 46 L68 88" fill="none" stroke="#94A3B8" stroke-width="5" stroke-linecap="round"/>

                        <!-- Cyan & Gold Speed Rays Behind Trophy -->
                        <g stroke-linecap="round">
                            <line x1="78" y1="54" x2="95" y2="74" stroke="#1FB6FF" stroke-width="4.5"/>
                            <line x1="69" y1="70" x2="91" y2="82" stroke="#1FB6FF" stroke-width="4.5"/>
                            <line x1="67" y1="86" x2="90" y2="90" stroke="#0EA5E9" stroke-width="4"/>
                            <line x1="162" y1="54" x2="145" y2="74" stroke="#1FB6FF" stroke-width="4.5"/>
                            <line x1="171" y1="70" x2="149" y2="82" stroke="#1FB6FF" stroke-width="4.5"/>
                            <line x1="173" y1="86" x2="150" y2="90" stroke="#0EA5E9" stroke-width="4"/>
                        </g>

                        <!-- Golden Trophy Cup -->
                        <g id="usl-trophy">
                            <!-- Left & Right Handles -->
                            <path d="M95 44 C78 44 76 68 94 74" fill="none" stroke="#F5B818" stroke-width="4.5" stroke-linecap="round"/>
                            <path d="M145 44 C162 44 164 68 146 74" fill="none" stroke="#38BDF8" stroke-width="4.5" stroke-linecap="round"/>
                            <!-- Cup Bowl -->
                            <path d="M93 36 L147 36 L141 68 C139 78 131 84 124 86 L124 96 L133 100 L107 100 L116 96 L116 86 C109 84 101 78 99 68 Z" fill="url(#uslGoldCup)" stroke="#06183A" stroke-width="2" stroke-linejoin="round"/>
                            <!-- Right Cyan Rim Accent -->
                            <path d="M124 36 L147 36 L141 68 C139 76 132 82 124 85 Z" fill="#1FB6FF" opacity="0.35"/>
                        </g>

                        <!-- ULTIMATE Gold Text -->
                        <text x="120" y="114" text-anchor="middle" fill="#F5B818" font-family="Outfit, Arial, sans-serif" font-weight="900" font-size="22" letter-spacing="1.2" stroke="#041029" stroke-width="1.2" paint-order="stroke">ULTIMATE</text>

                        <!-- SOCCER Ribbon Banner & Bold Silver-White Text -->
                        <path d="M40 120 L200 116 L192 152 L120 156 L48 152 Z" fill="#071E4A" stroke="#CBD5E1" stroke-width="3.5" stroke-linejoin="round"/>
                        <text x="120" y="147" text-anchor="middle" fill="url(#uslSilverShield)" font-family="Outfit, Arial, sans-serif" font-weight="900" font-size="31" letter-spacing="1" stroke="#041029" stroke-width="2.5" paint-order="stroke">SOCCER</text>

                        <!-- LEAUGE Gold/White Text -->
                        <line x1="68" y1="158" x2="78" y2="174" stroke="#E2E8F0" stroke-width="4" stroke-linecap="round"/>
                        <line x1="172" y1="158" x2="162" y2="174" stroke="#E2E8F0" stroke-width="4" stroke-linecap="round"/>
                        <text x="120" y="176" text-anchor="middle" fill="#F5B818" font-family="Outfit, Arial, sans-serif" font-weight="900" font-size="18.5" letter-spacing="1.5" stroke="#041029" stroke-width="1.2" paint-order="stroke">LEAUGE</text>

                        <!-- Curved Gold & Cyan Motion Streaks -->
                        <path d="M54 190 C78 198 106 196 128 190 C105 203 76 205 50 197 Z" fill="#F5B818"/>
                        <path d="M62 203 C88 210 114 208 134 202 C112 214 84 216 58 209 Z" fill="#1FB6FF"/>

                        <!-- Soccer Ball at Bottom -->
                        <g transform="translate(148, 198)">
                            <circle cx="0" cy="0" r="22" fill="url(#uslSoccerGrad)" stroke="#06183A" stroke-width="3"/>
                            <polygon points="0,-8 7,-2 4,7 -4,7 -7,-2" fill="#0F172A"/>
                            <polygon points="0,-16 8,-12 7,-2 0,-8 -7,-2 -8,-12" fill="none" stroke="#0F172A" stroke-width="1.6"/>
                            <path d="M-7 -2 L-16 -6 M7 -2 L16 -6 M-4 7 L-10 16 M4 7 L10 16 M0 -8 L0 -18" stroke="#0F172A" stroke-width="2" stroke-linecap="round"/>
                        </g>
                    </svg>
                `)}`;
            }

            return `data:image/svg+xml;utf8,${encodeURIComponent(`
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 120 120">
                    <defs>
                        <linearGradient id="g" x1="0" y1="0" x2="1" y2="1">
                            <stop offset="0%" stop-color="${bg1}"/>
                            <stop offset="100%" stop-color="${bg2}"/>
                        </linearGradient>
                    </defs>
                    <path d="M60 8 L104 24 L96 76 C92 98 76 110 60 114 C44 110 28 98 24 76 L16 24 Z" fill="url(#g)" stroke="${accent}" stroke-width="5"/>
                    <text x="60" y="68" text-anchor="middle" fill="#FFFFFF" font-family="Outfit, Arial, sans-serif" font-weight="900" font-size="26">${code}</text>
                </svg>
            `)}`;
        }

        /**
         * Builds the initial tournament state matching usl-backup-2026-12-01 (3).json,
         * including 10 clubs, 45 fixtures across 9 matchdays, awards, prizepool,
         * the 5 Admin Committee members, USL history archive, and registration records.
         */
        function createDefaultState() {
            // Map all 10 USL S-20 clubs with official owners from the backup JSON
            const teams = [
                { id: 't1', name: 'Supreme Dhaka', alias: 'Dhaka', code: 'SDH', owner: 'Abir Ahemmed Mihab', mp: 0, w: 0, d: 0, l: 0, gf: 0, ga: 0, pts: 0, logo: defaultLogoSvg('SDH', '#06183A', '#1E3A8A', '#F5B818') },
                { id: 't2', name: 'Rajshahi Kings', alias: 'Rajshahi kings', code: 'RJK', owner: 'Abrar Fahim Anik', mp: 0, w: 0, d: 0, l: 0, gf: 0, ga: 0, pts: 0, logo: defaultLogoSvg('RJK', '#0F172A', '#B45309', '#FDE047') },
                { id: 't3', name: 'HAOR FC', alias: 'Haor fc', code: 'HFC', owner: 'AlVi VAI', mp: 0, w: 0, d: 0, l: 0, gf: 0, ga: 0, pts: 0, logo: defaultLogoSvg('HFC', '#06183A', '#0D6E48', '#1FB6FF') },
                { id: 't4', name: 'Sylhet Divisions', alias: 'Sylhet', code: 'SYL', owner: 'Atik Hasan', mp: 0, w: 0, d: 0, l: 0, gf: 0, ga: 0, pts: 0, logo: defaultLogoSvg('SYL', '#06183A', '#047857', '#F5B818') },
                { id: 't5', name: 'Bd Sappers', alias: 'Bd sappers', code: 'BDS', owner: 'Hridoy Shikder', mp: 0, w: 0, d: 0, l: 0, gf: 0, ga: 0, pts: 0, logo: defaultLogoSvg('BDS', '#090D16', '#0D6E48', '#F5B818') },
                { id: 't6', name: 'Chattogram Royals', alias: 'Ctg royals', code: 'CGR', owner: 'Miran Islam', mp: 0, w: 0, d: 0, l: 0, gf: 0, ga: 0, pts: 0, logo: defaultLogoSvg('CGR', '#06183A', '#0369A1', '#F5B818') },
                { id: 't7', name: 'Naokhali Worriors', alias: 'Noakhali', code: 'NKW', owner: 'Mohammad Akbor Hossain', mp: 0, w: 0, d: 0, l: 0, gf: 0, ga: 0, pts: 0, logo: defaultLogoSvg('NKW', '#1E1B4B', '#991B1B', '#F5B818') },
                { id: 't8', name: 'Mymensingh Hunters', alias: 'Mymensingh', code: 'MMH', owner: 'Mohammad Sabbir', mp: 0, w: 0, d: 0, l: 0, gf: 0, ga: 0, pts: 0, logo: defaultLogoSvg('MMH', '#06183A', '#4338CA', '#F5B818') },
                { id: 't9', name: 'Chandpur Royals', alias: 'Chandpur r.', code: 'CPR', owner: 'Sabman Sakib', mp: 0, w: 0, d: 0, l: 0, gf: 0, ga: 0, pts: 0, logo: defaultLogoSvg('CPR', '#06183A', '#0F766E', '#F5B818') },
                { id: 't10', name: 'Chattogram Express', alias: 'Ctg expresss', code: 'CGX', owner: 'Sajjatul Islam Shakil', mp: 0, w: 0, d: 0, l: 0, gf: 0, ga: 0, pts: 0, logo: defaultLogoSvg('CGX', '#06183A', '#7F1D1D', '#F5B818') }
            ];

            // Helper to resolve team IDs cleanly from either full club name or fixture label
            const teamIdByLabel = {
                'Supreme Dhaka': 't1', 'Dhaka': 't1',
                'Rajshahi Kings': 't2', 'Rajshahi kings': 't2',
                'HAOR FC': 't3', 'Haor fc': 't3',
                'Sylhet Divisions': 't4', 'Sylhet': 't4',
                'Bd Sappers': 't5', 'Bd sappers': 't5',
                'Chattogram Royals': 't6', 'Ctg royals': 't6',
                'Naokhali Worriors': 't7', 'Noakhali': 't7',
                'Mymensingh Hunters': 't8', 'Mymensingh': 't8',
                'Chandpur Royals': 't9', 'Chandpur r.': 't9',
                'Chattogram Express': 't10', 'Ctg expresss': 't10'
            };

            // All 45 official USL S-20 fixtures across Matchdays 1 to 9 (5 matches per day)
            const rawFixturesByDay = {
                1: [
                    ['Ctg royals', 'Dhaka'],
                    ['Haor fc', 'Noakhali'],
                    ['Rajshahi kings', 'Chandpur r.'],
                    ['Mymensingh', 'Bd sappers'],
                    ['Ctg expresss', 'Sylhet']
                ],
                2: [
                    ['Noakhali', 'Ctg royals'],
                    ['Dhaka', 'Mymensingh'],
                    ['Bd sappers', 'Rajshahi kings'],
                    ['Sylhet', 'Haor fc'],
                    ['Chandpur r.', 'Ctg expresss']
                ],
                3: [
                    ['Mymensingh', 'Noakhali'],
                    ['Ctg royals', 'Sylhet'],
                    ['Rajshahi kings', 'Dhaka'],
                    ['Chandpur r.', 'Bd sappers'],
                    ['Ctg expresss', 'Haor fc']
                ],
                4: [
                    ['Sylhet', 'Mymensingh'],
                    ['Noakhali', 'Rajshahi kings'],
                    ['Dhaka', 'Chandpur r.'],
                    ['Haor fc', 'Ctg royals'],
                    ['Bd sappers', 'Ctg expresss']
                ],
                5: [
                    ['Rajshahi kings', 'Sylhet'],
                    ['Chandpur r.', 'Noakhali'],
                    ['Mymensingh', 'Haor fc'],
                    ['Bd sappers', 'Dhaka'],
                    ['Ctg expresss', 'Ctg royals']
                ],
                6: [
                    ['Sylhet', 'Chandpur r.'],
                    ['Haor fc', 'Rajshahi kings'],
                    ['Noakhali', 'Bd sappers'],
                    ['Ctg royals', 'Mymensingh'],
                    ['Dhaka', 'Ctg expresss']
                ],
                7: [
                    ['Chandpur r.', 'Haor fc'],
                    ['Bd sappers', 'Sylhet'],
                    ['Rajshahi kings', 'Ctg royals'],
                    ['Dhaka', 'Noakhali'],
                    ['Ctg expresss', 'Mymensingh']
                ],
                8: [
                    ['Haor fc', 'Bd sappers'],
                    ['Ctg royals', 'Chandpur r.'],
                    ['Sylhet', 'Dhaka'],
                    ['Mymensingh', 'Rajshahi kings'],
                    ['Noakhali', 'Ctg expresss']
                ],
                9: [
                    ['Bd sappers', 'Ctg royals'],
                    ['Dhaka', 'Haor fc'],
                    ['Chandpur r.', 'Mymensingh'],
                    ['Noakhali', 'Sylhet'],
                    ['Ctg expresss', 'Rajshahi kings']
                ]
            };

            const matches = [];
            let matchCounter = 1;
            for (let md = 1; md <= 9; md++) {
                (rawFixturesByDay[md] || []).forEach(([homeLabel, awayLabel]) => {
                    matches.push({
                        id: 'm_' + (matchCounter++),
                        matchday: md,
                        homeId: teamIdByLabel[homeLabel] || 't1',
                        awayId: teamIdByLabel[awayLabel] || 't2',
                        homeGoals: null,
                        awayGoals: null,
                        played: false
                    });
                });
            }

            return {
                leagueTitle: 'Ultimate Soccer League',
                seasonBadge: 'Season 20',
                kickoffDate: '2026-12-06T19:09',
                adminPin: DEFAULT_OWNER_PIN,
                uslLogo: defaultLogoSvg('USL', '#06183A', '#0D6E48', '#F5B818'),
                prizepool: {
                    total: 30000,
                    first: 12000,
                    firstNote: '10,000 BDT + Trophy + Medal',
                    second: 10000,
                    secondNote: '8,000 BDT + Trophy + Medal',
                    third: 50000,
                    thirdNote: '50,000 BDT Cash Prize'
                },
                teams,
                matches,
                top5Gold: [
                    { rank: 1, player: '--', club: '--', metric: '-- (Pending)' },
                    { rank: 2, player: '--', club: '--', metric: '-- (Pending)' },
                    { rank: 3, player: '--', club: '--', metric: '-- (Pending)' },
                    { rank: 4, player: '--', club: '--', metric: '-- (Pending)' },
                    { rank: 5, player: '--', club: '--', metric: '-- (Pending)' }
                ],
                top5Silver: [
                    { rank: 1, player: '--', club: '--', metric: '-- (Pending)' },
                    { rank: 2, player: '--', club: '--', metric: '-- (Pending)' },
                    { rank: 3, player: '--', club: '--', metric: '-- (Pending)' },
                    { rank: 4, player: '--', club: '--', metric: '-- (Pending)' },
                    { rank: 5, player: '--', club: '--', metric: '-- (Pending)' }
                ],
                bestPlayers: [
                    { award: 'Golden Boot', player: '', club: '', stat: 'Pending' },
                    { award: 'Top Playmaker', player: '', club: '', stat: 'Pending' },
                    { award: 'Golden Glove', player: '', club: '', stat: 'Pending' },
                    { award: 'Season MVP', player: '', club: '', stat: 'Pending' }
                ],
                admins: [
                    { name: 'SAGOR HOSSAIN', role: 'League Founder & Head Admin', badge: 'COMMISONER' },
                    { name: 'ROBIN KHAN', role: 'Fixtures, Standings & Results', badge: 'OPERATIONS' },
                    { name: 'SAKIBUR RAHIM', role: 'Rulebook & Disciplinary Board', badge: 'REFEREE' },
                    { name: 'TAPU GHOSH', role: 'Crests, Posters & Media', badge: 'MEDIA' },
                    { name: 'AMINUL MUNNNA', role: 'DRAFT MANAGER', badge: 'REFREE' }
                ],
                history: [
                    {
                        id: 'h1',
                        era: 'Season 20 (Current)',
                        title: '10-Club Single-Table Championship Era',
                        champion: 'Active Season',
                        description: 'Unified single-table format across 9 matchdays with official Top 5 Gold & Silver rankings and prizepool incentives.'
                    },
                    {
                        id: 'h2',
                        era: "USL Ballon d'Or",
                        title: "USL Presents Ballon d'Or Awards Night",
                        champion: 'Individual Honors',
                        description: 'Special gala recognizing standout forwards, midfield conductors, goalkeepers, and club captains across USL.'
                    },
                    {
                        id: 'h3',
                        era: 'World Cup Rush',
                        title: '48-Team Special Tournament Edition',
                        champion: 'World Cup Rush Cup',
                        description: 'High-intensity knockout and group rush showcase bringing expanded squads and classic crest aesthetics to USL.'
                    },
                    {
                        id: 'h4',
                        era: 'Seasons 17 – 19',
                        title: 'Golden Shield & Transfer Window Expansion',
                        champion: 'Galactico Heritage & Tokyo XI',
                        description: 'Established competitive transfer windows, shield emblem standards, and regional divisional clubs including Sylhet and Barishal.'
                    }
                ],
                registrations: []
            };
        }

        /**
         * Loads saved state from localStorage safely, falling back to default data if missing or corrupted.
         */
        function loadState() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (!raw) {
                    const initial = createDefaultState();
                    saveState(initial);
                    return initial;
                }
                const parsed = JSON.parse(raw);
                const def = createDefaultState();
                return {
                    ...def,
                    ...parsed,
                    adminPin: (parsed.adminPin && String(parsed.adminPin).trim()) ? String(parsed.adminPin).trim() : DEFAULT_OWNER_PIN,
                    prizepool: { ...def.prizepool, ...(parsed.prizepool || {}) }
                };
            } catch (e) {
                return createDefaultState();
            }
        }

        /**
         * Persists the latest state object to localStorage so edits and registrations survive reloads.
         */
        function saveState(newState) {
            state = newState;
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
            } catch (e) {
                showToast('Unable to write to browser storage.', 'error');
            }
        }

        let state = loadState();
        let secretClicks = 0;
        let secretClickTimer = null;

        /**
         * Displays a non-blocking toast notification at the bottom-right of the screen.
         */
        function showToast(msg, type = 'success') {
            const container = document.getElementById('toast-container');
            const el = document.createElement('div');
            const colorClass = type === 'success'
                ? 'bg-uslNavy text-white border-l-4 border-uslTurfLight'
                : 'bg-rose-900 text-white border-l-4 border-rose-400';
            el.className = `${colorClass} px-4 py-3 rounded-xl shadow-lg text-xs font-bold flex items-center gap-2 pointer-events-auto`;
            el.innerHTML = `<i class="fa-solid ${type === 'success' ? 'fa-circle-check text-uslTurfLight' : 'fa-circle-exclamation text-rose-300'}"></i><span>${msg}</span>`;
            container.appendChild(el);
            setTimeout(() => {
                el.style.opacity = '0';
                el.style.transition = 'opacity 0.25s';
                setTimeout(() => el.remove(), 250);
            }, 2600);
        }

        /**
         * Switches the active page section and updates navigation link active states.
         */
        function navigateTo(pageId) {
            if (pageId === 'admin' && localStorage.getItem(ADMIN_UNLOCK_KEY) !== '1') {
                openOwnerPinModal();
                return;
            }
            document.querySelectorAll('.page-section').forEach(sec => sec.classList.remove('active'));
            const target = document.getElementById('page-' + pageId);
            if (target) target.classList.add('active');

            document.querySelectorAll('.nav-link').forEach(btn => {
                btn.classList.toggle('active', btn.dataset.page === pageId);
            });

            document.getElementById('mobile-menu').classList.add('hidden');
            window.scrollTo({ top: 0, behavior: 'smooth' });
            renderAll();
        }

        function toggleMobileMenu() {
            document.getElementById('mobile-menu').classList.toggle('hidden');
        }

        /**
         * Tracks rapid clicks on the USL crest and opens the private Owner PIN lock modal on the 5th click.
         */
        function handleSecretLogoClick() {
            secretClicks++;
            clearTimeout(secretClickTimer);
            secretClickTimer = setTimeout(() => { secretClicks = 0; }, 1600);

            if (secretClicks >= 5) {
                secretClicks = 0;
                if (localStorage.getItem(ADMIN_UNLOCK_KEY) === '1') {
                    navigateTo('admin');
                } else {
                    openOwnerPinModal();
                }
            }
        }

        function openOwnerPinModal() {
            const modal = document.getElementById('owner-pin-modal');
            const input = document.getElementById('owner-pin-input');
            if (!modal || !input) return;
            input.value = '';
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            setTimeout(() => input.focus(), 60);
        }

        function closeOwnerPinModal() {
            const modal = document.getElementById('owner-pin-modal');
            if (!modal) return;
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function submitOwnerPinUnlock(e) {
            e.preventDefault();
            const input = document.getElementById('owner-pin-input');
            const card = document.getElementById('owner-pin-card');
            const entered = (input.value || '').trim();
            const expected = String(state.adminPin || DEFAULT_OWNER_PIN).trim();

            if (entered === expected) {
                localStorage.setItem(ADMIN_UNLOCK_KEY, '1');
                closeOwnerPinModal();
                const pill = document.getElementById('secret-admin-pill');
                pill.classList.remove('hidden');
                pill.classList.add('flex');
                showToast('Owner PIN Verified! Control Panel Unlocked.');
                navigateTo('admin');
            } else {
                input.value = '';
                input.focus();
                if (card) {
                    card.classList.remove('animate-shake');
                    void card.offsetWidth;
                    card.classList.add('animate-shake');
                }
                showToast('Invalid Owner PIN', 'error');
            }
        }

        function lockOwnerPanel() {
            localStorage.removeItem(ADMIN_UNLOCK_KEY);
            document.getElementById('secret-admin-pill').classList.add('hidden');
            document.getElementById('secret-admin-pill').classList.remove('flex');
            showToast('Owner Control Panel Locked.');
            navigateTo('home');
        }

        /**
         * Sorts clubs by points, then goal difference, then goals scored.
         */
        function getSortedStandings() {
            return [...state.teams].sort((a, b) => {
                if (b.pts !== a.pts) return b.pts - a.pts;
                const gdA = a.gf - a.ga;
                const gdB = b.gf - b.ga;
                if (gdB !== gdA) return gdB - gdA;
                return b.gf - a.gf;
            });
        }

        function getTeamById(id) {
            return state.teams.find(t => t.id === id) || { name: 'TBD', code: 'TBD', logo: defaultLogoSvg('TBD') };
        }

        function formatBDT(num) {
            return '৳' + Number(num || 0).toLocaleString('en-BD');
        }

        /**
         * Renders all public pages and admin views from current state.
         */
        function renderAll() {
            const logoHtml = `<img src="${state.uslLogo}" alt="USL Crest" class="w-full h-full object-contain">`;
            document.getElementById('nav-logo-wrapper').innerHTML = logoHtml;
            document.getElementById('hero-logo-wrapper').innerHTML = logoHtml;
            document.getElementById('nav-season-badge').textContent = state.seasonBadge;
            document.getElementById('hero-title').textContent = state.leagueTitle;

            if (localStorage.getItem(ADMIN_UNLOCK_KEY) === '1') {
                const pill = document.getElementById('secret-admin-pill');
                pill.classList.remove('hidden');
                pill.classList.add('flex');
            }

            const sorted = getSortedStandings();
            const leader = sorted[0];

            // Home Stats
            document.getElementById('stat-teams-count').textContent = state.teams.length;
            document.getElementById('stat-prize-total').textContent = formatBDT(state.prizepool.total);
            document.getElementById('stat-top-team').textContent = leader ? leader.name : 'TBD';

            // Featured Match
            const feat = state.matches[0];
            if (feat) {
                const h = getTeamById(feat.homeId);
                const a = getTeamById(feat.awayId);
                const scoreText = feat.played ? `${feat.homeGoals} - ${feat.awayGoals}` : 'VS';
                document.getElementById('home-featured-match').innerHTML = `
                    <div class="bg-slate-50 rounded-xl p-5 border border-slate-200">
                        <div class="text-[11px] font-extrabold uppercase text-uslTurf text-center mb-3">Matchday ${feat.matchday} • Opening Fixture</div>
                        <div class="grid grid-cols-3 items-center text-center gap-2">
                            <div class="flex flex-col items-center gap-2">
                                <img src="${h.logo}" alt="${h.name}" class="w-14 h-14 object-contain">
                                <span class="text-xs font-extrabold text-uslNavy">${h.name}</span>
                            </div>
                            <div>
                                <div class="font-sport text-2xl sm:text-3xl font-black text-uslNavy bg-white py-2 px-3 rounded-xl border border-slate-200 inline-block">${scoreText}</div>
                                <div class="text-[11px] text-slate-500 mt-1.5 font-semibold">${feat.played ? 'Full Time' : 'Scheduled'}</div>
                            </div>
                            <div class="flex flex-col items-center gap-2">
                                <img src="${a.logo}" alt="${a.name}" class="w-14 h-14 object-contain">
                                <span class="text-xs font-extrabold text-uslNavy">${a.name}</span>
                            </div>
                        </div>
                    </div>
                `;
            }

            // Home Mini Standings (Top 6)
            document.getElementById('home-mini-standings').innerHTML = sorted.slice(0, 6).map((t, idx) => `
                <div class="py-2.5 flex items-center justify-between text-xs">
                    <div class="flex items-center gap-3 min-w-0">
                        <span class="w-5 font-sport font-black ${idx < 4 ? 'text-uslTurf' : 'text-slate-500'}">${idx + 1}</span>
                        <img src="${t.logo}" alt="${t.name}" class="w-6 h-6 object-contain shrink-0">
                        <span class="font-bold text-uslNavy truncate">${t.name}</span>
                    </div>
                    <div class="flex items-center gap-4 shrink-0">
                        <span class="text-slate-500">MP: ${t.mp}</span>
                        <span class="font-sport font-black text-uslNavy w-10 text-right">${t.pts} PTS</span>
                    </div>
                </div>
            `).join('');

            // Standings Table
            document.getElementById('standings-tbody').innerHTML = sorted.map((t, i) => {
                const pos = i + 1;
                const gd = t.gf - t.ga;
                let badgeClass = 'bg-slate-100 text-slate-700';
                if (pos <= 4) badgeClass = 'bg-emerald-100 text-uslTurf font-black';
                else if (pos <= 6) badgeClass = 'bg-amber-100 text-amber-800 font-black';

                return `
                    <tr class="hover:bg-slate-50/80 transition">
                        <td class="py-3 px-4 text-center"><span class="inline-flex w-7 h-7 rounded-lg items-center justify-center text-xs ${badgeClass}">${pos}</span></td>
                        <td class="py-3 px-4">
                            <div class="flex items-center gap-3">
                                <img src="${t.logo}" alt="${t.name}" class="w-8 h-8 object-contain shrink-0">
                                <div>
                                    <div class="font-extrabold text-uslNavy">${t.name}</div>
                                    <div class="text-[11px] text-slate-500">Owner: ${t.owner}</div>
                                </div>
                            </div>
                        </td>
                        <td class="py-3 px-3 text-center font-semibold">${t.mp}</td>
                        <td class="py-3 px-3 text-center font-semibold text-emerald-700">${t.w}</td>
                        <td class="py-3 px-3 text-center font-semibold text-slate-600">${t.d}</td>
                        <td class="py-3 px-3 text-center font-semibold text-rose-600">${t.l}</td>
                        <td class="py-3 px-3 text-center hidden sm:table-cell">${t.gf}</td>
                        <td class="py-3 px-3 text-center hidden sm:table-cell">${t.ga}</td>
                        <td class="py-3 px-3 text-center font-bold ${gd > 0 ? 'text-emerald-700' : gd < 0 ? 'text-rose-600' : 'text-slate-600'}">${gd > 0 ? '+' + gd : gd}</td>
                        <td class="py-3 px-4 text-center font-sport font-black text-base text-uslNavy">${t.pts}</td>
                    </tr>
                `;
            }).join('');

            // Schedule Filters & List
            const mdSelect = document.getElementById('filter-matchday');
            const prevMd = mdSelect.value;
            mdSelect.innerHTML = '<option value="all">All Matchdays (1–9)</option>' +
                Array.from({ length: 9 }, (_, i) => `<option value="${i + 1}">Matchday ${i + 1}</option>`).join('');
            mdSelect.value = prevMd || 'all';

            const teamSelect = document.getElementById('filter-team');
            const prevTeam = teamSelect.value;
            teamSelect.innerHTML = '<option value="all">All 10 Clubs</option>' +
                state.teams.map(t => `<option value="${t.id}">${t.name}</option>`).join('');
            teamSelect.value = prevTeam || 'all';

            renderSchedulePage();

            // Top 5 Gold & Silver
            document.getElementById('top5-gold-container').innerHTML = state.top5Gold.map(item => `
                <div class="px-5 py-3.5 flex items-center justify-between">
                    <div class="flex items-center gap-3">
                        <span class="w-7 h-7 rounded-full bg-amber-100 text-amber-800 font-sport font-black text-xs flex items-center justify-center">#${item.rank}</span>
                        <div>
                            <div class="font-extrabold text-sm text-uslNavy">${item.player}</div>
                            <div class="text-xs text-slate-500">${item.club}</div>
                        </div>
                    </div>
                    <span class="text-xs font-extrabold px-2.5 py-1 rounded-lg bg-amber-50 text-amber-800 border border-amber-200">${item.metric}</span>
                </div>
            `).join('');

            document.getElementById('top5-silver-container').innerHTML = state.top5Silver.map(item => `
                <div class="px-5 py-3.5 flex items-center justify-between">
                    <div class="flex items-center gap-3">
                        <span class="w-7 h-7 rounded-full bg-slate-100 text-slate-800 font-sport font-black text-xs flex items-center justify-center">#${item.rank}</span>
                        <div>
                            <div class="font-extrabold text-sm text-uslNavy">${item.player}</div>
                            <div class="text-xs text-slate-500">${item.club}</div>
                        </div>
                    </div>
                    <span class="text-xs font-extrabold px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700 border border-slate-200">${item.metric}</span>
                </div>
            `).join('');

            // Best Players
            document.getElementById('best-players-grid').innerHTML = state.bestPlayers.map(bp => `
                <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-xs flex flex-col justify-between">
                    <div>
                        <span class="inline-block text-[10px] font-extrabold uppercase px-2.5 py-1 rounded bg-uslNavy text-uslGold mb-3">${bp.award}</span>
                        <h3 class="font-sport text-xl font-black text-uslNavy min-h-[1.75rem]">${bp.player || ''}</h3>
                        <p class="text-xs font-semibold text-uslTurf mt-0.5 min-h-[1rem]">${bp.club || ''}</p>
                    </div>
                    <div class="mt-4 pt-3 border-t border-slate-100 text-xs font-bold text-slate-500">${bp.stat || 'Pending'}</div>
                </div>
            `).join('');

            // Owners (10)
            document.getElementById('owners-grid').innerHTML = state.teams.map((t, idx) => `
                <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-xs text-center flex flex-col items-center">
                    <img src="${t.logo}" alt="${t.name}" class="w-16 h-16 object-contain mb-2.5">
                    <span class="text-[10px] font-extrabold uppercase text-slate-400">Club #${idx + 1}</span>
                    <h3 class="font-extrabold text-sm text-uslNavy mt-0.5">${t.owner}</h3>
                    <p class="text-xs font-semibold text-uslTurf mt-0.5">${t.name}</p>
                </div>
            `).join('');

            // Admins
            document.getElementById('admins-grid').innerHTML = state.admins.map(ad => `
                <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-xs">
                    <span class="inline-block text-[10px] font-extrabold uppercase px-2.5 py-0.5 rounded bg-emerald-100 text-uslTurf mb-2">${ad.badge}</span>
                    <h3 class="font-extrabold text-base text-uslNavy">${ad.name}</h3>
                    <p class="text-xs text-slate-500 mt-1">${ad.role}</p>
                </div>
            `).join('');

            // Prizepool
            const firstNote = state.prizepool.firstNote || '10,000 BDT + Trophy + Medal';
            const secondNote = state.prizepool.secondNote || '8,000 BDT + Trophy + Medal';
            const thirdNote = state.prizepool.thirdNote || '50,000 BDT Cash Prize';

            document.getElementById('prizepool-banner-total').textContent = formatBDT(state.prizepool.total) + ' BDT';
            document.getElementById('prizepool-main-cards').innerHTML = `
                <div class="bg-white rounded-2xl border-2 border-uslGold p-6 text-center shadow-xs">
                    <span class="text-xs font-extrabold uppercase text-amber-600">1st Place • Champion</span>
                    <div class="font-sport text-3xl font-black text-uslNavy mt-2">${formatBDT(state.prizepool.first)}</div>
                    <p class="text-xs font-bold text-slate-600 mt-1.5">${firstNote}</p>
                </div>
                <div class="bg-white rounded-2xl border border-slate-300 p-6 text-center shadow-xs">
                    <span class="text-xs font-extrabold uppercase text-slate-500">2nd Place • Runner-Up</span>
                    <div class="font-sport text-3xl font-black text-uslNavy mt-2">${formatBDT(state.prizepool.second)}</div>
                    <p class="text-xs font-bold text-slate-600 mt-1.5">${secondNote}</p>
                </div>
                <div class="bg-white rounded-2xl border border-amber-700/30 p-6 text-center shadow-xs">
                    <span class="text-xs font-extrabold uppercase text-amber-800">3rd Place • Bronze</span>
                    <div class="font-sport text-3xl font-black text-uslNavy mt-2">${formatBDT(state.prizepool.third)}</div>
                    <p class="text-xs font-bold text-slate-600 mt-1.5">${thirdNote}</p>
                </div>
            `;

            // USL History Timeline
            document.getElementById('usl-history-timeline').innerHTML = state.history.map(h => `
                <div class="bg-white rounded-2xl border border-slate-200 p-5 sm:p-6 shadow-xs flex flex-col sm:flex-row sm:items-start justify-between gap-4">
                    <div class="space-y-1.5">
                        <div class="flex flex-wrap items-center gap-2">
                            <span class="text-xs font-extrabold uppercase px-2.5 py-0.5 rounded bg-uslNavy text-uslGold">${h.era}</span>
                            <span class="text-xs font-bold text-uslTurf">• ${h.champion}</span>
                        </div>
                        <h3 class="font-sport text-xl font-black text-uslNavy">${h.title}</h3>
                        <p class="text-sm text-slate-600 leading-relaxed">${h.description}</p>
                    </div>
                </div>
            `).join('');

            // Registration Club Select
            document.getElementById('reg-p-club').innerHTML =
                '<option value="Free Agent / Any Club">Free Agent / Any Club</option>' +
                state.teams.map(t => `<option value="${t.name}">${t.name}</option>`).join('');

            renderAdminViews();
        }

        /**
         * Filters and renders fixtures grouped by matchday.
         */
        function renderSchedulePage() {
            const mdFilter = document.getElementById('filter-matchday').value;
            const teamFilter = document.getElementById('filter-team').value;

            const filtered = state.matches.filter(m => {
                const mdOk = mdFilter === 'all' || String(m.matchday) === mdFilter;
                const teamOk = teamFilter === 'all' || m.homeId === teamFilter || m.awayId === teamFilter;
                return mdOk && teamOk;
            });

            const grouped = {};
            filtered.forEach(m => {
                if (!grouped[m.matchday]) grouped[m.matchday] = [];
                grouped[m.matchday].push(m);
            });

            const container = document.getElementById('schedule-list-container');
            const days = Object.keys(grouped).sort((a, b) => Number(a) - Number(b));

            if (!days.length) {
                container.innerHTML = `<div class="bg-white rounded-2xl border border-slate-200 p-8 text-center text-sm text-slate-500">No fixtures match your filter.</div>`;
                return;
            }

            container.innerHTML = days.map(day => `
                <div class="bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-xs">
                    <div class="bg-uslNavy text-white px-5 py-3 flex items-center justify-between">
                        <span class="font-sport font-extrabold text-sm tracking-wide">MATCHDAY ${day}</span>
                        <span class="text-xs text-emerald-300 font-semibold">${grouped[day].length} Fixtures</span>
                    </div>
                    <div class="divide-y divide-slate-100">
                        ${grouped[day].map(m => {
                            const home = getTeamById(m.homeId);
                            const away = getTeamById(m.awayId);
                            const scoreDisplay = m.played ? `${m.homeGoals} - ${m.awayGoals}` : 'VS';
                            return `
                                <div class="px-5 py-3.5 grid grid-cols-3 items-center gap-2 text-xs sm:text-sm">
                                    <div class="flex items-center justify-end gap-2.5 font-extrabold text-uslNavy text-right">
                                        <span class="truncate">${home.name}</span>
                                        <img src="${home.logo}" alt="${home.name}" class="w-7 h-7 object-contain shrink-0">
                                    </div>
                                    <div class="text-center">
                                        <span class="inline-block font-sport font-black px-3 py-1 rounded-lg ${m.played ? 'bg-uslTurf text-white' : 'bg-slate-100 text-slate-700'}">${scoreDisplay}</span>
                                    </div>
                                    <div class="flex items-center justify-start gap-2.5 font-extrabold text-uslNavy text-left">
                                        <img src="${away.logo}" alt="${away.name}" class="w-7 h-7 object-contain shrink-0">
                                        <span class="truncate">${away.name}</span>
                                    </div>
                                </div>
                            `;
                        }).join('')}
                    </div>
                </div>
            `).join('');
        }

        /**
         * Updates the kickoff countdown timer every second.
         */
        function updateCountdown() {
            const target = new Date(state.kickoffDate).getTime();
            const now = Date.now();
            const diff = Math.max(0, target - now);

            const days = Math.floor(diff / (1000 * 60 * 60 * 24));
            const hours = Math.floor((diff / (1000 * 60 * 60)) % 24);
            const mins = Math.floor((diff / (1000 * 60)) % 60);
            const secs = Math.floor((diff / 1000) % 60);

            document.getElementById('cd-days').textContent = String(days).padStart(2, '0');
            document.getElementById('cd-hours').textContent = String(hours).padStart(2, '0');
            document.getElementById('cd-mins').textContent = String(mins).padStart(2, '0');
            document.getElementById('cd-secs').textContent = String(secs).padStart(2, '0');
            document.getElementById('cd-date-display').textContent = 'Target: ' + new Date(state.kickoffDate).toLocaleString();
        }

        // Registration Handlers
        function switchRegTab(tab) {
            const pBtn = document.getElementById('tab-btn-player');
            const oBtn = document.getElementById('tab-btn-owner');
            const pForm = document.getElementById('form-player-reg');
            const oForm = document.getElementById('form-owner-reg');

            if (tab === 'player') {
                pBtn.className = 'px-5 py-2 rounded-lg text-xs font-extrabold bg-uslNavy text-white transition cursor-pointer';
                oBtn.className = 'px-5 py-2 rounded-lg text-xs font-extrabold text-slate-600 hover:text-uslNavy transition cursor-pointer';
                pForm.classList.remove('hidden');
                oForm.classList.add('hidden');
            } else {
                oBtn.className = 'px-5 py-2 rounded-lg text-xs font-extrabold bg-uslNavy text-white transition cursor-pointer';
                pBtn.className = 'px-5 py-2 rounded-lg text-xs font-extrabold text-slate-600 hover:text-uslNavy transition cursor-pointer';
                oForm.classList.remove('hidden');
                pForm.classList.add('hidden');
            }
        }

        function handlePlayerRegistration(e) {
            e.preventDefault();
            const entry = {
                id: 'reg_' + Date.now(),
                type: 'PLAYER',
                name: document.getElementById('reg-p-name').value.trim(),
                tag: document.getElementById('reg-p-tag').value.trim(),
                tier: document.getElementById('reg-p-tier').value,
                position: document.getElementById('reg-p-pos').value,
                club: document.getElementById('reg-p-club').value,
                contact: document.getElementById('reg-p-contact').value.trim(),
                createdAt: new Date().toLocaleString()
            };
            state.registrations.unshift(entry);
            saveState(state);
            e.target.reset();
            showToast('Player registration saved permanently!');
            renderAdminViews();
        }

        function handleOwnerRegistration(e) {
            e.preventDefault();
            const entry = {
                id: 'reg_' + Date.now(),
                type: 'OWNER',
                name: document.getElementById('reg-o-name').value.trim(),
                club: document.getElementById('reg-o-club').value.trim(),
                code: document.getElementById('reg-o-code').value.trim().toUpperCase(),
                contact: document.getElementById('reg-o-contact').value.trim(),
                createdAt: new Date().toLocaleString()
            };
            state.registrations.unshift(entry);
            saveState(state);
            e.target.reset();
            showToast('Owner registration saved permanently!');
            renderAdminViews();
        }

        // Admin Panel Functions
        function switchAdminTab(tab) {
            document.querySelectorAll('.admin-panel').forEach(p => p.classList.add('hidden'));
            document.getElementById('admin-panel-' + tab).classList.remove('hidden');

            document.querySelectorAll('.admin-tab-btn').forEach(btn => {
                btn.className = 'admin-tab-btn px-4 py-2 rounded-xl text-xs font-bold text-slate-600 hover:bg-slate-100 cursor-pointer';
            });
            document.getElementById('admintab-' + tab).className = 'admin-tab-btn px-4 py-2 rounded-xl text-xs font-extrabold bg-uslNavy text-white cursor-pointer';
        }

        function renderAdminViews() {
            document.getElementById('adm-season').value = state.seasonBadge;
            document.getElementById('adm-title').value = state.leagueTitle;
            document.getElementById('adm-kickoff').value = state.kickoffDate;
            document.getElementById('adm-owner-pin').value = state.adminPin || DEFAULT_OWNER_PIN;
            document.getElementById('adm-prize-total').value = state.prizepool.total;
            document.getElementById('adm-prize-1st').value = state.prizepool.first;
            document.getElementById('adm-prize-2nd').value = state.prizepool.second;
            document.getElementById('adm-prize-3rd').value = state.prizepool.third;
            document.getElementById('adm-prize-1st-note').value = state.prizepool.firstNote || '10,000 BDT + Trophy + Medal';
            document.getElementById('adm-prize-2nd-note').value = state.prizepool.secondNote || '8,000 BDT + Trophy + Medal';
            document.getElementById('adm-prize-3rd-note').value = state.prizepool.thirdNote || '50,000 BDT Cash Prize';

            // Teams editor
            document.getElementById('admin-teams-list').innerHTML = state.teams.map((t, idx) => `
                <div class="grid grid-cols-2 sm:grid-cols-8 gap-2 items-center bg-slate-50 p-3 rounded-xl border border-slate-200 text-xs">
                    <input type="text" id="t-name-${idx}" value="${t.name}" placeholder="Club Name" class="col-span-2 border border-slate-300 rounded-lg px-2.5 py-1.5 bg-white font-bold">
                    <input type="text" id="t-owner-${idx}" value="${t.owner}" placeholder="Owner" class="col-span-2 border border-slate-300 rounded-lg px-2.5 py-1.5 bg-white">
                    <input type="number" id="t-mp-${idx}" value="${t.mp}" title="MP" class="border border-slate-300 rounded-lg px-2 py-1.5 bg-white text-center">
                    <input type="number" id="t-w-${idx}" value="${t.w}" title="W" class="border border-slate-300 rounded-lg px-2 py-1.5 bg-white text-center">
                    <input type="number" id="t-d-${idx}" value="${t.d}" title="D" class="border border-slate-300 rounded-lg px-2 py-1.5 bg-white text-center">
                    <input type="number" id="t-pts-${idx}" value="${t.pts}" title="PTS" class="border border-slate-300 rounded-lg px-2 py-1.5 bg-white text-center font-black">
                </div>
            `).join('');

            // Matchday selector
            const mdSel = document.getElementById('admin-matchday-select');
            const prev = mdSel.value;
            mdSel.innerHTML = Array.from({ length: 9 }, (_, i) => `<option value="${i + 1}">Matchday ${i + 1}</option>`).join('');
            mdSel.value = prev || '1';
            renderAdminMatches();

            // Editable History list in admin
            document.getElementById('admin-history-list').innerHTML = state.history.map((h, idx) => `
                <div class="bg-slate-50 p-4 rounded-xl border border-slate-200 space-y-2.5 text-xs">
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">
                        <div>
                            <label class="block text-[10px] font-bold uppercase text-slate-500 mb-0.5">Era / Season</label>
                            <input type="text" id="hist-edit-era-${idx}" value="${escapeAttr(h.era)}" class="w-full border border-slate-300 rounded-lg px-2.5 py-1.5 bg-white font-bold text-uslNavy">
                        </div>
                        <div>
                            <label class="block text-[10px] font-bold uppercase text-slate-500 mb-0.5">Title</label>
                            <input type="text" id="hist-edit-title-${idx}" value="${escapeAttr(h.title)}" class="w-full border border-slate-300 rounded-lg px-2.5 py-1.5 bg-white font-bold text-uslNavy">
                        </div>
                        <div>
                            <label class="block text-[10px] font-bold uppercase text-slate-500 mb-0.5">Winner / Highlight</label>
                            <input type="text" id="hist-edit-champ-${idx}" value="${escapeAttr(h.champion)}" class="w-full border border-slate-300 rounded-lg px-2.5 py-1.5 bg-white text-uslTurf font-semibold">
                        </div>
                    </div>
                    <div>
                        <label class="block text-[10px] font-bold uppercase text-slate-500 mb-0.5">Description</label>
                        <textarea id="hist-edit-desc-${idx}" rows="2" class="w-full border border-slate-300 rounded-lg px-2.5 py-1.5 bg-white text-slate-700">${escapeHtml(h.description)}</textarea>
                    </div>
                    <div class="flex items-center justify-end gap-2 pt-1">
                        <button type="button" onclick="saveEditedHistoryEntry(${idx})" class="px-3.5 py-1.5 rounded-lg bg-uslTurf hover:bg-emerald-700 text-white font-extrabold cursor-pointer">
                            Save Changes
                        </button>
                        <button type="button" onclick="deleteHistoryEntry('${h.id}')" class="px-3 py-1.5 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-600 font-bold cursor-pointer">
                            Delete
                        </button>
                    </div>
                </div>
            `).join('');

            // Admin Committee list editor
            document.getElementById('admin-committee-list').innerHTML = state.admins.map((ad, idx) => `
                <div class="grid grid-cols-1 sm:grid-cols-12 gap-2 items-center bg-slate-50 p-3 rounded-xl border border-slate-200 text-xs">
                    <input type="text" id="adm-mem-name-${idx}" value="${escapeAttr(ad.name)}" placeholder="Name" class="sm:col-span-4 border border-slate-300 rounded-lg px-2.5 py-1.5 bg-white font-bold text-uslNavy">
                    <input type="text" id="adm-mem-role-${idx}" value="${escapeAttr(ad.role)}" placeholder="Role" class="sm:col-span-5 border border-slate-300 rounded-lg px-2.5 py-1.5 bg-white">
                    <input type="text" id="adm-mem-badge-${idx}" value="${escapeAttr(ad.badge)}" placeholder="Badge" class="sm:col-span-2 border border-slate-300 rounded-lg px-2.5 py-1.5 bg-white uppercase font-bold">
                    <button type="button" onclick="deleteAdminMember(${idx})" class="sm:col-span-1 text-rose-600 font-bold hover:underline text-center cursor-pointer">Del</button>
                </div>
            `).join('');

            // Best Players editor
            document.getElementById('admin-best-players-list').innerHTML = state.bestPlayers.map((bp, idx) => `
                <div class="bg-slate-50 p-3 rounded-xl border border-slate-200 space-y-2 text-xs">
                    <div class="font-extrabold text-uslNavy">${bp.award}</div>
                    <div class="grid grid-cols-3 gap-1.5">
                        <input type="text" id="bp-player-${idx}" value="${escapeAttr(bp.player)}" placeholder="Player Name" class="border border-slate-300 rounded-lg px-2 py-1.5 bg-white">
                        <input type="text" id="bp-club-${idx}" value="${escapeAttr(bp.club)}" placeholder="Club" class="border border-slate-300 rounded-lg px-2 py-1.5 bg-white">
                        <input type="text" id="bp-stat-${idx}" value="${escapeAttr(bp.stat)}" placeholder="Stat / Pending" class="border border-slate-300 rounded-lg px-2 py-1.5 bg-white">
                    </div>
                </div>
            `).join('');

            // Top 5 Gold & Silver editors
            document.getElementById('admin-top5-gold-list').innerHTML = state.top5Gold.map((item, idx) => `
                <div class="grid grid-cols-12 gap-1.5 items-center bg-amber-50/50 p-2 rounded-xl border border-amber-200/70 text-xs">
                    <span class="col-span-1 font-sport font-black text-amber-800 text-center">#${item.rank}</span>
                    <input type="text" id="t5g-player-${idx}" value="${escapeAttr(item.player)}" placeholder="--" class="col-span-4 border border-slate-300 rounded-lg px-2 py-1 bg-white">
                    <input type="text" id="t5g-club-${idx}" value="${escapeAttr(item.club)}" placeholder="--" class="col-span-4 border border-slate-300 rounded-lg px-2 py-1 bg-white">
                    <input type="text" id="t5g-metric-${idx}" value="${escapeAttr(item.metric)}" placeholder="-- (Pending)" class="col-span-3 border border-slate-300 rounded-lg px-2 py-1 bg-white">
                </div>
            `).join('');

            document.getElementById('admin-top5-silver-list').innerHTML = state.top5Silver.map((item, idx) => `
                <div class="grid grid-cols-12 gap-1.5 items-center bg-slate-50 p-2 rounded-xl border border-slate-200 text-xs">
                    <span class="col-span-1 font-sport font-black text-slate-700 text-center">#${item.rank}</span>
                    <input type="text" id="t5s-player-${idx}" value="${escapeAttr(item.player)}" placeholder="--" class="col-span-4 border border-slate-300 rounded-lg px-2 py-1 bg-white">
                    <input type="text" id="t5s-club-${idx}" value="${escapeAttr(item.club)}" placeholder="--" class="col-span-4 border border-slate-300 rounded-lg px-2 py-1 bg-white">
                    <input type="text" id="t5s-metric-${idx}" value="${escapeAttr(item.metric)}" placeholder="-- (Pending)" class="col-span-3 border border-slate-300 rounded-lg px-2 py-1 bg-white">
                </div>
            `).join('');

            // Registrations list
            const regBox = document.getElementById('admin-regs-list');
            if (!state.registrations.length) {
                regBox.innerHTML = `<div class="text-xs text-slate-500">No registrations submitted yet.</div>`;
            } else {
                regBox.innerHTML = state.registrations.map(r => `
                    <div class="bg-slate-50 p-3.5 rounded-xl border border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-2 text-xs">
                        <div>
                            <span class="px-2 py-0.5 rounded font-extrabold mr-2 ${r.type === 'OWNER' ? 'bg-uslNavy text-uslGold' : 'bg-emerald-100 text-uslTurf'}">${r.type}</span>
                            <strong class="text-uslNavy">${r.name}</strong>
                            ${r.type === 'PLAYER'
                                ? `• Tag: ${r.tag} • ${r.tier} • ${r.position} • Club: ${r.club}`
                                : `• Club: ${r.club} (${r.code})`}
                            <span class="text-slate-500">• Contact: ${r.contact}</span>
                        </div>
                        <span class="text-[11px] text-slate-400">${r.createdAt}</span>
                    </div>
                `).join('');
            }
        }

        function saveGeneralAdminSettings() {
            const newPin = document.getElementById('adm-owner-pin').value.trim();
            if (!newPin) {
                showToast('Owner Secret PIN cannot be empty.', 'error');
                return;
            }
            state.seasonBadge = document.getElementById('adm-season').value.trim() || state.seasonBadge;
            state.leagueTitle = document.getElementById('adm-title').value.trim() || state.leagueTitle;
            state.kickoffDate = document.getElementById('adm-kickoff').value || state.kickoffDate;
            state.adminPin = newPin;
            state.prizepool.total = Number(document.getElementById('adm-prize-total').value) || 0;
            state.prizepool.first = Number(document.getElementById('adm-prize-1st').value) || 0;
            state.prizepool.second = Number(document.getElementById('adm-prize-2nd').value) || 0;
            state.prizepool.third = Number(document.getElementById('adm-prize-3rd').value) || 0;
            state.prizepool.firstNote = document.getElementById('adm-prize-1st-note').value.trim() || '10,000 BDT + Trophy + Medal';
            state.prizepool.secondNote = document.getElementById('adm-prize-2nd-note').value.trim() || '8,000 BDT + Trophy + Medal';
            state.prizepool.thirdNote = document.getElementById('adm-prize-3rd-note').value.trim() || '50,000 BDT Cash Prize';
            saveState(state);
            updateCountdown();
            renderAll();
            loadCurrentStateIntoJsonBox();
            showToast('General settings & Owner PIN saved!');
        }

        function saveTeamsFromAdmin() {
            state.teams = state.teams.map((t, idx) => {
                const mp = Number(document.getElementById(`t-mp-${idx}`).value) || 0;
                const w = Number(document.getElementById(`t-w-${idx}`).value) || 0;
                const d = Number(document.getElementById(`t-d-${idx}`).value) || 0;
                const l = Math.max(0, mp - w - d);
                const pts = Number(document.getElementById(`t-pts-${idx}`).value);
                return {
                    ...t,
                    name: document.getElementById(`t-name-${idx}`).value.trim() || t.name,
                    owner: document.getElementById(`t-owner-${idx}`).value.trim() || t.owner,
                    mp,
                    w,
                    d,
                    l,
                    pts: Number.isNaN(pts) ? (w * 3 + d) : pts
                };
            });
            saveState(state);
            renderAll();
            showToast('All 10 clubs & standings saved!');
        }

        function renderAdminMatches() {
            const md = Number(document.getElementById('admin-matchday-select').value || 1);
            const mdMatches = state.matches.filter(m => m.matchday === md);
            document.getElementById('admin-matches-list').innerHTML = mdMatches.map(m => {
                const h = getTeamById(m.homeId);
                const a = getTeamById(m.awayId);
                return `
                    <div class="flex flex-wrap items-center justify-between gap-2 bg-slate-50 p-3 rounded-xl border border-slate-200 text-xs">
                        <span class="font-extrabold text-uslNavy w-36 truncate">${h.name}</span>
                        <div class="flex items-center gap-1.5">
                            <input type="number" min="0" id="hg-${m.id}" value="${m.homeGoals ?? ''}" placeholder="0" class="w-12 border border-slate-300 rounded-lg px-2 py-1 text-center bg-white font-bold">
                            <span>-</span>
                            <input type="number" min="0" id="ag-${m.id}" value="${m.awayGoals ?? ''}" placeholder="0" class="w-12 border border-slate-300 rounded-lg px-2 py-1 text-center bg-white font-bold">
                        </div>
                        <span class="font-extrabold text-uslNavy w-36 truncate text-right">${a.name}</span>
                        <button onclick="saveMatchResult('${m.id}')" class="px-3 py-1.5 rounded-lg bg-uslTurf text-white font-bold hover:bg-emerald-700 cursor-pointer">Save</button>
                    </div>
                `;
            }).join('');
        }

        function saveMatchResult(matchId) {
            const hgVal = document.getElementById('hg-' + matchId).value;
            const agVal = document.getElementById('ag-' + matchId).value;
            if (hgVal === '' || agVal === '') {
                showToast('Enter both home and away goals.', 'error');
                return;
            }
            const hg = Number(hgVal);
            const ag = Number(agVal);
            const match = state.matches.find(m => m.id === matchId);
            if (!match) return;

            match.homeGoals = hg;
            match.awayGoals = ag;
            match.played = true;

            recalculateStandingsFromMatches();
            saveState(state);
            renderAll();
            showToast('Match score saved & standings recalculated!');
        }

        /**
         * Recomputes MP, W, D, L, GF, GA, and PTS for all 10 clubs from played fixtures.
         */
        function recalculateStandingsFromMatches() {
            const stats = {};
            state.teams.forEach(t => {
                stats[t.id] = { mp: 0, w: 0, d: 0, l: 0, gf: 0, ga: 0, pts: 0 };
            });

            state.matches.forEach(m => {
                if (!m.played || m.homeGoals === null || m.awayGoals === null) return;
                const h = stats[m.homeId];
                const a = stats[m.awayId];
                if (!h || !a) return;

                h.mp++; a.mp++;
                h.gf += m.homeGoals; h.ga += m.awayGoals;
                a.gf += m.awayGoals; a.ga += m.homeGoals;

                if (m.homeGoals > m.awayGoals) {
                    h.w++; h.pts += 3; a.l++;
                } else if (m.awayGoals > m.homeGoals) {
                    a.w++; a.pts += 3; h.l++;
                } else {
                    h.d++; a.d++; h.pts += 1; a.pts += 1;
                }
            });

            state.teams = state.teams.map(t => ({ ...t, ...stats[t.id] }));
        }

        function handleAddHistoryEntry(e) {
            e.preventDefault();
            const entry = {
                id: 'h_' + Date.now(),
                era: document.getElementById('hist-era').value.trim(),
                title: document.getElementById('hist-title').value.trim(),
                champion: document.getElementById('hist-champion').value.trim(),
                description: document.getElementById('hist-desc').value.trim()
            };
            state.history.unshift(entry);
            saveState(state);
            e.target.reset();
            renderAll();
            loadCurrentStateIntoJsonBox();
            showToast('Added entry to USL History!');
        }

        function saveEditedHistoryEntry(idx) {
            const item = state.history[idx];
            if (!item) return;
            const era = document.getElementById(`hist-edit-era-${idx}`).value.trim();
            const title = document.getElementById(`hist-edit-title-${idx}`).value.trim();
            const champion = document.getElementById(`hist-edit-champ-${idx}`).value.trim();
            const description = document.getElementById(`hist-edit-desc-${idx}`).value.trim();

            if (!era || !title) {
                showToast('Era and Title are required.', 'error');
                return;
            }

            state.history[idx] = {
                ...item,
                era,
                title,
                champion: champion || 'USL Archive',
                description
            };
            saveState(state);
            renderAll();
            loadCurrentStateIntoJsonBox();
            showToast('USL History entry updated & saved!');
        }

        function deleteHistoryEntry(id) {
            state.history = state.history.filter(h => h.id !== id);
            saveState(state);
            renderAll();
            loadCurrentStateIntoJsonBox();
            showToast('History entry removed.');
        }

        function handleAddAdminMember(e) {
            e.preventDefault();
            const name = document.getElementById('new-adm-name').value.trim();
            const role = document.getElementById('new-adm-role').value.trim();
            const badge = document.getElementById('new-adm-badge').value.trim().toUpperCase();
            if (!name || !role) return;

            state.admins.push({
                name,
                role,
                badge: badge || 'ADMIN'
            });
            saveState(state);
            e.target.reset();
            renderAll();
            loadCurrentStateIntoJsonBox();
            showToast('New Admin member added & saved!');
        }

        function saveAdminsFromAdmin() {
            state.admins = state.admins.map((ad, idx) => ({
                name: document.getElementById(`adm-mem-name-${idx}`).value.trim() || ad.name,
                role: document.getElementById(`adm-mem-role-${idx}`).value.trim() || ad.role,
                badge: (document.getElementById(`adm-mem-badge-${idx}`).value.trim() || ad.badge).toUpperCase()
            }));
            saveState(state);
            renderAll();
            loadCurrentStateIntoJsonBox();
            showToast('Admin Committee list updated & saved!');
        }

        function deleteAdminMember(idx) {
            state.admins.splice(idx, 1);
            saveState(state);
            renderAll();
            loadCurrentStateIntoJsonBox();
            showToast('Admin member removed.');
        }

        function saveAwardsAndTop5FromAdmin() {
            state.bestPlayers = state.bestPlayers.map((bp, idx) => ({
                ...bp,
                player: document.getElementById(`bp-player-${idx}`).value.trim(),
                club: document.getElementById(`bp-club-${idx}`).value.trim(),
                stat: document.getElementById(`bp-stat-${idx}`).value.trim() || 'Pending'
            }));

            state.top5Gold = state.top5Gold.map((item, idx) => ({
                ...item,
                player: document.getElementById(`t5g-player-${idx}`).value.trim() || '--',
                club: document.getElementById(`t5g-club-${idx}`).value.trim() || '--',
                metric: document.getElementById(`t5g-metric-${idx}`).value.trim() || '-- (Pending)'
            }));

            state.top5Silver = state.top5Silver.map((item, idx) => ({
                ...item,
                player: document.getElementById(`t5s-player-${idx}`).value.trim() || '--',
                club: document.getElementById(`t5s-club-${idx}`).value.trim() || '--',
                metric: document.getElementById(`t5s-metric-${idx}`).value.trim() || '-- (Pending)'
            }));

            saveState(state);
            renderAll();
            loadCurrentStateIntoJsonBox();
            showToast('Best Players & Top 5 lists saved!');
        }

        function escapeAttr(str) {
            return String(str ?? '')
                .replace(/&/g, '&amp;')
                .replace(/"/g, '&quot;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;');
        }

        function escapeHtml(str) {
            return String(str ?? '')
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;');
        }

        function deleteHistoryEntry(id) {
            state.history = state.history.filter(h => h.id !== id);
            saveState(state);
            renderAll();
            showToast('History entry removed.');
        }

        function exportUSLData() {
            const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `usl-backup-${new Date().toISOString().slice(0, 10)}.json`;
            a.click();
            URL.revokeObjectURL(url);
            loadCurrentStateIntoJsonBox();
            showToast('USL backup JSON downloaded!');
        }

        function triggerRestoreFilePicker() {
            const input = document.getElementById('restore-json-file-input');
            if (input) {
                input.value = '';
                input.click();
            }
        }

        function handleRestoreFileChange(event) {
            const file = event.target.files && event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                const rawText = String(e.target.result || '');
                document.getElementById('admin-json-editor').value = rawText;
                restoreStateFromJsonText(rawText);
            };
            reader.onerror = function() {
                showToast('Could not read the selected JSON file.', 'error');
            };
            reader.readAsText(file);
        }

        function loadCurrentStateIntoJsonBox() {
            const box = document.getElementById('admin-json-editor');
            if (box) {
                box.value = JSON.stringify(state, null, 2);
            }
        }

        function applyJsonFromTextarea() {
            const box = document.getElementById('admin-json-editor');
            if (!box || !box.value.trim()) {
                showToast('Paste or load JSON data first.', 'error');
                return;
            }
            restoreStateFromJsonText(box.value);
        }

        function restoreStateFromJsonText(rawText) {
            try {
                const parsed = JSON.parse(rawText);
                if (!parsed || typeof parsed !== 'object') {
                    showToast('Invalid JSON structure.', 'error');
                    return;
                }
                const def = createDefaultState();
                const restored = {
                    ...def,
                    ...parsed,
                    adminPin: (parsed.adminPin && String(parsed.adminPin).trim()) ? String(parsed.adminPin).trim() : (state.adminPin || DEFAULT_OWNER_PIN),
                    prizepool: {
                        total: Number((parsed.prizepool && parsed.prizepool.total) ?? def.prizepool.total),
                        first: Number((parsed.prizepool && parsed.prizepool.first) ?? def.prizepool.first),
                        firstNote: String((parsed.prizepool && parsed.prizepool.firstNote) ?? def.prizepool.firstNote),
                        second: Number((parsed.prizepool && parsed.prizepool.second) ?? def.prizepool.second),
                        secondNote: String((parsed.prizepool && parsed.prizepool.secondNote) ?? def.prizepool.secondNote),
                        third: Number((parsed.prizepool && parsed.prizepool.third) ?? def.prizepool.third),
                        thirdNote: String((parsed.prizepool && parsed.prizepool.thirdNote) ?? def.prizepool.thirdNote)
                    },
                    teams: Array.isArray(parsed.teams) && parsed.teams.length ? parsed.teams : def.teams,
                    matches: Array.isArray(parsed.matches) && parsed.matches.length ? parsed.matches : def.matches,
                    top5Gold: Array.isArray(parsed.top5Gold) ? parsed.top5Gold : def.top5Gold,
                    top5Silver: Array.isArray(parsed.top5Silver) ? parsed.top5Silver : def.top5Silver,
                    bestPlayers: Array.isArray(parsed.bestPlayers) ? parsed.bestPlayers : def.bestPlayers,
                    admins: Array.isArray(parsed.admins) ? parsed.admins : def.admins,
                    history: Array.isArray(parsed.history) ? parsed.history : def.history,
                    registrations: Array.isArray(parsed.registrations) ? parsed.registrations : []
                };
                saveState(restored);
                renderAll();
                updateCountdown();
                loadCurrentStateIntoJsonBox();
                showToast('JSON data restored & saved permanently!');
            } catch (err) {
                showToast('JSON parse error: check formatting.', 'error');
            }
        }

        function resetToDefaultUSLData() {
            const fresh = createDefaultState();
            saveState(fresh);
            renderAll();
            updateCountdown();
            loadCurrentStateIntoJsonBox();
            showToast('Reset to default USL data.');
        }

        renderAll();
        loadCurrentStateIntoJsonBox();
        updateCountdown();
        setInterval(updateCountdown, 1000);
    </script>
</body>
</html>
