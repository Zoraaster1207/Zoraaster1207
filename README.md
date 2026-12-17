<div align="center">

# Huangxing Lin · 林煌星

**AI Systems · Multimodal Generation · Inference Engineering**

AI undergraduate at Xidian University · Alibaba Tmall Campus AI internship · Kaggle Bronze

[Research](#research) · [Experience](#experience) · [Selected Work](#selected-work) · [Open Source](#open-source-contributions) · [Honors](#honors)

</div>

---

## Research

**Interests:** Digital humans · Embodied AI · AI infrastructure · Generative AI · World models

- **Real-time multimodal avatar generation.** I study how to generate continuous avatar motion from speech, music, and text, with an emphasis on low latency and smooth transitions as the input changes.
- **AI infrastructure for agent workloads.** I study how to make inference for multi-turn agents more efficient, with an emphasis on runtime scheduling, cache reuse, and reproducible latency and throughput measurements.

### Open-source direction · Personal Agent systems

I'm interested in how a local agent should respond when many asynchronous events arrive at once and inference capacity is limited. One experiment I'd like to run is to replay the same mix of routine and urgent events against a baseline that calls the model for every event, then test whether priority routing and deduplication reduce token use and interruptions without missing important alerts. I'd compare alert recall, false alarms, and P95 response latency.

## Experience

- **Alibaba Tmall Campus · AI Intern** (Jul–Sep 2026)  
  Worked on product recognition for smart retail. Built a two-stage detection and classification pipeline and benchmarked FP16 and INT8 deployment paths across ONNX, TensorRT, and OpenVINO.
- **Key Laboratory of Intelligent Perception and Image Understanding, Xidian University · Generative AI Research** (May 2025–May 2026)  
  Explored diffusion-based human motion generation conditioned on text, speech, and music. Focused on multimodal conditioning, model design, and evaluation.

## Selected Work

| Project | What I worked on |
| :--- | :--- |
| **Lightweight gesture recognition** | Led a 19-class edge vision project. Used channel pruning and quantization-aware training, then measured the speed–accuracy trade-off. |
| **Digital mural restoration · 壁语千载·AI续章** | Contributed to damage segmentation, multimodal fusion, and diffusion-based restoration design. Led technical materials and presentation integration for the team. |
| **ROS service robot · 智行 Mini** | Integrated and debugged route control, zone recognition, and item delivery with the team. |
| **Zoraaster · Conversational agent** | Built a multi-turn course project with Coze and Qwen, connecting knowledge retrieval, dialogue workflows, and referral logic. |

## Open Source Contributions

**Contributor** · [Paper List for Prototypical Learning](https://github.com/BeistMedAI/Paper-List-for-Prototypical-Learning)  
A curated literature collection on prototypical learning. I am credited as Huangxing Lin in the upstream project’s contributor list.

## Education

- **Xidian University (西安电子科技大学)** · Undergraduate in Artificial Intelligence, 2024–2028 (expected).
- **University of Cambridge summer programme**, 2025 · Studied interpretable vision and prototype-based learning, with project work on PIP-Net and local visual prototypes.

## Honors

| Year | Recognition |
| :--- | :--- |
| **2026** | **Bronze · Kaggle NVIDIA Nemotron Model Reasoning Challenge** · 329th of 4,182 teams worldwide (top 7.9%) |
| **2026** | University-round second prize · Xidian University Challenge Cup Entrepreneurship Competition (挑战杯), New Consumption and Cultural Creativity track, 《壁语千载·AI续章》 team |
| **2026** | Grand prize · 37th Spark Cup / 2026 Challenge Cup, School of Artificial Intelligence round (人工智能学院院赛), 《壁语千载·AI续章》 team |
| **2026** | Preliminary-round first prize · 2nd University Student AI Application and Innovation Competition |
| **2025** | Shaanxi division second prize · 16th Lanqiao Cup, Python Programming, University Group A |
| **2025** | Regional third prize · 8th China Collegiate Intelligent Robot Creativity Competition, service robot team |
| **2025** | 36th Spark Cup (星火杯) · School of Artificial Intelligence round: first prize in gesture recognition and second prize in face-swap detection; main competition, Invention and Making category: second and third prizes; LLM Agent special track: third prize |
| **2026** | First prize · 7th University Student Financial Literacy Competition (第七届大学生财经素养大赛) |
| **2026** | First prize, university student division · 5th National Student Scientific Literacy Outreach Event (第五届全国学生科学素质知识科普活动) |
| **2025** | **IITC Job Capability Certification** · Industrial Internet Platform Development Engineer (工业互联网平台开发工程师), issued by 工业和信息化部人才交流中心 (Aug 2025) |

**Tools:** Python, PyTorch, OpenCV, Linux, ONNX, TensorRT, OpenVINO, Coze, RAGFlow
