<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>الجامعة العالمية للعلوم الشرعية</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&family=Cairo:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <script src="https://unpkg.com/lucide@latest"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            emeraldDeep: '#064e3b',
            emeraldDark: '#022c22',
            goldWarm: '#d97706',
            goldLight: '#fef3c7',
            creamBg: '#fdfbf7',
          },
          fontFamily: {
            cairo: ['Cairo', 'sans-serif'],
            amiri: ['Amiri', 'serif'],
          }
        }
      }
    }
  </script>
  <style>
    body {
      font-family: 'Cairo', sans-serif;
      background-color: #fdfbf7;
      color: #1e293b;
    }
    .font-amiri {
      font-family: 'Amiri', serif;
    }
    .islamic-pattern {
      background-image: radial-gradient(#d97706 0.6px, transparent 0.6px), radial-gradient(#064e3b 0.6px, #fdfbf7 0.6px);
      background-size: 24px 24px;
      background-position: 0 0, 12px 12px;
    }
    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #f1f5f9;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 3px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #064e3b;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Header -->
  <header class="bg-emeraldDeep text-white shadow-lg sticky top-0 z-40 border-b-2 border-goldWarm">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between gap-4">
      <!-- Logo & Title -->
      <div class="flex items-center gap-3 cursor-pointer" onclick="switchView('dashboard')">
        <div class="w-12 h-12 rounded-xl bg-amber-500/20 border border-amber-400/50 flex items-center justify-center text-amber-300 shadow-inner">
          <i data-lucide="book-open-check" class="w-7 h-7"></i>
        </div>
        <div>
          <h1 class="font-amiri text-xl sm:text-2xl font-bold text-amber-300 leading-tight">الجامعة العالمية للعلوم الشرعية</h1>
          <p class="text-xs text-emerald-200 hidden sm:block">منصة التعليم الأكاديمي الشرعي المفتوح</p>
        </div>
      </div>

      <!-- Navigation Links -->
      <nav class="hidden md:flex items-center gap-2 bg-emeraldDark/50 p-1.5 rounded-xl border border-emerald-700/50">
        <button onclick="switchView('dashboard')" id="nav-dashboard" class="nav-btn px-4 py-2 rounded-lg text-sm font-semibold transition flex items-center gap-2 bg-amber-600 text-white shadow">
          <i data-lucide="layout-dashboard" class="w-4 h-4"></i>
          لوحة الطالب
        </button>
        <button onclick="switchView('courses')" id="nav-courses" class="nav-btn px-4 py-2 rounded-lg text-sm font-semibold transition flex items-center gap-2 text-emerald-100 hover:bg-emerald-800">
          <i data-lucide="library" class="w-4 h-4"></i>
          المقررات الدراسية
        </button>
        <button onclick="switchView('player')" id="nav-player" class="nav-btn px-4 py-2 rounded-lg text-sm font-semibold transition flex items-center gap-2 text-emerald-100 hover:bg-emerald-800">
          <i data-lucide="play-circle" class="w-4 h-4"></i>
          قاعة المحاضرات
        </button>
        <button onclick="switchView('favorites')" id="nav-favorites" class="nav-btn px-4 py-2 rounded-lg text-sm font-semibold transition flex items-center gap-2 text-emerald-100 hover:bg-emerald-800">
          <i data-lucide="bookmark" class="w-4 h-4"></i>
          المفضلة
          <span id="fav-count-badge" class="bg-amber-500 text-emeraldDark text-xs font-bold px-1.5 py-0.5 rounded-full">0</span>
        </button>
      </nav>

      <!-- Add Content Button -->
      <div class="flex items-center gap-2">
        <button onclick="openAddModal()" class="bg-amber-500 hover:bg-amber-600 text-emeraldDark font-bold text-sm px-3.5 py-2.5 rounded-xl shadow transition flex items-center gap-1.5">
          <i data-lucide="plus-circle" class="w-4 h-4"></i>
          <span class="hidden sm:inline">إضافة مقرر / درس</span>
        </button>
      </div>
    </div>

    <!-- Mobile Navigation -->
    <div class="flex md:hidden border-t border-emerald-800 bg-emeraldDark px-2 py-1.5 justify-around text-xs">
      <button onclick="switchView('dashboard')" class="mobile-nav-btn flex flex-col items-center gap-1 py-1 px-2 text-amber-300 font-bold" data-view="dashboard">
        <i data-lucide="layout-dashboard" class="w-4 h-4"></i>
        الرئيسية
      </button>
      <button onclick="switchView('courses')" class="mobile-nav-btn flex flex-col items-center gap-1 py-1 px-2 text-emerald-200" data-view="courses">
        <i data-lucide="library" class="w-4 h-4"></i>
        المقررات
      </button>
      <button onclick="switchView('player')" class="mobile-nav-btn flex flex-col items-center gap-1 py-1 px-2 text-emerald-200" data-view="player">
        <i data-lucide="play-circle" class="w-4 h-4"></i>
        المحاضرات
      </button>
      <button onclick="switchView('favorites')" class="mobile-nav-btn flex flex-col items-center gap-1 py-1 px-2 text-emerald-200" data-view="favorites">
        <i data-lucide="bookmark" class="w-4 h-4"></i>
        المفضلة
      </button>
    </div>
  </header>

  <!-- Main Content -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-8">

    <!-- VIEW 1: DASHBOARD -->
    <section id="view-dashboard" class="view-section space-y-8">
      <!-- Hero Banner -->
      <div class="bg-gradient-to-l from-emeraldDeep via-emerald-800 to-emeraldDark rounded-2xl p-6 sm:p-8 text-white shadow-xl relative overflow-hidden border border-amber-500/30">
        <div class="relative z-10 max-w-2xl space-y-3">
          <span class="inline-flex items-center gap-1.5 bg-amber-500/20 text-amber-300 border border-amber-400/30 text-xs font-semibold px-3 py-1 rounded-full">
            <i data-lucide="sparkles" class="w-3.5 h-3.5"></i>
            الفصل الدراسي الأول ١٤٤٨ هـ
          </span>
          <h2 class="font-amiri text-2xl sm:text-4xl font-bold text-white leading-relaxed">
            «مَنْ سَلَكَ طَرِيقًا يَلْتَمِسُ فِيهِ عِلْمًا سَهَّلَ اللَّهُ لَهُ بِهِ طَرِيقًا إِلَى الْجَنَّةِ»
          </h2>
          <p class="text-emerald-100 text-sm sm:text-base">
            أهلاً بك في رحاب الجامعة العالمية للعلوم الشرعية. تابع دروسك الأكاديمية، دوّن فوائدك العلمية، واختبر تحصيلك في مختلف الفنون الشرعية.
          </p>
          <div class="pt-2 flex flex-wrap gap-3">
            <button onclick="switchView('courses')" class="bg-amber-500 hover:bg-amber-600 text-emeraldDark font-bold px-5 py-2.5 rounded-xl text-sm transition shadow">
              استعراض جميع المقررات
            </button>
            <button onclick="resumeLastLesson()" class="bg-white/10 hover:bg-white/20 text-white border border-white/20 font-semibold px-5 py-2.5 rounded-xl text-sm transition flex items-center gap-2">
              <i data-lucide="play" class="w-4 h-4"></i>
              متابعة آخر محاضرة
            </button>
          </div>
        </div>
        <i data-lucide="book-open" class="w-64 h-64 text-white/5 absolute -left-8 -bottom-10 pointer-events-none"></i>
      </div>

      <!-- Stats Cards -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
        <div class="bg-white p-5 rounded-2xl border border-slate-200/80 shadow-sm flex items-center gap-4">
          <div class="w-12 h-12 rounded-xl bg-emerald-100 text-emeraldDeep flex items-center justify-center">
            <i data-lucide="book-copy" class="w-6 h-6"></i>
          </div>
          <div>
            <p class="text-xs text-slate-500 font-medium">إجمالي المقررات</p>
            <p id="stat-total-courses" class="text-2xl font-extrabold text-slate-800">0</p>
          </div>
        </div>

        <div class="bg-white p-5 rounded-2xl border border-slate-200/80 shadow-sm flex items-center gap-4">
          <div class="w-12 h-12 rounded-xl bg-amber-100 text-amber-700 flex items-center justify-center">
            <i data-lucide="video" class="w-6 h-6"></i>
          </div>
          <div>
            <p class="text-xs text-slate-500 font-medium">المحاضرات المتاحة</p>
            <p id="stat-total-lessons" class="text-2xl font-extrabold text-slate-800">0</p>
          </div>
        </div>

        <div class="bg-white p-5 rounded-2xl border border-slate-200/80 shadow-sm flex items-center gap-4">
          <div class="w-12 h-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center">
            <i data-lucide="check-circle-2" class="w-6 h-6"></i>
          </div>
          <div>
            <p class="text-xs text-slate-500 font-medium">المحاضرات المنجزة</p>
            <p id="stat-completed-lessons" class="text-2xl font-extrabold text-slate-800">0</p>
          </div>
        </div>

        <div class="bg-white p-5 rounded-2xl border border-slate-200/80 shadow-sm flex items-center gap-4">
          <div class="w-12 h-12 rounded-xl bg-purple-100 text-purple-800 flex items-center justify-center">
            <i data-lucide="award" class="w-6 h-6"></i>
          </div>
          <div>
            <p class="text-xs text-slate-500 font-medium">نسبة الإنجاز العام</p>
            <p id="stat-progress-percent" class="text-2xl font-extrabold text-slate-800">0%</p>
          </div>
        </div>
      </div>

      <!-- Departments Quick Access -->
      <div>
        <div class="flex items-center justify-between mb-4">
          <h3 class="text-xl font-bold text-emeraldDeep flex items-center gap-2">
            <span class="w-2 h-6 bg-amber-500 rounded-full"></span>
            الأقسام العلمية بالجامعة
          </h3>
          <button onclick="switchView('courses')" class="text-sm font-semibold text-amber-700 hover:underline">عرض الكل ←</button>
        </div>
        <div id="departments-grid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-3">
          <!-- Populated by JS -->
        </div>
      </div>

      <!-- Featured Courses -->
      <div>
        <div class="flex items-center justify-between mb-4">
          <h3 class="text-xl font-bold text-emeraldDeep flex items-center gap-2">
            <span class="w-2 h-6 bg-amber-500 rounded-full"></span>
            أبرز المقررات الدراسية
          </h3>
        </div>
        <div id="dashboard-courses-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
          <!-- Populated by JS -->
        </div>
      </div>
    </section>

    <!-- VIEW 2: COURSES CATALOG -->
    <section id="view-courses" class="view-section hidden space-y-6">
      <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm space-y-4">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
          <div>
            <h2 class="text-2xl font-bold text-emeraldDeep">قوائم المقررات والمواد الشرعية</h2>
            <p class="text-sm text-slate-500">اختر القسم العلمي أو ابحث باسم المادة أو الشيخ المحاضر</p>
          </div>
          <div class="relative w-full md:w-80">
            <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute right-3.5 top-3.5"></i>
            <input type="text" id="course-search-input" oninput="renderCoursesCatalog()" placeholder="ابحث عن مقرر أو محاضر..." class="w-full pr-10 pl-4 py-2.5 rounded-xl border border-slate-300 focus:outline-none focus:border-emeraldDeep text-sm">
          </div>
        </div>

        <!-- Category Filters -->
        <div id="category-filters" class="flex flex-wrap gap-2 pt-2 border-t border-slate-100">
          <!-- Populated by JS -->
        </div>
      </div>

      <div id="catalog-courses-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <!-- Populated by JS -->
      </div>
    </section>

    <!-- VIEW 3: LECTURE PLAYER & PLAYLIST -->
    <section id="view-player" class="view-section hidden">
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <!-- Main Lecture Area (2 Columns) -->
        <div class="lg:col-span-2 space-y-5">
          <!-- Breadcrumb -->
          <div class="flex items-center justify-between bg-white px-4 py-3 rounded-xl border border-slate-200 text-sm">
            <div class="flex items-center gap-2 text-slate-600">
              <button onclick="switchView('courses')" class="hover:text-emeraldDeep font-semibold">المقررات</button>
              <span>/</span>
              <span id="player-course-title" class="font-bold text-emeraldDeep">اسم المقرر</span>
            </div>
            <span id="player-department-badge" class="bg-amber-100 text-amber-800 text-xs font-bold px-2.5 py-1 rounded-lg">القسم</span>
          </div>

          <!-- Simulated Video / Audio Lecture Screen -->
          <div class="bg-emeraldDark rounded-2xl overflow-hidden shadow-lg border border-emerald-800">
            <div class="aspect-video bg-gradient-to-br from-emeraldDeep via-emeraldDark to-slate-900 p-6 sm:p-10 flex flex-col items-center justify-center text-center relative">
              <div class="w-16 h-16 rounded-full bg-amber-500/20 border border-amber-400/40 flex items-center justify-center text-amber-300 mb-4">
                <i data-lucide="mic" class="w-8 h-8"></i>
              </div>
              <span id="player-lesson-number" class="text-xs uppercase tracking-wider text-amber-300 font-bold mb-1">المحاضرة الأولى</span>
              <h2 id="player-lesson-title" class="font-amiri text-2xl sm:text-3xl font-bold text-white max-w-xl mb-3">عنوان المحاضرة</h2>
              <p id="player-instructor-name" class="text-emerald-200 text-sm mb-6">الشيخ الدكتور / المحاضر</p>

              <!-- Simulated Audio/Lecture Controls -->
              <div class="w-full max-w-md bg-black/30 backdrop-blur-sm p-4 rounded-xl border border-white/10 space-y-3">
                <div class="flex items-center justify-between text-xs text-emerald-200">
                  <span id="player-current-time">00:00</span>
                  <span id="player-duration">45:00</span>
                </div>
                <div class="w-full bg-white/20 h-2 rounded-full overflow-hidden cursor-pointer" onclick="simulateSeek(event)">
                  <div id="player-progress-bar" class="bg-amber-400 h-full w-1/3 transition-all"></div>
                </div>
                <div class="flex items-center justify-center gap-4 pt-1">
                  <button onclick="prevLesson()" class="p-2 text-white/80 hover:text-white" title="المحاضرة السابقة">
                    <i data-lucide="skip-forward" class="w-5 h-5"></i>
                  </button>
                  <button onclick="togglePlaySimulation()" id="play-pause-btn" class="w-11 h-11 rounded-full bg-amber-500 hover:bg-amber-600 text-emeraldDark flex items-center justify-center shadow-lg transition">
                    <i data-lucide="play" class="w-5 h-5 fill-current"></i>
                  </button>
                  <button onclick="nextLesson()" class="p-2 text-white/80 hover:text-white" title="المحاضرة التالية">
                    <i data-lucide="skip-back" class="w-5 h-5"></i>
                  </button>
                </div>
              </div>
            </div>

            <!-- Action Bar under player -->
            <div class="bg-white p-4 flex flex-wrap items-center justify-between gap-3 border-t border-slate-200">
              <div class="flex items-center gap-2">
                <button onclick="toggleCompleteCurrentLesson()" id="btn-mark-complete" class="px-4 py-2 rounded-xl text-sm font-bold flex items-center gap-2 transition bg-emerald-50 text-emeraldDeep border border-emerald-200 hover:bg-emerald-100">
                  <i data-lucide="check-circle" class="w-4 h-4"></i>
                  <span>تحديد كمكتملة</span>
                </button>
                <button onclick="toggleFavoriteCurrentLesson()" id="btn-toggle-fav" class="px-4 py-2 rounded-xl text-sm font-bold flex items-center gap-2 transition bg-amber-50 text-amber-800 border border-amber-200 hover:bg-amber-100">
                  <i data-lucide="bookmark" class="w-4 h-4"></i>
                  <span>حفظ في المفضلة</span>
                </button>
              </div>
              <button onclick="downloadLessonSummary()" class="px-4 py-2 rounded-xl text-sm font-semibold text-slate-700 bg-slate-100 hover:bg-slate-200 flex items-center gap-2 transition">
                <i data-lucide="download" class="w-4 h-4"></i>
                تحميل ملخص الدرس
              </button>
            </div>
          </div>

          <!-- Lesson Summary & Student Notes -->
          <div class="bg-white rounded-2xl border border-slate-200 p-6 space-y-6 shadow-sm">
            <div>
              <h3 class="text-lg font-bold text-emeraldDeep mb-2 flex items-center gap-2">
                <i data-lucide="file-text" class="w-5 h-5 text-amber-600"></i>
                المحاور العلمية للمحاضرة
              </h3>
              <p id="player-lesson-summary" class="text-slate-600 text-sm leading-relaxed bg-creamBg p-4 rounded-xl border border-amber-900/10">
                وصف المحاضرة ومحاورها...
              </p>
            </div>

            <div>
              <div class="flex items-center justify-between mb-2">
                <h3 class="text-lg font-bold text-emeraldDeep flex items-center gap-2">
                  <i data-lucide="pen-tool" class="w-5 h-5 text-amber-600"></i>
                  كناشة الطالب (ملاحظاتك الخاصة)
                </h3>
                <span id="note-save-status" class="text-xs text-emerald-600 font-semibold">يتم الحفظ تلقائياً</span>
              </div>
              <textarea id="student-lesson-notes" oninput="saveCurrentNote()" rows="4" placeholder="دوّن هنا الفوائد العلمية، المسائل الفقهية، أو الأسئلة المتعلقة بهذه المحاضرة..." class="w-full p-3.5 rounded-xl border border-slate-300 focus:outline-none focus:border-emeraldDeep text-sm leading-relaxed"></textarea>
            </div>
          </div>
        </div>

        <!-- Course Playlist Sidebar (1 Column) -->
        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden flex flex-col h-fit max-h-[820px]">
          <div class="p-4 bg-emeraldDeep text-white">
            <h3 class="font-bold text-base flex items-center justify-between">
              <span>قائمة محاضرات المقرر</span>
              <span id="playlist-progress-text" class="text-xs bg-amber-500 text-emeraldDark px-2 py-0.5 rounded-full font-bold">0/0</span>
            </h3>
            <div class="w-full bg-emeraldDark h-1.5 rounded-full mt-3 overflow-hidden">
              <div id="playlist-progress-bar" class="bg-amber-400 h-full w-0 transition-all"></div>
            </div>
          </div>
          <div id="course-playlist-items" class="divide-y divide-slate-100 overflow-y-auto">
            <!-- Populated by JS -->
          </div>
        </div>
      </div>
    </section>

    <!-- VIEW 4: FAVORITES -->
    <section id="view-favorites" class="view-section hidden space-y-6">
      <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm">
        <h2 class="text-2xl font-bold text-emeraldDeep">المحاضرات المحفوظة في المفضلة</h2>
        <p class="text-sm text-slate-500">قائمة سريعة للوصول إلى الدروس والمحاضرات التي قمت بحفظها للمراجعة</p>
      </div>
      <div id="favorites-list-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <!-- Populated by JS -->
      </div>
    </section>

  </main>

  <!-- Footer -->
  <footer class="bg-emeraldDark text-emerald-200 py-6 border-t border-emerald-800 mt-12">
    <div class="max-w-7xl mx-auto px-4 text-center space-y-1">
      <p class="font-amiri text-lg text-amber-300">الجامعة العالمية للعلوم الشرعية</p>
      <p class="text-xs text-emerald-300/80">منصة تعليمية تفاعلية لخدمة طلاب العلم الشرعي في شتى بقاع الأرض</p>
    </div>
  </footer>

  <!-- Modal: Add New Course or Lecture -->
  <div id="add-modal" class="fixed inset-0 bg-black/60 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-lg w-full overflow-hidden shadow-2xl border border-slate-200">
      <div class="bg-emeraldDeep text-white px-6 py-4 flex items-center justify-between">
        <h3 class="font-bold text-lg">إضافة محتوى علمي جديد</h3>
        <button onclick="closeAddModal()" class="text-emerald-200 hover:text-white">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>

      <div class="p-6 space-y-4">
        <!-- Tabs -->
        <div class="grid grid-cols-2 gap-2 bg-slate-100 p-1 rounded-xl">
          <button id="tab-add-lesson" onclick="switchModalTab('lesson')" class="py-2 rounded-lg text-sm font-bold bg-white text-emeraldDeep shadow-xs">إضافة محاضرة لمقرر</button>
          <button id="tab-add-course" onclick="switchModalTab('course')" class="py-2 rounded-lg text-sm font-bold text-slate-600">إنشاء مقرر جديد</button>
        </div>

        <!-- Form: Add Lesson -->
        <form id="form-add-lesson" onsubmit="handleAddLesson(event)" class="space-y-3">
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">اختر المقرر الدراسي</label>
            <select id="select-target-course" required class="w-full p-2.5 rounded-xl border border-slate-300 text-sm focus:border-emeraldDeep focus:outline-none"></select>
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">عنوان المحاضرة</label>
            <input type="text" id="input-lesson-title" required placeholder="مثال: شرح حديث إنما الأعمال بالنيات" class="w-full p-2.5 rounded-xl border border-slate-300 text-sm focus:border-emeraldDeep focus:outline-none">
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">مدة المحاضرة</label>
            <input type="text" id="input-lesson-duration" required value="40:00" placeholder="45:00" class="w-full p-2.5 rounded-xl border border-slate-300 text-sm focus:border-emeraldDeep focus:outline-none">
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">ملخص المحاضرة ومحاورها</label>
            <textarea id="input-lesson-summary" rows="3" required placeholder="اكتب نبذة مختصرة عن موضوع الدرس..." class="w-full p-2.5 rounded-xl border border-slate-300 text-sm focus:border-emeraldDeep focus:outline-none"></textarea>
          </div>
          <button type="submit" class="w-full bg-emeraldDeep hover:bg-emerald-800 text-white font-bold py-2.5 rounded-xl text-sm transition">حفظ وإضافة المحاضرة</button>
        </form>

        <!-- Form: Add Course -->
        <form id="form-add-course" onsubmit="handleAddCourse(event)" class="space-y-3 hidden">
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">اسم المقرر الدراسي</label>
            <input type="text" id="input-course-title" required placeholder="مثال: أصول الفقه الميسر" class="w-full p-2.5 rounded-xl border border-slate-300 text-sm focus:border-emeraldDeep focus:outline-none">
          </div>
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">القسم العلمي</label>
              <select id="input-course-dept" class="w-full p-2.5 rounded-xl border border-slate-300 text-sm focus:border-emeraldDeep focus:outline-none">
                <option value="العقيدة">العقيدة</option>
                <option value="الفقه وأصوله">الفقه وأصوله</option>
                <option value="التفسير وعلوم القرآن">التفسير وعلوم القرآن</option>
                <option value="الحديث وعلومه">الحديث وعلومه</option>
                <option value="السيرة النبوية">السيرة النبوية</option>
                <option value="اللغة العربية">اللغة العربية</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1">المستوى</label>
              <select id="input-course-level" class="w-full p-2.5 rounded-xl border border-slate-300 text-sm focus:border-emeraldDeep focus:outline-none">
                <option value="المستوى الأول">المستوى الأول</option>
                <option value="المستوى الثاني">المستوى الثاني</option>
                <option value="المستوى الثالث">المستوى الثالث</option>
                <option value="المستوى الرابع">المستوى الرابع</option>
              </select>
            </div>
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">اسم المحاضر</label>
            <input type="text" id="input-course-instructor" required placeholder="مثال: أ.د. عبد الله السلمي" class="w-full p-2.5 rounded-xl border border-slate-300 text-sm focus:border-emeraldDeep focus:outline-none">
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">وصف المقرر</label>
            <textarea id="input-course-desc" rows="2" required placeholder="نبذة تعريفية بالمقرر وأهدافه..." class="w-full p-2.5 rounded-xl border border-slate-300 text-sm focus:border-emeraldDeep focus:outline-none"></textarea>
          </div>
          <button type="submit" class="w-full bg-amber-500 hover:bg-amber-600 text-emeraldDark font-bold py-2.5 rounded-xl text-sm transition">إنشاء المقرر الدراسي</button>
        </form>
      </div>
    </div>
  </div>

  <script>
    // Initial Seed Data
    const defaultCourses = [
      {
        id: 'c1',
        title: 'مدخل إلى علم العقيدة الإسلامية',
        department: 'العقيدة',
        level: 'المستوى الأول',
        instructor: 'أ.د. عبد الرحمن المحمود',
        description: 'دراسة تأصيلية لأركان الإيمان الستة ومنهج أهل السنة والجماعة في التلقي والاستدلال.',
        lessons: [
          {
            id: 'l101',
            title: 'مبادئ علم العقيدة وأهميتها في حياة المسلم',
            duration: '42:15',
            summary: 'التعريف بعلم العقيدة لغة واصطلاحاً، وبيان ثمرة تعلم العقيدة الصحيحة وأثرها في استقامة السلوك وطمأنينة القلب.'
          },
          {
            id: 'l102',
            title: 'توحيد الربوبية وتوحيد الألوهية والصلة بينهما',
            duration: '48:30',
            summary: 'شرح أقسام التوحيد الثلاثة، وبيان أن الإقرار بتوحيد الربوبية يستلزم إفراد الله بالعبادة في توحيد الألوهية.'
          },
          {
            id: 'l103',
            title: 'منهج السلف الصالح في الأسماء والصفات',
            duration: '51:10',
            summary: 'القواعد الكلية في باب الأسماء والصفات: الإثبات بلا تمثيل والتنزيه بلا تعطيل، والوقوف عند نصوص الكتاب والسنة.'
          }
        ]
      },
      {
        id: 'c2',
        title: 'فقه العبادات الميسر (الطهارة والصلاة)',
        department: 'الفقه وأصوله',
        level: 'المستوى الأول',
        instructor: 'د. محمد بن صالح العثيمين (أرشيف)',
        description: 'شرح منهجي لأحكام الطهارة والوضوء والتيمم وصفة الصلاة وشروطها وأركانها وواجباتها.',
        lessons: [
          {
            id: 'l201',
            title: 'أحكام المياه والآنية وإزالة النجاسات',
            duration: '39:00',
            summary: 'بيان أقسام المياه من حيث الطهورية، وضابط الماء الطهور والنجس، وكيفية تطهير النجاسات المختلفة.'
          },
          {
            id: 'l202',
            title: 'فروض الوضوء وسننه ونواقضه',
            duration: '44:20',
            summary: 'التفصيل في فروض الوضوء الستة الواردة في آية المائدة، وبيان السنن المستحبة ونواقض الوضوء المجمع عليها والمختلف فيها.'
          },
          {
            id: 'l203',
            title: 'شروط صحة الصلاة وأركانها وواجباتها',
            duration: '55:00',
            summary: 'الفرق الفقهي بين الشرط والركن والواجب في الصلاة، وما يترتب على ترك كل واحد منها عمداً أو سهواً.'
          }
        ]
      },
      {
        id: 'c3',
        title: 'أصول التفسير وقواعد التدبر',
        department: 'التفسير وعلوم القرآن',
        level: 'المستوى الثاني',
        instructor: 'أ.د. مساعد الطيار',
        description: 'تأصيل علمي لطرق التفسير المأثورة، وأسباب النزول، والمكي والمدني، وضوابط فهم النص القرآني.',
        lessons: [
          {
            id: 'l301',
            title: 'نشأة علم التفسير ومراحله التاريخية',
            duration: '46:10',
            summary: 'كيف فسر النبي ﷺ القرآن للصحابة، ومناهج الصحابة والتابعين في تفسير كتاب الله.'
          },
          {
            id: 'l302',
            title: 'تفسير القرآن بالقرآن وبالسنة النبوية',
            duration: '41:45',
            summary: 'أمثلة تطبيقية على بيان مجمل القرآن في مواضع أخرى، ودور السنة النبوية في تخصيص العام وتقييد المطلق.'
          }
        ]
      },
      {
        id: 'c4',
        title: 'شرح الأربعين النووية في جوامع الكلم',
        department: 'الحديث وعلومه',
        level: 'المستوى الأول',
        instructor: 'د. عمر المقبل',
        description: 'دراسة تحليلية لأحاديث الأربعين النووية واستنباط الفوائد العقدية والفقهية والتربوية منها.',
        lessons: [
          {
            id: 'l401',
            title: 'الحديث الأول: إنما الأعمال بالنيات',
            duration: '38:50',
            summary: 'مكانة حديث النية في الإسلام، والفرق بين الإخلاص والمتابعة، وأثر النية في تحويل العادات إلى عبادات.'
          },
          {
            id: 'l402',
            title: 'الحديث الثاني: حديث جبريل في مراتب الدين',
            duration: '52:30',
            summary: 'شرح مراتب الدين الثلاث: الإسلام، والإيمان، والإحسان، وبيان علامات الساعة الواردة في الحديث.'
          }
        ]
      },
      {
        id: 'c5',
        title: 'فقه السيرة النبوية والعهد المكي',
        department: 'السيرة النبوية',
        level: 'المستوى الأول',
        instructor: 'د. راغب السرجاني',
        description: 'قراءة تحليلية لأحداث السيرة النبوية من البعثة إلى الهجرة واستخلاص الدروس الدعوية والتربوية.',
        lessons: [
          {
            id: 'l501',
            title: 'حال العرب والعالم قبل البعثة النبوية',
            duration: '43:15',
            summary: 'البيئة السياسية والاجتماعية والدينية في جزيرة العرب، وحكمة اختيار مكة مهبطاً للرسالة الخاتمة.'
          },
          {
            id: 'l502',
            title: 'مراحل الدعوة السرية والجهرية وبناء الجيل الأول',
            duration: '47:40',
            summary: 'منهج النبي ﷺ في التربية في دار الأرقم بن أبي الأرقم، وكيفية مواجهة أذى قريش بالصبر والثبات.'
          }
        ]
      },
      {
        id: 'c6',
        title: 'النحو التطبيقي لطلاب العلوم الشرعية',
        department: 'اللغة العربية',
        level: 'المستوى الثاني',
        instructor: 'د. عبد العزيز الحربي',
        description: 'تطبيق قواعد النحو والإعراب على الآيات القرآنية والأحاديث النبوية لتقويم اللسان وفهم المعاني.',
        lessons: [
          {
            id: 'l601',
            title: 'أقسام الكلام وعلامات الإعراب الأصلية والفرعية',
            duration: '36:20',
            summary: 'مدخل تطبيقي للتمييز بين الاسم والفعل والحرف، وضبط أواخر الكلمات في النصوص الشرعية.'
          }
        ]
      }
    ];

    const departments = [
      { name: 'العقيدة', icon: 'shield-check', color: 'bg-emerald-100 text-emeraldDeep' },
      { name: 'الفقه وأصوله', icon: 'scale', color: 'bg-amber-100 text-amber-800' },
      { name: 'التفسير وعلوم القرآن', icon: 'book-open', color: 'bg-teal-100 text-teal-800' },
      { name: 'الحديث وعلومه', icon: 'scroll-text', color: 'bg-blue-100 text-blue-800' },
      { name: 'السيرة النبوية', icon: 'compass', color: 'bg-orange-100 text-orange-800' },
      { name: 'اللغة العربية', icon: 'feather', color: 'bg-purple-100 text-purple-800' },
    ];

    // App State
    let state = {
      courses: JSON.parse(localStorage.getItem('islamic_uni_courses')) || defaultCourses,
      completedLessons: JSON.parse(localStorage.getItem('islamic_uni_completed')) || ['l101'],
      favorites: JSON.parse(localStorage.getItem('islamic_uni_favorites')) || ['l101', 'l401'],
      notes: JSON.parse(localStorage.getItem('islamic_uni_notes')) || {},
      activeCourseId: localStorage.getItem('islamic_uni_active_course') || 'c1',
      activeLessonId: localStorage.getItem('islamic_uni_active_lesson') || 'l101',
      selectedCategory: 'الكل',
      isPlaying: false,
      playInterval: null,
      progressPercent: 35
    };

    function saveState() {
      localStorage.setItem('islamic_uni_courses', JSON.stringify(state.courses));
      localStorage.setItem('islamic_uni_completed', JSON.stringify(state.completedLessons));
      localStorage.setItem('islamic_uni_favorites', JSON.stringify(state.favorites));
      localStorage.setItem('islamic_uni_notes', JSON.stringify(state.notes));
      localStorage.setItem('islamic_uni_active_course', state.activeCourseId);
      localStorage.setItem('islamic_uni_active_lesson', state.activeLessonId);
      updateGlobalStats();
    }

    // Navigation
    function switchView(viewName) {
      document.querySelectorAll('.view-section').forEach(el => el.classList.add('hidden'));
      document.getElementById(`view-${viewName}`).classList.remove('hidden');

      // Desktop Nav Styling
      document.querySelectorAll('.nav-btn').forEach(btn => {
        btn.classList.remove('bg-amber-600', 'text-white', 'shadow');
        btn.classList.add('text-emerald-100', 'hover:bg-emerald-800');
      });
      const activeNav = document.getElementById(`nav-${viewName}`);
      if (activeNav) {
        activeNav.classList.add('bg-amber-600', 'text-white', 'shadow');
        activeNav.classList.remove('text-emerald-100', 'hover:bg-emerald-800');
      }

      // Mobile Nav Styling
      document.querySelectorAll('.mobile-nav-btn').forEach(btn => {
        if (btn.dataset.view === viewName) {
          btn.classList.add('text-amber-300', 'font-bold');
          btn.classList.remove('text-emerald-200');
        } else {
          btn.classList.remove('text-amber-300', 'font-bold');
          btn.classList.add('text-emerald-200');
        }
      });

      if (viewName === 'dashboard') renderDashboard();
      if (viewName === 'courses') renderCoursesCatalog();
      if (viewName === 'player') renderPlayer();
      if (viewName === 'favorites') renderFavorites();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function updateGlobalStats() {
      const totalCourses = state.courses.length;
      const totalLessons = state.courses.reduce((acc, c) => acc + c.lessons.length, 0);
      const completedCount = state.completedLessons.length;
      const percent = totalLessons > 0 ? Math.round((completedCount / totalLessons) * 100) : 0;

      document.getElementById('stat-total-courses').textContent = totalCourses;
      document.getElementById('stat-total-lessons').textContent = totalLessons;
      document.getElementById('stat-completed-lessons').textContent = completedCount;
      document.getElementById('stat-progress-percent').textContent = `${percent}%`;
      document.getElementById('fav-count-badge').textContent = state.favorites.length;
    }

    // Course Card HTML Generator
    function createCourseCard(course) {
      const completedInCourse = course.lessons.filter(l => state.completedLessons.includes(l.id)).length;
      const totalInCourse = course.lessons.length;
      const progress = totalInCourse > 0 ? Math.round((completedInCourse / totalInCourse) * 100) : 0;

      return `
        <div class="bg-white rounded-2xl border border-slate-200/90 shadow-sm hover:shadow-md transition overflow-hidden flex flex-col justify-between group">
          <div class="p-5 space-y-3">
            <div class="flex items-center justify-between gap-2">
              <span class="text-xs font-bold px-2.5 py-1 rounded-lg bg-emerald-50 text-emeraldDeep border border-emerald-200/60">${course.department}</span>
              <span class="text-xs font-semibold text-amber-700 bg-amber-50 px-2.5 py-1 rounded-lg">${course.level}</span>
            </div>
            <h4 class="font-bold text-lg text-slate-800 group-hover:text-emeraldDeep transition leading-snug">${course.title}</h4>
            <p class="text-xs text-slate-500 flex items-center gap-1.5">
              <i data-lucide="user-check" class="w-3.5 h-3.5 text-amber-600"></i>
              ${course.instructor}
            </p>
            <p class="text-sm text-slate-600 line-clamp-2 leading-relaxed">${course.description}</p>
          </div>

          <div class="px-5 pb-5 pt-2 space-y-3">
            <div class="space-y-1">
              <div class="flex justify-between text-xs text-slate-500">
                <span>${totalInCourse} محاضرات</span>
                <span>الإنجاز: ${progress}%</span>
              </div>
              <div class="w-full bg-slate-100 h-1.5 rounded-full overflow-hidden">
                <div class="bg-emeraldDeep h-full transition-all" style="width: ${progress}%"></div>
              </div>
            </div>
            <button onclick="openCoursePlayer('${course.id}')" class="w-full bg-emeraldDeep hover:bg-emerald-800 text-white font-bold py-2.5 rounded-xl text-sm transition flex items-center justify-center gap-2">
              <i data-lucide="play-circle" class="w-4 h-4"></i>
              دخول قاعة المحاضرات
            </button>
          </div>
        </div>
      `;
    }

    // Render Dashboard
    function renderDashboard() {
      updateGlobalStats();

      // Departments
      const deptGrid = document.getElementById('departments-grid');
      deptGrid.innerHTML = departments.map(dept => {
        const count = state.courses.filter(c => c.department === dept.name).length;
        return `
          <div onclick="filterByDepartment('${dept.name}')" class="bg-white p-4 rounded-2xl border border-slate-200 hover:border-amber-400 shadow-xs cursor-pointer transition text-center space-y-2 group">
            <div class="w-11 h-11 mx-auto rounded-xl ${dept.color} flex items-center justify-center group-hover:scale-110 transition">
              <i data-lucide="${dept.icon}" class="w-5 h-5"></i>
            </div>
            <h4 class="font-bold text-sm text-slate-800">${dept.name}</h4>
            <p class="text-xs text-slate-500">${count} مقررات</p>
          </div>
        `;
      }).join('');

      // Featured Courses (First 3)
      const coursesGrid = document.getElementById('dashboard-courses-grid');
      coursesGrid.innerHTML = state.courses.slice(0, 3).map(createCourseCard).join('');
      lucide.createIcons();
    }

    function filterByDepartment(deptName) {
      state.selectedCategory = deptName;
      switchView('courses');
    }

    // Render Courses Catalog
    function renderCoursesCatalog() {
      const categories = ['الكل', ...departments.map(d => d.name)];
      const filterContainer = document.getElementById('category-filters');
      filterContainer.innerHTML = categories.map(cat => {
        const active = state.selectedCategory === cat;
        return `
          <button onclick="setCategoryFilter('${cat}')" class="px-3.5 py-1.5 rounded-xl text-xs font-bold transition ${active ? 'bg-emeraldDeep text-white shadow-xs' : 'bg-slate-100 text-slate-600 hover:bg-slate-200'}">
            ${cat}
          </button>
        `;
      }).join('');

      const query = document.getElementById('course-search-input').value.trim().toLowerCase();
      const filtered = state.courses.filter(course => {
        const matchCat = state.selectedCategory === 'الكل' || course.department === state.selectedCategory;
        const matchQuery = course.title.toLowerCase().includes(query) ||
                           course.instructor.toLowerCase().includes(query) ||
                           course.department.toLowerCase().includes(query);
        return matchCat && matchQuery;
      });

      const grid = document.getElementById('catalog-courses-grid');
      if (filtered.length === 0) {
        grid.innerHTML = `
          <div class="col-span-full bg-white p-12 rounded-2xl border border-slate-200 text-center space-y-2">
            <p class="text-lg font-bold text-slate-700">لا توجد مقررات مطابقة لبحثك</p>
            <p class="text-sm text-slate-500">جرّب البحث بكلمة أخرى أو اختر قسماً علمياً مختلفاً</p>
          </div>
        `;
      } else {
        grid.innerHTML = filtered.map(createCourseCard).join('');
      }
      lucide.createIcons();
    }

    function setCategoryFilter(cat) {
      state.selectedCategory = cat;
      renderCoursesCatalog();
    }

    // Player Functions
    function openCoursePlayer(courseId, lessonId = null) {
      const course = state.courses.find(c => c.id === courseId);
      if (!course) return;
      state.activeCourseId = course.id;
      if (lessonId) {
        state.activeLessonId = lessonId;
      } else if (course.lessons.length > 0) {
        state.activeLessonId = course.lessons[0].id;
      }
      saveState();
      switchView('player');
    }

    function resumeLastLesson() {
      switchView('player');
    }

    function renderPlayer() {
      const course = state.courses.find(c => c.id === state.activeCourseId) || state.courses[0];
      if (!course) return;
      state.activeCourseId = course.id;

      let lesson = course.lessons.find(l => l.id === state.activeLessonId) || course.lessons[0];
      if (!lesson) {
        lesson = { id: 'empty', title: 'لا توجد محاضرات مضافة بعد', duration: '00:00', summary: 'يمكنك إضافة محاضرات لهذا المقرر من زر الإضافة بالأعلى.' };
      } else {
        state.activeLessonId = lesson.id;
      }

      const lessonIndex = course.lessons.findIndex(l => l.id === lesson.id);

      document.getElementById('player-course-title').textContent = course.title;
      document.getElementById('player-department-badge').textContent = course.department;
      document.getElementById('player-lesson-number').textContent = lessonIndex >= 0 ? `المحاضرة رقم ${lessonIndex + 1}` : 'مقرر فارغ';
      document.getElementById('player-lesson-title').textContent = lesson.title;
      document.getElementById('player-instructor-name').textContent = course.instructor;
      document.getElementById('player-duration').textContent = lesson.duration;
      document.getElementById('player-lesson-summary').textContent = lesson.summary;

      // Notes
      document.getElementById('student-lesson-notes').value = state.notes[lesson.id] || '';

      // Complete Button State
      const isCompleted = state.completedLessons.includes(lesson.id);
      const completeBtn = document.getElementById('btn-mark-complete');
      if (isCompleted) {
        completeBtn.className = 'px-4 py-2 rounded-xl text-sm font-bold flex items-center gap-2 transition bg-emeraldDeep text-white shadow-xs';
        completeBtn.innerHTML = `<i data-lucide="check-circle-2" class="w-4 h-4"></i><span>تم إنجاز المحاضرة</span>`;
      } else {
        completeBtn.className = 'px-4 py-2 rounded-xl text-sm font-bold flex items-center gap-2 transition bg-emerald-50 text-emeraldDeep border border-emerald-200 hover:bg-emerald-100';
        completeBtn.innerHTML = `<i data-lucide="check-circle" class="w-4 h-4"></i><span>تحديد كمكتملة</span>`;
      }

      // Favorite Button State
      const isFav = state.favorites.includes(lesson.id);
      const favBtn = document.getElementById('btn-toggle-fav');
      if (isFav) {
        favBtn.className = 'px-4 py-2 rounded-xl text-sm font-bold flex items-center gap-2 transition bg-amber-500 text-emeraldDark shadow-xs';
        favBtn.innerHTML = `<i data-lucide="bookmark-check" class="w-4 h-4"></i><span>محفوظة في المفضلة</span>`;
      } else {
        favBtn.className = 'px-4 py-2 rounded-xl text-sm font-bold flex items-center gap-2 transition bg-amber-50 text-amber-800 border border-amber-200 hover:bg-amber-100';
        favBtn.innerHTML = `<i data-lucide="bookmark" class="w-4 h-4"></i><span>حفظ في المفضلة</span>`;
      }

      // Playlist Rendering
      const completedInCourse = course.lessons.filter(l => state.completedLessons.includes(l.id)).length;
      const totalInCourse = course.lessons.length;
      const pct = totalInCourse > 0 ? Math.round((completedInCourse / totalInCourse) * 100) : 0;

      document.getElementById('playlist-progress-text').textContent = `${completedInCourse}/${totalInCourse}`;
      document.getElementById('playlist-progress-bar').style.width = `${pct}%`;

      const playlistContainer = document.getElementById('course-playlist-items');
      playlistContainer.innerHTML = course.lessons.map((item, idx) => {
        const active = item.id === lesson.id;
        const done = state.completedLessons.includes(item.id);
        return `
          <div onclick="openCoursePlayer('${course.id}', '${item.id}')" class="p-4 cursor-pointer transition flex items-start gap-3 ${active ? 'bg-amber-50/80 border-r-4 border-amber-500' : 'hover:bg-slate-50'}">
            <div class="mt-0.5">
              ${done
                ? `<i data-lucide="check-circle-2" class="w-5 h-5 text-emerald-600"></i>`
                : `<span class="w-5 h-5 rounded-full border border-slate-300 text-xs flex items-center justify-center text-slate-500 font-bold">${idx + 1}</span>`
              }
            </div>
            <div class="flex-1 min-w-0">
              <p class="text-sm font-bold ${active ? 'text-emeraldDeep' : 'text-slate-800'} leading-snug">${item.title}</p>
              <span class="text-xs text-slate-400 flex items-center gap-1 mt-1">
                <i data-lucide="clock" class="w-3 h-3"></i>
                ${item.duration}
              </span>
            </div>
          </div>
        `;
      }).join('');

      lucide.createIcons();
    }

    function toggleCompleteCurrentLesson() {
      const id = state.activeLessonId;
      if (!id || id === 'empty') return;
      if (state.completedLessons.includes(id)) {
        state.completedLessons = state.completedLessons.filter(item => item !== id);
      } else {
        state.completedLessons.push(id);
      }
      saveState();
      renderPlayer();
    }

    function toggleFavoriteCurrentLesson() {
      const id = state.activeLessonId;
      if (!id || id === 'empty') return;
      if (state.favorites.includes(id)) {
        state.favorites = state.favorites.filter(item => item !== id);
      } else {
        state.favorites.push(id);
      }
      saveState();
      renderPlayer();
    }

    function saveCurrentNote() {
      const id = state.activeLessonId;
      if (!id || id === 'empty') return;
      state.notes[id] = document.getElementById('student-lesson-notes').value;
      saveState();
      const status = document.getElementById('note-save-status');
      status.textContent = 'تم الحفظ ✓';
      setTimeout(() => { status.textContent = 'يتم الحفظ تلقائياً'; }, 1500);
    }

    function nextLesson() {
      const course = state.courses.find(c => c.id === state.activeCourseId);
      if (!course) return;
      const idx = course.lessons.findIndex(l => l.id === state.activeLessonId);
      if (idx >= 0 && idx < course.lessons.length - 1) {
        openCoursePlayer(course.id, course.lessons[idx + 1].id);
      }
    }

    function prevLesson() {
      const course = state.courses.find(c => c.id === state.activeCourseId);
      if (!course) return;
      const idx = course.lessons.findIndex(l => l.id === state.activeLessonId);
      if (idx > 0) {
        openCoursePlayer(course.id, course.lessons[idx - 1].id);
      }
    }

    // Audio Simulation
    function togglePlaySimulation() {
      state.isPlaying = !state.isPlaying;
      const btn = document.getElementById('play-pause-btn');
      if (state.isPlaying) {
        btn.innerHTML = `<i data-lucide="pause" class="w-5 h-5 fill-current"></i>`;
        state.playInterval = setInterval(() => {
          state.progressPercent = (state.progressPercent + 1) % 101;
          document.getElementById('player-progress-bar').style.width = `${state.progressPercent}%`;
          const mins = Math.floor((state.progressPercent / 100) * 45);
          document.getElementById('player-current-time').textContent = `${String(mins).padStart(2, '0')}:15`;
        }, 800);
      } else {
        btn.innerHTML = `<i data-lucide="play" class="w-5 h-5 fill-current"></i>`;
        clearInterval(state.playInterval);
      }
      lucide.createIcons();
    }

    function simulateSeek(e) {
      const rect = e.currentTarget.getBoundingClientRect();
      const clickX = rect.right - e.clientX; // RTL calculation
      const pct = Math.max(0, Math.min(100, Math.round((clickX / rect.width) * 100)));
      state.progressPercent = pct;
      document.getElementById('player-progress-bar').style.width = `${pct}%`;
    }

    function downloadLessonSummary() {
      const course = state.courses.find(c => c.id === state.activeCourseId);
      const lesson = course?.lessons.find(l => l.id === state.activeLessonId);
      if (!lesson) return;
      const note = state.notes[lesson.id] || 'لا توجد ملاحظات مسجلة.';
      const content = `الجامعة العالمية للعلوم الشرعية\nالمقرر: ${course.title}\nالمحاضر: ${course.instructor}\nالمحاضرة: ${lesson.title}\n\n--- ملخص المحاضرة ---\n${lesson.summary}\n\n--- ملاحظات الطالب ---\n${note}`;
      const blob = new Blob([content], { type: 'text/plain;charset=utf-8' });
      const link = document.createElement('a');
      link.href = URL.createObjectURL(blob);
      link.download = `${lesson.title}.txt`;
      link.click();
    }

    // Favorites View
    function renderFavorites() {
      const grid = document.getElementById('favorites-list-grid');
      const favItems = [];
      state.courses.forEach(course => {
        course.lessons.forEach(lesson => {
          if (state.favorites.includes(lesson.id)) {
            favItems.push({ course, lesson });
          }
        });
      });

      if (favItems.length === 0) {
        grid.innerHTML = `
          <div class="col-span-full bg-white p-12 rounded-2xl border border-slate-200 text-center space-y-2">
            <p class="text-lg font-bold text-slate-700">قائمة المفضلة فارغة حالياً</p>
            <p class="text-sm text-slate-500">يمكنك حفظ أي محاضرة من داخل قاعة المحاضرات للرجوع إليها بسهولة</p>
          </div>
        `;
      } else {
        grid.innerHTML = favItems.map(({ course, lesson }) => `
          <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm flex flex-col justify-between space-y-4">
            <div class="space-y-2">
              <span class="text-xs font-bold px-2.5 py-1 rounded-lg bg-amber-100 text-amber-800">${course.department}</span>
              <h4 class="font-bold text-base text-slate-800">${lesson.title}</h4>
              <p class="text-xs text-slate-500">مقرر: ${course.title}</p>
              <p class="text-xs text-slate-600 line-clamp-2">${lesson.summary}</p>
            </div>
            <div class="flex items-center gap-2 pt-2">
              <button onclick="openCoursePlayer('${course.id}', '${lesson.id}')" class="flex-1 bg-emeraldDeep hover:bg-emerald-800 text-white text-xs font-bold py-2.5 rounded-xl transition">
                فتح المحاضرة
              </button>
              <button onclick="removeFavorite('${lesson.id}')" class="p-2.5 rounded-xl bg-red-50 text-red-600 hover:bg-red-100 transition" title="إزالة من المفضلة">
                <i data-lucide="trash-2" class="w-4 h-4"></i>
              </button>
            </div>
          </div>
        `).join('');
      }
      lucide.createIcons();
    }

    function removeFavorite(lessonId) {
      state.favorites = state.favorites.filter(id => id !== lessonId);
      saveState();
      renderFavorites();
    }

    // Modal Logic
    function openAddModal() {
      const select = document.getElementById('select-target-course');
      select.innerHTML = state.courses.map(c => `<option value="${c.id}">${c.title} (${c.department})</option>`).join('');
      document.getElementById('add-modal').classList.remove('hidden');
      document.getElementById('add-modal').classList.add('flex');
    }

    function closeAddModal() {
      document.getElementById('add-modal').classList.add('hidden');
      document.getElementById('add-modal').classList.remove('flex');
    }

    function switchModalTab(tab) {
      const lessonForm = document.getElementById('form-add-lesson');
      const courseForm = document.getElementById('form-add-course');
      const tabLesson = document.getElementById('tab-add-lesson');
      const tabCourse = document.getElementById('tab-add-course');

      if (tab === 'lesson') {
        lessonForm.classList.remove('hidden');
        courseForm.classList.add('hidden');
        tabLesson.className = 'py-2 rounded-lg text-sm font-bold bg-white text-emeraldDeep shadow-xs';
        tabCourse.className = 'py-2 rounded-lg text-sm font-bold text-slate-600';
      } else {
        courseForm.classList.remove('hidden');
        lessonForm.classList.add('hidden');
        tabCourse.className = 'py-2 rounded-lg text-sm font-bold bg-white text-emeraldDeep shadow-xs';
        tabLesson.className = 'py-2 rounded-lg text-sm font-bold text-slate-600';
      }
    }

    function handleAddLesson(e) {
      e.preventDefault();
      const courseId = document.getElementById('select-target-course').value;
      const title = document.getElementById('input-lesson-title').value.trim();
      const duration = document.getElementById('input-lesson-duration').value.trim();
      const summary = document.getElementById('input-lesson-summary').value.trim();

      const course = state.courses.find(c => c.id === courseId);
      if (!course) return;

      const newLesson = {
        id: 'l' + Date.now(),
        title,
        duration,
        summary
      };
      course.lessons.push(newLesson);
      saveState();
      e.target.reset();
      closeAddModal();
      openCoursePlayer(course.id, newLesson.id);
    }

    function handleAddCourse(e) {
      e.preventDefault();
      const title = document.getElementById('input-course-title').value.trim();
      const department = document.getElementById('input-course-dept').value;
      const level = document.getElementById('input-course-level').value;
      const instructor = document.getElementById('input-course-instructor').value.trim();
      const description = document.getElementById('input-course-desc').value.trim();

      const newCourse = {
        id: 'c' + Date.now(),
        title,
        department,
        level,
        instructor,
        description,
        lessons: [
          {
            id: 'l' + (Date.now() + 1),
            title: 'المحاضرة التمهيدية: مدخل إلى المقرر',
            duration: '35:00',
            summary: 'التعريف بمفردات المقرر وأهدافه العلمية ومنهجية الدراسة.'
          }
        ]
      };

      state.courses.unshift(newCourse);
      saveState();
      e.target.reset();
      closeAddModal();
      renderDashboard();
      renderCoursesCatalog();
    }

    // Initialize App
    renderDashboard();
  </script>
</body>
</html>
