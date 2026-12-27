ByteTrack: Multi-Object Tracking by Associating Every Detection Box

## Abstract
Instead of discarding bounding boxes with low detection scores (often leading to fragmented trajectories and trueobject missing issues), authors propose a simple, effective and generic association method, tracking by associating almost every detection box instead of only the high score ones. For the low score detection boxes, we utilize their similarities with tracklets to recover true objects and filter out the background detections. This logic, can be applied to any tracker separately, to improve `IDF1 score (identity switching metric)`. Authors also developed `ByteTrack`, a tracker that achieves 80.3 MOTA, 77.3 IDF1, 63.1 HOTA scores on MOD17 at 30FPS.

## Introduction
- Tracking by detection is the current method. Due to complexities in the scene, detectors are prone to make false positive / false negative predictions, where confidence values will be less. But even such low detection score bounding boxes indicate presence of some objects (maybe occluded objects). Filtering these out causes irreversible errors in trackers.
- Authors illustrate an example, like below, where red bounding box, is occluded in second frame (low detection score). In regular trackers, this box is discarded, leading to track being lost, while with ByteTrack, the detection is used, resulting in track being preserved.
- **Not saying to consider all bounding boxes - this will lead to lot of False positives from background objects. Similarity with tracklets provides a strong cue in distringuishing background from actual objects. Low score detection bounding boxes with matching tracklets (considering motion model) are retained**
- Simple association method, BYTE
    - First match the high detection score bounding boxes with tracklets using motion similarity and / or appearance similarity.
        - motion similarity is using Kalman filter (predicting location of tracklets in the new frame)
        - appearnce is matched using IoU / ReID feature distance of predicted bounding box and detection
    - second matching between unmatched tracklets and low score detection boxes using motion similarity.

## Related work

### Object detection in MOT
MOT17 provides Faster RCNN, DPM, SDP detection model outputs. Tried to improve trackers using the same detection results.

#### Tracking by detection
One stage OD - RetinaNet, CenterNet (most adopted), YOLO series (for trade off between speed and accuracy). But even these models perform poorly in occluded scenarios, evident in video object detection methods, as they don't use previous frame information.

#### Detection by Tracking
Next option is to use Tracking to improve detection results (indirectly). SOT (Single Object tracking) methods improve results by predicting tracklet's state for next frame and fuse it with the detection boxes. Transformer-based detectors have shown better performance. After obtaining detection boxes from detectors, most MOT methods keep only the high score detection boxes by a threshold (0.5) and use those boxes as input of data assocation.

### Data Association
Compute similarity between tracklest and detection boxes.

#### Similarity metrics
Location, motion and appearance are useful cues for association. SORT uses location and motion cues in simple way. Location and motion simlarity are accurate in short-range matching. Appearance similarity is useful in long-range matching. Appearance similarity is computed using cosine similarity of Re-ID features (DeepSORT uses dedicated Re-ID model). SOTA models perform Joint detection and Re-ID output.

#### Matching strategy
After similarity score is compueted, tracks and detection output is matched using some strategy (Hungarian algorithm in SORT). DeepSORT uses cascaded matching strategy, where recent tracks are assigned first, then lost ones. Many new approaches to improve the association methods are discussed. **Authors argue that the way detection boxes are used, determines the upper bound of data association and that's the focus of this paper**

## BYTE
- First, high score detection boxes are associated with tracklets. But some tracks and detection boxes will not be matched. Then, low score detection boxes are associated with unmatched tracklets and filter background simultaneously.

![bytetrack_pseudocode](images/bytetrack_pseudocode.png)

- After detection boxes, scores are got from detector, they're grouped into D_high, D_low. Existing tracks are predicted to current frame timestamps. Then D_high boxes and tracks are associated using **Similarity1 (either IoU distance and / or Re-ID distance)**. T_remain, D_remain are pending umatched tracks, detections respectively.
- Second association is performed between D_low (Low score detection boxes) and T_remain. Unmatched tracks are copied to T-re-remain, and delete all unmatched detections (background). **Only IoU is used for Similarity2, as appearance features and occlusion / motion blur makes pepearance similarity less reliable. This is applied for trackers, even where Re-ID / similar matching is usually used**
- After second association, umatched tracklets are moved to T_lost. For each track in T_lost, only if it exists for more than 30 frames, do we delete the track. Otherwise, the track is combined with normal tracks list (T), but its output bounding boxes / identities are not reported.
- New tracks are initialized from D_remain (high detection score boxes, for which no existing tracklets matched).
- A new tracker, ByeTrack is tesed, using YOLOX detections as input.

