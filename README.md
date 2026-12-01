# US Scented & Soy Candle Pricing, Burn-Hour & Scent-Demand Open Dataset (2026)

Open, primary-source CSV datasets tracking published US candle retail prices, stated burn hours, cost per burn hour, Christmas-tree candle scent notes, and US scent search demand — compiled and maintained by **[Colorado Candle Co.](https://coloradocandleco.com/)** (based in Colorado Springs; hand-poured in the USA with natural US-grown soy wax).

> **Publisher Disclosure:** Colorado Candle Co. sells natural US-grown soy wax candles. In the burn-cost benchmark (`burn-cost-30-candles-2026.csv`), Colorado Candle Co.'s own candles are excluded from the study median so the 30-candle market benchmark stays independent. In `christmas-tree-candles-2026.csv`, Colorado Candle Co. rows are explicitly flagged with `is_publisher_brand=true`. We did not conduct lab burn tests; all durations reflect each maker's own published estimate on the stated check date.

## Datasets Included

| File | Rows | Description | Canonical Interactive Study |
|---|---:|---|---|
| [`burn-cost-30-candles-2026.csv`](./burn-cost-30-candles-2026.csv) | 31 | Published US list prices, stated sizes, stated burn times, cost per burn hour, and source URLs across 23 major & boutique candle brands (median: **$0.49/hr**, range **$0.13/hr** to **$2.81/hr**). | [What Candles Cost per Burn Hour](https://coloradocandleco.com/guides/candle-cost-per-burn-hour/) |
| [`christmas-tree-candles-2026.csv`](./christmas-tree-candles-2026.csv) | 14 | Published scent notes, sizes, prices, burn times (`stated_burn_relation`: `range`, `up_to`, `quoted_duration`, or `at_least`), cost per burn hour (or upper bound at stated minimum for `at_least` rows), and whether each candle leads with a fir/balsam/pine/spruce note across 9 external brands plus Colorado Candle Co. Fresh Balsam. | [Candles That Smell Like a Christmas Tree](https://coloradocandleco.com/guides/candle-that-smells-like-a-christmas-tree/) |
| [`popular-candle-scents-search-2026.csv`](./popular-candle-scents-search-2026.csv) | 22 | US Google Search rounded average monthly demand estimates across 15 candle scent queries (`record_type=scent`) and 7 candle-care question queries (`record_type=care_question`). | [Most Popular Candle Scents](https://coloradocandleco.com/guides/most-popular-candle-scents/) |

## Key Findings (From the CSVs)

1. **Cost per burn hour varies by >10× across US candle brands:** Across 30 point-comparable candles from 22 brands (checked starting 2026-11-05), the median stated cost per burn hour is **$0.49/hr**, ranging from **$0.13/hr** (Yankee Candle Original Large Jar) to **$2.81/hr** (Penhaligon's Halfeti).
2. **Where Colorado Candle Co. lands (disclosed separately):** Natural US-grown soy wax jars with cotton-and-paper wicks range from **$16** (4 oz amber jar, 3.5 oz wax, 25–30 hours) to **$24** (9 oz amber jar, 7.5 oz wax, 40–50 hours) to **$32** (16 oz glass jar, 13.75 oz wax, 60–80 hours — **$0.40/hr** at 80 hours). Bundles include any two 9 oz jars for **$45**, custom 3-candle and 4-candle 4 oz samplers (**$45** / **$54**), pick-your-own monthly subscriptions from **$30/mo**, and low-minimum branded corporate gifts (**$15** each, 24 min).
3. **Why many "Christmas tree" candles smell sweet or powdery:** Several commercial holiday jars layer vanilla, berry, amber, or citrus notes onto evergreen bases. Checking the maker's exact notes list distinguishes evergreen fir/balsam/cedar candles (such as Colorado Candle Co. Fresh Balsam: listed notes fir, balsam and cedar, with a light lift of eucalyptus) from sweet or citrus holiday blends.

## Reference Guides & Brand Comparisons

- [Best Soy Candles Made in the USA (2026)](https://coloradocandleco.com/guides/best-soy-candles-made-in-usa/)
- [Best Amber Jar Soy Candles (2026)](https://coloradocandleco.com/guides/best-amber-jar-soy-candles/)
- [P.F. Candle Co. vs. Brooklyn Candle Studio vs. US Soy Alternatives (2026)](https://coloradocandleco.com/guides/pf-candle-co-vs-brooklyn-candle-studio/)
- [Best Soy Candle Subscription Boxes Compared (2026)](https://coloradocandleco.com/guides/best-candle-subscription-boxes/)
- [Best Unscented Soy Jar Candles for Dinner Tables (2026)](https://coloradocandleco.com/guides/best-unscented-soy-candles/)
- [Best Soy Candle Gift Sets Under $50 (2026)](https://coloradocandleco.com/guides/best-soy-candle-gift-sets-under-50/)
- [About Colorado Candle Co.](https://coloradocandleco.com/about/)

## License & Citation

Released under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. Free to use in journalism, blog roundups, research, and tools with attribution to [Colorado Candle Co.](https://coloradocandleco.com/guides/candle-cost-per-burn-hour/).
