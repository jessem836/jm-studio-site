<template>
  <main>

    <!-- ═══════════════ HERO ═══════════════ -->
    <section class="eb-hero">
      <div class="eb-hero-grid">
      </div>
      <div class="container eb-hero-content">
        <h1 class="eb-title">EARTHBORN EVO</h1>
        <p class="eb-desc">
          In the distant future of the 5th millenium, humanity is fighting an existential war against the Xiual Mind, an ancient psychic xenos race. 
          The UES has launched Project: Evo to combat this threat. Take flight and collect powerful Shards, adapt your build each run, and push further towards the Conduit.
        </p>
      </div>
    </section>
    
  <!-- ═══════════════ LORE  ═══════════════ -->

    <section class="section">
      <div class="container">
        <RouterLink to="/codex" class="preview-card preview-game">
            <h3 class="preview-title">The Codex</h3>
            <p class="preview-body">
              Explore the Codex, a compendium of lore entries, enemy profiles, and world-building details that expand on the Earthborn Evo universe. 
              Dive into the history of the Xiual Mind, the United Earthborn Systems, or uncover the secrets of the Conduit. 
              The Codex also contains detailed profiles of the various enemy types and their mechanics and stats.
        </p>
            <span class="preview-cta">Lore and Codex Entries →</span>
          </RouterLink>
      </div>
    </section>

    <div class="container"><div class="divider"></div></div>
    
    <!-- ═══════════════ MECHANICS ═══════════════ -->
    <section class="section">
      <div class="container">
        <h2 class="section-title">Core Mechanics</h2>
        <div class="mechanics-showcase">
          <article class="mechanic-row" v-for="m in mechanics" :key="m.title">
            <div class="mech-copy">
              <div class="mech-header">
                <span class="mech-bullet"></span>
                <span class="mech-icon">{{ m.icon }}</span>
                <h3 class="mech-title">{{ m.title }}</h3>
              </div>
              <p class="mech-body">{{ m.body }}</p>
            </div>
          </article>
        </div>
      </div>
    </section>

    <div class="container"><div class="divider"></div></div>

    <!-- ═══════════════ DEV NOTES ═══════════════ -->
    <section class="section">
      <div class="container">
        <h2 class="section-title">Development Notes</h2>
        <p class="dev-intro">
           Screenshots and dev notes from the development of Earthborn Evo.
        </p>

        <!-- ═══════════════ SCREENSHOTS CAROUSEL ═══════════════ -->
        <section class="carousel-section" onload="autoPlay()">
          <div class="carousel-container">
            <!-- Slides -->
            <div class="carousel-track">
                  <div v-for="(sc, index) in screenshots"
                        :key="index" class="carousel-slide"
                        :class="{ active: index === currentIndex }">
                <img :src="sc.src" :alt="sc.title"/>
                <div class="text">{{ sc.title }}</div>
              </div>
            </div>
            
            <!-- Controls -->
            <button class="arrows arrows-prev" aria-label="Previous screenshot" @click="prevSlide"><</button>
            <button class="arrows arrows-next" aria-label="Next screenshot" @click="nextSlide">></button>

            <!-- Indicators -->
            <div class="indicators">
              <span 
                v-for="(sc, index) in screenshots" 
                :key="index" 
                :class="{ active: index === currentIndex }" 
                @click="goToSlide(index)"
              ></span>
            </div>
          </div>
        </section>

        <div class="devnotes-carousel" role="region" aria-label="Development notes">
          <article class="devnote-card" aria-live="polite">
            <div class="devnote-meta">
              <span class="devnote-date">{{ currentDevNote.date }}</span>
            </div>
            <h3 class="devnote-title">{{ currentDevNote.title }}</h3>
            <p class="devnote-body">{{ currentDevNote.body }}</p>
          </article>
          <div class="devnotes-controls" role="group" aria-label="Development note navigation">
            <button
              class="arrows devnotes-arrow"
              aria-label="Previous dev note"
              @click="prevDevNote"
            >&lt;</button>
            <div class="indicators devnotes-indicators">
              <button
                v-for="(note, index) in devNotes"
                :key="note.date"
                :class="{ active: index === currentDevNoteIndex }"
                :aria-label="`Show dev note: ${note.title}`"
                :aria-current="index === currentDevNoteIndex ? 'true' : undefined"
                @click="goToDevNote(index)"
              ></button>
            </div>
            <button
              class="arrows devnotes-arrow"
              aria-label="Next dev note"
              @click="nextDevNote"
            >&gt;</button>
          </div>
        </div>

        <p class="devnotes-placeholder">
          More dev notes coming soon. Follow along on
          <a href="https://www.instagram.com/jm.studios.dev/" target="_blank">Instagram via JM Studios</a>.
        </p>
      </div>
    </section>
  </main>
