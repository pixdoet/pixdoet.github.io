---
title: "WebToys"
navbar-title: "Ian's WebToys!"

info_boxes:
  - title: "Welcome to WebToys!"
    content: |
      <strong>What's WebToys?</strong>

      WebToys are a collection of small, web based projects that I, or you, might find fun.

      They might be <strong style="font-size: 1.5em;">BIG</strong>, or they might be <span style="font-size: 0.85em;">smol</span>. 

      But they must be one thing, and MUST be: <span style="font-size:1.2em; font-family: 'Comic Sans Ms', 'Comic Sans', cursive;">fun</span>!

      <div class="light-blue">Coming soon...</div>
---

{% for box in page.info_boxes %}
  {% include infobox.html title=box.title content=box.content %}
{% endfor %}