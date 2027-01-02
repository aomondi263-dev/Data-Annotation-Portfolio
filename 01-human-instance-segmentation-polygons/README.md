[README.md](https://github.com/user-attachments/files/37093962/README.md)
# 01. Human Instance Segmentation (Polygon Slicing & Automatic Bordering)

## Project Overview
This project demonstrates high-precision **instance segmentation** on a human portrait using **CVAT**. Rather than drawing isolated shapes with overlapping edges or gaps, this workflow uses **polygon slicing** and **automatic bordering (Snap to Contour)** so adjacent body parts, clothing layers, and background regions share exact boundary vertices.

---

## Annotation Preview

| Raw Input Image | CVAT Polygon Overlay | Bitmap Verification (Zero Gaps) |
| :---: | :---: | :---: |
| ![Raw Image](./visuals/raw_image.png) | ![Annotated Overlay](./visuals/cvat_annotated_overlay.png) | ![Bitmap Verification](./visuals/cvat_bitmap_verification.png) |

*(Note: The 100% opacity bitmap check confirms complete pixel coverage with zero unannotated gaps between shared borders).*

---

## Label Schema & Attributes
The project uses a custom JSON label taxonomy (`cvat_schema/labels_config.json`) designed for layer-aware human parsing:

| Label Name | Shape Type | Attributes | Description |
| :--- | :--- | :--- | :--- |
| `background` | Polygon | — | Studio backdrop bordered seamlessly around the subject's outer contour |
| `head_and_neck` | Polygon | — | Smooth contour around the hair mass, face, and neck down to the collar seam |
| `torso` | Polygon | `garment_layer` (`outer_jacket`, `inner_sweater`) | Separated along the inner jacket lapels to distinguish outer and inner layers |
| `sleeve` | Polygon | `side` (`left`, `right`), `garment_layer` | Sliced at shoulder seams and folded cuffs to separate denim sleeves from sweater cuffs |
| `hand` | Polygon | `side` (`left`, `right`), `occluded` | Detailed finger contours bordered against cuffs and sweater fabric |

---

## Edge Cases & Solutions

| Edge Case | Visual Challenge | Annotation Solution |
| :--- | :--- | :--- |
| **Split Outer Jacket Panels (Foreground Occlusion)** | Forearms and wrists span horizontally across the lower torso, severing the lower corners of the denim jacket from the upper chest panels. | Annotated each visible jacket fragment as an individual `torso` polygon (`garment_layer: outer_jacket`) using visible-only (modal) segmentation rather than bridging across foreground wrists. |
| **Continuous Inner Sweater Channel** | Hands sit slightly apart in the center, leaving a narrow vertical strip of the knitted sweater running uninterrupted between the fingers from collar to hem. | Traced the inner sweater as one continuous `torso` polygon (`garment_layer: inner_sweater`) snaking cleanly around both hands without splitting the mask. |
| **Tight Finger-to-Sweater Contours** | Curved knuckles and individual fingertips rest directly against dark sweater folds with inward-tucked thumbs. | Used **Snap to Contour** and `side` (`left`/`right`) attributes to outline each hand independently with zero overlap into the center sweater channel. |
| **Hair-to-Collar Transition & Flyaway Strands** | Loose hair locks along the left cheek and ponytail behind the right neck meet the upturned denim collar with wispy flyaways. | Followed the solid hair mass down to the outer collar edge—skipping noisy single strands—to maintain a clean shared boundary between `head_and_neck`, `torso`, and `background`. |
| **Bottom Frame-Edge Truncation** | The lower jacket hem, sweater bottom, and forearms terminate at the bottom edge of the image frame. | Snapped lower polygon vertices flush along the bottom canvas border (`y = 1.0`) to prevent unannotated strips or canvas overhang. |

---

## Annotation Workflow
1. **Outer Silhouette Extraction:** Traced a single continuous outer polygon around the subject's perimeter, ignoring stray flyaway hair strands.
2. **Seam-Based Slicing (`Alt + J`):** Sliced the silhouette along natural structural seams (collar, shoulders, folded cuffs, lapels, and wrists) to create shared boundaries without overlaps.
3. **Automatic Bordering (Snap Tools):** Used vertex and contour snapping to border the `background` and `hand` polygons tightly against adjacent shapes.
4. **Quality Control:** Verified boundary alignment using CVAT's **Show Bitmap** mode at 100% opacity before exporting.

---

## Repository Contents
```text
01-human-instance-segmentation-polygons/
├── README.md
├── visuals/
│   ├── raw_image.png
│   ├── cvat_annotated_overlay.png
│   └── cvat_bitmap_verification.png
├── dataset_yolo_seg/
│   ├── data.yaml
│   ├── train.txt
│   ├── images/train/
│   └── labels/train/
└── cvat_schema/
    └── labels_config.json
```

## Export Format
Exported in **Ultralytics YOLO Segmentation 1.0** format, producing normalized polygon vertex coordinates (`<class_id> <x1> <y1> ... <xn> <yn>`) ready for YOLOv8/YOLO11 segmentation training.
