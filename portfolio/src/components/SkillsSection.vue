<template>
  <section id="skills" class="py-24 relative">
    <!-- Subtle bg accent -->
    <div class="absolute inset-0 pointer-events-none overflow-hidden">
      <div class="absolute top-1/2 right-0 w-96 h-96 bg-violet-600/5 rounded-full blur-3xl" />
    </div>

    <div class="section-container relative z-10">
      <!-- Header -->
      <div class="mb-14 scroll-animate fade-up">
        <div class="flex items-center gap-3 mb-3">
          <span class="font-mono text-violet-400 text-sm">02.</span>
          <div class="h-px flex-1 max-w-16 bg-violet-600/40" />
        </div>
        <h2 class="section-title">Skills & <span class="gradient-text">Tech Stack</span></h2>
        <p class="section-subtitle max-w-lg">
          The tools and technologies I work with — from frontend to blockchain.
        </p>
      </div>

      <!-- Skill categories -->
      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
        <div
          v-for="(category, idx) in skillCategories"
          :key="category.title"
          class="card-glass p-6 scroll-animate fade-up group"
          :style="`animation-delay: ${idx * 80}ms`"
        >
          <!-- Category header -->
          <div class="flex items-center gap-3 mb-5">
            <div :class="['w-9 h-9 rounded-xl flex items-center justify-center text-lg', category.iconBg]">
              {{ category.icon }}
            </div>
            <div>
              <h3 class="text-white font-semibold text-sm">{{ category.title }}</h3>
              <p class="text-slate-500 text-xs mt-0.5">{{ category.desc }}</p>
            </div>
          </div>

          <!-- Skills -->
          <div class="flex flex-wrap gap-2">
            <span
              v-for="skill in category.skills"
              :key="skill.name"
              class="skill-badge"
            >
              <span v-if="skill.icon" class="text-base leading-none">{{ skill.icon }}</span>
              {{ skill.name }}
              <span
                v-if="skill.level"
                :class="['text-xs px-1.5 py-0.5 rounded-md font-mono', levelClass(skill.level)]"
              >
                {{ skill.level }}
              </span>
            </span>
          </div>
        </div>
      </div>

      <!-- Proficiency legend -->
      <div class="flex flex-wrap items-center gap-4 mt-10 pt-8 border-t border-white/[0.05] scroll-animate fade-up">
        <span class="text-slate-500 text-xs font-mono uppercase tracking-wider">Proficiency:</span>
        <div class="flex flex-wrap gap-3">
          <span v-for="lvl in levels" :key="lvl.label" class="flex items-center gap-1.5 text-xs">
            <span :class="['w-2 h-2 rounded-full', lvl.dot]" />
            <span :class="lvl.text">{{ lvl.label }}</span>
          </span>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const skillCategories = [
  {
    title: 'Frontend',
    desc: 'UI & interface',
    icon: '🎨',
    iconBg: 'bg-violet-500/15 text-violet-400',
    skills: [
      { name: 'HTML5', icon: '🏗️', level: 'solid' },
      { name: 'CSS3', icon: '🎨', level: 'solid' },
      { name: 'JavaScript', icon: '⚡', level: 'solid' },
      { name: 'Vue.js 3', icon: '💚', level: 'solid' },
      { name: 'Tailwind CSS', icon: '🌊', level: 'solid' },
    ],
  },
  {
    title: 'Backend & Tools',
    desc: 'Dev environment',
    icon: '⚙️',
    iconBg: 'bg-cyan-500/15 text-cyan-400',
    skills: [
      { name: 'Python', icon: '🐍', level: 'basic' },
      { name: 'Vite', icon: '⚡', level: 'solid' },
      { name: 'Git', icon: '📦', level: 'solid' },
      { name: 'Node.js', icon: '🟢', level: 'basic' },
      { name: 'REST APIs', icon: '🔗', level: 'learning' },
    ],
  },
  {
    title: 'Web3 & Blockchain',
    desc: 'Decentralized stack',
    icon: '🔗',
    iconBg: 'bg-fuchsia-500/15 text-fuchsia-400',
    skills: [
      { name: 'Web3 Basics', icon: '🌐', level: 'learning' },
      { name: 'Blockchain', icon: '⛓️', level: 'learning' },
      { name: 'Smart Contracts', icon: '📜', level: 'learning' },
      { name: 'Ritual Network', icon: '🔮', level: 'learning' },
      { name: 'DeFi', icon: '💎', level: 'learning' },
    ],
  },
  {
    title: 'Trading',
    desc: 'Market analysis',
    icon: '📈',
    iconBg: 'bg-green-500/15 text-green-400',
    skills: [
      { name: 'SMC', icon: '📊', level: 'solid' },
      { name: 'Order Blocks', icon: '🧱', level: 'solid' },
      { name: 'Liquidity', icon: '💧', level: 'solid' },
      { name: 'Crypto Trading', icon: '₿', level: 'solid' },
      { name: 'Market Structure', icon: '🏔️', level: 'solid' },
    ],
  },
  {
    title: 'AI & Bots',
    desc: 'Automation & AI',
    icon: '🤖',
    iconBg: 'bg-amber-500/15 text-amber-400',
    skills: [
      { name: 'Telegram Bots', icon: '🤖', level: 'solid' },
      { name: 'Groq API', icon: '⚡', level: 'solid' },
      { name: 'Llama', icon: '🦙', level: 'learning' },
      { name: 'Prompt Eng.', icon: '✍️', level: 'learning' },
    ],
  },
  {
    title: 'Creative',
    desc: 'Design & art',
    icon: '🎭',
    iconBg: 'bg-rose-500/15 text-rose-400',
    skills: [
      { name: 'Pixel Art', icon: '🎮', level: 'solid' },
      { name: 'UI Design', icon: '✏️', level: 'learning' },
      { name: 'Figma', icon: '🖼️', level: 'basic' },
    ],
  },
]

const levels = [
  { label: 'Solid', dot: 'bg-violet-500', text: 'text-violet-400' },
  { label: 'Basic', dot: 'bg-cyan-500', text: 'text-cyan-400' },
  { label: 'Learning', dot: 'bg-amber-500', text: 'text-amber-400' },
]

function levelClass(level) {
  const map = {
    solid: 'bg-violet-500/20 text-violet-400',
    basic: 'bg-cyan-500/20 text-cyan-400',
    learning: 'bg-amber-500/20 text-amber-400',
  }
  return map[level] || 'bg-slate-700 text-slate-400'
}
</script>
