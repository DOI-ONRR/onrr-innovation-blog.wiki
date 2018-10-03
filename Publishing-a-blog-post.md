
## Purpose
The purpose of our innovation design blog is to share our user-centered design and development process at the Office of Natural Resources Revenue. The strategic purpose of the blog is to:

- provide a venue for long-form publishing about our process, decision making, and workflow
- nurture and support the adoption of our process, or elements of our process, in other federal agencies
- create another outreach vehicle for [Natural Resources Revenue Data](https://revenuedata.doi.gov/) (NRRD)
- introduce a tool for Information and Data Management team collaboration and sharing
- continue telling the story of the NRRD site, [started on 18F's blog](https://18f.gsa.gov/tags/useiti/) in 2014

## Development environment

Our blog is built with the open source site generator [GatsbyJS](https://www.gatsbyjs.org/). We built the blog in Gatsby as we simultaneously migrate the NRRD codebase from Jekyll to Gatsby.

While the blog is published on the same domain as NRRD, we manage the workflow for it in a separate GitHub repository. Although blog posts offer a backdrop of work related to NRRD development, the blog's purpose and workflow are distinct from NRRD.

## Workflow

There are two aspects of our blog workflow:

1. **Editorial**: the process of conceiving post ideas, applying editorial guidelines, reviewing and approving posts for publication, and strategic scheduling
2. **Publishing**: the technical process of drafting and publishing a blog post 

We'll cover each aspect of the workflow step by step below.

### Roles

#### Editorial
- **Managing editor**: Ryan Johnson, content strategist at the Office of Natural Resources Revenue
- **Product owner and chief editor**: Jennifer Malcolm, product manager at the Office of Natural Resources Revenue

#### Authors
- **Authors**: the entire Information and Data Management team is welcome to submit ideas for blog posts and author them, with approval and support from the editorial team

### Steps

#### Step 1: content calendar
Out team maintains a [content calendar](https://docs.google.com/spreadsheets/d/1H4f31rZN-d6hXnumW90FAMEqO4JFt6tK3llAfpM5bJI/edit?usp=sharing) (limited access) for the purpose of planning and coordinating data content publication, social media, press releases, and other outreach efforts. The first step in the workflow is to review this content calendar for opportunities to coordinate blog posts with other team activities or opportunities.

For instance, if we're planning to publish disbursements data in late November, we can add the task of authoring a blog post about disbursements user research to the previous sprint. The post will be ready to publish when we publish the data.

### Step 2: add blog posts to sprints



In our publishing environment, blog posts must be in [markdown](https://en.wikipedia.org/wiki/Markdown) format with appropriate front matter. Front matter refers to metadata at the top of the blog post that defines custom variables. For example, our blog template front matter defines the blog title, author(s), an excerpt, and the date of publication. Front matter is set apart from the rest of the post with three dashes:

```
---
title: A great blog post!
authors: 
- Ryan Johnson
- Jennifer Malcolm
excerpt: This is an example, testing the excerpt in front matter.
date: "2018-10-03"
---
```


