# Spotify-Video-First-Podcast-Discovery-Feed-A-B-Testing-Analysis
This project evaluates whether introducing short video previews in Spotify's podcast discovery feed improves podcast listening and user engagement.
The experiment compares the existing cover-art feed (Control) with a new Video-First Discovery Feed (Treatment).

Experiment ID: EXP-PODVID-014

Duration: 14 days (March 3–16, 2025)

Total Users: 2,000

Tools: Python, Pandas, NumPy, SciPy, SQL (SQLite), Matplotlib and Seaborn.

Business Objective

Evaluate whether video previews increase podcast listening time and discovery engagement without negatively affecting app stability or music listening.

Methodology

Data cleaning: Removed duplicate activity records, orphan IDs and impossible podcast listening values. Standardized region names and documented missing values.

Experiment validation: Performed Sample Ratio Mismatch testing and checked demographic balance across variants.

SQL analysis: Joined user and activity tables and generated user-level metrics using aggregation and LEFT JOIN.

Statistical testing: Applied Welch's t-test, confidence intervals, Cohen's d, Mann-Whitney U and bootstrap validation.

Guardrail analysis: Evaluated app crashes, music listening and active-day rate.

Segment analysis: Compared outcomes across Premium status and geographical regions.

Key Findings

Average daily podcast listening increased by approximately 10.39% in the Treatment group.

The absolute improvement was 1.08 minutes per user per day.

The primary Welch test was statistically significant (p = 0.0149).

The 95% confidence interval was approximately 0.21–1.94 minutes.

Discovery feed clicks increased by approximately 43.29%.

Podcast listening days increased in the Treatment group.

Music listening declined by only 0.18%, below the 3% guardrail threshold.

App crashes increased by approximately 18.8%, exceeding the 10% threshold.

Premium cancellation could not be evaluated because subscription event data was not provided.

Business Recommendation

Decision: ITERATE – Do Not Launch Globally Yet.

The video-first feed demonstrates positive podcast engagement results. However, the increase in app crashes represents a significant product stability concern.

Spotify should investigate and resolve crash-related issues before conducting a larger follow-up experiment.

Conclusion

This analysis demonstrates how A/B testing, SQL data preparation and statistical methods can support product decisions. It highlights the importance of balancing user engagement improvements with application stability and overall user experience.
