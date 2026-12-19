---
layout: single
title: "Fun"
author_profile: true
permalink: /fun/
---

I love to explore the outdoors! Here are a bunch of pictures from my travels.

{% comment %}
  One line per photo: file | caption (caption optional). Photos keep their
  own shape and flow into columns, so you can add or reorder lines freely.
  The bottom of the collage is faded out, and the parks map hidden, until
  "See more" is clicked (collapsed height set by .collage-wrap in main.scss). Click any photo to
  open it full size (the theme's built-in lightbox).
{% endcomment %}
{% capture photos %}
rrg.jpg|Red River Gorge
acatenango1.jpg|Acatenango
marathon.jpg|Wineglass
bryce.jpg|Bryce Canyon
yosemite1.jpg|Yosemite
joes.jpg|Joe's Valley
icecave.jpg|Vatnajökull
crater.jpg|Haleakalā
rumney2.jpg|Rumney Rocks
hueco2.jpg|Hueco Tanks
tri.jpg|Musselman
adirondacks.jpg|Adirondacks
hueco.jpg|Hueco Tanks
gavea.jpg|Pedra da Gávea
kayak.jpg|Channel Islands
moabclimb.jpg|Moab
yosemite2.jpg|Yosemite
acatenango2.jpg|Acatenango
rumney1.jpg|Rumney Rocks
moabbelay.jpg|Moab
{% endcapture %}

{% assign rows = photos | strip | newline_to_br | split: "<br />" %}

<div class="collage-wrap is-collapsed" id="collage-wrap">
  <div class="collage">
  {% for row in rows %}{% include collage-item.html row=row %}{% endfor %}
  </div>
</div>

<div class="see-more-extra" id="see-more-extra" hidden>
  <h2 id="national-parks">National parks</h2>
  {% include parks-map.html %}
</div>

<button class="show-more-btn" id="see-more" type="button" aria-controls="collage-wrap see-more-extra" aria-expanded="false">See more ▾</button>

<script>
(function () {
  // One button: un-fades the rest of the collage and reveals the parks map.
  var wrap = document.getElementById("collage-wrap");
  var extra = document.getElementById("see-more-extra");
  var btn = document.getElementById("see-more");
  btn.addEventListener("click", function () {
    var open = btn.getAttribute("aria-expanded") !== "true";
    wrap.classList.toggle("is-collapsed", !open);
    extra.hidden = !open;
    btn.setAttribute("aria-expanded", open);
    btn.textContent = open ? "See less ▴" : "See more ▾";
    if (!open) wrap.scrollIntoView({ block: "start", behavior: "smooth" });
  });
})();
</script>
