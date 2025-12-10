---
layout: home
title: Home
---

<div class="hero">
  <h1>Ferhad Mislim</h1>
  <p class="subtitle">Senior Full-Stack Software Engineer</p>
  <img src="{{ '/assets/images/ferhad1.png' | relative_url }}" alt="Ferhad Mislim" class="hero-image">
</div>

<div class="content-section">
  <h2>Profile</h2>
  <hr>
  
  <p>
    Full-stack software engineer specializing in backend architecture, distributed systems,
    and AI-driven automation. Experienced in designing scalable APIs, OCR pipelines, rules engines,
    and production-grade data workflows.
  </p>

  <h3>Core Expertise</h3>
  
  <div class="tags">
    <span class="tag">Python</span>
    <span class="tag">Django</span>
    <span class="tag">FastAPI</span>
    <span class="tag">PostgreSQL</span>
    <span class="tag">Redis</span>
    <span class="tag">Celery</span>
    <span class="tag">Kafka</span>
    <span class="tag">Docker</span>
    <span class="tag">AWS</span>
    <span class="tag">TypeScript</span>
    <span class="tag">React</span>
    <span class="tag">Next.js</span>
  </div>

  <h3>Focus Areas</h3>
  
  <div class="skill">
    <p class="skill-name">System Architecture</p>
    <div class="skill-bar">
      <div class="skill-fill" style="width: 95%"></div>
    </div>
  </div>

  <div class="skill">
    <p class="skill-name">Backend Engineering</p>
    <div class="skill-bar">
      <div class="skill-fill" style="width: 92%"></div>
    </div>
  </div>

  <div class="skill">
    <p class="skill-name">AI / Automation Systems</p>
    <div class="skill-bar">
      <div class="skill-fill" style="width: 88%"></div>
    </div>
  </div>
</div>

<div class="content-section">
  <h2>Selected Work</h2>
  <hr>

  <div class="project-card">
    <h4>AI-Driven OCR & Entity Extraction Platform</h4>
    <p>
      Built distributed OCR and entity extraction pipelines with job orchestration, retries,
      and auto-population of structured data.
    </p>
  </div>

  <div class="project-card">
    <h4>Rules Engine for Financial & Compliance Systems</h4>
    <p>
      Designed dynamic rule evaluation engines with safe literal parsing, performance optimization,
      and human-readable result rendering.
    </p>
  </div>

  <div class="project-card">
    <h4>Workflow Automation for Complex Web Interfaces</h4>
    <p>
      Developed browser-assisted automation tools that guide users through multi-step enterprise UIs.
    </p>
  </div>
</div>

<div class="content-section">
  <h2>Contact</h2>
  <hr>

  <div class="contact-item">
    <i class="fa-solid fa-location-dot"></i>
    <span>Oakville, Ontario, Canada</span>
  </div>

  <div class="contact-item">
    <i class="fa-solid fa-envelope"></i>
    <a href="mailto:{{ site.email }}">{{ site.email }}</a>
  </div>

  <div class="contact-item">
    <i class="fa-brands fa-github"></i>
    <a href="https://github.com/{{ site.github_username }}" target="_blank">github.com/{{ site.github_username }}</a>
  </div>

  <div class="contact-item">
    <i class="fa-brands fa-linkedin"></i>
    <a href="https://linkedin.com/in/{{ site.linkedin_username }}" target="_blank">linkedin.com/in/{{ site.linkedin_username }}</a>
  </div>
</div>