<a href="https://cran.r-project.org/web/checks/check_results_fplot.html"><img src="https://cranchecks.info/badges/flavor/release/fplot" alt="CRAN status"></a>
<a href="https://cran.r-project.org/web/packages/fplot/index.html"><img src="http://www.r-pkg.org/badges/version/fplot" alt="Version"> </a>
<a href="https://ipub.com/dev-corner/apps/r-package-downloads/"> <img src="https://cranlogs.r-pkg.org/badges/fplot" alt = "Downloads"> </a>

`fplot` is an `R` package made for the easy plotting of distributions. 

The problem when it comes to distributions is that we often face a variety of data, each requiring a different type of layout: we don't represent the distribution of categorical variables similarly to continuous variables, and regarding the latter heavily skewed data may require a special treatment. The aim of `fplot` is to automatically make choices for the user in order to always display meaningful (and hopefully beautiful!) graphs. 

This wiki page shows a brief gallery of `fplot` possibilities. For a more detailed introduction, please see the [walk-through](https://cran.r-project.org/web/packages/fplot/vignettes/fplot_walkthrough.html) ([pdf version](other/fplot_walkthrough.pdf)).

The data sets used are `us_pub_econ` (from `fplot`) relating to publications in economics from US institutions, `trade` (from package `fixest`) relating to trade value for some products in the European Union, and the `iris` data set (from base `R`).

One aim of `fplot`is to easily export graphs, it therefore includes a tool to relabel the variable names *globally* (once and for all!). The following line is run before plotting the graphs:

`setFplot_dict(c(Origin = "Exporting Country", Destination = "Importing Country", Euros = "Exports Value in €", jnl_top_5p = "Publications in Top 5% journal", journal = "Journal", institution = "U.S. Institution", Petal.Length = "Petal Length"))` 

The code to run the plots are in the titles of the graphs. You'll notice that the same command line can result in a various set of graphs. 

![Figure 1: Distribution of US institutions production (by number of publications in economics).](images/regular_pub.png)

![Figure 2: Distribution of exportation volumes.](images/regular_trade.png)

![Figure 3: Distribution of petal length.](images/regular_iris.png)

![Figure 4: Conditional distribution of US institutions by journal.](images/conditional_pub_1.png)

![Figure 5: Conditional distribution of US institutions by journal, for Cell, Nature and Science.](images/conditional_pub_2.png)

![Figure 6: Conditional distribution of US institutions by journal, for Cell, Nature and Science -- different layout.](images/conditional_pub_3_bis.png)

![Figure 7: Conditional distribution of exportation value by exporting country.](images/conditional_trade_1.png)

![Figure 8: Conditional distribution of exportation value by exporting country -- different layout.](images/conditional_trade_2.png)

![Figure 9: Conditional distribution of petal length by species.](images/conditional_iris_1.png)

![Figure 10: Conditional distribution of petal length by species -- different layout.](images/conditional_iris_2.png)

![Figure 10: Conditional distribution of petal length by species -- Stacked.](images/conditional_iris_3.png)

![Figure 11: Distribution of US institutions production, weighted by journal quality.](images/weighted_pub.png)

![Figure 12: Distribution of exporting value by exporting country.](images/weighted_trade_1.png)

![Figure 13: Distribution of exporting value by exporting country -- export value on top of the bars.](images/weighted_trade_2.png)

![Figure 14: Distribution of exporting value by importing country, the sample is split by the top exporters.](images/weighted_conditional_trade_1.png)

![Figure 15: Distribution of exporting value by importing country, the sample is split by the top exporters -- bar for the "other" group.](images/weighted_conditional_trade_2.png)

![Figure 16: Conditional production of US institution, conditional on year, stacked.](images/weighted_stacked_pub.png)

![Figure 17: Distribution of exporting value by importing country, the sample is split by the top exporters -- Stacked.](images/weighted_stacked_trade.png)

![Figure 18: Cumulative distribution of publications in top 5% journals.](images/cumul_pub.png)

![Figure 19: Cumulative distribution of exportations by value.](images/cumul_trade.png)


