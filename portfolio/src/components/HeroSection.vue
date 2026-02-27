<template>
  <section id="hero" class="relative min-h-screen flex items-center overflow-hidden">
    <!-- Background effects -->
    <div class="absolute inset-0 pointer-events-none">
      <!-- Gradient orbs -->
      <div class="absolute top-1/4 left-1/4 w-96 h-96 bg-violet-600/10 rounded-full blur-3xl animate-pulse-slow" />
      <div class="absolute bottom-1/3 right-1/4 w-80 h-80 bg-cyan-600/8 rounded-full blur-3xl animate-pulse-slow" style="animation-delay: 2s" />
      <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[600px] h-[600px] bg-violet-900/5 rounded-full blur-3xl" />
      <!-- Grid pattern -->
      <div class="absolute inset-0 bg-[linear-gradient(rgba(255,255,255,0.015)_1px,transparent_1px),linear-gradient(90deg,rgba(255,255,255,0.015)_1px,transparent_1px)] bg-[size:60px_60px]" />
      <!-- Fade bottom -->
      <div class="absolute bottom-0 left-0 right-0 h-32 bg-gradient-to-t from-[#0a0a0f] to-transparent" />
    </div>

    <div class="section-container relative z-10 pt-28 pb-20">
      <div class="max-w-4xl">
        <!-- Status badge -->
        <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-green-500/10 border border-green-500/20 text-green-400 text-xs font-medium mb-8 scroll-animate fade-up">
          <span class="w-1.5 h-1.5 rounded-full bg-green-400 animate-pulse" />
          Available for opportunities
        </div>

        <!-- Main heading -->
        <h1 class="text-5xl sm:text-6xl md:text-7xl font-extrabold leading-tight mb-4 scroll-animate fade-up" style="animation-delay: 100ms">
          <span class="text-white">Hey, I'm </span>
          <span class="gradient-text">Jimy</span>
        </h1>

        <div class="flex items-center gap-3 mb-6 scroll-animate fade-up" style="animation-delay: 180ms">
          <span class="font-mono text-violet-400 text-lg font-semibold">BorgirRaX</span>
          <span class="w-1 h-1 rounded-full bg-slate-600" />
          <span class="text-slate-500 text-sm font-mono">he/him</span>
        </div>

        <!-- Tagline -->
        <p class="text-xl sm:text-2xl text-slate-300 font-medium mb-8 scroll-animate fade-up" style="animation-delay: 250ms">
          Web3 Enjoyer
          <span class="text-slate-600 mx-2">|</span>
          <span class="text-cyan-400">Trader</span>
          <span class="text-slate-600 mx-2">|</span>
          <span class="text-violet-400">Junior Developer</span>
        </p>

        <!-- Bio -->
        <p class="text-slate-400 text-base md:text-lg leading-relaxed max-w-2xl mb-10 scroll-animate fade-up" style="animation-delay: 330ms">
          Passionate about the intersection of <span class="text-violet-300 font-medium">web development</span> and
          <span class="text-cyan-300 font-medium">Web3</span>. Building clean interfaces while exploring
          crypto trading with <span class="text-violet-300 font-medium">Smart Money Concepts</span>.
          Diving into blockchain ecosystems and contributing to decentralized futures.
        </p>

        <!-- CTA buttons -->
        <div class="flex flex-wrap gap-3 mb-14 scroll-animate fade-up" style="animation-delay: 410ms">
          <a href="#projects" class="btn-primary" @click.prevent="scrollTo('projects')">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 11H5m14 0l-7 7m7-7l-7-7"/>
            </svg>
            View Projects
          </a>
          <a href="#skills" class="btn-ghost" @click.prevent="scrollTo('skills')">
            Tech Stack
          </a>
          <a
            href="https://github.com/BorgirRaX"
            target="_blank"
            rel="noopener noreferrer"
            class="btn-ghost"
          >
            <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24">
              <path d="M12 0C5.374 0 0 5.373 0 12c0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23A11.509 11.509 0 0112 5.803c1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576C20.566 21.797 24 17.3 24 12c0-6.627-5.373-12-12-12z"/>
            </svg>
            GitHub
          </a>
        </div>

        <!-- Stats row -->
        <div class="flex flex-wrap gap-8 scroll-animate fade-up" style="animation-delay: 490ms">
          <div v-for="stat in stats" :key="stat.label" class="flex flex-col">
            <span class="text-2xl font-bold text-white">{{ stat.value }}</span>
            <span class="text-xs text-slate-500 mt-0.5">{{ stat.label }}</span>
          </div>
        </div>
      </div>
    </div>

    <!-- Scroll indicator -->
    <div class="absolute bottom-8 left-1/2 -translate-x-1/2 flex flex-col items-center gap-2 text-slate-600 animate-bounce">
      <span class="text-xs font-mono tracking-widest uppercase">scroll</span>
      <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/>
      </svg>
    </div>
  </section>
</template>

<script setup>
const stats = [
  { value: '3+', label: 'Projects Built' },
  { value: '2+', label: 'Years Exploring' },
  { value: 'Web3', label: 'Ecosystem Focus' },
  { value: 'SMC', label: 'Trading Strategy' },
]

function scrollTo(id) {
  const el = document.getElementById(id)
  if (el) el.scrollIntoView({ behavior: 'smooth' })
}
</script>
