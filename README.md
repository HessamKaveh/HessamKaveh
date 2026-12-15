## Hi, I'm Hessam Kaveh 👋

[![Google Scholar](https://img.shields.io/badge/Google_Scholar-4285F4?logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=YE8Qk2gAAAAJ)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hessam-kaveh/)
[![Website](https://img.shields.io/badge/Website-hessamkaveh.github.io-24292f?logo=github)](https://hessamkaveh.github.io)

**Research Fellow at the [Italian Institute of Technology (IIT)](https://www.iit.it)**, Italy.

I work on **computer vision for robotics**: perception for robotic manipulation, RGB-D object detection and 6D pose
estimation, and calibration on industrial arms. I'm also interested in **deep learning for medical imaging** and
**explainable AI**.

Most of my repositories are small studies built around one question: not "can I train model X", but *when can a
robot (or a clinician) trust what the model says, and when does it quietly fail?*


Seven of them are now small **pip-installable tools**, each shipped with the study that shaped it:

<p align="center">
  <a href="https://github.com/HessamKaveh/screwpose"><img src="assets/screwpose.gif" width="49%" alt="screw axis and calibrated angle margins on real photos"></a>
  <a href="https://github.com/HessamKaveh/sensoraug"><img src="assets/sensoraug.gif" width="49%" alt="label-free fix for camera corruptions"></a>
  <a href="https://github.com/HessamKaveh/slowtrack"><img src="assets/slowtrack.gif" width="49%" alt="people tracking at a few Hz"></a>
  <a href="https://github.com/HessamKaveh/posemargins"><img src="assets/posemargins.gif" width="49%" alt="conformal safety discs and a camera alarm"></a>
  <a href="https://github.com/HessamKaveh/riskmask"><img src="assets/riskmask.gif" width="49%" alt="risk-controlled masks under motion blur"></a>
  <a href="https://github.com/HessamKaveh/teachable"><img src="assets/teachable.gif" width="49%" alt="few-shot object teaching with I don't know"></a>
  <a href="https://github.com/HessamKaveh/cad2scan"><img src="assets/cad2scan.gif" width="49%" alt="CAD model vs simulated depth scan"></a>
<br><sub>Footage: MVTec Screws (CC BY-NC-SA 4.0) · MOT17 (MOTChallenge, CC BY-NC-SA 3.0) · CORe50 · ModelNet40 · scikit-image test images (public domain)</sub>
</p>

---

### 🛠️ Tools for robot perception

| Tool | Question | What the study found |
|---|---|---|
| [**screwpose**](https://github.com/HessamKaveh/screwpose) | Does a screw detector trained on synthetic images work on real photos? | Screws yes, nuts no (mAP@0.5 0.94 vs 0.63). Ten labelled real photos lift box mAP from 0.42 to 0.78. The training-free axis is within 0.7° (median), and one 90 % angle margin covers only 87 % of cluttered screws; margins per clutter level (4.5° to 11.7°) bring them to 91 %. |
| [**sensoraug**](https://github.com/HessamKaveh/sensoraug) | Can a robot undo its camera's blur and darkness without labels? | Frozen DINOv2 drops from 96 % to 33 % under heavy motion blur. An adapter trained on about 1,000 **unlabelled** frames lifts camera-corruption accuracy from 78 to 88-89 %, with the existing head unchanged. |
| [**slowtrack**](https://github.com/HessamKaveh/slowtrack) | Can a robot track people when its detector runs at 3-6 Hz? | With a life cycle in seconds and camera-motion compensation, tracking at 6 Hz keeps identities better than stock SORT at 30 Hz (IDF1 67.0 vs 63.3). Safety margins that repair themselves online bring the hardest scene from 32 % to 88 % coverage. |
| [**posemargins**](https://github.com/HessamKaveh/posemargins) | How close can a robot get to a person, and does it know when its margins fail? | Whole-body discs protect 90 % of detected people, but only 80 % of all people once misses count; calibrating end to end restores 90 %. Every camera corruption tested breaks the guarantee, and a label-free monitor (CameraWatch) catches 85-100 % of 10-frame windows in all 24 corrupted conditions at 1 % false alarms. |
| [**riskmask**](https://github.com/HessamKaveh/riskmask) | Can a segmentation mask come with a guarantee? | Yes, on the data it was calibrated on. Calibrating per predicted size cuts small-object misses from 21 % to 9 %. A pool of other corruptions covers an unseen one (49 % → 14 % missed), but not a new kind (overexposure). |
| [**teachable**](https://github.com/HessamKaveh/teachable) | Can a robot taught a few objects say "I don't know"? | DINOv2 and 5 images recognise 88 % of taught objects in a new place, and a threshold calibrated across places keeps 94 % of them. But 84 % of similar untaught objects (someone else's cup) still get through. |
| [**cad2scan**](https://github.com/HessamKaveh/cad2scan) | Does a point-cloud classifier survive a real depth camera? | On 14,197 real scans, the ModelNet40 benchmark ranks models in reverse. Training on simulated scans adds 10 points; the object's metric size alone beats every CAD-trained network. |

<sub>Each repository has a quickstart, tests, CI, a v2.0.0 release and an honest limitations section.</sub>

### 🔬 Other studies

* [**Which explanations of a dental AI model can be trusted?**](https://github.com/HessamKaveh/caries-xai) Caries detection on intraoral
  photos (AlphaDent): Integrated Gradients agrees best with expert lesion masks (71 % pointing game, Grad-CAM 55 %),
  and random splits instead of per-patient ones inflate AUROC by 3 points.

### 🤖 Robotics

* At IIT: ROS 2 perception for UR5e and UR15 arms with a ZED 2i stereo camera, including hand-eye calibration and
  screw detection and tracking.

### 📄 Selected publications

* **Advancing civil infrastructure with digital twins: a review of applications and challenges**. H. Kaveh, R. Alhajj.
  *Journal of Civil Engineering and Management* 31(8), 2025.
* **Recent advances in crack detection technologies for structures: a survey of 2022–2023 literature**. H. Kaveh, R. Alhajj.
  *Frontiers in Built Environment* 10, 2024.
* **Employing vision transformers for crack detection and health monitoring of concrete structures**. H. Kaveh, R. Alhajj.
  *International Journal of Reliability and Safety* 20(2), 2026.
* **Toxic language and threat detection in social media**. N. J. Tofighi, H. Kaveh, et al. *ICSAI* 2025.

Full list on [Google Scholar](https://scholar.google.com/citations?user=YE8Qk2gAAAAJ).

### 📚 Other projects

* [Diabetes risk in NHANES](https://github.com/HessamKaveh/nhanes-sex-ml): Elastic Net vs XGBoost with SHAP, women vs men (R)
* Reproductions trained on real benchmarks:
  [optical flow (FlyingChairs → KITTI)](https://github.com/HessamKaveh/optical-flow-estimation) ·
  [human pose (COCO)](https://github.com/HessamKaveh/human-pose-estimation) ·
  [video action recognition (UCF101)](https://github.com/HessamKaveh/video-action-recognition) ·
  [pix2pix (Facades)](https://github.com/HessamKaveh/pix2pix-image-translation)

---

<sub>Python · PyTorch · ROS 2 · OpenCV · conformal prediction · explainable AI</sub>
