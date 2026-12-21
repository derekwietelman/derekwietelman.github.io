---
# CV page: a link to the CV file (static/files/cv.pdf) and a photo. Photo:
# `![description](cv/file.jpg "Caption")` on its own line. Image files go in
# `assets/media/cv/`. The "Last updated" month fills itself in from the date
# the CV file was last committed (layouts/_shortcodes/cv-updated.html).
title: CV
# Search-result and link-preview text for this page (not shown on the page).
description: "Current curriculum vitae."
type: landing
# Keep it out of the theme's page list in the phone menu on paper pages.
sidebar:
  hidden: true
# Photo width for the image hook: full width less the 16px side padding on phones,
# 549px (34.3rem, set in custom.css) on larger screens.
image_sizes: "(max-width: 580px) calc(100vw - 32px), 549px"

sections:
  - block: markdown
    id: cv
    content:
      title: CV
      text: |-
        Download a copy of my [current CV](/files/cv.pdf).

        Last updated: {{< cv-updated >}}.

        ![Cherry blossoms hanging over the calm water of the Tidal Basin](cv/tidal-basin.jpg "A spring morning under the cherry blossoms at the Tidal Basin, constructed in the late 1800s to help control flooding and flush the Washington Channel.")
---
