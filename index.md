---
title: Home

info_boxes:
  - title: "Welcome!"
    content: |
      Hi people...just saw [this video](https://www.youtube.com/watch?v=LakqV60SfLE) on a shitty dev portfolio and decided to make my own! Hope y'all don't roast this hard lmao :pray:
      
      Also, this page has been rewritten with a templating engine ([Jekyll](https://jekyllrb.com/))! Hopefully this means I'll update this website more...
  - title: "My Projects"
    content: |
      <strong>[Crowd Detection System (CDS)](https://github.com/pixdoet/cd_cam)</strong>

      System to detect potential crowd crushing cases with pattern recognition.

      <div class="light-blue">Proud winner of YIC 2023 Gold Award (Klang Valley Region)</div>

      <strong>[aMuseMent](https://github.com/pixdoet/aMuseMent)</strong>

      Download and save YouTube Music songs to iTunes, with metadata and album art!


      ...more projects coming soon!
  - title: "About Me"
    content: |
      <strong class="light-blue">Basic info:</strong>

      Name: Ian Hiew

      Age: 19

      Gender: Male

      <strong class="light-blue">Education:</strong>

      Secondary: Chong Hwa Independent High School, Kuala Lumpur (SPM Level)

      University: Asia Pacific University
      - Foundation in Computing Technology (Class of 2025)
      - Bachelor of Science (Honours) in Information Technology with a specialism in Internet of Things (IoT) (expected 2029)
---

{% for box in page.info_boxes %}
  {% include infobox.html title=box.title content=box.content %}
{% endfor %}