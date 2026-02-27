<template>
  <section id="projects" class="py-24 relative">
    <!-- Background -->
    <div class="absolute inset-0 pointer-events-none overflow-hidden">
      <div class="absolute top-0 left-0 right-0 h-px bg-gradient-to-r from-transparent via-violet-600/30 to-transparent" />
      <div class="absolute bottom-0 left-0 right-0 h-px bg-gradient-to-r from-transparent via-violet-600/20 to-transparent" />
      <div class="absolute top-1/2 left-1/4 w-80 h-80 bg-violet-600/5 rounded-full blur-3xl" />
    </div>

    <div class="section-container relative z-10">
      <!-- Header -->
      <div class="mb-14 scroll-animate fade-up">
        <div class="flex items-center gap-3 mb-3">
          <span class="font-mono text-violet-400 text-sm">03.</span>
          <div class="h-px flex-1 max-w-16 bg-violet-600/40" />
        </div>
        <h2 class="section-title">Featured <span class="gradient-text">Projects</span></h2>
        <p class="section-subtitle max-w-lg">
          Things I've built — from real client work to personal experiments.
        </p>
      </div>

      <!-- Project cards -->
      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
        <article
          v-for="(project, idx) in projects"
          :key="project.title"
          class="card-glass p-6 flex flex-col group scroll-animate fade-up"
          :style="`animation-delay: ${idx * 100}ms`"
        >
          <!-- Top: icon + status -->
          <div class="flex items-start justify-between mb-5">
            <div :class="['w-12 h-12 rounded-xl flex items-center justify-center text-2xl', project.iconBg]">
              {{ project.icon }}
            </div>
            <div class="flex items-center gap-2">
              <span :class="['flex items-center gap-1.5 text-xs font-medium px-2.5 py-1 rounded-full', statusClass(project.status)]">
                <span :class="['w-1.5 h-1.5 rounded-full', statusDot(project.status)]" />
                {{ project.status }}
              </span>
            </div>
          </div>

          <!-- Title + desc -->
          <h3 class="text-white font-semibold text-lg mb-1 group-hover:text-violet-300 transition-colors">
            {{ project.title }}
          </h3>
          <p class="text-xs text-slate-500 font-mono mb-3">{{ project.type }}</p>
          <p class="text-slate-400 text-sm leading-relaxed flex-1 mb-5">
            {{ project.description }}
          </p>

          <!-- Tech tags -->
          <div class="flex flex-wrap gap-1.5 mb-5">
            <span
              v-for="tech in project.tech"
              :key="tech"
              class="text-xs px-2 py-0.5 rounded-md bg-white/[0.04] border border-white/[0.06] text-slate-500 font-mono"
            >
              {{ tech }}
            </span>
          </div>

          <!-- Links -->
          <div class="flex items-center gap-3 pt-4 border-t border-white/[0.05]">
            <a
              v-if="project.live"
              :href="project.live"
              target="_blank"
              rel="noopener noreferrer"
              class="flex items-center gap-1.5 text-xs font-medium text-violet-400 hover:text-violet-300 transition-colors group/link"
            >
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/>
              </svg>
              Live Demo
              <svg class="w-3 h-3 transition-transform group-hover/link:translate-x-0.5 group-hover/link:-translate-y-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
              </svg>
            </a>
            <span
              v-else
              class="flex items-center gap-1.5 text-xs font-medium text-slate-600"
            >
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/>
              </svg>
              Not Deployed
            </span>

            <a
              v-if="project.repo"
              :href="project.repo"
              target="_blank"
              rel="noopener noreferrer"
              class="ml-auto flex items-center gap-1.5 text-xs font-medium text-slate-500 hover:text-slate-300 transition-colors"
            >
              <svg class="w-3.5 h-3.5" fill="currentColor" viewBox="0 0 24 24">
                <path d="M12 0C5.374 0 0 5.373 0 12c0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23A11.509 11.509 0 0112 5.803c1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576C20.566 21.797 24 17.3 24 12c0-6.627-5.373-12-12-12z"/>
              </svg>
              Source
            </a>
          </div>
        </article>
      </div>

      <!-- More coming -->
      <div class="mt-10 text-center scroll-animate fade-up">
        <p class="text-slate-600 text-sm font-mono">
          // More projects in the works...
          <span class="text-violet-500 animate-pulse">|</span>
        </p>
      </div>
    </div>
  </section>
</template>

<script setup>
const projects = [
  {
    title: 'Go.Produktif',
    type: 'Konveksi / Apparel Website',
    icon: '👕',
    iconBg: 'bg-violet-500/15',
    status: 'Live',
    description:
      'A professional business website for a local konveksi (textile & clothing manufacturing) company. Clean design focused on showcasing products and driving customer inquiries.',
    tech: ['Vue.js', 'Tailwind CSS', 'Vite', 'Netlify'],
    live: 'https://goproduktif.netlify.app',
    repo: null,
  },
  {
    title: 'Kasir App',
    type: 'Point of Sale System',
    icon: '🧾',
    iconBg: 'bg-cyan-500/15',
    status: 'In Progress',
    description:
      'A feature-rich POS (Point of Sale) application built with Vue 3. Includes product management, transaction handling, receipt generation, and sales reporting.',
    tech: ['Vue 3', 'Composition API', 'Pinia', 'Tailwind CSS'],
    live: null,
    repo: null,
  },
  {
    title: 'OpenClaw Bot',
    type: 'Telegram AI Assistant',
    icon: '🤖',
    iconBg: 'bg-fuchsia-500/15',
    status: 'Live',
    description:
      'An intelligent Telegram bot powered by Groq API with Llama LLM. Supports multi-turn conversations, custom personas, and fast AI responses with minimal latency.',
    tech: ['Python', 'Groq API', 'Llama', 'Telegram Bot API'],
    live: null,
    repo: null,
  },
]

function statusClass(status) {
  const map = {
    'Live': 'bg-green-500/10 text-green-400 border border-green-500/20',
    'In Progress': 'bg-amber-500/10 text-amber-400 border border-amber-500/20',
    'Planned': 'bg-slate-500/10 text-slate-400 border border-slate-500/20',
  }
  return map[status] || 'bg-slate-700 text-slate-400'
}

function statusDot(status) {
  const map = {
    'Live': 'bg-green-400 animate-pulse',
    'In Progress': 'bg-amber-400',
    'Planned': 'bg-slate-400',
  }
  return map[status] || 'bg-slate-400'
}
</script>
