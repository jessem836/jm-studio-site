<template>
  <main>
 <!-- ═══════════════ HERO ═══════════════ -->
    <section class="personal-hero">
      <div class="ph-grid"></div>
      <div class="container ph-content">
        <p class="hero-eyebrow">Welcome to my site!</p>
        <h1 class="ph-title">Jesse Mota</h1>
        <p class="hero-body">
          A Systems Analyst at HelloFresh and a self-taught game developer on the side. Western Governors University alumnus with a B.S. in Computer Science.
        </p>
      </div>
    </section>

    <!-- ═══════════════ ABOUT ═══════════════ -->
    <section id="about" class="section about-section">
      <div class="container">
        <div class="about-grid">
          <div class="about-text">
            <h2 class="section-title">About Me</h2>
            <p class="about-body">
             I currently possess a B.S. in Computer Science from Western Governors University and 2 certifications, ITIL 4 and LPI Linux.
             My next goal is to become Security+ or Network+ certified and in the future, obtain my Master's degree.
             I am also a self-taught game developer, creating Earthborn Evo, a top-down arcade roguelike in Unreal Engine 5. 
             <br><br>
             Currently, I am employed at HelloFresh as a Systems Analyst, 
             where I support and troubleshoot the warehouse and automation systems (WES & WCS), utilize SQL for data analysis, 
             and create scripts to automate tasks, all while building reports and documentation that drive operational improvements.
            <br><br>
             Take a look around to see my projects, skills, or get in touch!
            </p>
          </div>
          <div class="about-aside">
            <div class="about-stat-card">
              <div class="resume-section">
                <span class="resume-label">Education</span>
                <strong>B.S. Computer Science</strong>
                <span>Western Governors University</span>
              </div>

              <div class="resume-divider"></div>

              <div class="resume-section">
                <span class="resume-label">Current Role</span>
                <strong>Systems Analyst</strong>
                <span>HelloFresh</span>
              </div>

              <div class="resume-divider"></div>

              <div class="resume-section">
                <span class="resume-label">Core Skills</span>
                <p class="resume-skills">Python | SQL | Bash | JavaScript | Jira | Git | Unreal Engine 5 | Vue.js</p>
              </div>

              <div class="resume-divider"></div>

              <div class="resume-section">
                <span class="resume-label">Certifications</span>
                <p class="resume-skills">ITIL 4 Foundation | LPI Linux Essentials</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <div class="container"><div class="divider"></div></div>
    <!-- ═══════════════ PAGE PREVIEWS ═══════════════ -->
    <section class="section previews-section">
      <div class="container">
        <h2 class="section-title">What's Here</h2>
        <div class="previews-grid">

          <RouterLink to="/earthborn" class="preview-card preview-game">
            <h3 class="preview-title">Earthborn Evo</h3>
            <p class="preview-body">
              A top-down arcade roguelike — Galaga meets Risk of Rain.
              Pilot a ship, collect Shards, survive endless alien hordes.
              Follow the dev journey.
            </p>
            <span class="preview-cta">Explore the game →</span>
          </RouterLink>

          <RouterLink to="/personal" class="preview-card preview-personal">
            <h3 class="preview-title">Personal</h3>
            <p class="preview-body">
              National Parks photography, Warhammer 40K, and a
              deeper look at who I am outside of IT and game development.
            </p>
            <span class="preview-cta">See the gallery →</span>
          </RouterLink>

        </div>
      </div>
    </section>

  </main>
</template>
<style scoped>
/* ── Hero ──────────────────────────────────────────────────── */
.personal-hero {
  position: relative;
  min-height: 45vh;
  display: flex;
  align-items: flex-end;
  padding-bottom: 4rem;
  overflow: hidden;
}
.ph-grid {
  position: absolute;
  inset: 0;
  background-image:
  linear-gradient(rgba(28, 35, 54, 0.4) 1px, transparent 1px),
  linear-gradient(90deg, rgba(28, 35, 54, 0.4) 1px, transparent 1px);
  background-size: 60px 60px;
}
.ph-content { 
position: relative; z-index: 1; padding-top: 8rem; 
}
.ph-title {
  font-size: clamp(3.5rem, 9vw, 6rem);
  font-weight: 625;
  line-height: 1;
  color: var(--text);
  margin-bottom: 1rem;
  letter-spacing: -0.01em;
}

.hero-eyebrow {
  font-family: 'Rajdhani', sans-serif;
  font-size: 0.8rem;
  letter-spacing: 0.22em;
  color: var(--accent);
  margin-bottom: 0.5rem;
}



/* ── About ─────────────────────────────────────────────────── */
.about-grid {
  display: grid;
  grid-template-columns: 1fr 320px;
  gap: 4rem;
  align-items: center;
}
.about-body {
  color: var(--text-muted);
  font-size: 1rem;
  line-height: 1.75;
  max-width: 560px;
}
.about-stat-card {
  background: var(--bg-surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 2rem;
}

.resume-section {
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
  text-align: left;
}
.resume-section strong {
  font-family: 'Rajdhani', sans-serif;
  font-size: 1.05rem;
  color: var(--text);
}
.resume-section > span:last-child,
.resume-skills {
  font-size: 0.82rem;
  color: var(--text-dim);
  line-height: 1.5;
}
.resume-label {
  margin-bottom: 0.15rem;
  font-size: 0.68rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--accent);
}
.resume-divider {
  height: 1px;
  background: var(--border);
  margin: 1.15rem 0;
}
.resume-skills {
  margin: 0;
  color: var(--text);
}

/* ── Page Previews ──────────────────────────────────────────── */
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

/* ── Responsive ─────────────────────────────────────────────── */
@media (max-width: 800px) {
  .about-grid { grid-template-columns: 1fr; gap: 2.5rem; }
  .about-aside { max-width: 320px; }
  .previews-grid { grid-template-columns: 1fr; }
}
@media (max-width: 480px) {
  .hero-cta { flex-direction: column; }
}
</style>
