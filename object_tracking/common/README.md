# Common Object tracking topics

## Common things to watch out for
- Might need to run NMS (Non maximal suppression), which may or may not be run on GPU. Was replaced by end to end detection algorithms like DETR and variants.
- Kalman filter values are often hacky and will most likely not work on other datasets
- chi2sq values is often implemented as LUT (Look up table)
- Cholesky decomposition is useful for matrix inverse calculation
    - Mahalanobis distance calculation
    - Kalman filter update step
- **Can we use history of movements to better estimate derivatives?**. Track initialization is currently based on just one measuremnt.
- Re-identification is a trade-off, we need to decide - if we do it, latency will be high. Else, track fragmentation will occur.
- MOT datasets don't have velocity information (either through IMU, speed etc). Hence, relative motion is difficult to model, without knowing if it was the ego vehicle moving or the objects in the scene moving.
- Motion similarity is good for short-range matching, while appearance similarity is good for long-range matching. Appearance similarity is computed using cosine similarity of Re-ID features (DeepSORT uses dedicated Re-ID model). SOTA models perform Joint detection and Re-ID output. **When camera motion is small (eg: in MOT* datasets) and annotations are in low frame rate, IoU based matching works well. But in datasets where there is large ego sensor motion (eg: BDD100k datasets), ReID is better.**
- Sensitivity to T_high (threshold for considering valid detection box)
- FP-16 variant with batch size 1, on single GPU is used to report official FPS.
- SimOTA label assignment strategy.
- Tracklet interpolation for finding position of objects, that have been occluded for some time (only during training). Effective post-processing method.
- Difficult cases include occlusion, motion blur, small objects.
- `trackeval` python package for generating evaluation metrics (HOTA (Higher Order Tracking Accuracy), CLEAR MOT (MOTA, MOTP), Identity (IDF1, IDP, IDR), VACE, and Count metrics) for common MOT datasets (MOTChallenge (MOT15–20), KITTI, RobMOTS, NuScenes, BDD100K, YouTubeVIS, and TAO)

## Training details

## Data Augmentation
- Mixup, Mosaic for camera based OD
- Multi-scale training

## Ablation studies
- Ablate detector confidence. Compare Box Tracking vs. Mask Tracking. Analyze failure cases (occlusion, missed detections).
- Association methods - IoU, ReID for camera based detectors
- Smaller vs Larger models.
- Input image size (512x928  to 800x1440)
- Oriented bounding boxes (OAB) vs Axis Aligned bounding boxes (AABB)

## Questions
- velocity component not being tracked in metrics?
- non-detection not being modelled in these trackign algorithms?
- **Using first half of videos in training set for "training" and remaining for "validation" (in ByteTrack and prior videos), introduces data leakage??**
- Are we ignoring associations, where the object classes are not same? (referred to as per-class tracking)

## Metrics

### Accuracy vs precision
- Accuracy is about correctness (trueness); precision is about consistency (repeatability).
- Accuracy can be calculated with just one measurement, while Precision requires multiple measurements.
- Accuracy is a good indicator of systemic bias, while precision indicates random error (variability)
- An algorithm can be inaccurate, but precise (requires calibration / bias fix). It can also be accurate on average, without being precise (standard deviation high)


### Standard MOT metrics
- CLEAR MOT metrics (MOTA, FP, FN, IDs, IDF1, HOTA)
- MOTA(↑): Multi-object tracking accuracy (FP, FN, ID)
- MOTP(↑): Multi-object tracking precision (bounding box overlap between predictions and ground truth)
- FAF(↓): number of false alarms per frame. = sum (FP) / total_frames. (normalized value; %).
- MT(↑): number of mostly tracked trajectories. I.e. target has the same label for at least 80% of its life span. (normalized value; %)
- ML(↓): number of mostly lost trajectories. i.e. target is not tracked for at least 20% of its life span. (normalized value; %)
- FP(↓): number of false detections.
- FN(↓): number of missed detections.
- ID sw(↓): number of times an ID switches to a different previously tracked object.
- Frag(↓): number of fragmentations where a track is interrupted by a missed detection.
- 3 cases where ID sw and Frag might be affected
    - Drop out without ID swap (an object is occluded and the tracker fails to track it) - affects Frag
    - ID swap without Dropout (two or more objects cross each other, after which IDs are swapped) - affects ID sw
    - Dropout with new ID.  A track is lost and later re-assigned a different ID. This can trigger both Fragmentation (trajectory interruption) and an IDSW (change in predicted ID for that ground truth target).
- MOTA is computed based on FP, FN and IDs. Considering FP and FN is more, it focusses more on detection performance.
- **for datasets with multiple classes, class wise value and overall mean values are reported**

Evaluation measures with (↑), higher scores denote better performance; while for evaluation measures with (↓), lower scores denote better performance

### Temporally local metrics
- [Temporally local metrics for MOT](https://github.com/google-research/localmot)
- mAP, MOTA, IDF1, HOTA, ID switches
- IDF1 evaluates idetnfity preservation ability and focus more on assocation peformance.
- HOTA is recent metrics that balances effect of performance acurate detection, associatioon and localization.

### Implementation
- [TrackEval repo](https://github.com/JonathonLuiten/TrackEval/tree/master)

## Choosing the right tracker

### Camera based object detection + trackers + ReID
Need maximum throughput (>500 FPS)?
    └─ SORT or ByteTrack

General purpose, great accuracy/speed balance?
    └─ ByteTrack · OC-SORT · OracleTrack

Heavy occlusion or non-linear motion?
    └─ OC-SORT · UCMCTrack · OracleTrack

Moving or drone camera?
    └─ UCMCTrack · BoT-SORT · OracleTrack

Have a ReID model and need best accuracy?
    └─ BoostTrack · StrongSORT · BoT-SORT

UniTrack as Re-ID model for multiple classes (cars, persons)
FastReID for just humans



## Related papers

### Metrics
- [Evaluating Multiple Object Tracking Performance: The CLEAR MOT Metrics](https://link.springer.com/article/10.1155/2008/246309)
- [Local Metrics for Multi-Object Tracking](https://arxiv.org/pdf/2104.02631)

### Camera based Multi object tracking
- [MOTChallenge: A Benchmark for Single-Camera Multiple Target Tracking / MOT17 benchmark](https://arxiv.org/pdf/2010.07548)
- [MOTChallenge 2015: Towards a Benchmark for Multi-Target Tracking](https://arxiv.org/pdf/1504.01942)
- [MARS (Motion Analysis and Re-identification Set): A Video Benchmark for Large-Scale Person Re-Identification](https://link.springer.com/chapter/10.1007/978-3-319-46466-4_52)


## Implementations
- [Modern C++ multi-object tracking library featuring SORT, ByteTrack, OC-SORT, BoostTrack, and more built for real-time performance, cross-platform deployment, and MOT benchmarks.](https://github.com/Geekgineer/motcpp?tab=readme-ov-file)
- [BoxMOT: Pluggable Python and C++ SOTA multi-object tracking modules with support for axis-aligned and oriented bounding boxes](https://github.com/mikel-brostrom/boxmot)
- [Faster Non maximal suppression implementation](http://www.pyimagesearch.com/2015/02/16/faster-non-maximum-suppression-python/)
- [SOTA Re-identification methods and techniques in pytorch](https://github.com/JDAI-CV/fast-reid)
