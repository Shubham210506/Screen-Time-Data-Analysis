SCREEN TIME AND DIGITAL WELLBEING PROJECT

A little EDA project looking at whether daily screen time actually tracks with how people say they're feeling — anxiety, sleep, overall wellbeing — using a 7,000-person survey dataset. Built with Pandas, Matplotlib, and Seaborn.

The question here is -
Does more screen time line up with worse mental wellbeing, and does that hold true across age groups or mostly for younger people?

What I found

- Screen time and anxiety move together (r ≈ 0.52) — not huge, but a real, consistent pattern.
- More screen time also means less sleep (r ≈ -0.38).
- This relationship holds from the teen years through midlife, but it's strongest for teenagers.
- The clearest signal: people in the "At-risk" wellbeing group average about 5 hours of screen time a day, versus 2.2 hours for the "Good" group.

Full reasoning, charts, and code are in Screentimes Project.ipynb.


How I got there----
Started by checking which relationships in the data were actually worth visualizing (quick correlation checks) instead of assuming a story upfront. Cleaned up a couple of missing-value columns with reasoning behind each choice (median for sleep hours, an explicit "not specified" for gender rather than guessing). Then went from single-variable distributions, to two-variable relationships, to breaking things out by age group — catching along the way that one age group had way too few responses to trust.


Honest limitations----
This is survey data, so everything here is correlation, not causation. People self-reported their own screen time and mood, which isn't perfectly reliable. And the oldest age group in this dataset had only 6 people in it, so I left that out of any real conclusions.

Tools used by me are:--
Python, Pandas, Matplotlib, Seaborn, Jupyter.



Files used here are:--
- Screentimes Project.ipynb — the analysis
- screentimes.csv — the raw dataset
