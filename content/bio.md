---
# Bio page: extended biography. Write the text under `text: |-` below,
# indented to line up with the paragraphs there, with a blank line between paragraphs.
# Photos: `![description](bio/file.jpg "Caption")` on its own line between two
# paragraphs, just above the paragraph it goes with. Image files go in
# `assets/media/bio/`. custom.css crops them to wide strips on larger screens
# (phones show the whole photo).
title: Bio
# Search-result and link-preview text for this page (not shown on the page).
description: "Extended biography."
type: landing
# Keep it out of the theme's page list in the phone menu on paper pages.
sidebar:
  hidden: true
# Photo width for the image hook: full width less the 16px side padding on phones,
# up to 744px (93% of the text column, set in custom.css) on larger screens.
image_sizes: "(max-width: 639px) calc(100vw - 32px), (max-width: 847px) calc(93vw - 45px), 744px"

sections:
  - block: markdown
    id: bio
    content:
      title: Bio
      text: |-
        My research career began late in my undergraduate studies as a statistics major at [Oklahoma State University](https://okstate.edu), when I realized that I cared more about analyzing the causal effects of public policy than about becoming a polling expert à la Nate Silver. I was first interested in understanding how energy-intensive firms and landowners respond to environmental regulation. This theme runs through much of my early work, including publications on [property value effects of Endangered Species Act listings](/research/chicken/), [voluntary third-party certifications for oil and gas projects](/research/fracking/), and [energy efficiency rules for heavy-duty trucking firms](/research/trucks/).

        ![A bronze statue of a terrapin wearing a black face mask that says Terrapin Strong, on a stone pedestal in front of a library](bio/testudo.jpg "A masked Testudo welcomed me to Maryland’s campus in August 2020. Rubbing his nose for good luck would have to wait.")

        Early-career stints at [Indiana University](https://bloomington.iu.edu) and [Resources for the Future](https://www.rff.org) confirmed my passion for research in environmental economics. In 2020, I began my doctoral studies in the [Department of Agricultural and Resource Economics](https://arec.umd.edu) at the [University of Maryland](https://umd.edu), where I was co-advised by [David Newburn](https://sites.google.com/umd.edu/dnewburn) and [Louis Preonas](https://louispreonas.com). After earning my Ph.D. in 2026, I joined the [Institute of Behavioral Science](https://ibs.colorado.edu) at the [University of Colorado Boulder](https://www.colorado.edu) as a [postdoctoral associate](https://ibs.colorado.edu/people/derek-wietelman/).

        ![Two elk standing on a paved trail beside a wooden fence, with golden aspens behind](bio/lake-estes-elk.jpg "Two Rocky Mountain elk joined me on a half marathon training run around Lake Estes. They weren’t the best pacers.")

        I live in the Denver metro area with my wife, four-year-old daughter, and two cats. I enjoy baseball (especially sabermetrics), trying out new vegetarian recipes, searching for kid-friendly day hikes along the Front Range, and running anything from a 5K to a half marathon. I’m always happy to talk about research or potential collaborations, so [feel free to reach out](/contact/).
---
