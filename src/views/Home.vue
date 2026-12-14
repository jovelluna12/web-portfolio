<script setup>
import SiteHeader from '../components/SiteHeader.vue'
</script>

<template>
  <div class="site-shell">
    <a class="skip-link" href="#main">Skip to content</a>

    <SiteHeader />

    <main id="main">
      <section id="top" class="hero page-width" aria-labelledby="hero-title">
        <div class="hero-copy">
          <p class="eyebrow"><span class="availability-dot"></span> Based in the Philippines · Working worldwide</p>
          <h1 id="hero-title">Thoughtful code.<br /><span>Useful things.</span></h1>
          <p class="hero-intro">
            I'm Jovel, a full stack developer building and improving web applications with care—from the first feature to the production details.
          </p>
          <div class="hero-actions">
            <a class="button button-dark" href="#work">Explore my work <span aria-hidden="true">↓</span></a>
            <a class="text-link" href="mailto:jovelchristerluna.professional@gmail.com">Get in touch <span aria-hidden="true">↗</span></a>
          </div>
          <div class="hero-meta">
            <span>PHP · Laravel · WordPress</span>
            <span class="meta-separator" aria-hidden="true"></span>
            <span>3+ years in web development</span>
          </div>
        </div>

        <div class="hero-visual" aria-label="Preview of JCL Dashboard, a headless CMS project">
          <div class="visual-heading">
            <span class="window-dots" aria-hidden="true"><i></i><i></i><i></i></span>
            <span>Selected build <b>01 / 03</b></span>
          </div>
          <div class="dashboard-preview">
            <img
              src="/images/jcl-dashboard/landing-page.bmp"
              alt="JCL Dashboard landing page showing its headless CMS feature overview"
              fetchpriority="high"
            />
          </div>
          <div class="visual-caption">
            <div><span class="caption-label">PERSONAL PROJECT</span><strong>JCL Dashboard</strong></div>
            <span class="caption-arrow" aria-hidden="true">↗</span>
          </div>
          <div class="floating-note"><span class="note-icon" aria-hidden="true">✳</span> Built for flexible content delivery</div>
        </div>
      </section>

      <div class="ticker" aria-label="Areas of expertise">
        <div class="ticker-inner">
          <span>Laravel</span><i>✳</i><span>WordPress</span><i>✳</i><span>JavaScript</span><i>✳</i><span>Vue</span><i>✳</i><span>Product thinking</span><i>✳</i><span>Laravel</span><i>✳</i><span>WordPress</span>
        </div>
      </div>

      <section id="about" class="about-section page-width section-pad" aria-labelledby="about-title">
        <div class="section-kicker"><span>01</span> A little about me</div>
        <div class="about-content">
          <h2 id="about-title">Good software starts with <span>understanding the problem.</span></h2>
          <div class="about-copy">
            <p>
              I’m a developer from the Philippines with more than three years of experience creating, maintaining, and improving websites and web applications. I’ve worked with teams and clients across the US, UK, and Australia.
            </p>
            <p>
              My work spans Laravel applications and WordPress sites—from implementing new features to figuring out what’s going wrong in a live product. I like getting to the heart of a requirement, making considered technical choices, and leaving a codebase easier to work with.
            </p>
            <a class="text-link" href="https://www.linkedin.com/in/jovelluna12" target="_blank" rel="noreferrer">More about my experience <span aria-hidden="true">↗</span></a>
          </div>
        </div>
        <div class="principles">
          <article>
            <span class="principle-number">01 / Understand</span>
            <h3>Start with the why</h3>
            <p>Clarify the real need and expected behavior before reaching for a solution.</p>
          </article>
          <article>
            <span class="principle-number">02 / Maintain</span>
            <h3>Make change easier</h3>
            <p>Build with the next developer—and the next requirement—in mind.</p>
          </article>
          <article>
            <span class="principle-number">03 / Own it</span>
            <h3>Follow through</h3>
            <p>Test, troubleshoot, and refine until the work holds up beyond the happy path.</p>
          </article>
        </div>
      </section>

      <section id="work" class="work-section section-pad" aria-labelledby="work-title">
        <div class="page-width">
          <div class="section-kicker"><span>02</span> Selected work</div>
          <div class="section-heading">
            <h2 id="work-title">A few things I’ve <span>worked on.</span></h2>
            <p>A mix of independent builds and real-world product work. Some client work is described in general terms to respect confidentiality.</p>
          </div>

          <div class="project-grid">
            <article class="project-card project-feature">
              <a class="project-image dashboard-image" href="https://github.com/jovelluna12/jcl-dashboard" target="_blank" rel="noreferrer" aria-label="View JCL Dashboard on GitHub">
                <img src="/images/jcl-dashboard/posts-management.bmp" alt="JCL Dashboard post management interface" loading="lazy" />
                <span class="image-link" aria-hidden="true">↗</span>
              </a>
              <div class="project-info">
                <div class="project-topline"><span>PERSONAL PROJECT</span><span>01 / 03</span></div>
                <h3>JCL Dashboard</h3>
                <p>A headless CMS concept built around structured content, role-based access, and an API that lets a frontend stay in control of its presentation.</p>
                <div class="tag-list"><span>Laravel</span><span>Vue</span><span>REST API</span><span>Sanctum</span></div>
                <a class="project-link" href="https://github.com/jovelluna12/jcl-dashboard" target="_blank" rel="noreferrer">Explore on GitHub <span aria-hidden="true">↗</span></a>
              </div>
            </article>

            <article class="project-card">
              <div class="project-art theme-art" aria-hidden="true">
                <div class="theme-browser">
                  <div class="browser-bar"><i></i><i></i><i></i><span>jovel-starter-theme</span></div>
                  <div class="theme-layout"><span class="layout-line"></span><span class="layout-title"></span><span class="layout-copy"></span><span class="layout-button"></span><span class="layout-image"></span></div>
                </div>
                <span class="art-caption">A practical starting point<br />for WordPress projects</span>
              </div>
              <div class="project-info">
                <div class="project-topline"><span>PERSONAL PROJECT</span><span>02 / 03</span></div>
                <h3>Jovel Starter Theme</h3>
                <p>A standalone WordPress theme shaped by the needs of real website projects: clear structure, reusable patterns, and room to adapt.</p>
                <div class="tag-list"><span>WordPress</span><span>PHP</span><span>JavaScript</span></div>
                <a class="project-link" href="https://github.com/jovelluna12/jovel-starter-theme" target="_blank" rel="noreferrer">Explore on GitHub <span aria-hidden="true">↗</span></a>
              </div>
            </article>

            <article class="project-card">
              <div class="project-art property-art" aria-hidden="true">
                <div class="property-window">
                  <div class="property-sidebar"><b>PROPERTY<span>DESK</span></b><i></i><i></i><i></i><i></i></div>
                  <div class="property-main"><span class="property-greeting">Workspace overview</span><span class="property-stat"></span><span class="property-stat short"></span><span class="property-table"></span></div>
                </div>
                <span class="art-caption">Production app<br />feature & maintenance work</span>
              </div>
              <div class="project-info">
                <div class="project-topline"><span>CLIENT WORK · ANONYMIZED</span><span>03 / 03</span></div>
                <h3>Property management platform</h3>
                <p>Extended an existing Laravel application with practical features and bug fixes, carefully preserving established workflows.</p>
                <div class="tag-list"><span>Laravel</span><span>MySQL</span><span>JavaScript</span><span>SCSS</span></div>
              </div>
            </article>
          </div>

          <div class="more-work">
            <div><span class="more-work-icon" aria-hidden="true">↗</span><p><strong>More in the day-to-day</strong><br />WordPress builds, business websites, eCommerce, and a nature park booking experience.</p></div>
            <div class="more-work-links">
              <RouterLink class="text-link" :to="{ name: 'projects' }">See all projects <span aria-hidden="true">↗</span></RouterLink>
              <a class="text-link" href="https://github.com/jovelluna12" target="_blank" rel="noreferrer">GitHub <span aria-hidden="true">↗</span></a>
            </div>
          </div>
        </div>
      </section>

      <section id="approach" class="toolkit-section section-pad" aria-labelledby="toolkit-title">
        <div class="page-width toolkit-layout">
          <div>
            <div class="section-kicker"><span>03</span> The toolkit</div>
            <h2 id="toolkit-title">Tools are useful.<br /><span>Good judgment matters more.</span></h2>
            <p class="toolkit-intro">I choose the approach that fits the product, the team, and what needs to happen next. These are the tools I’ve worked with across that process.</p>
          </div>
          <div class="toolkit-list">
            <div><span>Backend</span><p>PHP <i>·</i> Laravel <i>·</i> MySQL <i>·</i> REST APIs</p></div>
            <div><span>Frontend</span><p>JavaScript <i>·</i> Vue <i>·</i> React <i>·</i> HTML & CSS</p></div>
            <div><span>Platforms</span><p>WordPress <i>·</i> WooCommerce <i>·</i> Headless CMS</p></div>
            <div><span>Workflow</span><p>Git <i>·</i> Linux / SSH <i>·</i> Deployment <i>·</i> AI-assisted development</p></div>
          </div>
        </div>
      </section>

      <section id="contact" class="contact-section page-width section-pad" aria-labelledby="contact-title">
        <div class="contact-card">
          <div class="contact-copy">
            <div class="section-kicker"><span>04</span> Have something in mind?</div>
            <h2 id="contact-title">Let’s make it <span>work well.</span></h2>
            <p>Have a project, an opportunity, or an existing app that needs a thoughtful hand? I’d be glad to hear what you’re working on.</p>
            <a class="button button-light" href="mailto:jovelchristerluna.professional@gmail.com">Start a conversation <span aria-hidden="true">↗</span></a>
          </div>
          <div class="contact-links">
            <a href="mailto:jovelchristerluna.professional@gmail.com"><span>Email</span>jovelchristerluna.professional@gmail.com <b aria-hidden="true">↗</b></a>
            <a href="https://www.linkedin.com/in/jovelluna12" target="_blank" rel="noreferrer"><span>LinkedIn</span>Connect with me <b aria-hidden="true">↗</b></a>
            <a href="https://github.com/jovelluna12" target="_blank" rel="noreferrer"><span>GitHub</span>See what I’m building <b aria-hidden="true">↗</b></a>
          </div>
          <span class="contact-stamp" aria-hidden="true">JL</span>
        </div>
      </section>
    </main>

    <footer class="site-footer page-width">
      <a class="footer-brand" href="#top">Jovel Luna<span>Building with intention.</span></a>
      <span>© {{ new Date().getFullYear() }} Jovel Christer Luna</span>
      <a href="#top">Back to top ↑</a>
    </footer>
  </div>
</template>
