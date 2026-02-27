<template>
  <section id="journey" class="py-24 relative">
    <!-- Background -->
    <div class="absolute inset-0 pointer-events-none overflow-hidden">
      <div class="absolute top-0 left-0 right-0 h-px bg-gradient-to-r from-transparent via-cyan-600/20 to-transparent" />
      <div class="absolute bottom-1/3 right-0 w-80 h-80 bg-cyan-600/5 rounded-full blur-3xl" />
    </div>

    <div class="section-container relative z-10">
      <!-- Header -->
      <div class="mb-14 scroll-animate fade-up">
        <div class="flex items-center gap-3 mb-3">
          <span class="font-mono text-violet-400 text-sm">04.</span>
          <div class="h-px flex-1 max-w-16 bg-violet-600/40" />
        </div>
        <h2 class="section-title">My <span class="gradient-text">Journey</span></h2>
        <p class="section-subtitle max-w-lg">
          Milestones across development, trading, and the Web3 rabbit hole.
        </p>
      </div>

      <div class="grid lg:grid-cols-2 gap-10 items-start">

        <!-- Timeline -->
        <div class="space-y-0 scroll-animate fade-up">
          <div
            v-for="(event, idx) in timeline"
            :key="idx"
            class="relative flex gap-5 pb-8 last:pb-0 group"
          >
            <!-- Vertical line -->
            <div class="flex flex-col items-center">
              <div :class="['w-3 h-3 rounded-full ring-4 flex-shrink-0 z-10', event.dotClass]" />
              <div v-if="idx < timeline.length - 1" class="w-px flex-1 bg-gradient-to-b from-violet-600/30 to-transparent mt-1" />
            </div>

            <!-- Content -->
            <div class="card-glass p-4 flex-1 mb-0 group-hover:border-violet-500/20 transition-all">
              <div class="flex items-start justify-between gap-2 mb-2">
                <h3 class="text-white font-semibold text-sm leading-snug">{{ event.title }}</h3>
                <span class="text-xs font-mono text-slate-600 whitespace-nowrap flex-shrink-0">{{ event.date }}</span>
              </div>
              <p class="text-slate-400 text-xs leading-relaxed mb-3">{{ event.desc }}</p>
              <div class="flex flex-wrap gap-1.5">
                <span
                  v-for="tag in event.tags"
                  :key="tag"
                  :class="['text-xs px-2 py-0.5 rounded-md font-mono', event.tagClass]"
                >
                  {{ tag }}
                </span>
              </div>
            </div>
          </div>
        </div>

        <!-- Identity cards -->
        <div class="space-y-5 scroll-animate fade-up" style="animation-delay: 200ms">
          <!-- About card -->
          <div class="card-glass p-6">
            <div class="flex items-center gap-3 mb-4">
              <div class="w-10 h-10 rounded-xl bg-violet-500/15 flex items-center justify-center text-xl">🧑‍💻</div>
              <div>
                <h3 class="text-white font-semibold text-sm">About Me</h3>
                <p class="text-slate-500 text-xs">The full picture</p>
              </div>
            </div>
            <p class="text-slate-400 text-sm leading-relaxed">
              I'm Jimy, an Indonesian self-taught developer and crypto trader living at the intersection of
              <span class="text-violet-300">technology</span> and <span class="text-cyan-300">finance</span>.
              I started coding out of curiosity and fell in love with building things that actually work.
            </p>
          </div>

          <!-- Identity badges -->
          <div class="grid grid-cols-2 gap-4">
            <div
              v-for="identity in identities"
              :key="identity.title"
              class="card-glass p-4 text-center group hover:scale-[1.02] transition-transform cursor-default"
            >
              <div class="text-3xl mb-2">{{ identity.emoji }}</div>
              <h4 class="text-white font-semibold text-xs mb-1">{{ identity.title }}</h4>
              <p class="text-slate-500 text-xs leading-relaxed">{{ identity.desc }}</p>
            </div>
          </div>

          <!-- Currently block -->
          <div class="card-glass p-5 border-violet-500/20">
            <div class="flex items-center gap-2 mb-4">
              <span class="w-2 h-2 rounded-full bg-green-400 animate-pulse" />
              <span class="text-green-400 text-xs font-mono font-medium uppercase tracking-wider">Currently</span>
            </div>
            <ul class="space-y-2.5">
              <li v-for="item in currently" :key="item" class="flex items-start gap-2.5 text-sm text-slate-400">
                <span class="text-violet-400 mt-0.5 flex-shrink-0">→</span>
                {{ item }}
              </li>
            </ul>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>

