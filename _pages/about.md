---
layout: about
title: about
permalink: /
subtitle: Philosopher of Science · University of South Carolina

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false

selected_papers: false
social: false

announcements:
  enabled: false

latest_posts:
  enabled: false
---

<style>
  .profile { width: 40%; }
  .profile figure { position: relative; margin-top: 7px !important; }
  .profile figure::after { content: "@ Sequoia National Park"; position: absolute; left: 0; right: 0; bottom: 0; padding: 0.45rem 0.5rem;
    background: rgba(0, 0, 0, 0.45); color: #fff; font-family: 'Latin Modern', serif; font-style: italic; font-size: 0.8rem; text-align: center;
    border-radius: 0 0 4px 4px; opacity: 0; transition: opacity 0.25s ease; pointer-events: none; }
  .profile figure:hover::after { opacity: 1; }
  .post .clearfix > p { font-size: 1.16rem; line-height: 1.6; }
  .profile img { border-radius: 4px; box-shadow: 0 10px 30px rgba(0, 0, 0, 0.35), 0 2px 8px rgba(0, 0, 0, 0.2) !important; }
  html[data-theme="dark"] .profile img { box-shadow: 0 8px 32px rgba(255, 255, 255, 0.14), 0 0 2px rgba(255, 255, 255, 0.25) !important; }
  @media (min-width: 576px) { .profile { width: 25%; } }
  .profile figure { margin-bottom: 0 !important; }

  .post .clearfix > p em, .poem-fa, .poem-fa span { color: var(--global-theme-color) !important; }
  .poem-en .name { color: var(--global-theme-color) !important; }
  .poem-cite a { color: inherit !important; }
  .post .clearfix > p .hl { color: var(--global-theme-color); }
  .post-title .font-weight-bold { color: var(--global-theme-color); }
  .post-header { margin-bottom: 2.2rem !important; }
  .home-rule { clear: both; width: 340px; max-width: 80%; margin: 3rem auto 1.5rem; border: 0; border-top: 1px solid rgba(128, 128, 128, 0.55); }
  .social { clear: both; text-align: center; margin-top: 2.5rem; }
  .social .contact-icons a { position: relative; display: inline-block; }
  .social .contact-icons a::after { position: absolute; left: 50%; top: calc(100% + 6px); transform: translateX(-50%); white-space: nowrap;
    font-family: 'Latin Modern', serif; font-size: 0.75rem; letter-spacing: 0.02em; padding: 0.15rem 0.5rem; border-radius: 3px;
    background: var(--global-text-color); color: var(--global-bg-color); opacity: 0; pointer-events: none; transition: opacity 0.15s ease; }
  .social .contact-icons a:hover::after, .social .contact-icons a:focus-visible::after { opacity: 1; }
  .social .contact-icons a[href^="mailto:"]::after { content: "Email"; }
  .social .contact-icons a[href*="scholar.google"]::after { content: "Google Scholar"; }
  .social .contact-icons a[href*="orcid.org"]::after { content: "ORCID"; }
  .social .contact-icons a[href*="github.com"]::after { content: "GitHub"; }
  .social .contact-icons a[href*="linkedin.com"]::after { content: "LinkedIn"; }
  .social .contact-icons a[href$=".pdf"]::after { content: "CV"; }
  .social .contact-icons { font-size: 1.9rem !important; }
  .social .contact-icons a { margin: 0 0.35rem; }
  .social .contact-icons a img { width: 1.6rem !important; height: 1.6rem !important; }

  @font-face { font-family: 'Noto Nastaliq Urdu'; font-style: normal; font-weight: 400; font-display: swap;
    src: url("{{ '/assets/fonts/noto-nastaliq-urdu/noto-nastaliq-urdu-arabic-400-normal.woff2' | relative_url }}") format('woff2'), url("{{ '/assets/fonts/noto-nastaliq-urdu/noto-nastaliq-urdu-arabic-400-normal.woff' | relative_url }}") format('woff'); }
  @font-face { font-family: 'Cormorant Garamond'; font-style: normal; font-weight: 400; font-display: swap;
    src: url("{{ '/assets/fonts/cormorant-garamond/cormorant-garamond-latin-400-normal.woff2' | relative_url }}") format('woff2'), url("{{ '/assets/fonts/cormorant-garamond/cormorant-garamond-latin-400-normal.woff' | relative_url }}") format('woff'); }
  @font-face { font-family: 'Cormorant Garamond'; font-style: italic; font-weight: 400; font-display: swap;
    src: url("{{ '/assets/fonts/cormorant-garamond/cormorant-garamond-latin-400-italic.woff2' | relative_url }}") format('woff2'), url("{{ '/assets/fonts/cormorant-garamond/cormorant-garamond-latin-400-italic.woff' | relative_url }}") format('woff'); }
  .poem { clear: both; width: fit-content; max-width: 100%; margin: 0 auto 1rem; text-align: center; }
  .poem-fa { display: grid; grid-template-columns: max-content max-content; column-gap: 2.2rem; justify-content: center; direction: rtl;
    font-family: 'Noto Nastaliq Urdu', serif !important; font-size: 0.92rem; line-height: 2.4; }
  .poem-fa .bayt { display: contents; }
  .poem-fa .bayt span { text-align: center; }
  .poem-en { font-family: 'Cormorant Garamond', 'EB Garamond', serif !important; font-style: normal; font-size: 1.05rem; line-height: 1.45; margin-top: 1.2rem; }
  .poem-en p { margin: 0 0 0.9rem; }
  .poem-cite { margin-top: 0.6rem; font-size: 0.85rem; letter-spacing: 0.04em; opacity: 0.6; }
  @media (max-width: 575px) { .poem-fa { grid-template-columns: max-content; } .poem-fa .bayt span { text-align: center; } }
