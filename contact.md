---
title: "Contact"

info_boxes:
  - title: "Contact me"
    content: |
      <strong>My email</strong>

      Please do contact me on my email address! Any forms of other contact should proceed after initial contact by email.

      My email address (click to copy):

      <div class="light-blue">
        pixdo.et AT gmail DOT com
      </div>

      <button onclick="navigator.clipboard.writeText('pixdo.et@gmail.com')">Copy address!</button>
  - title: "Socials"
    content: |
      <strong>My socials</strong>

      I'm half active on most of my socials on the sidebar. If you know me by my socials not listed here, keep it a secret (shhhh)

      You can contact me on GitHub and I'll most likely respond, especially if it's towards a project that I maintain (issues/pull requests etc.)

      For professional contact though I highly recommend contacting me through email!
---

{% for box in page.info_boxes %}
  {% include infobox.html title=box.title content=box.content %}
{% endfor %}