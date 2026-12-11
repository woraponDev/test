# ระบบคัดกรองความเสี่ยงอัจฉริยะด้วยเทคโนโลยีแมชชีนเลิร์นนิง
## (Intelligent Risk Triage System using Machine Learning)

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![Framework](https://img.shields.io/badge/scikit--learn-Latest-orange.svg)](https://scikit-learn.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 1. บทนำและวัตถุประสงค์โครงการ (Project Overview & Objectives)

โครงการนี้มีวัตถุประสงค์เพื่อพัฒนา**ระบบสนับสนุนการตัดสินใจและคัดกรองความเสี่ยง**แบบอัตโนมัติ โดยเน้นประยุกต์ใช้ใน 2 โดเมนหลักที่มีความสำคัญสูง:
*   **ด้านการศึกษา (Educational Risk Triage):** คัดกรองและประเมินความเสี่ยงของนักเรียน/นักศึกษาที่มีโอกาสเผชิญปัญหาทางด้านพฤติกรรม สภาพจิตใจ หรือการปรับตัวทางวิชาการ เพื่อให้ผู้สอนและผู้ดูแลสามารถเข้าช่วยเหลือได้อย่างทันท่วงที
*   **ด้านการแพทย์และสุขภาพ (Health & Triage Screening):** คัดกรองผู้ป่วยกลุ่มอาการวิกฤต (เช่น ภาวะติดเชื้อในกระแสเลือดหรือ Sepsis) เพื่อช่วยจำแนกระดับความเร่งด่วนในการเข้ารับการรักษา ช่วยเพิ่มโอกาสในการรอดชีวิตและจัดสรรทรัพยากรทางการแพทย์อย่างมีประสิทธิภาพ

---

## 2. ผังขั้นตอนการทำงาน (System Workflow)

กระบวนการพัฒนาและประมวลผลของระบบแบ่งออกเป็น 5 ขั้นตอนหลัก ดังนี้:

[ ข้อมูลดิบ (Raw Data) ] │ ▼ [ 1. การเตรียมและการทำความสะอาดข้อมูล (Data Cleaning) ] ├── จัดการค่าสูญหาย (Missing Values) และขจัดข้อมูล Outliers └── แปลงประเภทข้อมูล (Data Type Casting) ให้พร้อมใช้งาน │ ▼ [ 2. การแปลงข้อมูลและวิศวกรรมฟีเจอร์ (Feature Engineering) ] ├── สร้างตัวแปรใหม่ (เช่น สัญญาณชีพร่วม, ระดับความเครียดเฉลี่ย) └── ทำ One-Hot Encoding และ Scaling สำหรับคุณลักษณะ │ ▼ [ 3. การแบ่งข้อมูลและทดลองโมเดล (Data Splitting & Model Training) ] ├── แบ่งข้อมูลเป็น Training Set และ Test Set └── ทดลองโมเดลหลากหลายชนิด (Decision Tree, Random Forest, Logistic Regression) │ ▼ [ 4. การประเมินและปรับจูนประสิทธิภาพ (Model Evaluation & Tuning) ] ├── ปรับพารามิเตอร์ (Hyperparameter Tuning เช่น Max Depth) └── วิเคราะห์ Metrics สำคัญ (Accuracy, Recall สำหรับกลุ่มความเสี่ยงสูง) │ ▼ [ 5. การจำลองและการนำไปใช้งาน (Simulation & Deployment) ] └── ทำการจำลองผลเหตุการณ์จริงและการตรวจสอบความถูกต้อง (Validation Cases)


---

## 3. สรุปผลประสิทธิภาพของโมเดลล่าสุด (Model Performance Summary)

จากการทดลองปรับปรุงโครงสร้างโมเดลและพารามิเตอร์อย่างต่อเนื่องทั้งหมด **100 รอบการทดลอง (Experiments)** ระบบได้คัดเลือกโมเดลที่ดีที่สุดในด้านต่าง ๆ เพื่อตอบโจทย์การใช้งานจริง ดังนี้:

### 🏆 โมเดลแนะนำสำหรับการใช้งานจริง (Best Balanced Model)
*   **หมายเลขการทดลอง:** `EXP_071`
*   **ประเภทโมเดล:** Decision Tree
*   **เทคนิคการปรับปรุง:** ปรับปรุงด้วยการตัดข้อมูลผิดปกติ (Outliers) ออกจากระบบ
*   **ผลลัพธ์ประสิทธิภาพ:**
    *   **Accuracy:** **92.50%**
    *   **Recall (High Risk Group):** **94.60%** *(มีความแม่นยำสูงมากในการดักจับกลุ่มที่มีความเสี่ยงสูง ไม่ให้หลุดรอดการคัดกรอง)*

### 📈 ผลการเปรียบเทียบจากประวัติการทดลองทั้งหมด (Benchmark Highlights)

| มิติการวัดผล (Metrics) | หมายเลขการทดลอง | โมเดลที่ใช้ | เทคนิคที่ใช้ปรับปรุง | ค่าประสิทธิภาพที่ได้ |
| :--- | :---: | :---: | :--- | :---: |
| **Accuracy สูงสุด** | `EXP_054` | Logistic Regression | เพิ่มตัวแปรสัญญาณชีพ (Feature Engineering) | **94.00%** |
| **Recall (คัดกรองกลุ่มเสี่ยงได้สูงสุด)** | `EXP_010` | Logistic Regression | ปรับจูนค่าความลึกต้นไม้และการกระจายคลาส | **96.00%** |
| **สมดุลภาพดีที่สุด (Best Balanced)** | `EXP_071` | Decision Tree | ตัดข้อมูลกลุ่มที่เป็น Outlier ออกจากชุดฝึกสอน | **Accuracy: 92.5% / Recall: 94.6%** |

> *หมายเหตุ: สำหรับงานคัดกรองความเสี่ยงสูง (Triage) ทีมพัฒนาเลือกใช้ `EXP_071` เป็นตัวหลัก เนื่องจากให้สัดส่วน Recall สำหรับกลุ่มเสี่ยงที่สูงถึง 94.6% ควบคู่ไปกับความถูกต้องในภาพรวม (Accuracy) ที่เสถียรเหนือเกณฑ์ 90%*

---

## 4. รายชื่อผู้จัดทำ (Contributors & Team)

*   **สมศักดิ์ รักดี (Somsak Rakdee)** - Lead Data Scientist & Machine Learning Engineer
*   **ใจดี รักเรียน (Jaidee Rakrian)** - Data Engineer & Pipeline Architect
*   **สมหญิง นักวิจัย (Somying Nakwijai)** - Domain Expert (Educational & Healthcare Analyst)

---

**สถาบัน/หน่วยงาน:** ภาควิชาวิทยาการคอมพิวเตอร์และนวัตกรรมข้อมูล
**ช่องทางการติดต่อ:** [support@domain.com](mailto:support@domain.com) | [GitHub Project Issues](https://github.com/your-repo/issues)
