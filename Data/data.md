


Hi Curtis,

We have enhanced our EDE Enrollment Reporting Automation to include weekly comparisons while maintaining the existing cumulative enrollment reporting.

Since the current Sisense dashboard does not provide an enrollment date filter for weekly reporting, we implemented our own snapshot-based comparison mechanism. The automation captures and stores enrollment records, identifies historical baselines, and dynamically calculates changes between reporting periods.

Although we initially planned to begin tracking this week, we were able to leverage the historical records captured on December 22 to generate our first comparison.

**Initial Comparison Results (December 22–28):**

- Previous cumulative enrollment count: 422,168
- Current cumulative enrollment count: 426,163
- Net enrollment change: +3,995 (+0.95%)
- EDE platforms: 20
- Issuers: 16

The enhanced reporting includes:

- Full cumulative enrollment reporting
- Weekly net changes by issuer and EDE platform
- Interactive HTML dashboard and detailed Excel reports
- Missing combinations displayed as zero
- Historical snapshot storage and independent audit logs

Going forward, the automation will support consistent weekly comparisons using dynamically maintained historical baselines.

Please note that the weekly comparison represents the net change between snapshots rather than the number of newly created enrollments.

Please find the updated reports attached for your review.

Best regards,
Selma