</style>

I'm Amir Motesharei, a PhD candidate in Philosophy at the University of South Carolina. I work in <span class="hl">philosophy of science</span>, mainly on <span class="hl">scientific realism</span> and on the role of computational models, especially <span class="hl">machine learning models</span>, in science.

My dissertation, _Scientific Realism and the Epistemology of Computational Modeling_, takes up the scientific realism debate in light of computational modeling, with a focus on machine learning models in science. It is supervised by Michael Stoeltzner. My work has appeared or is forthcoming in _Philosophy of Science_ and the _European Journal for Philosophy of Science_.

Before coming to South Carolina, I earned an M.S. in Philosophy of Science at Sharif University of Technology. Earlier, I earned an M.A. in Visual Arts at the University of Tehran and a B.S. in Electrical Engineering at Amirkabir University of Technology. For my engineering thesis, I designed an artificial neural network.

The best way to reach me is by email: moteshaa [at] email [dot] sc [dot] edu.

<div class="social"><div class="contact-icons">{% social_links %}</div></div>
<script>
  var names = { "mailto:": "Email", "scholar.google": "Google Scholar", "orcid.org": "ORCID", "github.com": "GitHub", "linkedin.com": "LinkedIn", ".pdf": "CV" };
  document.querySelectorAll(".social .contact-icons [title]").forEach(function (el) { el.removeAttribute("title"); });
  document.querySelectorAll(".social .contact-icons a").forEach(function (a) {
    var href = a.getAttribute("href") || "";
    Object.keys(names).forEach(function (k) { if (href.indexOf(k) !== -1) a.setAttribute("aria-label", names[k]); });
  });
</script>

<hr class="home-rule">

<div class="poem">
  <div class="poem-fa" dir="rtl" lang="fa">
    <div class="bayt"><span>شاد باش ای عشق خوش سودای ما</span><span>ای طبیب جمله علت های ما</span></div>
    <div class="bayt"><span>ای دوای نخوت و ناموس ما</span><span>ای تو افلاطون و جالینوس ما</span></div>
  </div>
  <div class="poem-en" lang="en">
    <p>Hail, our sweet-thoughted <a class="name" href="https://en.wikipedia.org/wiki/Ishq" target="_blank" rel="noopener">Love</a>,<br>thou that art the physician of all our ills,</p>
    <p>The remedy of our pride and vainglory,<br>our <a class="name" href="https://plato.stanford.edu/entries/plato/" target="_blank" rel="noopener">Plato</a> and our <a class="name" href="https://plato.stanford.edu/entries/galen/" target="_blank" rel="noopener">Galen</a>!</p>
  </div>
  <div class="poem-cite">— <a href="https://en.wikipedia.org/wiki/Rumi" target="_blank" rel="noopener">Rumi</a> (trans. r. a. nicholson)</div>
</div>
