# Tier 2 on real footage: 1 videos, detector liveness_detector_v1:FrameLivenessTracker

- Dataset: Own clips (night)
- Date: 2026-12-03 16:53:40 UTC
- Clips: 1 evaluated, 0 dropped (< 12s)
- Command: `python3 eval/tier2_real_footage.py --data 'C:\Users\goldi\datasets\own\night' --dataset 'Own clips (night)' --detector liveness_detector_v1:FrameLivenessTracker --width 320 --min-seconds 12 --max-seconds 90 --out eval/results/own_night_v1`

## Alarm level: degraded

| Run | Detected | Median delay (s) |
|---|---|---|
| freeze | 1/1 | 1.7 |
| loop | 0/1 | n/a |
| blur | 1/1 | 0.0 |
| slow_blur | 1/1 | 3.3 |
| cover | 1/1 | 0.0 |
| partial_cover | 1/1 | 1.7 |
| moved | 1/1 | 0.0 |
| downscale | 1/1 | 0.0 |

Clean footage: 0 false alarms over 0.02 h (0.0 per hour), 0/1 videos with at least one.

## Alarm level: tripped

| Run | Detected | Median delay (s) |
|---|---|---|
| freeze | 1/1 | 1.7 |
| loop | 0/1 | n/a |
| blur | 1/1 | 0.0 |
| slow_blur | 1/1 | 35.5 |
| cover | 1/1 | 0.0 |
| partial_cover | 1/1 | 1.7 |
| moved | 1/1 | 9.7 |
| downscale | 1/1 | 0.0 |

Clean footage: 0 false alarms over 0.02 h (0.0 per hour), 0/1 videos with at least one.
