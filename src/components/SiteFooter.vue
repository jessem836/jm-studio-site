<template>
  <footer id="contact" class="site-footer">
    <div class="container">
      <div class="footer-inner">
        <span class="footer-brand">JM<span class="dot">.</span></span>
        <p class="footer-copy">Jesse M. and JM Studios | Built with Vue 3 + Vite.</p>
        <div class="footer-contact">
          <h2 class="footer-contact-title">Contacts</h2>
          <nav class="footer-links" aria-label="Contact links">
            <a href="https://github.com/jessem836" target="_blank" rel="noopener">
              <svg aria-hidden="true" viewBox="0 0 24 24" fill="currentColor"><path d="M12 0C5.37 0 0 5.37 0 12c0 5.3 3.438 9.8 8.205 11.385.6.113.82-.258.82-.577 0-.285-.01-1.04-.015-2.04-3.338.724-4.042-1.61-4.042-1.61C4.422 18.07 3.633 17.7 3.633 17.7c-1.087-.744.084-.729.084-.729 1.205.084 1.838 1.236 1.838 1.236 1.07 1.835 2.809 1.305 3.495.998.108-.776.417-1.305.76-1.605-2.665-.3-5.466-1.332-5.466-5.93 0-1.31.465-2.38 1.235-3.22-.135-.303-.54-1.523.105-3.176 0 0 1.005-.322 3.3 1.23.96-.267 1.98-.399 3-.405 1.02.006 2.04.138 3 .405 2.28-1.552 3.285-1.23 3.285-1.23.645 1.653.24 2.873.12 3.176.765.84 1.23 1.91 1.23 3.22 0 4.61-2.805 5.625-5.475 5.92.42.36.81 1.096.81 2.22 0 1.606-.015 2.896-.015 3.286 0 .315.21.69.825.57C20.565 21.795 24 17.295 24 12c0-6.63-5.37-12-12-12"/></svg>
              <span>GitHub</span>
            </a>
            <a href="https://www.linkedin.com/in/jessem836/" target="_blank" rel="noopener" style="margin-right: -2rem;">
              <svg aria-hidden="true" viewBox="0 0 24 24" fill="currentColor"><path d="M19 0h-14c-2.761 0-5 2.239-5 5v14c0 2.761 2.239 5 5 5h14c2.762 0 5-2.239 5-5v-14c0-2.761-2.238-5-5-5zm-11 19h-3v-11h3v11zm-1.5-12.268c-.966 0-1.75-.79-1.75-1.764s.784-1.764 1.75-1.764 1.75.79 1.75 1.764-.783 1.764-1.75 1.764zm13.5 12.268h-3v-5.604c0-3.368-4-3.113-4 0v5.604h-3v-11h3v1.765c1.396-2.586 7-2.777 7 2.476v6.759z"/></svg>
              <span>LinkedIn</span>
            </a>
            <a class="footer-email" href="mailto:jessemota836@gmail.com">
              <svg aria-hidden="true" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="m3 7 9 6 9-6"/></svg>
              <span>jessemota836@gmail.com</span>
            </a>
          </nav>
        </div>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.site-footer {
  border-top: 1px solid var(--border);
  padding: 2rem 0;
  margin-top: 4rem;
}
.footer-inner {
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  align-items: center;
  gap: 0.75rem 1rem;
}
.footer-brand {
  font-family: 'Rajdhani', sans-serif;
  font-weight: 1000;
  font-size: 1.2rem;
  color: var(--text);
}
.footer-brand .dot { color: var(--accent); }
.footer-copy {
  color: var(--text-dim);
  font-size: 0.85rem;
  text-align: center;
}
.footer-contact { justify-self: end; }
.footer-contact-title {
  margin-bottom: 0.4rem;
  color: var(--accent);
  font-size: 0.75rem;
  letter-spacing: 0.16em;
  text-align: right;
}
.footer-links {
  display: grid;
  grid-template-columns: auto auto;
  justify-content: end;
  gap: 0.5rem 0.75rem;
}
.footer-email {
  grid-column: 1 / -1;
  justify-self: end;
}
.footer-links a {
  display: inline-flex;
  align-items: center;
  gap: 0.3rem;
  font-size: 0.8rem;
  color: var(--text-muted);
  transition: color 0.2s;
}
.footer-links a:hover { color: var(--accent); }
.footer-links svg {
  width: 13px;
  height: 13px;
  color: var(--accent);
}

@media (max-width: 700px) {
  .footer-inner { grid-template-columns: 1fr 1fr; }
  .footer-copy {
    grid-row: 2;
    grid-column: 1 / -1;
    justify-self: center;
  }
}
</style>