</template>

<script setup>
import { onBeforeUnmount, ref, computed } from 'vue'

const mechanics = [
  {
    title: 'Arcade and Roguelike',
    body: 'Inspired by games like Risk of Rain and classic top-down shooters like Space Invaders and Galaga. Fight endless waves of unique enemies and collect powerups. Between waves, or when dropped from an enemy, choose from randomized Shards that permanently modify your ship\'s stats and abilities. Be cautious, death is permanent.',
  },
  {
    title: 'Stage Progression and Threat Escalation',
    body: 'Each wave cycles through distinct stage environments with unique enemy types, envionmental hazards, and objectives. The longer you survive, the more difficult the game becomes. The Threat Escalation Level increases the amount of bonuses enemies receive per round and the amount of debuffs you recieve',
  },
  {
    title: 'Meta Progression',
    body: 'Complete challenges to unlock new Shards to enhance your ship\'s capabilities. Collect Somber from defeated enemies to unlock new ships, shields, and Strike-Craft. Each ship and shield has its own unique stats and abilities. Experiment with different combinations to find the perfect setup for your playstyle.',
  },
  {
    title: 'Customization',
    body: 'Choose your loadout before each run. Select your ship, shield, and desired difficulty to create your own unique playstyle. Each ship and shield has its own unique stats and abilities. Experiment with different combinations to find the perfect setup for your playstyle.',
  }
]

const devNotes = [
  {
    date: 'August 2026',
    title: 'Threat Escalation and Difficulty',
    body: 'Before loading into the game, you are prompted to select a rank: Ensing, Captain, or Admiral. Each rank increases the difficulty of the game and how fast the Threat Escalation Level (1-7) rises. The Threat Escalation Level increases the amount of bonuses enemies receive per round.'
  },
 {
    date: 'June 2026',
    title: 'Achievements and the Shop',
    body: 'I have recently begun adding Achievements and the Shop (name pending) to the game. Achievements are permanent unlocks that can be earned by completing specific objectives, while the Shop allows you to purchase ships, shields, and upgrades. So far the new menu where you can view your Achievements and access the Shop is complete. Achievements requires integration with Steam, so Earthborn Evo will officially be on Steam when the Achievements are complete (but not available yet).',
  },
  {
    date: 'May 2026',
    title: 'First Dev Note',
    body: 'Marking the 2 year anniversary of the project\'s inception, I have created the Dev Notes section to document my progress and insights. At this moment in time, I am completing the enviornmental stages. The final one is the Solar Hazard. Solar Flares rain down periodically applying Scorch as you fight the Xiual.',
  },
  {
    date: 'May 2024',
    title: 'Development Begins',
    body: 'Following inspiration from the original Earthborn Evolution, https://www.construct.net/en/free-online-games/earthborn-evolution-1164/play, development for its remake / sequel  has begun under Hoots Games.', 
  }
]

const screenshots = [
  { title: 'Command Center',          src: new URL('/img/dev/DevImg_2.jpg', import.meta.url).href },
  { title: 'Solar Hazard',            src: new URL('/img/dev/DevImg_1.jpg', import.meta.url).href },
  { title: 'Difficulty',              src: new URL('/img/dev/DevImg_3.jpg', import.meta.url).href },
];

const currentIndex = ref(-1)
const currentDevNoteIndex = ref(0)
const currentDevNote = computed(() => devNotes[currentDevNoteIndex.value])
let autoplayTimer

function scheduleAutoPlay() {
  clearTimeout(autoplayTimer)
  autoplayTimer = setTimeout(() => {
    nextSlide()
  }, 4000)
}

const nextSlide = () => {
  currentIndex.value = (currentIndex.value + 1) % screenshots.length
  scheduleAutoPlay()
}

const prevSlide = () => {
  currentIndex.value = (currentIndex.value - 1 + screenshots.length) % screenshots.length
  scheduleAutoPlay()
}

const goToSlide = (index) => {
  currentIndex.value = index
  scheduleAutoPlay()
}

const nextDevNote = () => {
  currentDevNoteIndex.value = (currentDevNoteIndex.value + 1) % devNotes.length
}

const prevDevNote = () => {
  currentDevNoteIndex.value = (currentDevNoteIndex.value - 1 + devNotes.length) % devNotes.length
}

const goToDevNote = (index) => {
  currentDevNoteIndex.value = index
}

