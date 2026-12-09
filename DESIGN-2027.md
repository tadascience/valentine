# Valentine 2027 design notes

Proposal for the [ellmer redesign](https://github.com/tadascience/valentine/issues/5), part of [Valentine 2027](https://github.com/tadascience/valentine/issues/4).

## The workflow

Call `roses()` about an R package or function. Read the poem and learn one thing about the subject. When you're happy with the result, share it on your favorite social platform.

```r
roses("dplyr")

card <- roses(dplyr::summarise)
share(card, to = "bluesky")
```

These are proposed calls. With a package name, Valentine can pick a feature or a small workflow. With a qualified function name, it can focus on one documented behavior. An optional hint can steer the topic or tone.

## A poem you can learn from

Return a poem, a short explanation, a runnable example, and source links. A small exercise can invite the reader to change the example and see what happens. For `roses(dplyr::summarise)`, the poem could focus on one row per group:

> Roses are red,<br>
> Violets are blue,<br>
> One row per group,<br>
> And a mean just for you.

```r
dplyr::starwars |>
  dplyr::group_by(species) |>
  dplyr::summarise(mean_height = mean(height, na.rm = TRUE))
```

Here, `group_by(species)` sets the groups and `summarise()` computes a mean height for each species. Remove `group_by(species)` to see what the summary looks like for the whole dataset. [dplyr’s grouped data vignette](https://dplyr.tidyverse.org/articles/grouping.html)

## Give ellmer package context

Start with the package description, exported functions, help topics, vignettes, and examples. Prefer documentation for the installed version when it is available. Maintainer posts, release notes, and credible R tutorials or case studies can add a concrete use case. An optional article URL would let users supply that context while automatic source discovery is still being explored.

Give ellmer a focused selection of facts and examples. Keep the source links with the result and make the context inspectable before a model call. Retain the offline prompt workflow and support for a caller-supplied ellmer chat. Validate example behavior against the documented package version and cover prompt assembly with credential-free tests.

## Share when ready

Have `roses()` display the result and return it for review, revision, or later sharing. Prepare an editable post for Mastodon, Bluesky, LinkedIn, or Threads with the poem and one useful takeaway. Include a link to the full lesson when a shareable page exists.

Copyable text and a Markdown export would support the workflow from the start. Platform-specific composers can follow. The user reviews and publishes the post.
