---
layout: side-quests
title: Side Quests
seo_title: Side quests, speaking, book & podcast | Varun Choraria
intro: "Things I make and share outside my job: projects, talks, a book, and a podcast."
description: Explore my open-source AI projects and experiments, plus talks on product marketing and GTM, my book, and The Edge Podcast.
last_modified_at: 2026-12-27
mcp: true
mcp_note: >-
  Before you install any of these: <a href="/mcp/">connect my MCP server</a> and let your coding agent tell you what they actually do.
ask_quip: "Or tap one below and ask which one deserves a GitHub star."
---
<nav aria-label="On this page">
  <p><a href="#projects-quests">Projects</a> · <a href="#speaking">Speaking</a> · <a href="#book">Book</a> · <a href="#podcast">Podcast</a></p>
</nav>


{% assign quest_groups = "Projects" | split: "," %}
{% for group in quest_groups %}
  {% assign group_quests = site.data.quests | where: "group", group %}
  <section class="projects-category" aria-labelledby="{{ group | slugify }}-quests">
    <h2 id="{{ group | slugify }}-quests">{% if group == "Projects" %}<span id="personal-quests"></span><span id="experiments-quests"></span>{% endif %}{{ group }}</h2>
    <ul class="repo-list quest-directory">
      {% for quest in group_quests %}
        <li>
          <div class="quest-heading">
            {% if quest.link %}
              {% if quest.link contains 'http' %}
                <a class="repo-link" href="{{ quest.link }}" target="_blank" rel="noopener noreferrer">
              {% else %}
                <a class="repo-link" href="{{ quest.link | relative_url }}">
              {% endif %}
                {% if quest.icon %}{% include logo.html name=quest.icon %}{% endif %}
                <span>{{ quest.name }}</span>
              </a>
            {% else %}
              <strong>{{ quest.name }}</strong>
            {% endif %}
            <span class="quest-state" data-status="{{ quest.status }}">{{ quest.status }}</span>
          </div>
          {% assign related_essay = nil %}
          {% if quest.essay %}{% assign related_essay = site.posts | where: "slug", quest.essay | first %}{% endif %}
          <p>{{ quest.description }}{% assign has_source = false %}{% if quest.repo_url and quest.link %}{% unless quest.link contains 'http' %}{% assign has_source = true %} <br><a href="{{ quest.repo_url }}" target="_blank" rel="noopener noreferrer" aria-label="{{ quest.name | escape }} source code">Source code</a>{% endunless %}{% endif %}{% if related_essay %}{% if has_source %} · {% else %} <br>{% endif %}Related essay: <a href="{{ related_essay.url | relative_url }}">{{ related_essay.title | escape }}</a>{% endif %}</p>
        </li>
      {% endfor %}
    </ul>
  </section>
{% endfor %}

---

