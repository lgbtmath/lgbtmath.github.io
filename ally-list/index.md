---
title: Ally List
permalink: /ally-list/
description: Mathematicians who self-identify as allies to the LGBTQ+ community.
---

<section class="section">
  <div class="wrap">
    <div class="section__head">
      <p class="section__kicker">Visibility</p>
      <h1>The Ally List</h1>
      <p class="lede">Mathematicians who self-identify as allies to the LGBTQ+ community.</p>
    </div>

    <div class="callout" style="margin-bottom:2rem;">
      <p><strong>The Out and Ally Lists are moving.</strong> We are shifting the <a class="text-link" href="{{ '/outlist/' | relative_url }}">Out List</a> and Ally List to our <a class="text-link" href="{{ '/members/directory/' | relative_url }}">Member Directory</a> on MembershipWorks, and are no longer adding new names to the lists below. To be listed or to update your listing, <a class="text-link" href="{{ '/members/join/' | relative_url }}">join Spectra</a> or <a class="text-link" href="{{ '/members/sign-in/' | relative_url }}">sign in</a> to manage your member profile.</p>
    </div>

    <h2 style="font-size:1.2rem;">Legend</h2>
    {% include list-legend.html %}

    <div class="list-tools" style="margin-top:2rem;">
      <div class="form-row">
        <label for="allylist-search">Search the Ally List</label>
        <input type="text" id="allylist-search" placeholder="Name, institution…" data-filter-list="allylist" data-filter-count="allylist-count">
      </div>
      <p class="list-count" id="allylist-count" aria-live="polite">{{ site.data.allylist | size }} allies</p>
    </div>

    <div class="people-list people-list--cols" id="allylist">
      {% for p in site.data.allylist %}{% include person.html p=p %}{% endfor %}
    </div>
  </div>
</section>
