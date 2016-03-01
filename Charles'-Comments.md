*Comments for Coursera peer review*

## [Project link][proj]

* Scott tells me to be careful with `1:length(x)`, and suggests using
  `seq_len(length(x))` instead to avoid a two element list of
  `c(1,0)`.
* Ah! I forgot about `suppressWarnings()`, I need to use that more
  often in knitr.
* "Since there are many more events on record in recent years, we will
  have to be aware of this trend. It may be due to changing weather
  patterns, increases in population, increases of measurement of
  weather events or a combination of these factors." - The almost
  certain explanation is an increase in *reporting*, which is similar
  to an increase in measurement, but might bring different types of
  missing value issues. In particular, I suspect some weather
  districts are more enthusiastic about reporting, which might skew
  some event categories.
* The maps are quite nice. Plotting absolute values may have benefited
  from normalization by total population, particularly for states like
  California, which have ~10% of the [US population][pop]. I just
  looked, there's a base data set from 1977, but it should serve to
  help to normalize the data:

```R
state.x77["California","Population"] / sum(state.x77[,"Population"])
```

* You found a better US map than I; If I had that map layout I might
  have skipped using a hex abstraction. Having a true geographic
  layout does a nice job of highlighting the tornado threat
  area. It still has problems showing statistics for small states,
  though.
* You're not preserving the color scheme for your threat factor. That
  is, "tornado" is green, red or gray depending on the map. It makes
  comparison much harder. You're already using `scale_fill_manual()`,
  I'd set it up so that rather than generating a fresh pallete each
  time it takes one you provide.
* Once again, I'm reminded I need to learn more of dplyr...

[proj]: https://cdn.rawgit.com/ronammar/RepData_A2/master/analysis.html
[pop]:https://en.wikipedia.org/wiki/List_of_U.S._states_and_territories_by_population#States_and_territories