## Speaking <span class="quest-state" data-status="Live">Available for speaking engagements</span>
{: #speaking}

### Product Marketing

- [(Wynter) Building a Cohesive Powerhouse for B2B Enterprise SaaS](https://www.youtube.com/watch?v=EG65TZ_Itz4&t=647s)
- [GTM-101 For B2B Startups: AIC Prestige, AIM, Niti Aayog, Microsoft For Startups](https://www.youtube.com/watch?v=yNDnIpA3WYA)
- [Growth hacking product marketing](https://youtu.be/KWClyMaIC20?si=3zI4DlLa2xUmoRlp)
- Product Marketing Alliance: "What Good Looks Like: The Research Inputs Behind High-Performing PLG Funnels" at the Customer & Market Research Summit

### Career

- [Artha Series E3: Career Frameworks at Jai Hind College, Mumbai](https://www.youtube.com/watch?v=enSvK4A01JA&t=2950s)
- [Keynote at BIT](https://www.youtube.com/watch?v=A0a-WjeKr5E&list=PL8UKaHt0PXy4dpqYDpzHxpQ00nDdc45ZA)

### Judging

- [Startup event at BIT](https://youtu.be/oQzBJCKSmFU?si=-IwDf1unhDOdn0Oo)

Want me to speak at your event, join a panel, or appear on your podcast? [Get in touch](/contact/).

---

## Book

### Miracle-preneuring: Why anyone can and should be an entrepreneur <span class="quest-state" data-status="Live">Live</span>
{: #miracle-preneuring-why-anyone-can-and-should-be-an-entrepreneur}

**2016**

Available on [Amazon](https://www.amazon.com/Miracle-preneuring-Why-anyone-should-entrepreneur-ebook/dp/B01IT0WN5C?sr=8-1), [Apple Books](https://books.apple.com/us/book/miracle-preneuring/id1137891452), and [eBay](https://www.ebay.com/itm/395268053664).

Wrote, edited, and self-published across platforms. Worked with PR for distribution across 50+ outlets including Forbes, Entrepreneur, and Morning Star. Officially launched at Cafe Coffee Day HQ in Bangalore.

YouTube promos:

- [#1](https://youtu.be/mG9VlVG0J64?si=Nz8zA0Fhi9nZFx5u)
- [#2](https://youtu.be/bqNYRDoU2_4?si=wiG4hk7OmuxzGdkE)
- [#3](https://youtu.be/4lSpcp8-U8E?si=gb3w2DbONw7HinYi)

---

## Podcast

### [The Edge Podcast for CHROs](https://www.youtube.com/@theedgepodcastforchros3212) <span class="quest-state" data-status="Retired">Retired</span>
{: #the-edge-podcast-for-chros}

**2021**: co-hosted two seasons exploring the future of work, with guests from GoJek, Infosys, Oracle, MetLife, Ather Energy, Razorpay, Zoho, Doist, and others.

**Start here.** 4 episodes worth your time:

- **Oracle**: [Masterclass on people, process, and productivity](https://www.youtube.com/watch?v=6i42aSUYZKk), with Shaakun Khanna
- **Infosys**: [Reskilling and the skills passport](https://www.youtube.com/watch?v=bkswfulI3IM), with Richard Lobo, EVP & Head of Human Resources
- **Ather Energy**: [Building culture from ground zero](https://www.youtube.com/watch?v=cwHUMaHXOjY), with Sunitha Lal, CHRO
- **Doist**: [Rethinking organisational culture, remote or not](https://www.youtube.com/watch?v=e-rOTNROIAo), with Andrew Gobran, People Ops

**Full playlists:** [Season 1: return to work and remote work](https://www.youtube.com/playlist?list=PL8OJ-OTWd9gLyxP9ezKm1TBWWsvYHj2Ov) · [Season 2: compensation and other deep dives](https://www.youtube.com/playlist?list=PL8OJ-OTWd9gK_fWVv0-ixaCBGXWI8e6Cw) · [Quick takes](https://www.youtube.com/playlist?list=PL8OJ-OTWd9gJux_Y8no_EDXz9VNT_Qzyt) · [Seeing Beyond: futuristic trends](https://www.youtube.com/playlist?list=PL8OJ-OTWd9gIWqCTeV0k7vBvZPEfQgYu-)

### Moneycontrol

- [A guide to how organisations need to reset people practices for "new normal"](https://www.moneycontrol.com/news/business/a-guide-to-how-organisations-need-to-reset-people-practices-for-new-normal-6929301.html)
- [Future of work: 6 things everyone needs to know about product management](https://www-moneycontrol-com.cdn.ampproject.org/c/s/www.moneycontrol.com/news/trends/features-2/6-things-everyone-needs-to-learn-about-product-management-6783491.html/amp)
- [5 signs that the creator economy has arrived in India](https://www.moneycontrol.com/news/business/here-are-5-signs-that-creator-economy-has-arrived-in-india-6663691.html)
- [When you go fully remote, terms and conditions apply](https://www.moneycontrol.com/news/business/when-you-go-fully-remote-terms-and-conditions-apply-6532991.html)
- [The varied shades of remote work](https://www.moneycontrol.com/news/business/the-varied-shades-of-remote-work-6435401.html)
