---
layout: none
permalink: /cv/
title: CV
nav: false
nav_order: 6
target: _blank
published: false
---
# ---
# layout: cv
# permalink: /cv/
# title: CV
# nav: false
# nav_order: 7
# cv_pdf: /assets/pdf/example_pdf.pdf # you can also use external links here
# cv_format: rendercv # options: rendercv, jsonresume
# description:
# toc:
#   sidebar: left
# ---

<!doctype html>
<html lang="{{ site.lang | default: 'en' }}">
  <head>
    <meta charset="utf-8" />
    <meta http-equiv="refresh" content="0; url={{ '/assets/pdf/cv.pdf' | relative_url }}" />
    <link rel="canonical" href="{{ '/assets/pdf/cv.pdf' | absolute_url }}" />
    <script>
      window.location.replace({{ '/assets/pdf/cv.pdf' | relative_url | jsonify }});
    </script>
  </head>
  <body>
    <p>Redirecting to <a href="{{ '/assets/pdf/cv.pdf' | relative_url }}">the CV PDF</a>.</p>
  </body>
</html>