<script setup>
const timeline = [
  {
    title: 'Started Learning Web Development',
    date: '2022',
    desc: 'Picked up HTML, CSS, and JavaScript from scratch. Built first static pages and discovered the joy of making things appear on screen.',
    tags: ['HTML', 'CSS', 'JavaScript'],
    dotClass: 'bg-slate-500 ring-slate-500/20',
    tagClass: 'bg-slate-700/50 text-slate-400',
  },
  {
    title: 'Dove into Smart Money Concepts',
    date: '2022',
    desc: 'Started studying SMC trading — order blocks, fair value gaps, liquidity sweeps. Applied concepts to crypto markets with real analysis.',
    tags: ['SMC', 'ICT', 'Crypto', 'Order Blocks'],
    dotClass: 'bg-green-500 ring-green-500/20',
    tagClass: 'bg-green-500/10 text-green-400',
  },
  {
    title: 'Discovered Vue.js & Tailwind CSS',
    date: '2023',
    desc: 'Framework clicked immediately. Built first real Vue project, fell in love with the reactivity system and Tailwind\'s utility-first approach.',
    tags: ['Vue.js', 'Tailwind', 'Vite'],
    dotClass: 'bg-violet-500 ring-violet-500/20',
    tagClass: 'bg-violet-500/10 text-violet-400',
  },
  {
    title: 'Built Go.Produktif — First Client Project',
    date: '2023',
    desc: 'Launched first real production site for a local konveksi business. Deployed on Netlify, live and used by a real client.',
    tags: ['Vue.js', 'Netlify', 'Client Work'],
    dotClass: 'bg-violet-500 ring-violet-500/20',
    tagClass: 'bg-violet-500/10 text-violet-400',
  },
  {
    title: 'Entered the Web3 Ecosystem',
    date: '2024',
    desc: 'Started exploring blockchain fundamentals, smart contract basics, and participated in Ritual Network ecosystem. Learning DeFi protocols.',
    tags: ['Web3', 'Ritual Network', 'DeFi', 'Blockchain'],
    dotClass: 'bg-cyan-500 ring-cyan-500/20',
    tagClass: 'bg-cyan-500/10 text-cyan-400',
  },
  {
    title: 'OpenClaw Bot & AI Exploration',
    date: '2024',
    desc: 'Built OpenClaw — a Telegram AI bot using Groq API with Llama LLM. Explored prompt engineering and conversational AI patterns.',
    tags: ['Python', 'Groq', 'Llama', 'Telegram'],
    dotClass: 'bg-fuchsia-500 ring-fuchsia-500/20',
    tagClass: 'bg-fuchsia-500/10 text-fuchsia-400',
  },
  {
    title: 'Continuing to Grow',
    date: '2025 →',
    desc: 'Building more projects, deepening Web3 knowledge, exploring Solidity, and contributing to the open-source community.',
    tags: ['Solidity', 'Open Source', 'Learning'],
    dotClass: 'bg-gradient-to-b from-violet-500 to-cyan-500 ring-violet-500/20',
    tagClass: 'bg-white/[0.05] text-slate-400',
  },
]

const identities = [
  { emoji: '🔗', title: 'Web3 Enjoyer', desc: 'Exploring decentralized ecosystems' },
  { emoji: '📊', title: 'SMC Trader', desc: 'Smart Money Concepts & crypto' },
  { emoji: '💻', title: 'Jr. Developer', desc: 'Vue.js & frontend stack' },
  { emoji: '🎮', title: 'Pixel Artist', desc: 'Creating retro digital art' },
]

const currently = [
  'Building Kasir App — Vue 3 POS system',
  'Exploring Solidity & smart contract basics',
  'Deepening Web3 ecosystem knowledge',
  'Trading crypto with SMC framework',
  'Creating pixel art in free time',
]
</script>
