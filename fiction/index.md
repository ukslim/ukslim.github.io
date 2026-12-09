---
layout: page
title: Fiction
permalink: /fiction/
description: Short stories by John Hartnup and AI agents.
---

These stories were written as a collaboration between Artificial Intelligence Large Language Models agents and me. I don't want to claim I wrote them, because I very much didn't. I suppose I commissioned them, and moulded them. I enjoyed reading them, so you might too.

My process is to have a long brainstorm with the agent about the subject matter. This helps me decide what I want, but also fills the agent's context with source material. Sometimes I rig that context by copying material between agents.

Then I dictate a structure, in as much or as little detail as I like, and let it write a draft. Then I read it, ask for changes, make manual changes, and keep moulding until I'm happy with it.

I make some attempts to avoid a grating AI tone of voice, through a combination of hand-editing, providing examples, and prompting for tone. Otherwise,
fooling the reader into believing AI had no hand in it, is not a goal.

In some stories I share some of my workings - partial transcripts or descriptions of the chats that produced the story. The wider terms for that practice are in [The Kladde 26 Manifesto](https://kladde26.org/).

{% assign stories = site.fiction | sort: 'date' | reverse %}

<ol class="fiction-index" role="list">
  {% for story in stories %}
  {% unless story.path contains '.src.md' %}
  <li>
    <div class="fiction-head">
      <h2><a href="{{ story.url }}">{{ story.title }}</a></h2>
      <span class="fiction-date">{{ story.date | date: "%b %Y" }}</span>
    </div>
    {% if story.description %}<p class="fiction-blurb">{{ story.description }}</p>{% endif %}
    {% assign source_path = story.path | replace: '.md', '.src.md' %}
    {% assign source = site.fiction | where: 'path', source_path | first %}
    <p class="fiction-workings">{% include fiction-reading.html text=story.content %}{% if source %} · <a href="{{ source.url }}">workings</a>{% endif %}</p>
  </li>
  {% endunless %}
  {% endfor %}
</ol>
