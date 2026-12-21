---
# Research page: publications, working papers, then works in progress (the CV's order),
# with a wide photo between the lists. The first two lists come from the papers in
# `content/publications/`, sorted by their publication type. Works in progress are typed
# in below, in the same order as on the CV.
# Coauthor links come from `data/coauthors.yaml`; a name that isn't there has no link.
# Photos: `![description](research/file.jpg "Caption")` on its own line in a photo
# section. Image files go in `assets/media/research/`. custom.css crops them to wide
# strips on larger screens (phones show the whole photo).
title: Research
# Search-result and link-preview text for this page (not shown on the page).
description: "Peer-reviewed publications, working papers, and works in progress."
type: landing
# Keep it out of the theme's page list in the phone menu on paper pages.
sidebar:
  hidden: true
# Photo width for the image hook: full width less the 16px side padding on phones,
# up to 800px (the width of the lists, set in custom.css) on larger screens.
image_sizes: "(max-width: 639px) calc(100vw - 32px), (max-width: 847px) calc(100vw - 48px), 800px"

sections:
  - block: collection
    id: publications
    content:
      title: Peer-Reviewed Publications
      filters:
        folders:
          - publications
        publication_type: article-journal
      count: 0
    design:
      view: citation

  - block: markdown
    id: research-photo-1
    content:
      text: |-
        ![Boulder Creek tumbling over rocks between leafy green banks](research/boulder-creek.jpg "A summer morning on the banks of Boulder Creek, whose mountain headwaters help fill Boulder's water bottles, bathtubs, and garden hoses.")

  - block: collection
    id: working-papers
    content:
      title: Working Papers
      filters:
        folders:
          - publications
        publication_type: article
      count: 0
    design:
      view: citation

  - block: markdown
    id: research-photo-2
    content:
      text: |-
        ![The San Diego River at sunset, with a small tree-covered island between leafy banks under an orange sky](research/san-diego-river.jpg "A summer sunset over Mission Valley and the San Diego River, which is dammed upstream to keep water in reserve for times of drought.")

  - block: works-in-progress
    id: works-in-progress
    content:
      title: Works in Progress
      items:
        - title: Conservation Mandates Under Regulated Prices
        - title: Lead Exposure and Remediation in Colorado
          coauthors: [Stephen B. Billings, Ludovica Gazze, Kevin Schnepel]
        - title: Modeling Household Participation in Cost-Share Programs for Water Quality Improvements
          coauthors: [Kaichao Chang, Robert J. Johnston, David Newburn]
        - title: "Complementary Conservation: Estimating Energy Benefits from Water Conservation"
          coauthors: [Casey J. Wichman]
        - title: Leak Detection and Cost Recovery Implications of Advanced Metering Infrastructure
          coauthors: [Christopher Tull]
        - title: "When the Credit Dries Up: Examining the Effect of Water Utility Surcharges on Consumer Credit"
          coauthors: [Hannah Farkas, Steve Ramos]
---
