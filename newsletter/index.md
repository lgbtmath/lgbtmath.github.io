---
title: Newsletter
permalink: /newsletter/
description: Spectra's newsletters, with news and events from the community.
---

<section class="section">
  <div class="wrap">
    <div class="section__head">
      <p class="section__kicker">About</p>
      <h1>Newsletter</h1>
      <p class="lede">News, events and announcements from the Spectra community. To get future issues and other updates by email, join our <a class="text-link" href="{{ '/join/#mailing-list' | relative_url }}">mailing list</a>.</p>
    </div>

    <div class="grid grid--2">
      {% for issue in site.data.newsletters %}
      <div class="card">
        <p class="meta">{{ issue.season }}</p>
        <h3>{{ issue.title }}</h3>
        <p>{{ issue.summary }}</p>
        <a class="btn" href="{{ issue.file | relative_url }}">Read the newsletter (PDF)</a>
      </div>
      {% endfor %}
    </div>
  </div>
</section>
