# Tier 2 on real footage: 1 videos, detector liveness_detector_v1:FrameLivenessTracker

- Dataset: Own clips (day)
- Date: 2026-12-03 16:51:54 UTC
- Clips: 1 evaluated, 0 dropped (< 12s)
- Command: `python3 eval/tier2_real_footage.py --data 'C:\Users\goldi\datasets\own\day' --dataset 'Own clips (day)' --detector liveness_detector_v1:FrameLivenessTracker --width 320 --min-seconds 12 --max-seconds 90 --out eval/results/own_day_v1`

## Alarm level: degraded

| Run | Detected | Median delay (s) |
|---|---|---|
| freeze | 1/1 | 1.5 |
| loop | 0/1 | n/a |
| blur | 1/1 | 0.0 |
| slow_blur | 1/1 | 2.9 |
| cover | 1/1 | 0.0 |
| partial_cover | 1/1 | 1.7 |
| moved | 1/1 | 0.0 |
| downscale | 1/1 | 0.0 |

Clean footage: 2 false alarms over 0.02 h (90.0 per hour), 1/1 videos with at least one.

## Alarm level: tripped

| Run | Detected | Median delay (s) |
|---|---|---|
| freeze | 1/1 | 1.5 |
| loop | 0/1 | n/a |
| blur | 1/1 | 0.0 |
| slow_blur | 0/1 | n/a |
| cover | 1/1 | 0.0 |
| partial_cover | 1/1 | 1.7 |
| moved | 1/1 | 7.9 |
| downscale | 1/1 | 0.0 |

Clean footage: 2 false alarms over 0.02 h (90.0 per hour), 1/1 videos with at least one.
