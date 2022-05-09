## Store files as [qs](https://cran.r-project.org/web/packages/qs/vignettes/vignette.html)

## Use `data.table` for large datasets
When dealing with large data, such as the info group data, it is imperative to use `data.table` over `dplyr`. While `dplyr` is easier to use, `data.table` is much faster on data and cuts processing down to less than 10%. It has a C++ backend which greatly speeds up processing as well as built in ways to use multiple cores. 

If you are familiar with `dplyr`, this [cheat sheet](https://atrebas.github.io/post/2019-03-03-datatable-dplyr/) is a wonderful guide to see how to translate `dplyr` operations to `data.table`. 