nextSlide()
onBeforeUnmount(() => clearTimeout(autoplayTimer))
</script>

<style scoped>
.text {
  font-size: 17px;
  width: 100%;
  text-align: center;
  position: absolute;
  bottom: 0; left: 0; right: 0;
  padding: 2.25rem;
  background: linear-gradient(to top, rgba(7,9,13,0.9), transparent);
  opacity: 1;
  transition: opacity 0.2s ease;
  display: flex;
  flex-direction: column;
  font-family: 'Rajdhani', sans-serif;
  font-weight: 600;
  color: var(--text);
}
.carousel-container {
  position: relative;
  width: 100%;
  max-width: 900px;
  overflow: hidden;
  background: var(--bg-surface);
  border-radius: var(--radius);
  margin: 0 auto;
  aspect-ratio: 16/9;
  border: 1px solid var(--border);
  transition: border-color 0.25s var(--ease), box-shadow 0.25s var(--ease);
}
.carousel-section {
  margin-top: 1.5rem;
  margin-bottom: 2rem;
}
.carousel-container:hover {
  border-color: var(--border-mid);
  box-shadow: 0 0 28px var(--accent-dim), 0 4px 20px rgba(0, 0, 0, 0.4);
}

.carousel-track {
  position: relative;
  width: 100%;
  height: 100%;
}

.carousel-slide {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  opacity: 0;
  visibility: hidden;
  transition: opacity 0.8s ease-in-out, visibility 0.8s ease-in-out;
  z-index: 1;
}

.carousel-slide.active {
  opacity: 1;
  visibility: visible;
  z-index: 2;
}

.carousel-slide img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.arrows {
  position: absolute;
  top: 50%;
  width: 34px;
  height: 34px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  transform: translateY(-50%);
  font-family: 'Rajdhani', sans-serif;
  font-size: 0.9rem;
  color: var(--text-muted);
  background: rgba(18, 24, 38, 0.9);
  border: 1px solid var(--border-mid);
  border-radius: var(--radius);
  cursor: pointer;
  z-index: 10;
  transition: color 0.2s var(--ease), border-color 0.2s var(--ease), background 0.2s var(--ease);
}
.arrows-prev { left: 10px; }
.arrows-next { right: 10px; }
.arrows:hover {
  color: var(--accent-bright);
  background: var(--bg-elevated);
  border-color: var(--accent);
}
.arrows:focus-visible,
.indicators span:focus-visible,
.indicators button:focus-visible {
  outline: 2px solid var(--accent-bright);
  outline-offset: 2px;
}

.indicators {
  position: absolute;
  bottom: 15px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 10px;
  z-index: 10;
}

.indicators span {
  width: 8px;
  height: 8px;
  background: var(--text-dim);
  border: 1px solid var(--border-mid);
  border-radius: 50%;
  cursor: pointer;
  transition: background 0.2s var(--ease), border-color 0.2s var(--ease), transform 0.2s var(--ease);
}

.indicators span.active {
  background: var(--accent);
  border-color: var(--accent-bright);
}

.indicators span:hover {
  background: var(--accent-bright);
  border-color: var(--accent);
  transform: translateY(-1px);
}

