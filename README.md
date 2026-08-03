<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flip Clock ⏰ — README</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://code.iconify.design/3/3.1.0/iconify.min.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500&family=Playfair+Display:ital,wght@0,400;0,500;0,600;1,400&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        serif: ['Playfair Display', 'serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    }
                }
            }
        }
    </script>
    <style>
        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: #0a0a0a; }
        ::-webkit-scrollbar-thumb { background: #333; border-radius: 3px; }
        ::-webkit-scrollbar-thumb:hover { background: #555; }

        body {
            -webkit-font-smoothing: antialiased;
            -moz-osx-font-smoothing: grayscale;
            background: #0a0a0a;
            color: #e5e5e5;
        }

        .hero-gradient {
            background: radial-gradient(ellipse 80% 50% at 50% -20%, rgba(255,255,255,0.07), transparent);
        }

        .card-glow:hover {
            box-shadow: 0 0 40px rgba(255,255,255,0.03);
        }

        .screenshot-card {
            transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .screenshot-card:hover {
            transform: translateY(-6px);
            box-shadow: 0 20px 60px rgba(0,0,0,0.5), 0 0 0 1px rgba(255,255,255,0.08);
        }

        .feature-icon-box {
            transition: all 0.3s ease;
        }
        .feature-card:hover .feature-icon-box {
            background: #ffffff;
            color: #000000;
        }

        .nav-pill {
            transition: all 0.3s ease;
        }
        .nav-pill:hover {
            background: rgba(255,255,255,0.08);
            color: #ffffff;
        }
        .nav-pill.active {
            background: rgba(255,255,255,0.1);
            color: #ffffff;
        }

        .color-swatch {
            transition: transform 0.3s ease;
        }
        .color-swatch:hover {
            transform: scale(1.08);
        }

        .fade-in {
            opacity: 0;
            transform: translateY(20px);
            transition: all 0.8s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }

        .divider {
            height: 1px;
            background: linear-gradient(to right, transparent, rgba(255,255,255,0.08), transparent);
        }

        .code-block {
            background: #111111;
            border: 1px solid rgba(255,255,255,0.06);
        }

        .badge {
            transition: all 0.3s ease;
        }
        .badge:hover {
            transform: translateY(-1px);
            box-shadow: 0 4px 12px rgba(0,0,0,0.3);
        }

        .timeline-dot {
            box-shadow: 0 0 0 3px #0a0a0a, 0 0 0 5px rgba(255,255,255,0.1);
        }

        .flip-digit {
            animation: flipPulse 3s ease-in-out infinite;
        }
        @keyframes flipPulse {
            0%, 100% { opacity: 0.7; }
            50% { opacity: 1; }
        }

        .gradient-text {
            background: linear-gradient(135deg, #ffffff 0%, #a3a3a3 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .section-label {
            letter-spacing: 0.15em;
        }

        .dep-row {
            transition: background 0.2s ease;
        }
        .dep-row:hover {
            background: rgba(255,255,255,0.02);
        }
    </style>
</head>
<body class="font-sans">

    <!-- Navigation -->
    <nav id="navbar" class="fixed top-0 left-0 right-0 z-50 transition-all duration-500" style="background: rgba(10,10,10,0.7); backdrop-filter: blur(16px);">
        <div class="max-w-6xl mx-auto px-6 h-16 flex items-center justify-between">
            <a href="#hero" class="flex items-center gap-2.5 group">
                <div class="w-8 h-8 rounded-lg bg-white flex items-center justify-center transition-transform duration-300 group-hover:scale-105">
                    <span class="text-black text-sm font-bold">⏰</span>
                </div>
                <span class="text-white font-medium text-sm tracking-tight">Flip Clock</span>
            </a>
            <div class="hidden md:flex items-center gap-1">
                <a href="#about" class="nav-pill px-3 py-1.5 rounded-full text-xs text-neutral-400 font-medium">About</a>
                <a href="#features" class="nav-pill px-3 py-1.5 rounded-full text-xs text-neutral-400 font-medium">Features</a>
                <a href="#screenshots" class="nav-pill px-3 py-1.5 rounded-full text-xs text-neutral-400 font-medium">Screenshots</a>
                <a href="#tech" class="nav-pill px-3 py-1.5 rounded-full text-xs text-neutral-400 font-medium">Tech Stack</a>
                <a href="#design" class="nav-pill px-3 py-1.5 rounded-full text-xs text-neutral-400 font-medium">Design</a>
            </div>
            <a href="https://github.com/bit6byte/Flip_Clock" target="_blank" class="flex items-center gap-2 px-4 py-2 bg-white text-black rounded-full text-xs font-medium hover:bg-neutral-200 transition-colors duration-300">
                <span class="iconify" data-icon="lucide:github" data-width="14"></span>
                GitHub
            </a>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="hero" class="relative min-h-screen flex items-center justify-center hero-gradient overflow-hidden">
        <!-- Background Grid -->
        <div class="absolute inset-0 opacity-[0.03]" style="background-image: url('data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 width=%2240%22 height=%2240%22><rect width=%2240%22 height=%2240%22 fill=%22none%22 stroke=%22white%22 stroke-width=%220.5%22/></svg>'); background-size: 40px 40px;"></div>

        <!-- Floating Flip Digits Background -->
        <div class="absolute inset-0 overflow-hidden pointer-events-none">
            <div class="absolute top-[15%] left-[8%] text-[120px] font-bold text-white/[0.02] flip-digit" style="animation-delay: 0s;">0</div>
            <div class="absolute top-[20%] right-[10%] text-[180px] font-bold text-white/[0.015] flip-digit" style="animation-delay: 0.5s;">3</div>
            <div class="absolute bottom-[25%] left-[15%] text-[100px] font-bold text-white/[0.02] flip-digit" style="animation-delay: 1s;">7</div>
            <div class="absolute bottom-[20%] right-[20%] text-[140px] font-bold text-white/[0.02] flip-digit" style="animation-delay: 1.5s;">1</div>
            <div class="absolute top-[50%] left-[50%] -translate-x-1/2 -translate-y-1/2 text-[300px] font-bold text-white/[0.01] flip-digit" style="animation-delay: 2s;">:</div>
        </div>

        <div class="relative z-10 max-w-4xl mx-auto px-6 text-center">
            <!-- Badges -->
            <div class="flex items-center justify-center gap-3 mb-8 fade-in">
                <span class="badge inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full border border-white/10 text-xs font-medium text-neutral-300">
                    <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                    v1.0.0
                </span>
                <span class="badge inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full border border-white/10 text-xs font-medium text-neutral-300">
                    <span class="iconify" data-icon="logos:flutter" data-width="12"></span>
                    Flutter
                </span>
                <span class="badge inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full border border-white/10 text-xs font-medium text-neutral-300">
                    <span class="iconify" data-icon="logos:android-icon" data-width="12"></span>
                    Android
                </span>
            </div>

            <!-- Title -->
            <h1 class="text-5xl md:text-7xl lg:text-8xl font-medium tracking-tight leading-[0.95] mb-6 fade-in" style="transition-delay: 100ms;">
                <span class="gradient-text">Flip Clock</span>
            </h1>

            <!-- Subtitle -->
            <p class="text-lg md:text-xl font-light text-neutral-400 max-w-2xl mx-auto leading-relaxed mb-10 fade-in" style="transition-delay: 200ms;">
                A beautiful, feature-rich flip clock app with customizable settings and real-time battery monitoring.
            </p>

            <!-- CTA Buttons -->
            <div class="flex flex-col sm:flex-row items-center justify-center gap-4 fade-in" style="transition-delay: 300ms;">
                <a href="#features" class="group flex items-center gap-2.5 px-8 py-3.5 bg-white text-black rounded-full text-sm font-medium hover:bg-neutral-200 transition-all duration-300">
                    Explore Features
                    <span class="iconify transition-transform duration-300 group-hover:translate-x-1" data-icon="lucide:arrow-down" data-width="16"></span>
                </a>
                <a href="https://github.com/bit6byte/Flip_Clock" target="_blank" class="group flex items-center gap-2.5 px-8 py-3.5 border border-white/10 rounded-full text-sm font-medium text-neutral-300 hover:border-white/25 hover:text-white transition-all duration-300">
                    <span class="iconify" data-icon="lucide:github" data-width="16"></span>
                    View Source
                </a>
            </div>

            <!-- Tech Pills -->
            <div class="flex flex-wrap items-center justify-center gap-2 mt-14 fade-in" style="transition-delay: 400ms;">
                <span class="px-3 py-1 rounded-full bg-white/[0.04] text-[11px] text-neutral-500 font-mono">Dart</span>
                <span class="px-3 py-1 rounded-full bg-white/[0.04] text-[11px] text-neutral-500 font-mono">Provider</span>
                <span class="px-3 py-1 rounded-full bg-white/[0.04] text-[11px] text-neutral-500 font-mono">Battery Plus</span>
                <span class="px-3 py-1 rounded-full bg-white/[0.04] text-[11px] text-neutral-500 font-mono">Wakelock Plus</span>
                <span class="px-3 py-1 rounded-full bg-white/[0.04] text-[11px] text-neutral-500 font-mono">ScreenUtil</span>
            </div>
        </div>

        <!-- Scroll Indicator -->
        <div class="absolute bottom-10 left-1/2 -translate-x-1/2 flex flex-col items-center gap-2 fade-in" style="transition-delay: 600ms;">
            <span class="text-[10px] text-neutral-600 uppercase tracking-widest">Scroll</span>
            <div class="w-5 h-8 rounded-full border border-white/10 flex justify-center pt-1.5">
                <div class="w-1 h-2 rounded-full bg-white/30 animate-bounce"></div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-24 md:py-32">
        <div class="max-w-6xl mx-auto px-6">
            <div class="divider mb-20"></div>

            <div class="grid md:grid-cols-2 gap-16 items-center">
                <div>
                    <span class="section-label text-[10px] font-semibold uppercase text-neutral-600 mb-4 block">About the App</span>
                    <h2 class="text-3xl md:text-4xl font-medium tracking-tight text-white mb-6 leading-tight">
                        Time, reimagined<br>
                        <span class="text-neutral-500">with elegance.</span>
                    </h2>
                    <p class="text-sm font-light text-neutral-400 leading-relaxed mb-8">
                        Flip Clock is a beautifully designed Android application that displays time in an elegant flip clock format. Built with Flutter, it features smooth animations, real-time battery monitoring, and various customization options to enhance your experience.
                    </p>
                    <div class="flex flex-wrap gap-3">
                        <div class="flex items-center gap-2 px-3 py-2 rounded-lg bg-white/[0.03] border border-white/5">
                            <span class="iconify text-neutral-500" data-icon="lucide:palette" data-width="14"></span>
                            <span class="text-xs text-neutral-400">Beautiful Animations</span>
                        </div>
                        <div class="flex items-center gap-2 px-3 py-2 rounded-lg bg-white/[0.03] border border-white/5">
                            <span class="iconify text-neutral-500" data-icon="lucide:battery-charging" data-width="14"></span>
                            <span class="text-xs text-neutral-400">Battery Monitor</span>
                        </div>
                        <div class="flex items-center gap-2 px-3 py-2 rounded-lg bg-white/[0.03] border border-white/5">
                            <span class="iconify text-neutral-500" data-icon="lucide:settings" data-width="14"></span>
                            <span class="text-xs text-neutral-400">Customizable</span>
                        </div>
                        <div class="flex items-center gap-2 px-3 py-2 rounded-lg bg-white/[0.03] border border-white/5">
                            <span class="iconify text-neutral-500" data-icon="lucide:smartphone" data-width="14"></span>
                            <span class="text-xs text-neutral-400">Responsive</span>
                        </div>
                    </div>
                </div>
                <div class="relative">
                    <div class="aspect-[4/3] rounded-2xl overflow-hidden border border-white/5 screenshot-card">
                        <img src="vertical.PNG" alt="Flip Clock Portrait" class="w-full h-full object-cover">
                    </div>
                    <!-- Floating Badge -->
                    <div class="absolute -bottom-4 -left-4 md:-left-6 px-4 py-3 rounded-xl bg-white/[0.05] border border-white/10 backdrop-blur-sm">
                        <div class="flex items-center gap-2">
                            <div class="w-8 h-8 rounded-lg bg-white/10 flex items-center justify-center">
                                <span class="iconify text-white" data-icon="lucide:zap" data-width="16"></span>
                            </div>
                            <div>
                                <div class="text-xs font-medium text-white">Flutter Powered</div>
                                <div class="text-[10px] text-neutral-500">60fps Animations</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Features Section -->
    <section id="features" class="py-24 md:py-32">
        <div class="max-w-6xl mx-auto px-6">
            <div class="divider mb-20"></div>

            <div class="text-center mb-16">
                <span class="section-label text-[10px] font-semibold uppercase text-neutral-600 mb-4 block">Features</span>
                <h2 class="text-3xl md:text-4xl font-medium tracking-tight text-white mb-4">
                    Everything you need.
                </h2>
                <p class="text-sm font-light text-neutral-500 max-w-lg mx-auto">
                    Packed with features that make timekeeping a delightful experience.
                </p>
            </div>

            <!-- Feature Cards Grid -->
            <div class="grid md:grid-cols-3 gap-4 mb-4">
                <!-- Flip Clock Display -->
                <div class="feature-card group p-6 rounded-2xl border border-white/5 hover:border-white/10 card-glow transition-all duration-500 bg-white/[0.01]">
                    <div class="feature-icon-box w-10 h-10 rounded-xl bg-white/5 border border-white/10 flex items-center justify-center mb-5">
                        <span class="iconify text-neutral-400" data-icon="lucide:clock" data-width="20"></span>
                    </div>
                    <h3 class="text-base font-medium text-white mb-3">Flip Clock Display</h3>
                    <ul class="space-y-2">
                        <li class="flex items-start gap-2 text-xs text-neutral-500 leading-relaxed">
                            <span class="iconify mt-0.5 shrink-0 text-neutral-600" data-icon="lucide:check" data-width="12"></span>
                            12-hour format with AM/PM
                        </li>
                        <li class="flex items-start gap-2 text-xs text-neutral-500 leading-relaxed">
                            <span class="iconify mt-0.5 shrink-0 text-neutral-600" data-icon="lucide:check" data-width="12"></span>
                            Real-time seconds display
                        </li>
                        <li class="flex items-start gap-2 text-xs text-neutral-500 leading-relaxed">
                            <span class="iconify mt-0.5 shrink-0 text-neutral-600" data-icon="lucide:check" data-width="12"></span>
                            DD/MM/YYYY date format
                        </li>
                        <li class="flex items-start gap-2 text-xs text-neutral-500 leading-relaxed">
                            <span class="iconify mt-0.5 shrink-0 text-neutral-600" data-icon="lucide:check" data-width="12"></span>
                            Smooth flip animations
                        </li>
                        <li class="flex items-start gap-2 text-xs text-neutral-500 leading-relaxed">
                            <span class="iconify mt-0.5 shrink-0 text-neutral-600" data-icon="lucide:check" data-width="12"></span>
                            Split line effect
                        </li>
                    </ul>
                </div>

                <!-- Battery Monitoring -->
                <div class="feature-card group p-6 rounded-2xl border border-white/5 hover:border-white/10 card-glow transition-all duration-500 bg-white/[0.01]">
                    <div class="feature-icon-box w-10 h-10 rounded-xl bg-white/5 border border-white/10 flex items-center justify-center mb-5">
                        <span class="iconify text-neutral-400" data-icon="lucide:battery-charging" data-width="20"></span>
                    </div>
                    <h3 class="text-base font-medium text-white mb-3">Battery Monitoring</h3>
                    <ul class="space-y-2">
                        <li class="flex items-start gap-2 text-xs text-neutral-500 leading-relaxed">
                            <span class="iconify mt-0.5 shrink-0 text-neutral-600" data-icon="lucide:check" data-width="12"></span>
                            Real-time level percentage
                        </li>
                        <li class="flex items-start gap-2 text-xs text-neutral-500 leading-relaxed">
                            <span class="iconify mt-0.5 shrink-0 text-neutral-600" data-icon="lucide:check" data-width="12"></span>
                            6 dynamic battery icons
                        </li>
                        <li class="flex items-start gap-2 text-xs text-neutral-500 leading-relaxed">
                            <span class="w-2 h-2 rounded-full bg-emerald-400 mt-1 shrink-0"></span>
                            Green — Charging
                        </li>
                        <li class="flex items-start gap-2 text-xs text-neutral-500 leading-relaxed">
                            <span class="w-2 h-2 rounded-full bg-red-400 mt-1 shrink-0"></span>
                            Red — Low battery (≤20%)
                        </li>
                        <li class="flex items-start gap-2 text-xs text-neutral-500 leading-relaxed">
                            <span class="w-2 h-2 rounded-full bg-neutral-400 mt-1 shrink-0"></span>
                            Gray — Normal
                        </li>
                    </ul>
                </div>

                <!-- Display Controls -->
                <div class="feature-card group p-6 rounded-2xl border border-white/5 hover:border-white/10 card-glow transition-all duration-500 bg-white/[0.01]">
                    <div class="feature-icon-box w-10 h-10 rounded-xl bg-white/5 border border-white/10 flex items-center justify-center mb-5">
                        <span class="iconify text-neutral-400" data-icon="lucide:monitor" data-width="20"></span>
                    </div>
                    <h3 class="text-base font-medium text-white mb-3">Display Controls</h3>
                    <ul class="space-y-2">
                        <li class="flex items-start gap-2 text-xs text-neutral-500 leading-relaxed">
                            <span class="iconify mt-0.5 shrink-0 text-neutral-600" data-icon="lucide:check" data-width="12"></span>
                            Immersive sticky fullscreen
                        </li>
                        <li class="flex items-start gap-2 text-xs text-neutral-500 leading-relaxed">
                            <span class="iconify mt-0.5 shrink-0 text-neutral-600" data-icon="lucide:check" data-width="12"></span>
                            Landscape mode toggle
                        </li>
                        <li class="flex items-start gap-2 text-xs text-neutral-500 leading-relaxed">
                            <span class="iconify mt-0.5 shrink-0 text-neutral-600" data-icon="lucide:check" data-width="12"></span>
                            Keep screen on (wakelock)
                        </li>
                        <li class="flex items-start gap-2 text-xs text-neutral-500 leading-relaxed">
                            <span class="iconify mt-0.5 shrink-0 text-neutral-600" data-icon="lucide:check" data-width="12"></span>
                            Tap-to-toggle fullscreen
                        </li>
                        <li class="flex items-start gap-2 text-xs text-neutral-500 leading-relaxed">
                            <span class="iconify mt-0.5 shrink-0 text-neutral-600" data-icon="lucide:check" data-width="12"></span>
                            Split screen supported
                        </li>
                    </ul>
                </div>
            </div>

            <!-- Second Row -->
            <div class="grid md:grid-cols-2 gap-4">
                <!-- Settings -->
                <div class="feature-card group p-6 rounded-2xl border border-white/5 hover:border-white/10 card-glow transition-all duration-500 bg-white/[0.01]">
                    <div class="flex items-start gap-5">
                        <div class="feature-icon-box w-10 h-10 rounded-xl bg-white/5 border border-white/10 flex items-center justify-center shrink-0">
                            <span class="iconify text-neutral-400" data-icon="lucide:settings" data-width="20"></span>
                        </div>
                        <div>
                            <h3 class="text-base font-medium text-white mb-3">Settings Screen</h3>
                            <div class="grid grid-cols-2 gap-2">
                                <div class="flex items-center gap-2 text-xs text-neutral-500">
                                    <span class="iconify text-neutral-600" data-icon="lucide:info" data-width="12"></span>
                                    App info & version
                                </div>
                                <div class="flex items-center gap-2 text-xs text-neutral-500">
                                    <span class="iconify text-neutral-600" data-icon="lucide:user" data-width="12"></span>
                                    Developer details
                                </div>
                                <div class="flex items-center gap-2 text-xs text-neutral-500">
                                    <span class="iconify text-neutral-600" data-icon="lucide:shield" data-width="12"></span>
                                    Privacy policy
                                </div>
                                <div class="flex items-center gap-2 text-xs text-neutral-500">
                                    <span class="iconify text-neutral-600" data-icon="lucide:toggle-right" data-width="12"></span>
                                    Display toggles
                                </div>
                                <div class="flex items-center gap-2 text-xs text-neutral-500">
                                    <span class="iconify text-neutral-600" data-icon="lucide:battery" data-width="12"></span>
                                    Battery settings
                                </div>
                                <div class="flex items-center gap-2 text-xs text-neutral-500">
                                    <span class="iconify text-neutral-600" data-icon="lucide:sun" data-width="12"></span>
                                    Screen settings
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Navigation -->
                <div class="feature-card group p-6 rounded-2xl border border-white/5 hover:border-white/10 card-glow transition-all duration-500 bg-white/[0.01]">
                    <div class="flex items-start gap-5">
                        <div class="feature-icon-box w-10 h-10 rounded-xl bg-white/5 border border-white/10 flex items-center justify-center shrink-0">
                            <span class="iconify text-neutral-400" data-icon="lucide:navigation" data-width="20"></span>
                        </div>
                        <div>
                            <h3 class="text-base font-medium text-white mb-3">Navigation Controls</h3>
                            <p class="text-xs text-neutral-500 mb-3">Easy-to-use bottom navigation with tooltips:</p>
                            <div class="flex flex-wrap gap-2">
                                <span class="px-2.5 py-1 rounded-md bg-white/[0.04] text-[11px] text-neutral-400 font-mono">Fullscreen</span>
                                <span class="px-2.5 py-1 rounded-md bg-white/[0.04] text-[11px] text-neutral-400 font-mono">Rotate</span>
                                <span class="px-2.5 py-1 rounded-md bg-white/[0.04] text-[11px] text-neutral-400 font-mono">Battery</span>
                                <span class="px-2.5 py-1 rounded-md bg-white/[0.04] text-[11px] text-neutral-400 font-mono">Wakelock</span>
                                <span class="px-2.5 py-1 rounded-md bg-white/[0.04] text-[11px] text-neutral-400 font-mono">Settings</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Screenshots Section -->
    <section id="screenshots" class="py-24 md:py-32">
        <div class="max-w-6xl mx-auto px-6">
            <div class="divider mb-20"></div>

            <div class="text-center mb-16">
                <span class="section-label text-[10px] font-semibold uppercase text-neutral-600 mb-4 block">Screenshots</span>
                <h2 class="text-3xl md:text-4xl font-medium tracking-tight text-white mb-4">
                    See it in action.
                </h2>
                <p class="text-sm font-light text-neutral-500 max-w-lg mx-auto">
                    Clean, immersive interfaces that look stunning on any screen.
                </p>
            </div>

            <!-- Portrait Screenshots -->
            <div class="mb-12">
                <div class="flex items-center gap-3 mb-6">
                    <span class="iconify text-neutral-600" data-icon="lucide:smartphone" data-width="16"></span>
                    <span class="text-xs font-medium text-neutral-400 uppercase tracking-wider">Portrait Mode</span>
                </div>
                <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
                    <div class="screenshot-card rounded-2xl overflow-hidden border border-white/5 aspect-[9/16]">
                        <img src="vertical.PNG" alt="Portrait Mode 1" class="w-full h-full object-cover">
                    </div>
                    <div class="screenshot-card rounded-2xl overflow-hidden border border-white/5 aspect-[9/16]">
                        <img src="vertical_1.PNG" alt="Portrait Mode 2" class="w-full h-full object-cover">
                    </div>
                    <div class="hidden md:block screenshot-card rounded-2xl overflow-hidden border border-white/5 aspect-[9/16]">
                        <img src="settings.PNG" alt="Settings Screen" class="w-full h-full object-cover">
                    </div>
                </div>
            </div>

            <!-- Landscape Screenshot -->
            <div class="mb-12">
                <div class="flex items-center gap-3 mb-6">
                    <span class="iconify text-neutral-600" data-icon="lucide:monitor" data-width="16"></span>
                    <span class="text-xs font-medium text-neutral-400 uppercase tracking-wider">Landscape Mode</span>
                </div>
                <div class="screenshot-card rounded-2xl overflow-hidden border border-white/5">
                    <img src="horizontal.PNG" alt="Landscape Mode" class="w-full h-auto object-cover">
                </div>
            </div>

            <!-- Mobile-only Settings -->
            <div class="md:hidden">
                <div class="flex items-center gap-3 mb-6">
                    <span class="iconify text-neutral-600" data-icon="lucide:settings" data-width="16"></span>
                    <span class="text-xs font-medium text-neutral-400 uppercase tracking-wider">Settings</span>
                </div>
                <div class="screenshot-card rounded-2xl overflow-hidden border border-white/5 aspect-[9/16] max-w-[200px] mx-auto">
                    <img src="settings.PNG" alt="Settings Screen" class="w-full h-full object-cover">
                </div>
            </div>
        </div>
    </section>

    <!-- Tech Stack Section -->
    <section id="tech" class="py-24 md:py-32">
        <div class="max-w-6xl mx-auto px-6">
            <div class="divider mb-20"></div>

            <div class="text-center mb-16">
                <span class="section-label text-[10px] font-semibold uppercase text-neutral-600 mb-4 block">Tech Stack</span>
                <h2 class="text-3xl md:text-4xl font-medium tracking-tight text-white mb-4">
                    Built with precision.
                </h2>
                <p class="text-sm font-light text-neutral-500 max-w-lg mx-auto">
                    Carefully selected dependencies for performance and reliability.
                </p>
            </div>

            <!-- Core Tech -->
            <div class="grid grid-cols-2 md:grid-cols-4 gap-4 mb-12">
                <div class="p-5 rounded-2xl border border-white/5 bg-white/[0.01] text-center hover:border-white/10 transition-all duration-300">
                    <span class="iconify mx-auto mb-3 text-[#02569B]" data-icon="logos:flutter" data-width="36"></span>
                    <div class="text-sm font-medium text-white mb-1">Flutter</div>
                    <div class="text-[11px] text-neutral-500 font-mono">^3.12.2</div>
                </div>
                <div class="p-5 rounded-2xl border border-white/5 bg-white/[0.01] text-center hover:border-white/10 transition-all duration-300">
                    <span class="iconify mx-auto mb-3" data-icon="logos:dart" data-width="36"></span>
                    <div class="text-sm font-medium text-white mb-1">Dart</div>
                    <div class="text-[11px] text-neutral-500 font-mono">Language</div>
                </div>
                <div class="p-5 rounded-2xl border border-white/5 bg-white/[0.01] text-center hover:border-white/10 transition-all duration-300">
                    <span class="iconify mx-auto mb-3" data-icon="logos:android-icon" data-width="36"></span>
                    <div class="text-sm font-medium text-white mb-1">Android</div>
                    <div class="text-[11px] text-neutral-500 font-mono">API 21+</div>
                </div>
                <div class="p-5 rounded-2xl border border-white/5 bg-white/[0.01] text-center hover:border-white/10 transition-all duration-300">
                    <span class="iconify mx-auto mb-3 text-neutral-400" data-icon="lucide:box" data-width="36"></span>
                    <div class="text-sm font-medium text-white mb-1">Java/Kotlin</div>
                    <div class="text-[11px] text-neutral-500 font-mono">JVM 17</div>
                </div>
            </div>

            <!-- Dependencies Table -->
            <div class="grid md:grid-cols-3 gap-6">
                <!-- UI & Animation -->
                <div>
                    <div class="flex items-center gap-2 mb-4">
                        <span class="iconify text-neutral-500" data-icon="lucide:sparkles" data-width="14"></span>
                        <span class="text-xs font-medium text-neutral-400 uppercase tracking-wider">UI & Animation</span>
                    </div>
                    <div class="rounded-xl border border-white/5 overflow-hidden">
                        <div class="dep-row flex items-center justify-between px-4 py-3 border-b border-white/5">
                            <div>
                                <div class="text-xs font-medium text-neutral-300">flip_board</div>
                                <div class="text-[10px] text-neutral-600">Flip clock widget</div>
                            </div>
                            <span class="text-[10px] font-mono text-neutral-500">^1.0.0</span>
                        </div>
                        <div class="dep-row flex items-center justify-between px-4 py-3 border-b border-white/5">
                            <div>
                                <div class="text-xs font-medium text-neutral-300">animated_digit</div>
                                <div class="text-[10px] text-neutral-600">Digit transitions</div>
                            </div>
                            <span class="text-[10px] font-mono text-neutral-500">^3.0.0</span>
                        </div>
                        <div class="dep-row flex items-center justify-between px-4 py-3">
                            <div>
                                <div class="text-xs font-medium text-neutral-300">flutter_screenutil</div>
                                <div class="text-[10px] text-neutral-600">Responsive scaling</div>
                            </div>
                            <span class="text-[10px] font-mono text-neutral-500">^5.9.3</span>
                        </div>
                    </div>
                </div>

                <!-- State & Device -->
                <div>
                    <div class="flex items-center gap-2 mb-4">
                        <span class="iconify text-neutral-500" data-icon="lucide:cpu" data-width="14"></span>
                        <span class="text-xs font-medium text-neutral-400 uppercase tracking-wider">State & Device</span>
                    </div>
                    <div class="rounded-xl border border-white/5 overflow-hidden">
                        <div class="dep-row flex items-center justify-between px-4 py-3 border-b border-white/5">
                            <div>
                                <div class="text-xs font-medium text-neutral-300">provider</div>
                                <div class="text-[10px] text-neutral-600">State management</div>
                            </div>
                            <span class="text-[10px] font-mono text-neutral-500">^6.1.5</span>
                        </div>
                        <div class="dep-row flex items-center justify-between px-4 py-3 border-b border-white/5">
                            <div>
                                <div class="text-xs font-medium text-neutral-300">battery_plus</div>
                                <div class="text-[10px] text-neutral-600">Battery monitoring</div>
                            </div>
                            <span class="text-[10px] font-mono text-neutral-500">^7.1.1</span>
                        </div>
                        <div class="dep-row flex items-center justify-between px-4 py-3 border-b border-white/5">
                            <div>
                                <div class="text-xs font-medium text-neutral-300">wakelock_plus</div>
                                <div class="text-[10px] text-neutral-600">Keep screen on</div>
                            </div>
                            <span class="text-[10px] font-mono text-neutral-500">^1.2.0</span>
                        </div>
                        <div class="dep-row flex items-center justify-between px-4 py-3">
                            <div>
                                <div class="text-xs font-medium text-neutral-300">url_launcher</div>
                                <div class="text-[10px] text-neutral-600">Launch URLs</div>
                            </div>
                            <span class="text-[10px] font-mono text-neutral-500">^6.3.1</span>
                        </div>
                    </div>
                </div>

                <!-- Utilities -->
                <div>
                    <div class="flex items-center gap-2 mb-4">
                        <span class="iconify text-neutral-500" data-icon="lucide:wrench" data-width="14"></span>
                        <span class="text-xs font-medium text-neutral-400 uppercase tracking-wider">Utilities</span>
                    </div>
                    <div class="rounded-xl border border-white/5 overflow-hidden">
                        <div class="dep-row flex items-center justify-between px-4 py-3 border-b border-white/5">
                            <div>
                                <div class="text-xs font-medium text-neutral-300">intl</div>
                                <div class="text-[10px] text-neutral-600">i18n & date format</div>
                            </div>
                            <span class="text-[10px] font-mono text-neutral-500">^0.20.3</span>
                        </div>
                        <div class="dep-row flex items-center justify-between px-4 py-3 border-b border-white/5">
                            <div>
                                <div class="text-xs font-medium text-neutral-300">flutter_lints</div>
                                <div class="text-[10px] text-neutral-600">Code linting</div>
                            </div>
                            <span class="text-[10px] font-mono text-neutral-500">^6.0.0</span>
                        </div>
                        <div class="dep-row flex items-center justify-between px-4 py-3 border-b border-white/5">
                            <div>
                                <div class="text-xs font-medium text-neutral-300">flutter_launcher_icons</div>
                                <div class="text-[10px] text-neutral-600">App icon gen</div>
                            </div>
                            <span class="text-[10px] font-mono text-neutral-500">^0.13.1</span>
                        </div>
                        <div class="dep-row flex items-center justify-between px-4 py-3">
                            <div>
                                <div class="text-xs font-medium text-neutral-300">change_app_package_name</div>
                                <div class="text-[10px] text-neutral-600">Package rename</div>
                            </div>
                            <span class="text-[10px] font-mono text-neutral-500">^1.5.0</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Design System Section -->
    <section id="design" class="py-24 md:py-32">
        <div class="max-w-6xl mx-auto px-6">
            <div class="divider mb-20"></div>

            <div class="text-center mb-16">
                <span class="section-label text-[10px] font-semibold uppercase text-neutral-600 mb-4 block">Design System</span>
                <h2 class="text-3xl md:text-4xl font-medium tracking-tight text-white mb-4">
                    Crafted to detail.
                </h2>
                <p class="text-sm font-light text-neutral-500 max-w-lg mx-auto">
                    Every pixel is intentional. Here's the system behind the beauty.
                </p>
            </div>

            <div class="grid md:grid-cols-2 gap-6">
                <!-- Color Palette -->
                <div class="p-6 rounded-2xl border border-white/5 bg-white/[0.01]">
                    <div class="flex items-center gap-2 mb-5">
                        <span class="iconify text-neutral-500" data-icon="lucide:palette" data-width="16"></span>
                        <span class="text-sm font-medium text-white">Color Palette</span>
                    </div>
                    <div class="grid grid-cols-4 gap-3 mb-4">
                        <div class="color-swatch">
                            <div class="w-full aspect-square rounded-xl border border-white/10 mb-2" style="background: #000000;"></div>
                            <div class="text-[10px] font-mono text-neutral-500 text-center">#000000</div>
                            <div class="text-[9px] text-neutral-600 text-center">Background</div>
                        </div>
                        <div class="color-swatch">
                            <div class="w-full aspect-square rounded-xl border border-white/10 mb-2" style="background: #111111;"></div>
                            <div class="text-[10px] font-mono text-neutral-500 text-center">#111111</div>
                            <div class="text-[9px] text-neutral-600 text-center">Sub BG</div>
                        </div>
                        <div class="color-swatch">
                            <div class="w-full aspect-square rounded-xl border border-white/10 mb-2" style="background: #FFFFFF;"></div>
                            <div class="text-[10px] font-mono text-neutral-500 text-center">#FFFFFF</div>
                            <div class="text-[9px] text-neutral-600 text-center">Text</div>
                        </div>
                        <div class="color-swatch">
                            <div class="w-full aspect-square rounded-xl border border-white/10 mb-2" style="background: #9D9D9D;"></div>
                            <div class="text-[10px] font-mono text-neutral-500 text-center">#9D9D9D</div>
                            <div class="text-[9px] text-neutral-600 text-center">Sub Text</div>
                        </div>
                    </div>
                    <div class="color-swatch max-w-[25%]">
                        <div class="w-full aspect-square rounded-xl border border-white/10 mb-2" style="background: #3A3A3C;"></div>
                        <div class="text-[10px] font-mono text-neutral-500 text-center">#3A3A3C</div>
                        <div class="text-[9px] text-neutral-600 text-center">Border</div>
                    </div>
                </div>

                <!-- Typography -->
                <div class="p-6 rounded-2xl border border-white/5 bg-white/[0.01]">
                    <div class="flex items-center gap-2 mb-5">
                        <span class="iconify text-neutral-500" data-icon="lucide:type" data-width="16"></span>
                        <span class="text-sm font-medium text-white">Typography</span>
                    </div>
                    <div class="space-y-4">
                        <div class="flex items-baseline justify-between border-b border-white/5 pb-3">
                            <div>
                                <div class="text-xs text-neutral-500 mb-1">Primary Font</div>
                                <div class="text-lg font-medium text-white">TitanOne</div>
                            </div>
                            <span class="text-[10px] px-2 py-0.5 rounded bg-white/5 text-neutral-500">Custom</span>
                        </div>
                        <div class="flex items-baseline justify-between border-b border-white/5 pb-3">
                            <div>
                                <div class="text-xs text-neutral-500 mb-1">Time Display</div>
                                <div class="text-4xl font-bold text-white tracking-tight">12:45</div>
                            </div>
                            <span class="text-[10px] px-2 py-0.5 rounded bg-white/5 text-neutral-500 font-mono">210.sp</span>
                        </div>
                        <div class="flex items-baseline justify-between border-b border-white/5 pb-3">
                            <div>
                                <div class="text-xs text-neutral-500 mb-1">Secondary Text</div>
                                <div class="text-base text-neutral-400">Monday, 01/01/2026</div>
                            </div>
                            <span class="text-[10px] px-2 py-0.5 rounded bg-white/5 text-neutral-500 font-mono">22.sp</span>
                        </div>
                        <div class="flex items-baseline justify-between">
                            <div>
                                <div class="text-xs text-neutral-500 mb-1">Icon Size</div>
                                <div class="flex gap-2">
                                    <span class="iconify text-neutral-400" data-icon="lucide:sun" data-width="20"></span>
                                    <span class="iconify text-neutral-400" data-icon="lucide:moon" data-width="20"></span>
                                    <span class="iconify text-neutral-400" data-icon="lucide:battery" data-width="20"></span>
                                </div>
                            </div>
                            <span class="text-[10px] px-2 py-0.5 rounded bg-white/5 text-neutral-500 font-mono">20.sp</span>
                        </div>
                    </div>
                </div>

                <!-- Responsive Design -->
                <div class="p-6 rounded-2xl border border-white/5 bg-white/[0.01]">
                    <div class="flex items-center gap-2 mb-5">
                        <span class="iconify text-neutral-500" data-icon="lucide:layout" data-width="16"></span>
                        <span class="text-sm font-medium text-white">Responsive Design</span>
                    </div>
                    <div class="space-y-3">
                        <div class="flex items-center justify-between py-2">
                            <span class="text-xs text-neutral-400">Base Design Size</span>
                            <span class="text-xs font-mono text-neutral-500">360 × 690</span>
                        </div>
                        <div class="flex items-center justify-between py-2 border-t border-white/5">
                            <span class="text-xs text-neutral-400">Framework</span>
                            <span class="text-xs font-mono text-neutral-500">flutter_screenutil</span>
                        </div>
                        <div class="flex items-center justify-between py-2 border-t border-white/5">
                            <span class="text-xs text-neutral-400">Default Orientation</span>
                            <span class="text-xs font-mono text-neutral-500">Portrait</span>
                        </div>
                        <div class="flex items-center justify-between py-2 border-t border-white/5">
                            <span class="text-xs text-neutral-400">Split Screen</span>
                            <span class="inline-flex items-center gap-1 text-xs text-emerald-400">
                                <span class="iconify" data-icon="lucide:check-circle" data-width="12"></span>
                                Supported
                            </span>
                        </div>
                    </div>
                </div>

                <!-- Configuration -->
                <div class="p-6 rounded-2xl border border-white/5 bg-white/[0.01]">
                    <div class="flex items-center gap-2 mb-5">
                        <span class="iconify text-neutral-500" data-icon="lucide:settings-2" data-width="16"></span>
                        <span class="text-sm font-medium text-white">Configuration</span>
                    </div>
                    <div class="space-y-3">
                        <div class="flex items-center justify-between py-2">
                            <span class="text-xs text-neutral-400">Package Name</span>
                            <span class="text-[10px] font-mono text-neutral-500 bg-white/[0.03] px-2 py-0.5 rounded">com.bit6byte.flip_clock</span>
                        </div>
                        <div class="flex items-center justify-between py-2 border-t border-white/5">
                            <span class="text-xs text-neutral-400">Min SDK</span>
                            <span class="text-xs font-mono text-neutral-500">21 (Android 5.0)</span>
                        </div>
                        <div class="flex items-center justify-between py-2 border-t border-white/5">
                            <span class="text-xs text-neutral-400">Java Version</span>
                            <span class="text-xs font-mono text-neutral-500">17</span>
                        </div>
                        <div class="flex items-center justify-between py-2 border-t border-white/5">
                            <span class="text-xs text-neutral-400">Kotlin JVM</span>
                            <span class="text-xs font-mono text-neutral-500">17</span>
                        </div>
                    </div>
                    <div class="mt-5 pt-4 border-t border-white/5">
                        <div class="text-[10px] text-neutral-600 uppercase tracking-wider mb-2">Permissions</div>
                        <div class="flex flex-wrap gap-1.5">
                            <span class="px-2 py-0.5 rounded bg-white/[0.03] text-[10px] text-neutral-500">Battery Stats</span>
                            <span class="px-2 py-0.5 rounded bg-white/[0.03] text-[10px] text-neutral-500">Wake Lock</span>
                            <span class="px-2 py-0.5 rounded bg-white/[0.03] text-[10px] text-neutral-500">System UI</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Usage Section -->
    <section id="usage" class="py-24 md:py-32">
        <div class="max-w-6xl mx-auto px-6">
            <div class="divider mb-20"></div>

            <div class="text-center mb-16">
                <span class="section-label text-[10px] font-semibold uppercase text-neutral-600 mb-4 block">Usage</span>
                <h2 class="text-3xl md:text-4xl font-medium tracking-tight text-white mb-4">
                    Simple to use.
                </h2>
            </div>

            <div class="grid md:grid-cols-3 gap-6 max-w-4xl mx-auto">
                <!-- Step 1 -->
                <div class="relative text-center">
                    <div class="w-10 h-10 rounded-full border border-white/10 flex items-center justify-center mx-auto mb-4">
                        <span class="text-sm font-medium text-white">1</span>
                    </div>
                    <h3 class="text-sm font-medium text-white mb-2">Basic Controls</h3>
                    <p class="text-xs text-neutral-500 leading-relaxed">Tap clock widgets to toggle fullscreen. Use bottom navigation for quick settings.</p>
                    <!-- Connector -->
                    <div class="hidden md:block absolute top-5 left-[calc(50%+30px)] w-[calc(100%-60px)] h-px bg-gradient-to-r from-white/10 to-white/5"></div>
                </div>

                <!-- Step 2 -->
                <div class="relative text-center">
                    <div class="w-10 h-10 rounded-full border border-white/10 flex items-center justify-center mx-auto mb-4">
                        <span class="text-sm font-medium text-white">2</span>
                    </div>
                    <h3 class="text-sm font-medium text-white mb-2">Settings</h3>
                    <p class="text-xs text-neutral-500 leading-relaxed">Tap the gear icon for app info, developer details, and display toggles.</p>
                    <div class="hidden md:block absolute top-5 left-[calc(50%+30px)] w-[calc(100%-60px)] h-px bg-gradient-to-r from-white/5 to-transparent"></div>
                </div>

                <!-- Step 3 -->
                <div class="text-center">
                    <div class="w-10 h-10 rounded-full border border-white/10 flex items-center justify-center mx-auto mb-4">
                        <span class="text-sm font-medium text-white">3</span>
                    </div>
                    <h3 class="text-sm font-medium text-white mb-2">Display Modes</h3>
                    <p class="text-xs text-neutral-500 leading-relaxed">Switch between portrait, landscape, and fullscreen for the perfect view.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Developer & Support Section -->
    <section id="developer" class="py-24 md:py-32">
        <div class="max-w-6xl mx-auto px-6">
            <div class="divider mb-20"></div>

            <div class="grid md:grid-cols-2 gap-12 items-center">
                <!-- Developer Card -->
                <div class="p-8 rounded-2xl border border-white/5 bg-white/[0.01]">
                    <span class="section-label text-[10px] font-semibold uppercase text-neutral-600 mb-6 block">Developer</span>
                    <div class="flex items-center gap-4 mb-6">
                        <div class="w-16 h-16 rounded-2xl bg-white/5 border border-white/10 flex items-center justify-center">
                            <span class="iconify text-neutral-400" data-icon="lucide:user" data-width="28"></span>
                        </div>
                        <div>
                            <h3 class="text-xl font-medium text-white">Ahmed Khan</h3>
                            <p class="text-xs text-neutral-500">Computer Science Student & Developer</p>
                        </div>
                    </div>
                    <div class="flex flex-wrap gap-2 mb-6">
                        <a href="https://github.com/ahmedkhan-dev99" target="_blank" class="group flex items-center gap-2 px-4 py-2.5 rounded-xl border border-white/10 hover:border-white/20 hover:bg-white/[0.03] transition-all duration-300">
                            <span class="iconify text-neutral-400 group-hover:text-white transition-colors" data-icon="lucide:github" data-width="16"></span>
                            <span class="text-xs text-neutral-400 group-hover:text-white transition-colors">@ahmedkhan-dev99</span>
                        </a>
                        <a href="https://github.com/bit6byte" target="_blank" class="group flex items-center gap-2 px-4 py-2.5 rounded-xl border border-white/10 hover:border-white/20 hover:bg-white/[0.03] transition-all duration-300">
                            <span class="iconify text-neutral-400 group-hover:text-white transition-colors" data-icon="lucide:github" data-width="16"></span>
                            <span class="text-xs text-neutral-400 group-hover:text-white transition-colors">@bit6byte</span>
                        </a>
                        <a href="mailto:bit6byte@gmail.com" class="group flex items-center gap-2 px-4 py-2.5 rounded-xl border border-white/10 hover:border-white/20 hover:bg-white/[0.03] transition-all duration-300">
                            <span class="iconify text-neutral-400 group-hover:text-red-400 transition-colors" data-icon="lucide:mail" data-width="16"></span>
                            <span class="text-xs text-neutral-400 group-hover:text-white transition-colors">Email</span>
                        </a>
                    </div>
                    <div class="pt-5 border-t border-white/5">
                        <div class="flex items-center gap-2 text-xs text-neutral-600">
                            <span class="iconify" data-icon="lucide:building-2" data-width="12"></span>
                            Bit6Byte
                        </div>
                    </div>
                </div>

                <!-- Support Card -->
                <div>
                    <span class="section-label text-[10px] font-semibold uppercase text-neutral-600 mb-6 block">Support</span>
                    <h3 class="text-xl font-medium text-white mb-4">Need help?</h3>
                    <p class="text-sm font-light text-neutral-500 leading-relaxed mb-6">
                        For questions, bug reports, or feature requests, reach out through any of these channels.
                    </p>
                    <div class="space-y-3">
                        <a href="mailto:bit6byte@gmail.com?subject=Flip%20Clock%20App%20Support" class="group flex items-center gap-4 p-4 rounded-xl border border-white/5 hover:border-white/10 hover:bg-white/[0.02] transition-all duration-300">
                            <div class="w-10 h-10 rounded-lg bg-white/5 flex items-center justify-center shrink-0">
                                <span class="iconify text-neutral-500 group-hover:text-red-400 transition-colors" data-icon="lucide:mail" data-width="18"></span>
                            </div>
                            <div>
                                <div class="text-sm font-medium text-neutral-300 group-hover:text-white transition-colors">Email Support</div>
                                <div class="text-xs text-neutral-600">bit6byte@gmail.com</div>
                            </div>
                            <span class="iconify ml-auto text-neutral-700 group-hover:text-neutral-400 group-hover:translate-x-1 transition-all" data-icon="lucide:arrow-right" data-width="16"></span>
                        </a>
                        <a href="https://github.com/bit6byte/Flip_Clock/issues" target="_blank" class="group flex items-center gap-4 p-4 rounded-xl border border-white/5 hover:border-white/10 hover:bg-white/[0.02] transition-all duration-300">
                            <div class="w-10 h-10 rounded-lg bg-white/5 flex items-center justify-center shrink-0">
                                <span class="iconify text-neutral-500 group-hover:text-white transition-colors" data-icon="lucide:circle-dot" data-width="18"></span>
                            </div>
                            <div>
                                <div class="text-sm font-medium text-neutral-300 group-hover:text-white transition-colors">GitHub Issues</div>
                                <div class="text-xs text-neutral-600">Report bugs & request features</div>
                            </div>
                            <span class="iconify ml-auto text-neutral-700 group-hover:text-neutral-400 group-hover:translate-x-1 transition-all" data-icon="lucide:arrow-right" data-width="16"></span>
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- License Section -->
    <section class="py-16">
        <div class="max-w-6xl mx-auto px-6">
            <div class="divider mb-16"></div>
            <div class="max-w-2xl mx-auto text-center">
                <span class="iconify text-neutral-700 mx-auto mb-4" data-icon="lucide:shield-check" data-width="28"></span>
                <h3 class="text-lg font-medium text-white mb-2">License</h3>
                <p class="text-xs text-neutral-500 leading-relaxed mb-3">
                    This project is proprietary software. All rights reserved.
                </p>
                <p class="text-xs text-neutral-600">
                    Copyright © 2026 <span class="text-neutral-400">Bit6Byte</span>. All rights reserved.
                </p>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="py-12 border-t border-white/5">
        <div class="max-w-6xl mx-auto px-6">
            <div class="flex flex-col md:flex-row items-center justify-between gap-4">
                <div class="flex items-center gap-2.5">
                    <div class="w-6 h-6 rounded-md bg-white flex items-center justify-center">
                        <span class="text-black text-[10px] font-bold">⏰</span>
                    </div>
                    <span class="text-xs text-neutral-500">Flip Clock by <span class="text-neutral-300">Bit6Byte</span></span>
                </div>
                <div class="flex items-center gap-6">
                    <span class="text-[10px] text-neutral-600 font-mono">v1.0.0</span>
                    <span class="text-[10px] text-neutral-600">•</span>
                    <span class="text-[10px] text-neutral-600">Last Updated: 2026</span>
                </div>
                <div class="flex items-center gap-4">
                    <a href="https://github.com/bit6byte/Flip_Clock" target="_blank" class="text-neutral-600 hover:text-white transition-colors duration-300">
                        <span class="iconify" data-icon="lucide:github" data-width="16"></span>
                    </a>
                    <a href="mailto:bit6byte@gmail.com" class="text-neutral-600 hover:text-red-400 transition-colors duration-300">
                        <span class="iconify" data-icon="lucide:mail" data-width="16"></span>
                    </a>
                </div>
            </div>
            <div class="text-center mt-8">
                <p class="text-[10px] text-neutral-700">Made with <span class="text-red-500">❤️</span> using Flutter & Dart</p>
            </div>
        </div>
    </footer>

    <!-- Back to Top -->
    <button id="backToTop" onclick="window.scrollTo({top:0,behavior:'smooth'})" class="fixed bottom-6 right-6 w-10 h-10 rounded-full bg-white/5 border border-white/10 flex items-center justify-center opacity-0 pointer-events-none transition-all duration-300 hover:bg-white/10 hover:border-white/20 z-40 backdrop-blur-sm">
        <span class="iconify text-neutral-400" data-icon="lucide:arrow-up" data-width="16"></span>
    </button>

    <script>
        // Scroll-triggered animations
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, { threshold: 0.1, rootMargin: '0px 0px -50px 0px' });

        document.querySelectorAll('.fade-in').forEach(el => observer.observe(el));

        // Navbar scroll effect
        const navbar = document.getElementById('navbar');
        const backToTop = document.getElementById('backToTop');
        let lastScroll = 0;

        window.addEventListener('scroll', () => {
            const currentScroll = window.pageYOffset;

            // Navbar background
            if (currentScroll > 100) {
                navbar.style.borderBottom = '1px solid rgba(255,255,255,0.05)';
            } else {
                navbar.style.borderBottom = 'none';
            }

            // Back to top button
            if (currentScroll > 600) {
                backToTop.style.opacity = '1';
                backToTop.style.pointerEvents = 'auto';
            } else {
                backToTop.style.opacity = '0';
                backToTop.style.pointerEvents = 'none';
            }

            lastScroll = currentScroll;
        });

        // Active nav pill on scroll
        const sections = document.querySelectorAll('section[id]');
        const navPills = document.querySelectorAll('.nav-pill');

        window.addEventListener('scroll', () => {
            let current = '';
            sections.forEach(section => {
                const sectionTop = section.offsetTop - 100;
                if (window.pageYOffset >= sectionTop) {
                    current = section.getAttribute('id');
                }
            });

            navPills.forEach(pill => {
                pill.classList.remove('active');
                if (pill.getAttribute('href') === `#${current}`) {
                    pill.classList.add('active');
                }
            });
        });
    </script>
</body>
</html>