## Experiments

### Setting

#### Datasets
- MOT17 and MOT20 datasets first half of each vides is used for training, rest for validation.
- CrowdHuman, Cityperson, ETHZ

#### Metrics
- CLEAR MOT metrics (MOTA, FP, FN, IDs, IDF1, HOTA)
- MOTA is computed based on FP, FN and IDs. Considering FP and FN is more, it focusses more on detection performance.
- IDF1 evaluates idetnfity preservation ability and focus more on assocation peformance.
- HOTA is recent metrics that balances effect of performance acurate detection, associatioon and localization.

#### Implementation details
- High detection thresold = 0.6
- If the IoU is below 0.2, assignment between tracklet and detection box is rejected.
- For BDD100k, UniTrack as Re-ID model. For MOT17, FastReID.
- YOLOX-X is detector, pretrained COCO dataset model, used as initialization weights.
- MOT17, CrowdHuman, ETZ - 80 epochs. BDD100k - 50 epochs.
- 1440 x 800. Shortest side ranges from 576 to 1024 during multi-scale training.
- Mosaic, Mixup data augmentation. Batchsize of 48 (Tesla V100 GPU).
- SGD optimizer with decay of 5e-4, momentum of 0.9. Initiali learning rate is 1e-3 with 1 epoch of cosine annealring schedule.
-

### Ablation studies on BYTE

#### Similarity analysis
- IoU vs ReID for Similarity1; In MOT17, IoU gives better MOTA, ReID gives better IDF1. But ReID performs bettter in BDD100k, because camera motion is larger (IoU based methods ignore ego motion). For second association, IoU is better, because ReID features don't work well with occluded, motion blur beyond a point.

#### Comparison with other association methods
- SORT (baseline), DeepSORT, MOTDT.
- ByteTrack surprisingly performs better than DeepSORT (which uses specialized ReID models for long range association)

#### Robustness to detection score threshold
- T_high is sensitive hyper parameter (normal range 0.2 to 0.8). As value increases, only high quality output remains.
- ByteTrack is more robust, because second association recovers anything lower than T_high.

#### Analysis on low score detection boxes
- To prove the effectiveness of the approach, authors evaluate the TPs, FPs count from low detection score boxes.
- Second half of MOT* datasets used to validate the approach. They contain ground truth bounding boxes, while ByteTrack is used to predict the tracks. TP% is more compared to FP in this validation sets.

### Benchmark Evaluation
#### MOT17
- SOTA at time of publishing (Apr 2022) in metrics (MOTA, IDF1), but also real time (30 FPS)
- Uses less training data, and requires no ReID model.

#### MOT20
- more crowded than MOT17. 1st among all trackers.

#### Human in Events
- Complex scenes and diverse camera views, yet ByteTrack is 1st in metrics.

#### BDD100k
- Best performance

## Appendix
### Bounding box annotations
- MOT17 requires bounding box to covert entire body, even if object is occluded / partly out of image. YOLOX default implementation clips it inside the image. Hence, pre-processing and label assignment strategies had to be modified (only BBs, which fall entirely out of image are deleted).

### Tracking performance of light models
- Compare DeepSORT vs ByteTrack on YOLOX with different backbones on MOT17 dataset.
- ByteTrack performs better on metrics as well as FPS.

### Ablation studies on ByteTrack
#### Speed vs accuracy
- 512x928 to 800x1440 size images (both use multi-scale training) - 17.7ms to 30ms.
- association time is around 4.0ms.
#### Training data
- Just with MOT17 half, performance is SOTA. When adding CrowdHuman, ETHZ, IDF1 score increase, reahcing new SOTA.

#### Tracklet interpolation
- There are some fully occluded pedestrains in MOT17, where visibility ratio is 0 in ground truth annotations. Since its impossible to detect them by visual cues, we obtain these objects by tracklet interpolation.
- Define a max frame gap (t2 - t1), where we can interpolate tracks. t1, B1=time, bounding box, after which track was lost. t2, B2 = time, bounding box after recovery. B1, B2= R4 (top left and bottom right image coordinates). If t2-t1 is below threshold, Bt is obtained by B1 + (B2-B1) * (t-t1) / (t2-t1)
- Tracklet interpolation used in private detection results (increases MOTA from 76.6 to 78.3)
