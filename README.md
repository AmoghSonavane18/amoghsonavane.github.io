# amoghsonavane.github.io
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Gamma-Type Stirling Engine: 3D Kinematic Assembly — Amogh Sonavane</title>
  <meta name="description" content="Complete multi-part parametric CAD model and motion simulation of a Low-Temperature Differential (LTD) Stirling engine designed in Onshape by Amogh Sonavane." />

  <!-- Google Fonts: Inter & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet">

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
          colors: {
            canvasbg: '#f8fafc',
            ink: '#0f172a',
            emeraldwheel: '#389e34',
            brassplate: '#d4a359',
            basering: '#3b6ea5',
          }
        }
      }
    }
  </script>

  <style>
    body {
      background-color: #f8fafc;
      color: #0f172a;
      -webkit-font-smoothing: antialiased;
    }

    /* Subtle technical grid backdrop */
    .bg-cad-grid {
      background-image:
        linear-gradient(to right, rgba(15, 23, 42, 0.035) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(15, 23, 42, 0.035) 1px, transparent 1px);
      background-size: 28px 28px;
    }

    /* Custom sleek range slider */
    input[type="range"] {
      -webkit-appearance: none;
      appearance: none;
      background: transparent;
      cursor: pointer;
    }
    input[type="range"]::-webkit-slider-runnable-track {
      background: #cbd5e1;
      height: 5px;
      border-radius: 999px;
    }
    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      margin-top: -5px;
      background-color: #0f172a;
      height: 15px;
      width: 15px;
      border-radius: 50%;
      border: 2px solid #ffffff;
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.28);
    }

    @media print {
      .no-print { display: none !important; }
    }
  </style>
