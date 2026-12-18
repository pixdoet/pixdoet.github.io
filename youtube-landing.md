---
title: YouTube Landing

info_boxes:
  - title: "Woah..."
    content: |
      <strong>If you arrived here, it's because I haven't updated my YouTube channel id somewhere...</strong>

      <a href="https://youtube.com/@Pixdoet"><button>Click here to my channel</button></a>

      ... or click the sidebar button

      <span style="font-size:0.85em">also youtube lmfao</span>
  
---

{% for box in page.info_boxes %}
  {% include infobox.html title=box.title content=box.content %}
{% endfor %}