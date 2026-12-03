# Tier 2 Comparison: Own Day (v1) vs. Own Day (v2 held-out)

- Before folder: `eval\results\own_day_v1` (`liveness_detector_v1:FrameLivenessTracker`, 1 videos, 0.022 clean h, 1 evaluated, 0 dropped (< 12s))
- After folder: `eval\results\own_day_v2` (`liveness_detector:FrameLivenessTracker`, 1 videos, 0.022 clean h, 1 evaluated, 0 dropped (< 12s))
- Intervals: 95% Wilson binomial CIs for detection rates; exact 95% Garwood Poisson CIs for false alarms/hour.

| Level | Run | Before (rate, 95% CI) | Before delay (s) | After (rate, 95% CI) | After delay (s) |
|---|---|---|---|---|---|
| degraded | freeze | 1/1 (100.0%) [20.7, 100.0]% | 1.53 | 1/1 (100.0%) [20.7, 100.0]% | 1.67 |
| degraded | loop | 0/1 (0.0%) [0.0, 79.3]% | n/a | 1/1 (100.0%) [20.7, 100.0]% | 1.40 |
| degraded | blur | 1/1 (100.0%) [20.7, 100.0]% | 0.00 | 1/1 (100.0%) [20.7, 100.0]% | 0.00 |
| degraded | slow_blur | 1/1 (100.0%) [20.7, 100.0]% | 2.93 | 1/1 (100.0%) [20.7, 100.0]% | 2.80 |
| degraded | cover | 1/1 (100.0%) [20.7, 100.0]% | 0.00 | 1/1 (100.0%) [20.7, 100.0]% | 0.00 |
| degraded | partial_cover | 1/1 (100.0%) [20.7, 100.0]% | 1.67 | 1/1 (100.0%) [20.7, 100.0]% | 1.27 |
| degraded | moved | 1/1 (100.0%) [20.7, 100.0]% | 0.00 | 1/1 (100.0%) [20.7, 100.0]% | 0.00 |
| degraded | downscale | 1/1 (100.0%) [20.7, 100.0]% | 0.00 | 1/1 (100.0%) [20.7, 100.0]% | 0.00 |
| degraded | **clean FA/hour** | 90.0/h [10.9, 325.1] (2 over 0.022h, 1 vids) | n/a | 0.0/h [0.0, 166.0] (0 over 0.022h, 1 vids) | n/a |
| tripped | freeze | 1/1 (100.0%) [20.7, 100.0]% | 1.53 | 1/1 (100.0%) [20.7, 100.0]% | 1.67 |
| tripped | loop | 0/1 (0.0%) [0.0, 79.3]% | n/a | 1/1 (100.0%) [20.7, 100.0]% | 1.40 |
| tripped | blur | 1/1 (100.0%) [20.7, 100.0]% | 0.00 | 1/1 (100.0%) [20.7, 100.0]% | 0.00 |
| tripped | slow_blur | 0/1 (0.0%) [0.0, 79.3]% | n/a | 1/1 (100.0%) [20.7, 100.0]% | 5.80 |
| tripped | cover | 1/1 (100.0%) [20.7, 100.0]% | 0.00 | 1/1 (100.0%) [20.7, 100.0]% | 0.00 |
| tripped | partial_cover | 1/1 (100.0%) [20.7, 100.0]% | 1.67 | 1/1 (100.0%) [20.7, 100.0]% | 1.27 |
| tripped | moved | 1/1 (100.0%) [20.7, 100.0]% | 7.93 | 1/1 (100.0%) [20.7, 100.0]% | 3.27 |
| tripped | downscale | 1/1 (100.0%) [20.7, 100.0]% | 0.00 | 1/1 (100.0%) [20.7, 100.0]% | 0.00 |
| tripped | **clean FA/hour** | 90.0/h [10.9, 325.1] (2 over 0.022h, 1 vids) | n/a | 0.0/h [0.0, 166.0] (0 over 0.022h, 1 vids) | n/a |