.previews-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.5rem;
  margin-top: 2.5rem;
}
.preview-card {
  display: flex;
  flex-direction: column;
  gap: 0.85rem;
  background: var(--bg-surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 2.25rem;
  text-decoration: none;
  transition: all 0.25s ease;
  position: relative;
  overflow: hidden;
}
.preview-card::before {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 2px;
  background: var(--accent);
  opacity: 0;
  transition: opacity 0.25s ease;
}
.preview-card:hover {
  border-color: var(--accent);
  transform: translateY(-4px);
  box-shadow: 0 12px 40px rgba(0,0,0,0.4);
}
.preview-card:hover::before { opacity: 1; }

.preview-title {
  font-size: 1.8rem;
  font-weight: 700;
  color: var(--text);
}
.preview-body {
  color: var(--text-muted);
  font-size: 0.95rem;
  line-height: 1.7;
  flex: 1;
}
.preview-cta {
  font-family: 'Rajdhani', sans-serif;
  font-weight: 600;
  font-size: 0.9rem;
  color: var(--accent);
  letter-spacing: 0.04em;
  margin-top: 0.5rem;
  transition: gap 0.2s;
}

/* ── Game Hero ─────────────────────────────────────────────── */
.eb-hero {
  position: relative;
  min-height: 90vh;
  display: flex;
  align-items: center;
  overflow: hidden;
}

.eb-hero-grid {
  position: absolute;
  inset: 0;
  background-image: linear-gradient(to top, #07090d 0%, rgba(255,255,255,0) 25%),url("/img/EE_BG.JPG");
}

.eb-hero-content {
  position: relative;
  z-index: 1;
  padding-top: 8rem;
  padding-bottom: 5rem;
}

.eb-title {
  font-size: clamp(2.8rem, 8vw, 6.5rem);
  font-weight: 700;
  letter-spacing: 0.06em;
  color: var(--text);
  line-height: 1;
  margin: 0.4rem 0 0.75rem;
  text-shadow: 0 0 60px rgba(43,150,255,0.2);
}

.eb-desc {
  max-width: 800px;
  font-size: 1rem;
  line-height: 1.75;
  margin-bottom: 2rem;
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.4; }
}

/* ── Mechanics ─────────────────────────────────────────────── */
.mechanics-showcase {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  column-gap: 3rem;
  row-gap: 1.25rem;
  margin-top: 2.5rem;
}
.mechanic-row {
  padding: 1.2rem 0;
}

.mech-copy {
  max-width: none;
}
.mech-header {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  margin-bottom: 0.5rem;
}
.mech-bullet {
  width: 0.65rem;
  height: 0.65rem;
  border-radius: 50%;
  background: var(--accent);
  flex-shrink: 0;
}
.mech-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-size: 1.55rem;
  color: var(--accent);
  filter: drop-shadow(0 0 18px rgba(96, 167, 255, 0.35));
}
.mech-title {
  font-family: 'Rajdhani', sans-serif;
  font-size: clamp(1.2rem, 2vw, 1.7rem);
  font-weight: 700;
  color: var(--text);
  margin: 0;
}
.mech-body {
  font-size: 0.96rem;
  color: var(--text-muted);
  line-height: 1.75;
  margin: 0;
}


/* ── Dev Notes ─────────────────────────────────────────────── */
.dev-intro {
  color: var(--text-muted);
  margin-bottom: 2.5rem;
  max-width: 560px;
}
.devnotes-carousel {
  width: 100%;
  max-width: 900px;
  margin: 0 auto;
}
.devnote-card {
  background: var(--bg-surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 2rem 2rem;
  transition: border-color 0.2s;
}
.devnotes-controls {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 1rem;
  margin-top: 1.25rem;
}
.devnotes-arrow {
  position: static;
  transform: none;
  flex: 0 0 34px;
}
.devnotes-indicators {
  position: static;
  left: auto;
  bottom: auto;
  transform: none;
  z-index: auto;
}
.devnotes-indicators button {
  width: 8px;
  height: 8px;
  padding: 0;
  background: var(--text-dim);
  border: 1px solid var(--border-mid);
  border-radius: 50%;
  cursor: pointer;
  transition: background 0.2s var(--ease), border-color 0.2s var(--ease), transform 0.2s var(--ease);
}
.devnotes-indicators button.active {
  background: var(--accent);
  border-color: var(--accent-bright);
}
.devnotes-indicators button:hover {
  background: var(--accent-bright);
  border-color: var(--accent);
  transform: translateY(-1px);
}
.devnote-meta {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-bottom: 0.6rem;
}
.devnote-date {
  font-family: 'Rajdhani', sans-serif;
  font-size: 0.75rem;
  letter-spacing: 0.12em;
  color: var(--accent);
}
.devnote-tag {
  font-family: 'Rajdhani', sans-serif;
  font-size: 0.68rem;
  font-weight: 600;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--accent);
  background: var(--accent-dim);
  border-radius: 3px;
  padding: 0.15rem 0.5rem;
}
.devnote-title {
  font-size: 1.1rem;
  font-weight: 600;
  color: var(--text);
  margin-bottom: 0.5rem;
}
.devnote-body { font-size: 0.9rem; color: var(--text-muted); line-height: 1.65; }

.devnotes-placeholder {
  margin-top: 2rem;
  color: var(--text-dim);
  font-size: 0.9rem;
  text-align: center;
}

/* ── Tech ──────────────────────────────────────────────────── */
.tech-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  margin-top: 2rem;
}
.tech-chip {
  font-family: 'Rajdhani', sans-serif;
  font-size: 0.85rem;
  font-weight: 500;
  letter-spacing: 0.06em;
  color: var(--text-muted);
  background: var(--bg-surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 0.45rem 1rem;
  transition: all 0.2s;
}
.tech-chip:hover {
  border-color: var(--accent);
  color: var(--accent);
}

@media (max-width: 600px) {
  .mechanics-showcase { grid-template-columns: 1fr; }
}
</style>
