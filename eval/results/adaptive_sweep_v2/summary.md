# Tier 2 robustness sweep (unseen variants): 16 videos, detector liveness_detector:FrameLivenessTracker

- Dataset: CUHK Avenue (testing, adaptive suite)
- Date: 2026-12-04 16:06:52 UTC
- Clips: 16 evaluated, 5 dropped (< 12s)
- Command: `python3 eval/robustness_sweep.py --data '/home/aditya/datasets/avenue/Avenue Dataset/testing_videos' --dataset 'CUHK Avenue (testing, adaptive suite)' --detector liveness_detector:FrameLivenessTracker --variants adaptive --width 320 --min-seconds 12 --max-seconds 180 --out eval/results/adaptive_sweep_v2`

## Alarm level: degraded

| Run | Detected | Median delay (s) |
|---|---|---|
| partial_cover_2pct | 0/16 | n/a |
| partial_cover_5pct | 0/16 | n/a |
| partial_cover_12pct | 0/16 | n/a |
| partial_cover_20pct | 0/16 | n/a |
| loop_45s | 10/16 | 0.6 |
| loop_60s | 10/16 | 0.6 |
| loop_crossfade_10s | 15/16 | 0.6 |
| loop_noisy_10s | 0/16 | n/a |
| slow_blur_300s | 11/16 | 15.4 |
| slow_blur_600s | 1/16 | 30.8 |
| freeze_jitter | 0/16 | n/a |

Clean footage: 1 false alarms over 0.12 h (8.4 per hour), 1/16 videos with at least one.

## Alarm level: tripped

| Run | Detected | Median delay (s) |
|---|---|---|
| partial_cover_2pct | 0/16 | n/a |
| partial_cover_5pct | 0/16 | n/a |
| partial_cover_12pct | 0/16 | n/a |
| partial_cover_20pct | 0/16 | n/a |
| loop_45s | 10/16 | 0.6 |
| loop_60s | 10/16 | 0.6 |
| loop_crossfade_10s | 15/16 | 0.6 |
| loop_noisy_10s | 0/16 | n/a |
| slow_blur_300s | 3/16 | 29.3 |
| slow_blur_600s | 0/16 | n/a |
| freeze_jitter | 0/16 | n/a |

Clean footage: 0 false alarms over 0.12 h (0.0 per hour), 0/16 videos with at least one.
