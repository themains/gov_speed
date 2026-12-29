## FastGov: How Fast Are Government Websites?

We speed-test government websites to produce metrics on responsiveness.

### Reading the January 26–30, 2025 results

Of 12,047 listed URLs, 7,369 (61.17%) have at least one recorded success.
One has only failures on file and 4,677 have no CSV row. The notebook
skipped previous successes and could retry failures. It returned before
saving a row when the preliminary website or DNS check failed. The final
run attempted 4,688 URLs and skipped 7,359. The 99.72% success fraction
(7,369 of 7,390 saved rows) describes this selective log. Neither percentage
estimates availability. A success can include a later failed request.

Among successful rows the median `total` was 0.513468 seconds. Each row
averages the recorded GET timings for a URL. The clock includes session
setup, redirects and waiting for response headers. It excludes the
preliminary checks and stops before reading the final response body.
The CSV's `connection` times the GET call, `ttfb` records Requests' elapsed
time through the final response headers, and `download` measures the time
outside the GET call within `total` (median 0.000277 seconds). These
measurements cannot establish download speeds or browser page load times.

To reproduce the summary offline, use the `scripts` directory as the
working directory in `speed_test.ipynb`. Run just the imports and the
two analysis cells starting with the results CSV read. Running the
collection cells would contact websites and append to the historical file.