</head>
<body class="bg-canvasbg text-ink selection:bg-emerald-100 selection:text-emerald-950">

  <!-- Toast Notification Banner (No alert() used) -->
  <div id="toast" class="fixed bottom-5 right-5 z-50 transform translate-y-20 opacity-0 transition-all duration-300 pointer-events-none no-print">
    <div class="bg-slate-900 text-white px-4 py-3 rounded-xl shadow-xl border border-slate-700 flex items-center gap-3 text-sm font-medium">
      <span id="toast-dot" class="w-2.5 h-2.5 rounded-full bg-emerald-400 shrink-0"></span>
      <span id="toast-text">Notification</span>
    </div>
  </div>

  <!-- 1. STICKY TOP NAVIGATION BAR -->
  <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-200/90 no-print">
    <div class="max-w-5xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-4">
      <!-- Brand / Project Badge -->
      <a href="#" class="flex items-center gap-2.5 group min-w-0">
        <span class="w-2.5 h-2.5 rounded-full bg-[#389e34] shrink-0"></span>
        <span class="font-mono font-bold text-xs sm:text-sm tracking-tight text-slate-900 truncate">
          AMOGH SONAVANE // CAD PORTFOLIO
        </span>
      </a>

      <!-- Quick Anchor Links -->
      <nav class="hidden md:flex items-center gap-7 text-sm font-medium text-slate-600">
        <a href="#overview" class="hover:text-slate-900 transition-colors">Overview</a>
        <a href="#cad-assembly" class="hover:text-slate-900 transition-colors">CAD Assembly</a>
        <a href="#how-it-works" class="hover:text-slate-900 transition-colors">How It Works</a>
        <a href="#contact" class="hover:text-slate-900 transition-colors">Contact</a>
      </nav>

      <!-- Action Buttons -->
      <div class="flex items-center gap-2 shrink-0">
        <button onclick="shareOnLinkedIn()" class="px-3.5 py-1.5 rounded-lg bg-[#0a66c2] hover:bg-[#004182] text-white text-xs sm:text-sm font-semibold flex items-center gap-1.5 shadow-sm transition-all active:scale-95">
          <svg class="w-3.5 h-3.5 fill-current" viewBox="0 0 24 24"><path d="M19 3a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14m-.5 15.5v-5.3a3.26 3.26 0 0 0-3.26-3.26c-.85 0-1.84.52-2.28 1.3v-1.11h-2.79v8.37h2.79v-4.93c0-.77.62-1.4 1.39-1.4a1.4 1.4 0 0 1 1.4 1.4v4.93h2.75M6.88 8.56a1.68 1.68 0 0 0 1.68-1.68c0-.93-.75-1.69-1.68-1.69a1.69 1.69 0 0 0-1.69 1.69c0 .93.76 1.68 1.69 1.68m1.39 9.94v-8.37H5.5v8.37h2.77z"/></svg>
          <span>Share on LinkedIn</span>
        </button>

        <button onclick="downloadStandaloneHTML()" class="px-3.5 py-1.5 rounded-lg border border-slate-300 bg-white hover:bg-slate-50 text-slate-800 text-xs sm:text-sm font-semibold flex items-center gap-1.5 transition-all active:scale-95" title="Download standalone index.html for GitHub Pages">
          <svg class="w-3.5 h-3.5 text-slate-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"></path></svg>
          <span class="hidden sm:inline">Download HTML</span>
        </button>
      </div>
    </div>
  </header>

  <!-- 2. HERO SECTION & FEATURED CAD SHOWCASE -->
  <section id="overview" class="bg-cad-grid border-b border-slate-200 pt-10 pb-14 sm:pt-14 sm:pb-18">
    <div class="max-w-5xl mx-auto px-4 sm:px-6">
      <!-- Eyebrow Tag -->
      <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white border border-slate-200 shadow-sm text-[11px] sm:text-xs font-mono font-semibold tracking-wider text-slate-700 mb-5">
        <span class="w-2 h-2 rounded-full bg-[#389e34]"></span>
        <span>MECHANICAL DESIGN &amp; CAD ASSEMBLY • ONSHAPE</span>
      </div>

      <!-- Main Title -->
      <h1 class="text-3xl sm:text-5xl font-extrabold text-slate-900 tracking-tight leading-[1.12] mb-4">
        Gamma-Type Stirling Engine: 3D Kinematic Assembly
      </h1>

      <!-- Subtitle -->
      <p class="text-base sm:text-xl text-slate-600 max-w-3xl leading-relaxed mb-8">
        Complete multi-part parametric CAD model and motion simulation of a Low-Temperature Differential (LTD) Stirling engine designed in Onshape.
      </p>

      <!-- Metadata Strip -->
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 mb-10">
        <div class="bg-white border border-slate-200 rounded-xl px-4 py-3 shadow-sm">
          <div class="text-[11px] font-mono uppercase tracking-wider text-slate-400">Author</div>
          <div class="text-sm font-semibold text-slate-900 mt-0.5">Amogh Sonavane</div>
        </div>
        <div class="bg-white border border-slate-200 rounded-xl px-4 py-3 shadow-sm">
          <div class="text-[11px] font-mono uppercase tracking-wider text-slate-400">Software</div>
          <div class="text-sm font-semibold text-slate-900 mt-0.5">Onshape CAD</div>
        </div>
        <div class="bg-white border border-slate-200 rounded-xl px-4 py-3 shadow-sm">
          <div class="text-[11px] font-mono uppercase tracking-wider text-slate-400">Configuration</div>
          <div class="text-sm font-semibold text-slate-900 mt-0.5">Gamma-Type LTD</div>
        </div>
        <div class="bg-white border border-slate-200 rounded-xl px-4 py-3 shadow-sm">
          <div class="text-[11px] font-mono uppercase tracking-wider text-slate-400">Motion Mate</div>
          <div class="text-sm font-semibold text-slate-900 mt-0.5">Revolute 1 • 360° Loop</div>
        </div>
      </div>

      <!-- FEATURED CAD SHOWCASE CARD -->
      <div id="cad-assembly" class="bg-white rounded-2xl border border-slate-200 shadow-lg overflow-hidden">
        <!-- Onshape-Inspired Assembly Header Bar -->
        <div class="bg-slate-50 border-b border-slate-200 px-4 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-3">
          <div class="flex items-center gap-2.5">
            <span class="px-2 py-0.5 rounded bg-slate-900 text-white font-mono text-[11px] font-semibold">MAIN ASSEMBLY</span>
            <span class="text-xs font-mono text-slate-500 hidden sm:inline">Animate mate: Revolute 1 (0 deg → 360 deg)</span>
          </div>

          <div class="flex items-center gap-2 no-print">
            <!-- Upload / Embed Own Video or Screenshot Button -->
            <label class="cursor-pointer px-3 py-1.5 rounded-lg border border-slate-300 bg-white hover:bg-slate-100 text-slate-700 text-xs font-semibold flex items-center gap-1.5 transition-colors" title="Upload your Onshape MP4 video or PNG screenshot so it embeds permanently in the HTML file">
              <svg class="w-3.5 h-3.5 text-slate-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12"></path></svg>
              <span id="media-upload-label">Replace with your video/screenshot</span>
              <input id="media-file-input" type="file" accept="video/*,image/*" class="hidden" onchange="handleCustomMediaUpload(event)" />
            </label>

            <button id="restore-sim-btn" onclick="restoreInteractiveSimulation()" class="hidden px-3 py-1.5 rounded-lg bg-slate-200 hover:bg-slate-300 text-slate-800 text-xs font-semibold transition-colors">
              Restore 3D Simulation
            </button>
          </div>
        </div>

        <!-- Viewport Area: Interactive 3D-Isometric Canvas OR User's Uploaded Video/Image -->
        <div class="relative bg-gradient-to-b from-[#f8fafc] to-[#eef2f6]">
          
          <!-- Default View: High-Precision Interactive 3D-Isometric Onshape Kinematic Replica -->
          <div id="interactive-cad-wrapper" class="w-full">
            <div class="relative w-full aspect-[16/10] sm:aspect-[16/9] max-h-[540px] flex items-center justify-center overflow-hidden">
              <canvas id="stirling-canvas" class="w-full h-full block"></canvas>

              <!-- Floating Onshape-Style "Animate mate" Telemetry Card (Top-Left) -->
              <div class="hidden sm:block absolute top-4 left-4 bg-white/95 backdrop-blur-sm border border-slate-200/90 rounded-xl shadow-md p-3.5 w-56 text-xs font-mono">
                <div class="flex items-center justify-between border-b border-slate-100 pb-2 mb-2">
                  <span class="font-bold text-slate-800">Animate mate</span>
                  <span class="px-1.5 py-0.5 rounded bg-emerald-50 text-[#389e34] text-[10px] font-bold">LOOP</span>
                </div>
                <div class="space-y-1.5 text-[11px] text-slate-600">
                  <div class="flex justify-between">
                    <span class="text-slate-400">Mate:</span>
                    <span class="font-semibold text-slate-800">Revolute 1</span>
                  </div>
                  <div class="flex justify-between">
                    <span class="text-slate-400">Range:</span>
                    <span>0 deg – 360 deg</span>
                  </div>
                  <div class="flex justify-between items-center pt-1 border-t border-slate-100">
                    <span class="text-slate-400">Current value:</span>
                    <span id="telemetry-angle" class="font-bold text-slate-900 bg-slate-100 px-1.5 py-0.5 rounded">0.0 deg</span>
                  </div>
                </div>
              </div>

              <!-- Floating Legend Pill (Top-Right) -->
              <div class="hidden md:flex flex-col gap-1.5 absolute top-4 right-4 bg-white/90 backdrop-blur-sm border border-slate-200 rounded-xl p-3 text-[11px] font-mono shadow-sm">
                <div class="flex items-center gap-2">
                  <span class="w-2.5 h-2.5 rounded-sm bg-[#389e34]"></span>
                  <span class="text-slate-700">6-Spoke Flywheel</span>
                </div>
                <div class="flex items-center gap-2">
                  <span class="w-2.5 h-2.5 rounded-sm bg-[#d4a359]"></span>
                  <span class="text-slate-700">Brass Plates &amp; Displacer</span>
                </div>
                <div class="flex items-center gap-2">
                  <span class="w-2.5 h-2.5 rounded-sm bg-[#94a3b8]"></span>
                  <span class="text-slate-700">Power Cylinder &amp; Con-Rod</span>
                </div>
                <div class="flex items-center gap-2">
                  <span class="w-2.5 h-2.5 rounded-sm bg-[#3b6ea5]"></span>
                  <span class="text-slate-700">Base Ring Standard</span>
                </div>
              </div>
            </div>

            <!-- Interactive Motion Controls Bar -->
            <div class="bg-white border-t border-slate-200 px-4 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-4 no-print">
              <div class="flex items-center gap-3">
                <button id="play-pause-btn" onclick="togglePlayPause()" class="px-3.5 py-1.5 rounded-lg bg-slate-900 hover:bg-slate-800 text-white text-xs font-semibold flex items-center gap-1.5 transition-colors">
                  <span id="play-pause-icon">❚❚</span>
                  <span id="play-pause-label">Pause</span>
                </button>

                <div class="flex items-center gap-2 bg-slate-50 border border-slate-200 rounded-lg px-3 py-1">
                  <span class="text-xs font-mono text-slate-500">Speed</span>
                  <input id="speed-slider" type="range" min="10" max="120" value="45" class="w-24 sm:w-32" oninput="updateAnimationSpeed(this.value)" />
                  <span id="rpm-readout" class="text-xs font-mono font-bold text-slate-800 w-14 text-right">45 RPM</span>
                </div>
              </div>

              <!-- Mobile Angle Badge + Onshape Tab Strip -->
              <div class="flex items-center gap-2 overflow-x-auto max-w-full">
                <span id="mobile-angle-badge" class="sm:hidden px-2 py-1 rounded bg-slate-100 font-mono text-xs font-bold text-slate-800">0.0°</span>
                <span class="px-2 py-0.5 rounded bg-slate-100 text-slate-600 font-mono text-[11px]">MAIN MECHANISM</span>
                <span class="px-2 py-0.5 rounded bg-emerald-50 text-[#389e34] border border-emerald-200 font-mono text-[11px] font-semibold">FLYWHEEL</span>
                <span class="px-2 py-0.5 rounded bg-slate-100 text-slate-600 font-mono text-[11px]">CON-ROD REAR</span>
                <span class="px-2 py-0.5 rounded bg-slate-100 text-slate-600 font-mono text-[11px]">DISPLACERS</span>
              </div>
            </div>
          </div>

          <!-- Optional Custom Uploaded Video / Screenshot Container (Hidden until user uploads a file) -->
          <div id="custom-media-wrapper" class="hidden w-full bg-slate-950 flex items-center justify-center">
            <video id="custom-video-player" class="hidden w-full max-h-[560px] object-contain" controls autoplay loop muted playsinline></video>
            <img id="custom-image-viewer" class="hidden w-full max-h-[560px] object-contain" alt="Onshape Stirling Engine Assembly" />
          </div>
        </div>

        <!-- Caption Footer -->
        <div class="bg-slate-50 border-t border-slate-200 px-5 py-3.5 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
          <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
            <strong class="text-slate-900 font-semibold">Onshape Main Assembly</strong> — Animated 360° Kinematic Motion Study (<code class="font-mono text-xs bg-slate-200/70 px-1.5 py-0.5 rounded text-slate-800">Revolute 1</code>) featuring Main Mechanism, Flywheel, Rear Con-Rod, Pins, and Displacers.
          </p>
        </div>
      </div>
    </div>
  </section>

  <!-- 3. BRIEF INFORMATION ABOUT A STIRLING ENGINE -->
  <main id="how-it-works" class="max-w-5xl mx-auto px-4 sm:px-6 py-14 sm:py-16 space-y-14">

    <!-- What is a Stirling Engine? -->
    <section class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
      <div class="lg:col-span-4">
        <div class="text-xs font-mono font-bold uppercase tracking-widest text-[#389e34] mb-2">01 / Overview</div>
        <h2 class="text-2xl sm:text-3xl font-bold text-slate-900 tracking-tight">What is a Stirling Engine?</h2>
      </div>
      <div class="lg:col-span-8 space-y-4 text-slate-600 text-base leading-relaxed">
        <p>
          A <strong class="text-slate-900 font-semibold">Stirling engine</strong> is a closed-cycle regenerative heat engine invented by Robert Stirling in 1816. Unlike conventional internal combustion engines, it operates by cyclically compressing and expanding a fixed volume of working gas (such as air) sealed inside the engine between two temperature reservoirs—a <strong class="text-slate-900 font-semibold">heated bottom plate</strong> and a <strong class="text-slate-900 font-semibold">cooled top plate</strong>—without any internal explosions, fuel injection, or exhaust valves.
        </p>
        <p>
          In this <strong class="text-slate-900 font-semibold">Gamma-Type Low-Temperature Differential (LTD)</strong> configuration, a large-diameter lower displacer chamber is separated from a smaller upper power cylinder, allowing the engine to run quietly on modest temperature differences while demonstrating pure thermodynamic energy conversion.
        </p>
      </div>
    </section>

    <hr class="border-slate-200" />

    <!-- Key Sub-Assemblies Modeled in Onshape -->
    <section class="space-y-6">
      <div>
        <div class="text-xs font-mono font-bold uppercase tracking-widest text-[#389e34] mb-2">02 / CAD Architecture</div>
        <h2 class="text-2xl sm:text-3xl font-bold text-slate-900 tracking-tight">Key Sub-Assemblies Modeled in Onshape</h2>
        <p class="text-sm sm:text-base text-slate-600 mt-1.5 max-w-3xl">
          Each mechanical sub-system was parametrically modeled and constrained using revolute, cylindrical, and slider mates to verify zero interference across a full 360° crank rotation.
        </p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
        <!-- Card 1: Displacer & Transparent Chamber -->
        <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between gap-2 mb-3">
              <span class="px-2.5 py-1 rounded-md bg-amber-50 text-amber-800 border border-amber-200/80 font-mono text-[11px] font-bold">DISPLACERS</span>
              <span class="w-3 h-3 rounded-full bg-[#d4a359]"></span>
            </div>
            <h3 class="text-lg font-bold text-slate-900 mb-2">Displacer &amp; Transparent Chamber</h3>
            <p class="text-sm text-slate-600 leading-relaxed">
              A lightweight foam displacer shuttles air back and forth between the hot bottom plate and cool top plate inside a clear cylindrical chamber, inducing cyclic pressure fluctuations without extracting mechanical work directly.
            </p>
          </div>
          <div class="mt-5 pt-3 border-t border-slate-100 text-[11px] font-mono text-slate-400">
            Parts: Brass Plates • Clear Cylinder • Displacer Rod
          </div>
        </div>

        <!-- Card 2: Power Cylinder & Connecting Rods -->
        <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between gap-2 mb-3">
              <span class="px-2.5 py-1 rounded-md bg-sky-50 text-sky-800 border border-sky-200/80 font-mono text-[11px] font-bold">MAIN MECHANISM • CON-ROD • PINS</span>
              <span class="w-3 h-3 rounded-full bg-[#3b6ea5]"></span>
            </div>
            <h3 class="text-lg font-bold text-slate-900 mb-2">Power Cylinder &amp; Connecting Rods</h3>
            <p class="text-sm text-slate-600 leading-relaxed">
              Converts thermal gas expansion and contraction into linear reciprocating piston motion, transmitted via precision crankpins and connecting rods (<code class="font-mono text-xs text-slate-800">CON-ROD REAR</code>) set at a 90° phase offset.
            </p>
          </div>
          <div class="mt-5 pt-3 border-t border-slate-100 text-[11px] font-mono text-slate-400">
            Mates: Revolute 1 • Slider • Cylindrical
          </div>
        </div>

        <!-- Card 3: Spoked Flywheel -->
        <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between gap-2 mb-3">
              <span class="px-2.5 py-1 rounded-md bg-emerald-50 text-[#389e34] border border-emerald-200/80 font-mono text-[11px] font-bold">FLYWHEEL</span>
              <span class="w-3 h-3 rounded-full bg-[#389e34]"></span>
            </div>
            <h3 class="text-lg font-bold text-slate-900 mb-2">6-Spoke Balanced Flywheel</h3>
            <p class="text-sm text-slate-600 leading-relaxed">
              Stores rotational kinetic energy and angular momentum to carry both pistons smoothly through top and bottom dead-center positions across all four thermodynamic phases of the cycle.
            </p>
          </div>
          <div class="mt-5 pt-3 border-t border-slate-100 text-[11px] font-mono text-slate-400">
            Geometry: 6-Spoke Rim • Crankpin Boss
          </div>
        </div>
      </div>
    </section>

    <hr class="border-slate-200" />

    <!-- 4-Stage Thermodynamic Cycle Grid -->
    <section class="space-y-6">
      <div>
        <div class="text-xs font-mono font-bold uppercase tracking-widest text-[#389e34] mb-2">03 / Working Principle</div>
        <h2 class="text-2xl sm:text-3xl font-bold text-slate-900 tracking-tight">4-Stage Stirling Thermodynamic Cycle</h2>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
        <!-- Stage 1 -->
        <div class="bg-white rounded-xl border border-slate-200 p-5 shadow-sm">
          <div class="flex items-center justify-between mb-3">
            <span class="w-7 h-7 rounded-lg bg-orange-50 text-orange-700 border border-orange-200 font-mono text-xs font-bold flex items-center justify-center">01</span>
            <span class="text-[11px] font-mono text-orange-600 font-semibold">ISOTHERMAL</span>
          </div>
          <h3 class="font-bold text-slate-900 text-base mb-1.5">Expansion</h3>
          <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
            Air heated by the bottom plate expands, increasing internal pressure and driving the power piston upward to deliver mechanical work.
          </p>
        </div>

        <!-- Stage 2 -->
        <div class="bg-white rounded-xl border border-slate-200 p-5 shadow-sm">
          <div class="flex items-center justify-between mb-3">
            <span class="w-7 h-7 rounded-lg bg-amber-50 text-amber-800 border border-amber-200 font-mono text-xs font-bold flex items-center justify-center">02</span>
            <span class="text-[11px] font-mono text-amber-700 font-semibold">ISOCHORIC</span>
          </div>
          <h3 class="font-bold text-slate-900 text-base mb-1.5">Transfer to Cold Side</h3>
          <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
            The displacer moves downward, shuttling the warm air up around its perimeter into the cooler upper chamber at nearly constant volume.
          </p>
        </div>

        <!-- Stage 3 -->
        <div class="bg-white rounded-xl border border-slate-200 p-5 shadow-sm">
          <div class="flex items-center justify-between mb-3">
            <span class="w-7 h-7 rounded-lg bg-sky-50 text-sky-700 border border-sky-200 font-mono text-xs font-bold flex items-center justify-center">03</span>
            <span class="text-[11px] font-mono text-sky-600 font-semibold">ISOTHERMAL</span>
          </div>
          <h3 class="font-bold text-slate-900 text-base mb-1.5">Compression</h3>
          <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
            As the air cools against the upper plate, pressure drops and flywheel momentum pushes the power piston back down, compressing the gas.
          </p>
        </div>

        <!-- Stage 4 -->
        <div class="bg-white rounded-xl border border-slate-200 p-5 shadow-sm">
          <div class="flex items-center justify-between mb-3">
            <span class="w-7 h-7 rounded-lg bg-emerald-50 text-[#389e34] border border-emerald-200 font-mono text-xs font-bold flex items-center justify-center">04</span>
            <span class="text-[11px] font-mono text-[#389e34] font-semibold">ISOCHORIC</span>
          </div>
          <h3 class="font-bold text-slate-900 text-base mb-1.5">Transfer to Hot Side</h3>
          <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
            The displacer rises again, shifting the compressed cool air back down to the heated bottom plate to begin the next power stroke.
          </p>
        </div>
      </div>
    </section>

    <hr class="border-slate-200" />

    <!-- 4. ABOUT & CONTACT SECTION -->
    <section id="contact" class="bg-white rounded-2xl border border-slate-200 p-6 sm:p-10 shadow-sm">
      <div class="max-w-3xl">
        <div class="inline-flex items-center gap-2 px-2.5 py-1 rounded-md bg-slate-100 text-slate-700 font-mono text-xs font-semibold mb-3">
          <span>04 / CONNECT</span>
        </div>

        <h2 class="text-2xl sm:text-3xl font-bold text-slate-900 tracking-tight mb-4">
          About the Designer &amp; Contact
        </h2>

        <!-- User's Exact Requested Paragraph -->
        <p class="text-base sm:text-lg text-slate-700 leading-relaxed bg-slate-50 border-l-4 border-[#389e34] p-4 sm:p-5 rounded-r-xl mb-6">
          I am Amogh Sonavane, a diploma level mechanical engineering student graduating in 2028. After that I will pursue a degree in same field. I am interested in learning mechanical design, research and analysis. I look forward for your insights and comments, you can connect me at <a href="mailto:amoghsonavane@gmail.com" class="font-semibold text-[#0a66c2] underline decoration-slate-300 hover:decoration-[#0a66c2] underline-offset-4">amoghsonavane@gmail.com</a>
        </p>

        <!-- Direct Contact Action Buttons -->
        <div class="flex flex-wrap items-center gap-3">
          <a href="mailto:amoghsonavane@gmail.com?subject=Stirling%20Engine%20CAD%20Assembly%20Feedback" class="px-5 py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-sm font-semibold flex items-center gap-2 shadow-sm transition-all active:scale-95">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path></svg>
            <span>Email Amogh</span>
          </a>

          <button onclick="copyEmailAddress()" class="px-4 py-2.5 rounded-xl border border-slate-300 bg-white hover:bg-slate-50 text-slate-800 text-sm font-semibold flex items-center gap-2 transition-all active:scale-95">
            <svg class="w-4 h-4 text-slate-500" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z"></path></svg>
            <span id="copy-email-label">Copy Email</span>
          </button>
        </div>
      </div>
    </section>

  </main>

  <!-- 5. MINIMALIST ENGINEERING PORTFOLIO FOOTER -->
  <footer class="bg-white border-t border-slate-200 mt-8">
    <div class="max-w-5xl mx-auto px-4 sm:px-6 py-8 flex flex-col sm:flex-row items-center justify-between gap-4">
      <div class="text-xs sm:text-sm text-slate-500 font-medium text-center sm:text-left">
        © 2026 Amogh Sonavane • Mechanical Engineering Portfolio
      </div>

      <button onclick="downloadStandaloneHTML()" class="no-print px-4 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs sm:text-sm font-semibold flex items-center gap-2 shadow-sm transition-all active:scale-95">
        <svg class="w-4 h-4 text-emerald-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"></path></svg>
        <span>Download Standalone HTML</span>
      </button>
    </div>
  </footer>

  <!-- INTERACTIVE 3D-ISOMETRIC KINEMATIC ENGINE & PAGE UTILITIES -->
  <script>
    // =========================================================
    // 1. TOAST NOTIFICATION & CLIPBOARD / LINKEDIN HELPERS
    // =========================================================
    let toastTimer;
    function showToast(message) {
      const toast = document.getElementById('toast');
      const text = document.getElementById('toast-text');
      text.textContent = message;
      toast.classList.remove('translate-y-20', 'opacity-0');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.add('translate-y-20', 'opacity-0');
      }, 3000);
    }

    function copyEmailAddress() {
      const email = 'amoghsonavane@gmail.com';
      const tempInput = document.createElement('input');
      tempInput.value = email;
      document.body.appendChild(tempInput);
      tempInput.select();
      document.execCommand('copy');
      document.body.removeChild(tempInput);

      const label = document.getElementById('copy-email-label');
      label.textContent = 'Copied!';
      showToast('Copied amoghsonavane@gmail.com to clipboard');
      setTimeout(() => {
        label.textContent = 'Copy Email';
      }, 2200);
    }

    function shareOnLinkedIn() {
      const currentUrl = encodeURIComponent(window.location.href);
      window.open(`https://www.linkedin.com/sharing/share-offsite/?url=${currentUrl}`, '_blank', 'noopener,noreferrer');
    }

    // =========================================================
    // 2. CUSTOM VIDEO / SCREENSHOT UPLOAD & STANDALONE HTML EXPORT
    // =========================================================
    function handleCustomMediaUpload(event) {
      const file = event.target.files[0];
      if (!file) return;

      const reader = new FileReader();
      reader.onload = function(e) {
        const dataUrl = e.target.result;
        const simWrapper = document.getElementById('interactive-cad-wrapper');
        const mediaWrapper = document.getElementById('custom-media-wrapper');
        const videoEl = document.getElementById('custom-video-player');
        const imgEl = document.getElementById('custom-image-viewer');
        const restoreBtn = document.getElementById('restore-sim-btn');

        simWrapper.classList.add('hidden');
        mediaWrapper.classList.remove('hidden');
        restoreBtn.classList.remove('hidden');

        if (file.type.startsWith('video/')) {
          imgEl.classList.add('hidden');
          imgEl.removeAttribute('src');
          videoEl.src = dataUrl;
          videoEl.classList.remove('hidden');
          videoEl.play();
          showToast('Video embedded! Click "Download HTML" to save it in your page.');
        } else {
          videoEl.pause();
          videoEl.classList.add('hidden');
          videoEl.removeAttribute('src');
          imgEl.src = dataUrl;
          imgEl.classList.remove('hidden');
          showToast('Screenshot embedded! Click "Download HTML" to save it in your page.');
        }
      };
      reader.readAsDataURL(file);
      event.target.value = '';
    }

    function restoreInteractiveSimulation() {
      const simWrapper = document.getElementById('interactive-cad-wrapper');
      const mediaWrapper = document.getElementById('custom-media-wrapper');
      const videoEl = document.getElementById('custom-video-player');
      const imgEl = document.getElementById('custom-image-viewer');
      const restoreBtn = document.getElementById('restore-sim-btn');

      videoEl.pause();
      videoEl.classList.add('hidden');
      imgEl.classList.add('hidden');
      mediaWrapper.classList.add('hidden');
      restoreBtn.classList.add('hidden');
      simWrapper.classList.remove('hidden');
      resizeCanvas();
      showToast('Restored interactive 3D kinematic simulation.');
    }

    function downloadStandaloneHTML() {
      const clone = document.documentElement.cloneNode(true);
      const clonedToast = clone.querySelector('#toast');
      if (clonedToast) {
        clonedToast.classList.add('translate-y-20', 'opacity-0');
      }

      const htmlOutput = '<!DOCTYPE html>\n' + clone.outerHTML;
      const blob = new Blob([htmlOutput], { type: 'text/html;charset=utf-8' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = 'index.html';
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      showToast('Downloaded standalone index.html ready for GitHub Pages!');
    }

    // =========================================================
    // 3. 3D-ISOMETRIC KINEMATIC REPLICA OF ONSHAPE STIRLING ENGINE
    // =========================================================
    const canvas = document.getElementById('stirling-canvas');
    const ctx = canvas.getContext('2d');

    let isRunning = true;
    let crankDeg = 4.8; // Starts at 4.8 deg matching Onshape frame 00:00
    let degPerFrame = 0.9;

    function togglePlayPause() {
      isRunning = !isRunning;
      document.getElementById('play-pause-icon').textContent = isRunning ? '❚❚' : '▶';
      document.getElementById('play-pause-label').textContent = isRunning ? 'Pause' : 'Play';
    }

    function updateAnimationSpeed(val) {
      degPerFrame = (val / 45) * 0.9;
      document.getElementById('rpm-readout').textContent = `${val} RPM`;
    }

    function resizeCanvas() {
      if (!canvas) return;
      const rect = canvas.parentElement.getBoundingClientRect();
      const dpr = Math.min(window.devicePixelRatio || 1, 2);
      canvas.width = rect.width * dpr;
      canvas.height = rect.height * dpr;
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
      drawAssembly(crankDeg);
    }

    // Isometric projection helper: maps 3D (x, y, z) to 2D canvas coordinates
    // x = right-down, y = back-right (depth), z = vertical up
    function isoProject(x, y, z, originX, originY, scale) {
      const cos30 = 0.866025;
      const sin30 = 0.5;
      const sx = originX + (x - y) * cos30 * scale;
      const sy = originY + (x + y) * sin30 * scale - z * scale;
      return { x: sx, y: sy };
    }

    // Draw an isometric horizontal disc / cylinder cap
    function drawIsoDisc(cx, cy, cz, radius, height, topColor, sideColor, strokeColor, originX, originY, scale) {
      const rx = radius * 0.866025 * 1.15 * scale;
      const ry = radius * 0.5 * 1.15 * scale;
      const topCenter = isoProject(cx, cy, cz + height, originX, originY, scale);
      const botCenter = isoProject(cx, cy, cz, originX, originY, scale);

      if (height > 0) {
        ctx.beginPath();
        ctx.ellipse(botCenter.x, botCenter.y, rx, ry, 0, 0, Math.PI);
        ctx.lineTo(topCenter.x - rx, topCenter.y);
        ctx.ellipse(topCenter.x, topCenter.y, rx, ry, 0, Math.PI, 0, true);
        ctx.closePath();
        ctx.fillStyle = sideColor;
        ctx.fill();
        if (strokeColor) {
          ctx.strokeStyle = strokeColor;
          ctx.lineWidth = 1.2;
          ctx.stroke();
        }
      }

      ctx.beginPath();
      ctx.ellipse(topCenter.x, topCenter.y, rx, ry, 0, 0, Math.PI * 2);
      ctx.fillStyle = topColor;
      ctx.fill();
      if (strokeColor) {
        ctx.strokeStyle = strokeColor;
        ctx.lineWidth = 1.2;
        ctx.stroke();
      }
    }

    function drawAssembly(angleDegrees) {
      if (!canvas) return;
      const w = canvas.width / (Math.min(window.devicePixelRatio || 1, 2));
      const h = canvas.height / (Math.min(window.devicePixelRatio || 1, 2));
      ctx.clearRect(0, 0, w, h);

      // Responsive scale & origin centering
      const scale = Math.min(w / 460, h / 340);
      const originX = w * 0.50;
      const originY = h * 0.76;

      // Subtle isometric floor grid shadow under engine
      const shadowCenter = isoProject(0, 0, -6, originX, originY, scale);
      ctx.beginPath();
      ctx.ellipse(shadowCenter.x, shadowCenter.y, 128 * scale, 66 * scale, 0, 0, Math.PI * 2);
      ctx.fillStyle = 'rgba(15, 23, 42, 0.06)';
      ctx.fill();

      // Kinematics (Revolute 1 = 0..360 deg)
      const theta = (angleDegrees * Math.PI) / 180;
      // Displacer leads Power Piston by 90 degrees
      const dispLift = 11 * Math.sin(theta);         // Vertical oscillation inside lower chamber
      const powerLift = 13 * Math.sin(theta - Math.PI / 2); // Reciprocating power piston

      // 1. DARK FEET & CIRCULAR BLUE BASE RING (#3b6ea5)
      const footAngles = [0.4, 2.0, 3.6, 5.2];
      footAngles.forEach(a => {
        const fx = 86 * Math.cos(a);
        const fy = 86 * Math.sin(a);
        drawIsoDisc(fx, fy, -6, 9, 6, '#334155', '#1e293b', '#0f172a', originX, originY, scale);
      });

      // Blue base ring
      drawIsoDisc(0, 0, 0, 102, 11, '#4b83bf', '#3b6ea5', '#274c77', originX, originY, scale);
      // Inner recessed base ring cutout
      drawIsoDisc(0, 0, 11.2, 84, 0, '#cbd5e1', '#94a3b8', '#475569', originX, originY, scale);

      // 2. LOWER BRASS/GOLD CHAMBER PLATE (#d4a359)
      drawIsoDisc(0, 0, 12, 92, 6, '#e2b66d', '#c59246', '#7c5821', originX, originY, scale);

      // Back 2 vertical tie-rods / standoffs (behind displacer)
      const postRadius = 82;
      const postAngles = [Math.PI * 0.78, Math.PI * 1.25, Math.PI * 0.22, -Math.PI * 0.28];
      [postAngles[0], postAngles[1]].forEach(pa => {
        const px = postRadius * Math.cos(pa);
        const py = postRadius * Math.sin(pa);
        drawIsoDisc(px, py, 18, 3.2, 54, '#475569', '#334155', '#1e293b', originX, originY, scale);
      });

      // 3. INTERNAL COPPER/GOLD FOAM DISPLACER PISTON (Moves vertically inside transparent chamber)
      const dispZ = 33 + dispLift;
      drawIsoDisc(0, 0, dispZ, 76, 17, '#d99b52', '#b87632', '#784718', originX, originY, scale);

      // 4. TRANSPARENT ACRYLIC DISPLACER CYLINDER WALL
      const cylBot = isoProject(0, 0, 18, originX, originY, scale);
      const cylTop = isoProject(0, 0, 72, originX, originY, scale);
      const cylRx = 86 * 0.866025 * 1.15 * scale;
      const cylRy = 86 * 0.5 * 1.15 * scale;

      ctx.beginPath();
      ctx.ellipse(cylBot.x, cylBot.y, cylRx, cylRy, 0, 0, Math.PI);
      ctx.lineTo(cylTop.x - cylRx, cylTop.y);
      ctx.ellipse(cylTop.x, cylTop.y, cylRx, cylRy, 0, Math.PI, 0, true);
      ctx.closePath();
      ctx.fillStyle = 'rgba(224, 242, 254, 0.24)';
      ctx.fill();
      ctx.strokeStyle = 'rgba(148, 163, 184, 0.75)';
      ctx.lineWidth = 1.4;
      ctx.stroke();

      // Front 2 vertical tie-rods / standoffs
      [postAngles[2], postAngles[3]].forEach(pa => {
        const px = postRadius * Math.cos(pa);
        const py = postRadius * Math.sin(pa);
        drawIsoDisc(px, py, 18, 3.2, 54, '#475569', '#334155', '#1e293b', originX, originY, scale);
      });

      // 5. TOP BRASS/GOLD CHAMBER PLATE (#d4a359)
      drawIsoDisc(0, 0, 72, 92, 6, '#e5ba73', '#c99649', '#7c5821', originX, originY, scale);

      // Brass central gland bushing for displacer rod
      drawIsoDisc(0, 0, 78, 8, 9, '#d4a359', '#b08038', '#5c4016', originX, originY, scale);

      // 6. TALL DARK VERTICAL SUPPORT COLUMN STANDARD (Rear-Left side supporting crankshaft)
      const colX = -32;
      const colY = 36;
      const colBase = isoProject(colX, colY, 78, originX, originY, scale);
      const colTop = isoProject(colX, colY, 198, originX, originY, scale);

      // Support pillar body
      ctx.beginPath();
      ctx.moveTo(colBase.x - 10 * scale, colBase.y);
      ctx.lineTo(colTop.x - 8 * scale, colTop.y);
      ctx.lineTo(colTop.x + 8 * scale, colTop.y);
      ctx.lineTo(colBase.x + 10 * scale, colBase.y);
      ctx.closePath();
      ctx.fillStyle = '#334155';
      ctx.fill();
      ctx.strokeStyle = '#0f172a';
      ctx.lineWidth = 1.4;
      ctx.stroke();

      // Upper bearing pillow block
      drawIsoDisc(colX, colY, 188, 13, 16, '#475569', '#1e293b', '#0f172a', originX, originY, scale);

      // 7. SMALL SILVER VERTICAL POWER CYLINDER (Front-Right on Top Brass Plate)
      const powX = 36;
      const powY = -28;
      // Power cylinder mounting flange
      drawIsoDisc(powX, powY, 78, 19, 4, '#cbd5e1', '#94a3b8', '#475569', originX, originY, scale);
      // Power cylinder barrel
      drawIsoDisc(powX, powY, 82, 15, 38, '#e2e8f0', '#94a3b8', '#475569', originX, originY, scale);
      // Inner cylinder bore opening
      drawIsoDisc(powX, powY, 120.2, 11.5, 0, '#334155', '#1e293b', '#475569', originX, originY, scale);

      // Reciprocating Silver Power Piston inside/above cylinder
      const pistonZ = 114 + powerLift;
      drawIsoDisc(powX, powY, pistonZ, 11, 16, '#f1f5f9', '#cbd5e1', '#334155', originX, originY, scale);

      // 8. CRANKSHAFT & CONNECTING RODS (CON-ROD REAR + DISPLACER ROD)
      const shaftZ = 196;
      const shaftStart = isoProject(colX, colY, shaftZ, originX, originY, scale);
      const crank1Center = isoProject(0, 0, shaftZ, originX, originY, scale);
      const crank2Center = isoProject(powX, powY, shaftZ, originX, originY, scale);

      // Crankpin positions orbiting crankshaft axis
      const crankR = 13;
      const dispPinY = crankR * Math.cos(theta);
      const dispPinZ = shaftZ + crankR * Math.sin(theta);
      const dispPinPt = isoProject(0, dispPinY, dispPinZ, originX, originY, scale);

      const powPinY = crankR * Math.cos(theta - Math.PI / 2);
      const powPinZ = shaftZ + crankR * Math.sin(theta - Math.PI / 2);
      const powPinPt = isoProject(powX, powPinY, powPinZ, originX, originY, scale);

      // Central Displacer Rod (displacer rod<1>) from displacer top up to crankpin 1
      const dispRodBot = isoProject(0, 0, dispZ + 17, originX, originY, scale);
      ctx.beginPath();
      ctx.moveTo(dispRodBot.x, dispRodBot.y);
      ctx.lineTo(dispPinPt.x, dispPinPt.y);
      ctx.strokeStyle = '#64748b';
      ctx.lineWidth = 3.2 * scale;
      ctx.lineCap = 'round';
      ctx.stroke();

      // Power Piston Connecting Rod (CON-ROD REAR) from power piston wrist pin to crankpin 2
      const powWristPt = isoProject(powX, 0, pistonZ + 14, originX, originY, scale);
      ctx.beginPath();
      ctx.moveTo(powWristPt.x, powWristPt.y);
      ctx.lineTo(powPinPt.x, powPinPt.y);
      ctx.strokeStyle = '#94a3b8';
      ctx.lineWidth = 4.2 * scale;
      ctx.lineCap = 'round';
      ctx.stroke();
      ctx.strokeStyle = '#334155';
      ctx.lineWidth = 1.2 * scale;
      ctx.stroke();

      // Main Steel Crankshaft & Crank Webs
      ctx.beginPath();
      ctx.moveTo(shaftStart.x, shaftStart.y);
      ctx.lineTo(crank1Center.x, crank1Center.y);
      ctx.lineTo(dispPinPt.x, dispPinPt.y);
      ctx.moveTo(crank1Center.x, crank1Center.y);
      ctx.lineTo(crank2Center.x, crank2Center.y);
      ctx.lineTo(powPinPt.x, powPinPt.y);
      ctx.strokeStyle = '#475569';
      ctx.lineWidth = 4.5 * scale;
      ctx.stroke();

      // Crankpin hubs
      [dispPinPt, powPinPt].forEach(pt => {
        ctx.beginPath();
        ctx.arc(pt.x, pt.y, 3.6 * scale, 0, Math.PI * 2);
        ctx.fillStyle = '#e2e8f0';
        ctx.fill();
        ctx.strokeStyle = '#0f172a';
        ctx.lineWidth = 1.2;
        ctx.stroke();
      });

      // 9. LARGE VIBRANT GREEN 6-SPOKE FLYWHEEL (#389e34) WITH DARK RIM
      // Mounted on the left side of the crankshaft (x = -46)
      const fwX = -46;
      const fwY = 36;
      const fwZ = shaftZ;
      const fwRadius = 68;
      const fwThickness = 9;

      // Helper to get point on flywheel circle in YZ plane at depth offset dx
      function fwPoint(dx, r, ang) {
        return isoProject(fwX + dx, fwY + r * Math.cos(ang), fwZ + r * Math.sin(ang), originX, originY, scale);
      }

      // Draw flywheel dark outer rim depth (extruded ring)
      const segs = 48;
      ctx.beginPath();
      for (let i = 0; i <= segs; i++) {
        const a = (i / segs) * Math.PI * 2;
        const p = fwPoint(-fwThickness, fwRadius, a);
        if (i === 0) ctx.moveTo(p.x, p.y);
        else ctx.lineTo(p.x, p.y);
      }
      ctx.strokeStyle = '#1e293b';
      ctx.lineWidth = 7 * scale;
      ctx.stroke();

      // Draw 6 rotating green spokes
      for (let s = 0; s < 6; s++) {
        const spokeAngle = theta + (s * Math.PI) / 3;
        const pInner = fwPoint(-2, 12, spokeAngle);
        const pOuter = fwPoint(-2, fwRadius - 5, spokeAngle);
        ctx.beginPath();
        ctx.moveTo(pInner.x, pInner.y);
        ctx.lineTo(pOuter.x, pOuter.y);
        ctx.strokeStyle = '#389e34';
        ctx.lineWidth = 6.5 * scale;
        ctx.lineCap = 'round';
        ctx.stroke();
        ctx.strokeStyle = '#1e5c1b';
        ctx.lineWidth = 1.2 * scale;
        ctx.stroke();
      }

      // Draw front green flywheel rim face
      ctx.beginPath();
      for (let i = 0; i <= segs; i++) {
        const a = (i / segs) * Math.PI * 2;
        const p = fwPoint(0, fwRadius, a);
        if (i === 0) ctx.moveTo(p.x, p.y);
        else ctx.lineTo(p.x, p.y);
      }
      ctx.strokeStyle = '#389e34';
      ctx.lineWidth = 7.5 * scale;
      ctx.stroke();

      // Crisp dark outer tire edge
      ctx.beginPath();
      for (let i = 0; i <= segs; i++) {
        const a = (i / segs) * Math.PI * 2;
        const p = fwPoint(0, fwRadius + 3.5, a);
        if (i === 0) ctx.moveTo(p.x, p.y);
        else ctx.lineTo(p.x, p.y);
      }
      ctx.strokeStyle = '#1e293b';
      ctx.lineWidth = 2 * scale;
      ctx.stroke();

      // Central Green Flywheel Hub & Metallic Axle Nut
      const hubCenter = isoProject(fwX + 1, fwY, fwZ, originX, originY, scale);
      ctx.beginPath();
      ctx.ellipse(hubCenter.x, hubCenter.y, 11 * scale, 14 * scale, -0.35, 0, Math.PI * 2);
      ctx.fillStyle = '#389e34';
      ctx.fill();
      ctx.strokeStyle = '#14532d';
      ctx.lineWidth = 1.5;
      ctx.stroke();

      ctx.beginPath();
      ctx.ellipse(hubCenter.x, hubCenter.y, 4.5 * scale, 6 * scale, -0.35, 0, Math.PI * 2);
      ctx.fillStyle = '#cbd5e1';
      ctx.fill();
      ctx.strokeStyle = '#0f172a';
      ctx.lineWidth = 1.2;
      ctx.stroke();

      // Update live Onshape angle telemetry readouts
      const formattedDeg = `${angleDegrees.toFixed(1)} deg`;
      const telEl = document.getElementById('telemetry-angle');
      const mobEl = document.getElementById('mobile-angle-badge');
      if (telEl) telEl.textContent = formattedDeg;
      if (mobEl) mobEl.textContent = `${angleDegrees.toFixed(1)}°`;
    }

    function animate() {
      if (isRunning) {
        crankDeg = (crankDeg + degPerFrame) % 360;
        drawAssembly(crankDeg);
      }
      requestAnimationFrame(animate);
    }

    window.addEventListener('resize', resizeCanvas);

    window.onload = function() {
      resizeCanvas();
      animate();
    };
  </script>
</body>
</html>
