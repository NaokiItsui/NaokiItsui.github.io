---
title: "Publications"
layout: gridlay
sitemap: false
permalink: /publications/
years: [2016, 2017, 2018, 2019, 2020, 2021]
---

<style>
.jumbotron{
    padding:3%;
    padding-bottom:10px;
    padding-top:10px;
    margin-top:10px;
    margin-bottom:30px;
}
/* Each paper: <div class="pub-item" data-num="n">; the number is drawn here, not written in the text. */
.pub-item{
    position:relative;
    padding-left:2.8em;
    margin-bottom:1.2rem;
}
.pub-item::before{
    content:"[" attr(data-num) "]";
    position:absolute;
    left:0;
    top:0;
    font-weight:bold;
}
.pub-item p, .pub-doi p, .pub-links p{
    margin:0;
}
.pub-doi{
    margin-bottom:0.4rem;
}
/* Colors follow the theme text color (white on Darkly); grays are translucent so a light theme also works. */
.pub-btn{
    display:inline-block;
    padding:0.1rem 0.6rem;
    margin:0 0.3rem 0.3rem 0;
    font-size:0.8rem;
    line-height:1.5;
    color:inherit;
    background:transparent;
    border:1px solid rgba(127,127,127,0.8);
    border-radius:0.25rem;
    cursor:pointer;
}
.pub-btn:hover{
    color:inherit;
    text-decoration:none;
    border-color:currentColor;
}
.pub-btn:focus{
    color:inherit;
    outline:none;
    box-shadow:none;
}
.pub-btn:focus-visible{
    outline:2px solid currentColor;
    outline-offset:1px;
}
.pub-btn[aria-expanded="true"]{
    background:rgba(127,127,127,0.35);
    border-color:currentColor;
}
.pub-panel{
    margin-bottom:0.3rem;
    padding:0.6rem 0.9rem;
    color:inherit;
    background:rgba(127,127,127,0.15);
    border-left:3px solid rgba(127,127,127,0.8);
    border-radius:0.25rem;
    font-size:0.9rem;
}
.pub-panel pre{
    margin:0.4rem 0 0 0;
    color:inherit;
    white-space:pre-wrap;
    font-size:0.8rem;
}
</style>

## Publications

<div class="jumbotron">
### Preprints

<div class="pub-item" id="pub-2612-16299" data-num="1">
<p>
  <u>Naoki Itsui</u>, Masafumi Udagawa, and Takashi Oka,<br>
  <strong>Proposal of a Topological Space-Time Crystal in the Honeycomb Lattice Fermion System Driven by Surface Acoustic Waves</strong>,<br>
  <a href="https://arxiv.org/abs/2612.16299" target="_blank" rel="noopener noreferrer">arXiv:2612.16299</a> [cond-mat.mes-hall] (2026)
</p>
<div class="pub-doi">
DOI: 10.48550/arXiv.2612.16299
</div>
<div class="pub-links">
<button type="button" class="pub-btn" data-bs-toggle="collapse" data-bs-target="#abs-2612-16299" aria-expanded="false" aria-controls="abs-2612-16299">Abstract</button>
<button type="button" class="pub-btn" data-bs-toggle="collapse" data-bs-target="#bib-2612-16299" aria-expanded="false" aria-controls="bib-2612-16299">BibTeX</button>
<a class="pub-btn" href="https://arxiv.org/pdf/2612.16299" target="_blank" rel="noopener noreferrer">PDF</a>
</div>
<div class="collapse" id="abs-2612-16299" data-bs-parent="#pub-2612-16299">
<div class="pub-panel">
Periodic driving is a powerful tool for controlling quantum matter and realizing phases without equilibrium counterparts. Most studies consider spatially uniform drives; a propagating wave instead breaks spatial and temporal translations separately while preserving a combined space-time translation, thereby realizing a space-time crystal. Here we study noninteracting fermions on the honeycomb lattice whose nearest-neighbor hoppings are modulated by the strain field of a surface acoustic wave (SAW), a setting motivated by graphene and Kitaev quantum spin liquids. Using the generalized Floquet--Bloch theory of space-time crystals, we compute the bulk and edge quasienergy spectra as functions of the SAW polarization, wave vector, amplitude, and frequency. Circularly polarized SAWs gap out the Dirac points, whereas linearly polarized SAWs leave them gapless. When the SAW frequency is comparable to the bandwidth, the system enters an anomalous Floquet phase, in which chiral edge modes traverse both the zero- and $π$-quasienergy gaps while all bulk Floquet bands have zero Chern number. A van Vleck expansion traces the gap to an effective Haldane-type next-nearest-neighbor hopping and relates its magnitude to the strain amplitude, wave vector, and frequency. Finally, we discuss applications to graphene and Kitaev quantum spin liquids and show that a SAW-induced Majorana gap in $α$-RuCl$_3$ can be opened.
</div>
</div>
<div class="collapse" id="bib-2612-16299" data-bs-parent="#pub-2612-16299">
<div class="pub-panel">
<button type="button" class="pub-btn pub-copy">Copy</button>
<pre>@unpublished{Itsui-Udagawa-etal-2026,
  title = &#123;{Proposal of a Topological Space-Time Crystal in the Honeycomb Lattice Fermion System Driven by Surface Acoustic Waves}},
  author = {Itsui, Naoki and Udagawa, Masafumi and Oka, Takashi},
  archiveprefix = {arXiv},
  primaryclass = {cond-mat.mes-hall},
  date = {2026-12-10},
  eprint = {2612.16299},
  url = {https://arxiv.org/abs/2612.16299},
  year = {2026},
}</pre>
</div>
</div>
</div>
</div>

<div class="jumbotron">
### Journal articles
    
</div>

<div class="jumbotron">
### Proceedings
    
</div>

<script>
document.querySelectorAll(".pub-copy").forEach(function (button) {
  button.addEventListener("click", function () {
    var text = button.closest(".pub-panel").querySelector("pre").textContent;
    navigator.clipboard.writeText(text).then(function () {
      button.textContent = "Copied";
      setTimeout(function () { button.textContent = "Copy"; }, 1500);
    });
  });
});
</script>
