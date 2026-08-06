# ISM Studio

**Interpretive Structural Modeling (ISM) in your browser.**

A single-page tool that turns an *n × n* relationship-frequency matrix into an
adjacency matrix, a reachability matrix, a level hierarchy, a MICMAC
driving-power/dependence classification, and a transitive-reduced structural
digraph. Everything is computed locally in the browser — no data ever leaves
your computer, and there is no server.

## Use it

- **Online:** open the GitHub Pages URL for this repository.
- **Offline:** download `index.html` and open it in any modern browser.

Press **"Load worked example (JSR 2024)"** to see the full pipeline run on the
11-construct dataset from Tuunanen et al. (2024).

### Input

Paste an *n × n* matrix of counts — how many times each relation
`row → column` appears in your coded data. You can copy a range straight from
Excel, or upload a `.csv`. Set a **threshold**: a relation becomes a link only
if its frequency clears the threshold.

## Method

The pipeline follows the ISM procedure as used in:

> Tuunanen, T., Lumivalo, J., Vartiainen, T., Zhang, Y., & Myers, M. D. (2024).
> Micro-level mechanisms to support value co-creation for design of digital
> services. *Journal of Service Research, 27*(3), 381–396.
> https://doi.org/10.1177/10946705231173116

Steps: threshold → adjacency `A` → reachability `(A+I)ⁿ` (Boolean) → level
partitioning → canonical form → transitive-reduced digraph.

## Citation

If you use ISM Studio in a publication, please cite the paper above.

## Author

Created by **Yixin Zhang**.

- Homepage: https://yixinsarahzhang.github.io/
- Google Scholar: https://scholar.google.com/citations?hl=en&user=2UPHMyAAAAAJ&view_op=list_works&authuser=1
- LinkedIn: https://www.linkedin.com/in/yixin-zhang-83866410/
- Email: yixin.zh@gmail.com

## License

Released for research and teaching use.
