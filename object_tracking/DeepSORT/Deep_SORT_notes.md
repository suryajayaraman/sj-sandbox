
## ABSTRACT
SORT is a simple, pragmatic approach to real time tracking. This paper focusses on adding appearnac einformation to improve performance. Result is better performance when objects are occluded. The new approach invovles learninga  deep association metrics on large scale person re-idetnfication dataset. During online operation, measurement to track associations are established suing nearest neighbour quereis in visual appearance space. Results show 45% reduction in identity switches

## INTRODUCTION
- Tracking by detection was the best approach (at least in Mar 2017, when Fast-RCNN was SORT OD model)
- Other Frame-Frame tracking appraoches included classical approaches like JPDA (weighted sum of hypothesis) and MHT (multiple hypothesis maintained). But implementation and compute complexity make it not suitable for real time.
- SORT is simple approach which makes use of Kalman filtering in image space, and frame-frame association using Hungarian algorithm, with an association metric, that measures bounding box overlap.
- SORT + SOTA detector >  MHT + standard detectors.
- Overall tracking precision and accuracy for SORT is good, but Identity switching results are poor.
- Reason
    - association metric just measures bounding box overlap. So, it works well, when we have less uncertainty in state.
    - Hence, SORT has issues dealing with occlusions, which is common in frontal-view cameras.
- This paper tries to fix this, by using a more informed metric, that combines both motion and appearance information.
- Authors trained a separate CNN model, to discriminate pedestrians on large scale pedestrian re-identification dataset. Integrating this network increases the robustness of the algorithm against misses and occlusions.

## SORT WITH DEEP ASSOCIATION METRIC
- Conventional single hypothesis trackinng with recursive Kalman filters and frame-frame data assocaiation

### Track Handling and State Estimation
- Mostly identical to original SORT algorithm.
- **Assume camera is uncalibrated and don't consider ego motion information. Hence object movement in image space due to eeog-motion is not modelled (ideally should increase the uncertainty accordingly in process model), but this was the norm for all MOT benchmarks**
- State vector = [u, v, r, h, x_dot, y_dot, r_rot, h_dot]
    - (x,y) = bounding box center position
    - r = aspect ratio
    - h = height of bounding box
- `Constant velocity motion model` in image space
- Measurement z = [u, v, r, h]
- **For every track, the algorithm keeps track of time since last successful measurement, called as age (ak)**. This counter is reset fo zero, once we get a measurement, and is incremented during Kalman filter prediction step. Tracks whose age is beyond a particular threshold (A_max) are removed from the tracking set (on the basis, that they have left the scene).
- New track hypothesis are initiated for every detection, that has not be associated with any of existing tracks. These tracks are `tentative` for three frames. During this time, successful measurement association is expected at all the timestamps. Tracks, which are not successfully associated with a measurement during the first three frames, are deleted.

### Assignment problem
- Hungarian algorithm is conventional method to associate object detections against existing tracks. This paper, integrates motion and appearance cost metrics into each entry of the cost matrix.
- `Motion information is calculated as squared Mahalanobis distance between the predicted KF states and the measreuments. d1(i,j) = (dj -yi).T * Si^-1 * (dj -yi)`, where ith track distribution is projected into measurement space using (yi, Si) and jth bounding box.
- **Mahalanobis distance measures how many standard deviation is the measurement from mean of the predicted track**.
- Unlikely associations are excluded, using a confidence interval threshold (95%) using `inverse chi-squared distribution`
- **b1(i,j) = 1[d1(i,j) < t1]**, b1 is a boolean output, indicating possibility of track-detection association. Based on experiments, t1 = 9.4877.
- Mahalanobis distance is a useful metric, when the motion uncertainty is low. But because of unmodelled camera motion, rapid displacements in the image plans is possible, making this an uninformed metric, particularly for tracking through occlusions.
- For each bounding box dj, we calculate an appearance descriptor rj, with || rj || = 1. For every track, we maintain Rk = {rk}k=1:Lk, where Lk=100, is list of descriptors of the past 100 associated detections.
- **d2(i,j) = min{ 1 - rk.T * rk; rk in Rk}** and associated binary variable, where  **b2(i,j) = 1[d2(i,j) < t2]**. A CNN is pre-trained for generating appearance descriptors on separate training dataset.
- Mahalanobis distance uses motion information and is useful for short-term predictions. Cosine distance considers appearance information, useful to recover idettiteis after long-term occlusions. Total metric is weighted sum of the two `c(i,j) = lambda * d1(i,j) + (1 - lambda) * d2(i,j)`, where we have admissable association => `b(i,j) = b1(i,j) * b2(i,j)`. Based on experiments, `lambda=0, due to large camera motion -> only appearance metric is used for matching; but mahalanobis metric filter is used to discard unreasonable detections association`

### Matching Cascade
- Solving for measurement-to-tracks on global assignment is compute-intensive, suggest to break down into sub-problems
- `Example usecase`
    - When an object is occluded for long time, its state uncertainty will inrease. Hence, probability mass spreads out in state space and the observation liklihood becomes less peaaked. Intuitively, the association metric should account for this spread of probability mass by increasing the measurement-to-track distance. Counterintuitively, when two tracks compete for the same detection, the Mahalanobis distance faors larger uncertainty, because it effectively reduces the distance in standard deviations of any detection twoares the projected track mean. This is an uncersired behaviour as it can lead to increase track fragmentations and unstable tracks.
- `Therefore, we introduce a matching cascade that give priority or more frequently seen objects to encode our motion of probability spread in association likelihood`

![matching_algorithm](images/matching_algorithm.png)

- Compute the cost matrix and metric matrix for all possible detection and track pairs.
- Initialize unmatched detections (U) with all detections and matched detections (M) to be empty set
- Iterate over **track age n** to solve linear assignment problem. **Select a subset of tracks Tn, that have not been associated for past n frames. Perform linear assignment with Tn tracks and unmatched detections to get updated M,U.**
- Essentially, match tracks which have been seen recently first. In final matching stage, we run IoU on set of unconfirmed and unmatched tracks, to account for sudden appearance change.

### Deep Appearance descriptor
- Need a feature embedding, to perform person-discrimination well. Authors use a CNN, trained on large-scale person re-identification dataset,ccontains over 1.1M images, of 1261 pedestrians.

![feature_descriptor_cnn](images/feature_descriptor_cnn.png)

- The model outputs a 128 dim unit vector for each bounding box detected.

## Experiments
- MOT16 benchmark for evaluation.
- Faster-RCNN detections from previous work, used as input. Ran `SORT` on same detections for fair comparison.
- **Amax=30 (max age before track is pruned), object detection confidence threshold=0.3, lambda =0 (weight to mahalanobis distance)**
- Summary of results
    - 45% reduction in ID-switches over SORT
    - Mostly tracked (MT) increase, Mostly lost (ML) decrease
    - Track fragmentation increase due to maintaining object identities through occlusion.
- 20Hz possible. ~reasonably real time.
- `Tracking performance impacted by FP. This is due to sporadic detections in static environments. But, due to relatively large allowed agen, these detections are converted to tracks by the algorithm`
