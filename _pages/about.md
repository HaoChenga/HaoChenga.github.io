---
layout: about
title: Home
permalink: /
description: Haocheng Peng is a PhD student at Zhejiang University researching 3D perception, robot navigation, and scalable, generalizable spatial intelligence.
---

<section class="hero" id="about" aria-labelledby="biography-title">
  <div class="hero-copy">
    <h1 id="biography-title">Biography</h1>
    <p class="hero-bio">
      I am a PhD student in the <a href="http://www.cs.zju.edu.cn/" target="_blank" rel="noopener noreferrer">College of Computer Science and Technology</a> at <a href="https://www.zju.edu.cn/english/" target="_blank" rel="noopener noreferrer">Zhejiang University</a>, affiliated with the <a href="http://www.cad.zju.edu.cn/index.html" target="_blank" rel="noopener noreferrer">State Key Laboratory of CAD&amp;CG</a>, under the supervision of <a href="https://zhpcui.github.io/" target="_blank" rel="noopener noreferrer">Prof. Zhaopeng Cui</a>.
    </p>
    <p class="hero-bio">
      My research focuses on <strong>3D perception and navigation</strong>, with a broader goal of <strong>developing scalable and generalizable spatial intelligence</strong> that enables <strong>robots to navigate diverse real-world environments</strong>.
    </p>
  </div>

  <aside class="portrait-card" aria-labelledby="profile-name">
    <div class="portrait-frame">
      <img src="{{ '/assets/img/profile_pic.png' | relative_url }}" alt="Portrait of Haocheng Peng" width="250" height="351">
    </div>
    <p class="profile-name" id="profile-name">Haocheng Peng <span>(彭好成)</span></p>
    <div class="profile-links" aria-label="Profile links">
      <a href="mailto:haochengpeng@zju.edu.cn"><i class="fas fa-envelope" aria-hidden="true"></i> Email</a>
      <a href="https://github.com/HaoChenga" target="_blank" rel="noopener noreferrer"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a>
      <a class="profile-scholar" href="https://scholar.google.com/citations?user=iKN9NJkAAAAJ&amp;hl=en" target="_blank" rel="noopener noreferrer"><i class="ai ai-google-scholar" aria-hidden="true"></i> Google Scholar</a>
    </div>
  </aside>
</section>

<section class="home-section split-section" id="news" aria-labelledby="news-title">
  <div class="section-label">
    <h2 id="news-title">News</h2>
  </div>
  <div class="section-content">
    {% include news.html %}
  </div>
</section>

<section class="home-section" id="publications" aria-labelledby="publications-title">
  <div class="section-heading section-heading-row">
    <div>
      <h2 id="publications-title">Publications</h2>
    </div>
    <a class="text-link" href="{{ '/publications/' | relative_url }}" hidden>View publication list <span aria-hidden="true">↗</span></a>
  </div>
  <div class="publications">
    {% bibliography -f {{ site.scholar.bibliography }} %}
  </div>
</section>

<section class="home-section split-section experience-section" id="experience" aria-labelledby="experience-title">
  <div class="section-label">
    <h2 id="experience-title">Experience</h2>
  </div>
  <div class="section-content">
    {% include experience.html %}
  </div>
</section>

<section class="home-section split-section services-section" id="services" aria-labelledby="services-title">
  <div class="section-label">
    <h2 id="services-title">Services</h2>
  </div>
  <div class="section-content">
    <p class="service-summary">Reviewer for ECCV, NeurIPS, IEEE RA-L, ICRA, IROS</p>
  </div>
</section>
