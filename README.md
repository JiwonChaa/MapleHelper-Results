# MapleHelper

> **MapleHelper is not for sale and will never be sold.** I do not accept purchase offers or paid licensing requests.

I built MapleHelper in Python to recognize rotating rune arrows and navigate between waypoints in MapleStory. Both tasks depend on timing. A single frame can show where an arrow points, but it takes several observations to tell whether it is turning. A minimap shows where the character was when the frame was captured, which can differ from where it is when the controller acts.

**Research paper** · [Reading Rotating Symbols and Returning to a Waypoint under Visual Feedback](paper/VisualFeedback-EN.pdf) (PDF, 8 pages)

![MapleHelper route editor showing connected waypoints, platform outlines and overlapping skill ranges on a minimap](images/route-editor.png)

*A route from the MapleHelper editor. The turquoise lines trace platforms. The numbered icons mark planned actions, the white lines connect successive waypoints, and the shaded rectangles show the range of each skill.*

## From minimap pixels to route coordinates

A route saved in the editor has to stay aligned with the minimap when the window changes size. I used **OpenCV** to register the two images in stages.

- **Feature correspondence.** I extracted Scale-Invariant Feature Transform (SIFT) descriptors from both images. I applied Lowe’s nearest-neighbor ratio test in both directions and kept reciprocal matches. Multiple orientations at the same keypoint counted as one location.
- **Geometric verification.** I used random sample consensus (RANSAC) to fit an affine transform and isolate consistent matches. A cluster of matches on one platform can fit locally while misaligning the rest of the map, so I checked how far the inliers extended along both axes.
- **Calibration.** After rejecting implausible rotation or shear, I used least squares to fit a scale and offset on each axis. I checked the reprojection error before replacing the saved calibration. An ambiguous match left the previous transform intact.

## Route planning and delayed feedback

### Dijkstra search over landing positions

Two paths can reach the same platform at opposite ends. If the next transition starts on the right, the path that lands on the left must still cross the platform. A search that keeps only the earliest arrival per platform can discard the faster route.

I used a directed, weighted graph with search state $s=(p,x)$, where $p$ identifies the supporting platform and $x$ is the horizontal landing coordinate. For a path $P$, I estimated travel time as

$$
T(P)=\sum_{e\in P}\left(t_{\mathrm{approach},e}+t_{\mathrm{transfer},e}\right)+t_{\mathrm{final}}.
$$

**Dijkstra’s algorithm** tracks the best cost for each landing state. Each edge includes the walk to the departure point and the transfer to the next platform. The final term accounts for the walk from the last landing to the requested waypoint.

### Delay compensation with quantized measurements

The minimap can display the same pixel position across successive frames. Differentiating those coordinates frame by frame produces a series of zeros punctuated by velocity spikes. I estimated walking speed over intervals of uninterrupted motion and excluded direction changes and discontinuous jumps from that estimate.

For horizontal motion, I used a signed command history to estimate the displacement still missing from the image. In simplified notation,

$$
e_{\mathrm{remaining}}=e_{\mathrm{observed}}-\hat{v}\int_{t_{\mathrm{visible}}}^{t_{\mathrm{now}}} u(\tau)\mathrm{d}\tau.
$$

Here $u$ is the signed movement command, $\hat v$ is the estimated walking speed, and $t_{\mathrm{visible}}$ is the latest command time represented in the observation. The controller uses the corrected error to decide when to stop walking. To close the feedback loop, it checks a fresh position measurement and the supporting platform before confirming arrival. The same check verifies a return to the original node after a detour.

## Recognizing stationary and rotating rune arrows

I used **Windows Graphics Capture** to acquire frames and **OpenCV** to locate the rune prompt. I timestamped each frame at acquisition so the decoder could measure elapsed time even when the capture queue dropped a frame. A persistent **PyTorch** worker kept the model in memory and reset its temporal state between sequences.

### Circular orientation estimation

I trained a convolutional neural network (CNN) with strided convolutions, ReLU activations and a shared fully connected output layer. It produced logits over angular bins and an auxiliary vector representing the orientation on the unit circle.

For a labeled angle $\theta$, I assigned soft targets $q_\theta$ using a Gaussian over wrapped angular distance. Bins on opposite sides of the wraparound boundary could therefore receive similar target weights. I used **AdamW** to minimize the joint loss

$$
\mathcal{L}=\mathrm{CE}(q_\theta,p)+\lambda\cdot\mathrm{MSE}\left(\hat{\mathbf{v}},[\cos\theta,\sin\theta]\right).
$$

The cross-entropy term trains the angular distribution $p$. The auxiliary regression term encourages a continuous representation of direction. At inference, a local weighted average around the strongest angular bin refines the orientation estimate.

### Causal sequence decoding

A single frame can show the same orientation for a stationary arrow and a rotating one. I used a **circular mean** over consistent observations for stable sequences. For moving sequences, I compared candidate trajectories against timestamped observations using a **clipped Huber loss** on angular residuals. A single bad frame then had limited influence on the accumulated cost.

The decoder could abstain when competing hypotheses remained too close. Replaying the same observations with different decoders let me isolate temporal errors from errors in the image model.

## A separate experiment in visual tracking

For a moving target, I tested a **coordinated-turn extended Kalman filter (EKF)** coupled to **model predictive control (MPC)**. This experiment used a different controller from the waypoint navigation described above.

The filter estimated planar position, velocity and turn rate. I scaled measurement uncertainty with observation confidence and used the **normalized innovation squared** to assess whether a new measurement agreed with the predicted state. The Joseph covariance update helped preserve numerical stability.

The controller modeled position, velocity and acceleration as a triple integrator. Its control variable was jerk, the rate of change of acceleration. I formulated a constrained **quadratic program** in OSQP. Slack variables allowed the trajectory to leave the target region at a cost. Bounds on Bézier control points constrained motion between planning instants, where checking only the sampled endpoints could miss a violation.

## Observations from project runs

In my own runs, the rune solver rarely failed. I tracked rune resolution and the return to the original waypoint separately because recognizing the arrows correctly did not guarantee a successful return.

I compared node-based movement with human play using criteria drawn from Nexon’s public materials and industry methods for behavioral analysis. Under those criteria, I could not distinguish the two in the logs I reviewed. That finding applies only to this comparison.

[Nexon’s discussion of gameplay logs](https://notice.nexon.com/Notice/NoticeView?sn=140474) provides background on this type of analysis.
