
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
- **Authors**: the entire Information and Data Management team is welcome to submit ideas for blog posts and author them, with approval and support from the editorial team. The editorial team encourages 

### Steps

#### Step 1: clone the blog repository (*publishing*, *optional*)
This is an optional step for authors who want to manage most of the publication workflow on their own, as opposed to being dependent on the editorial team.

This step requires [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git). Git can be installed on its own or by installing [GitHub Desktop](https://desktop.github.com/).

Most of the team already has git, as it's required software to work on NRRD. If you don't have git or GitHub Desktop, it may take time for IT to approve and install it. Work that into your sprint and publication timeline. You'll also want to set up a GitHub profile and request to be added to the [ONRR GitHub organization](https://github.com/ONRR).

Once you have git and/or GitHub Desktop installed, you can clone the blog repository using this command in the command line interface (Terminal on macOS; PowerShell on Windows):

`git -c http.sslVerify=false clone https://github.com/ONRR/onrr-innovation-blog.git`

You can also use the "Clone or download" button in GitHub.

#### Step 2: content calendar (*editorial*)
Out team maintains a [content calendar](https://docs.google.com/spreadsheets/d/1H4f31rZN-d6hXnumW90FAMEqO4JFt6tK3llAfpM5bJI/edit?usp=sharing) (limited access) for the purpose of planning and coordinating data content publication, social media, press releases, and other outreach efforts. The first step in the workflow is to review this content calendar for opportunities to coordinate blog posts with other team activities or opportunities.

For instance, if we're planning to publish disbursements data in late November, we can add the task of authoring a blog post about disbursements user research to the previous sprint. The post will be ready to publish when we publish the data.

#### Step 3: add blog posts to sprints (*editorial*)
We work in two-week sprints, so we should refer to the content calendar and create issues that we can add to sprints. We can assign authors in GitHub to those issues. Even though the blog is in a separate repository, we should use the [`doi-extractives-data` repository](https://github.com/ONRR/doi-extractives-data), so we can maintain our existing sprint workflow and tools (e.g. Waffle) to manage the publication of blog posts.

#### Step 4: use Google Docs to write blog post (*editorial*, *publishing*)
In a perfect world, we would use one software tool to draft, review, and publish a blog post. Unfortunately, we don't have a single tool that fulfills all of the requirements of our workflow.

We'll use Google Docs to write our draft blog posts, for these reasons:

- provides a real-time, collaborative environment for writing, editing, and commenting
- our whole team has default access to Google Docs, so we don't need to work with IT to secure new software
- tracks revisions, so we can easily revert to a previous version
- can export to multiple formats, some of which are relatively easy to convert to markdown (more on markdown later)

When setting up the Google Doc, the author should share the doc with coauthors (if multiple authors) and the editorial team.

#### Step 4: refer to content guide
While writing – or following the completion of a first draft – authors should [refer to the NRRD content guide](https://github.com/ONRR/doi-extractives-data/wiki/Content-guide) for guidance on punctuation, capitalization, and vocabulary, among other things. We'll use the NRRD content guide at first and determine if we need a custom guide for the blog as we test this workflow over time.

#### Step 5: 


In our publishing environment, blog posts must be in [markdown](https://en.wikipedia.org/wiki/Markdown) format with appropriate front matter. Front matter refers to metadata at the top of the blog post that defines custom variables. For example, our blog template front matter defines the blog title, author(s), an excerpt, and the date of publication. Front matter is set apart from the rest of the post with three dashes:

```
---
title: A great blog post!
authors: 
- Ryan Johnson
- Jennifer Malcolm
excerpt: This is an example, testing the excerpt in front matter.
date: "2018-10-03"
tags:
- test
- example
---
```


