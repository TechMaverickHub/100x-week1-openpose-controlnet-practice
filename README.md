# 100x Week 1 — OpenPose ControlNet Practice (ComfyUI)

Practice set for the 100x Cohort (Week 1): take a **single base image**, use **OpenPose ControlNet** to capture the pose of a person and generate multiple stylistic variations in **ComfyUI**.  

---

## 🎯 Goals
- Use a **base image** as ControlNet OpenPose guidance.  
- Generate new images that **preserve human pose** while changing style and appearance.  
- Track parameters for **repeatable results**.  

---

## 🧭 What is OpenPose ControlNet?
**OpenPose ControlNet** extracts the **pose/skeleton of a person** from the reference image and uses it as a guide for generating new images.  

---

## 📂 Repo Layout
- `workflows/` → ComfyUI workflow JSON  
- `inputs/` → base image(s)  
- `outputs/` → generated results  

---

## 🚀 How to Run
1. Open ComfyUI → load `workflows/openpose_controlnet_workflow.json`.  
2. Input `inputs/base.jpg`.  
3. Run the workflow.  

---

## ✅ Checklist
- [ ] Workflow JSON  
- [ ] Base image  
- [ ] 3+ variations in `outputs/`  

---

## 📜 License
MIT (repo). Generated images follow base model license.
