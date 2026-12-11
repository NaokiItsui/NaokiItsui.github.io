---
title: "About"
layout: gridlay
sitemap: false
permalink: /about/
---


## About

{% for member in site.data.pi %}

<div class="jumbotron">
<div class="row">
<div class="col-sm-4">
  <img src="{{ site.url }}{{ site.baseurl }}/images/{{ member.photo }}" width="100%" style="max-width:250px"/>
</div>
<div class="col-sm-8 col-xs-12">
  <h3>{{ member.name }}</h3>
  <h4><i>{{ member.info }}</i></h4>
  {% if member.email %}<a href="mailto:{{ member.email }}" target="_blank"><i class="fa fa-envelope-square fa-3x"></i></a> {% endif %}
  {% if member.scholar %} <a href="{{ member.scholar }}" target="_blank"><i class="ai ai-google-scholar-square ai-3x"></i></a> {% endif %}
  {% if member.orcid %} <a href="{{ member.orcid }}" target="_blank"><i class="ai ai-orcid-square ai-3x"></i></a> {% endif %}
  {% if member.github %} <a href="{{ member.github }}" target="_blank"><i class="fa fa-github-square fa-3x"></i></a> {% endif %}
  {% if member.home %}<a href="{{ member.home }}" target="_blank"><i class="fa fa-home fa-3x"></i></a> {% endif %}
  {% if member.twitter %}<a href="{{ member.twitter }}" target="_blank"><i class="fa fa-twitter-square fa-3x"></i></a> {% endif %}
  <!-- {% if member.researchgate %} <a href="{{ member.researchgate }}" target="_blank"><i class="ai ai-researchgate-square ai-3x"></i></a> {% endif %}
  {% if member.cv %} <a href="{{ site.url }}{{ site.baseurl }}/{{ member.cv }}" target="_blank"><i class="ai ai-cv-square ai-3x"></i></a> {% endif %} -->

  <ul style="overflow: hidden">
    {% for education in member.education %}
      <li>{{ education | replace: "-","&#8211;" }}</li>
    {% endfor %}
  </ul>

</div>
</div>
</div>
{% endfor %}


<div class="jumbotron">
  <h3>Experiences</h3>
  <ul>
     <li> <u>Nov. 2026</u> <br>
            Research Visit, Okinawa Institute of Science and Technology, Japan <br>
            <a href="https://www.oist.jp/research/research-units/cdqt" target="_blank" rel="noopener noreferrer">Collective Dynamics and Quantum Transport Unit</a> (Shu Zhang) </li>
     <li> <u>Oct. 2025 - Sep. 2026</u> <br>
            Organizing Committee Member, 2026 MERIT Student-Led Camp </li>
     <li> <u>Aug. 2025 - Jul. 2026</u> <br>
            Organizing Committee Member, 71st Condensed Matter Physics Summer School </li>
     <li> <u>Apr. 2024 - Aug. 2024</u> <br>
            Research Internship, Okinawa Institute of Science and Technology, Japan <br>
            <a href="https://www.oist.jp/research/research-units/qsu" target="_blank" rel="noopener noreferrer">Quantum Systems Unit</a> (Thomas Busch) </li>
  </ul>
</div>

<div class="jumbotron">
  <h3>Awards</h3>
  <ul>
     <li> 優秀発表賞, 第71回物性若手夏の学校, 2026年8月 [<a href="https://cmpss.jp/ss2026/program/presenters/" target="_blank" rel="noopener noreferrer">Link</a>] </li>
     <li> ポスター賞, 第70回物性若手夏の学校, 2025年8月 [<a href="https://cmpss.jp/" target="_blank" rel="noopener noreferrer">Link</a>] </li>
     <li> 広島大学理学部物理学科 卒業論文発表優秀賞, 2025年3月（3次元トポロジカル絶縁体の電磁応答の研究） </li>
  </ul>
</div>


<div class="jumbotron">
  <h3>Fellowship</h3>
  <ul>
     <li> 統合物質・情報国際卓越大学院プログラム（MERIT-WINGS）, 東京大学, 2025年10月–2030年3月 </li>
  </ul>
</div>







