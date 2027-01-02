# Computer Vision Data Annotation Portfolio

Welcome to my data annotation portfolio. This repository showcases structured, high-precision datasets annotated using **CVAT (Computer Vision Annotation Tool)** and formatted for modern computer vision pipelines, including **Ultralytics YOLO**.

## Core Competencies
* **Annotation Types:** Instance Segmentation (Polygons), Linear & Route Tracing (Polylines), 2D Bounding Boxes, Occlusion & Truncation Handling.
* **Precision Workflows:** Automatic Bordering / Snap to Contour, Polygon Slicing (`Alt + J`), Shared-Boundary Verification (Bitmap Mode), Custom JSON Label Schemas & Attributes.
* **Tools & Formats:** CVAT, Ultralytics YOLO Segmentation (`1.0`), COCO (`1.0`), CVAT XML (`1.1`), JSON.

---

## Featured Projects

| Project | Annotation Type | Key Techniques Demonstrated | Export Format |
| :--- | :--- | :--- | :--- |
| **[01. Human Instance Segmentation](./01-human-instance-segmentation-polygons/)** | Polygons | Polygon slicing, automatic bordering, layered garment attributes, zero-gap bitmap verification | Ultralytics YOLO Segmentation 1.0 |
| **[02. Aerial Road & Path Network](./02-aerial-road-network-polylines/)** *(Upcoming)* | Polylines & Polygons | Branching path topology, dashed road markings, under-canopy occlusion | CVAT 1.1 / Datumaro 1.0 |

---

## Quality Assurance Standards
Every dataset in this repository follows strict annotation guidelines:
1. **Zero-Gap Shared Boundaries:** Adjacent polygons share exact vertices via automatic bordering and slicing to prevent unannotated pixel gaps or overlapping masks.
2. **Consistent Taxonomy:** Custom JSON schemas enforce standardized class names, garment layers, and occlusion flags.
3. **Visual & Format Verification:** Every export is verified both visually (100% opacity bitmap check) and structurally (`data.yaml` + normalized coordinate validation).

---

## Contact
* **Name:** Alfred Omondi
* **Email:** aomondi263@gmail.com
* **GitHub:** https://github.com/aomondi263-dev