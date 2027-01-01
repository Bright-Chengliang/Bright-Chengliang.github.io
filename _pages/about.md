---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>


I am currently a Ph.D. student at the [Department of Computing (COMP)](https://www.polyu.edu.hk/comp/), [The Hong Kong Polytechnic University (PolyU)](https://www.polyu.edu.hk/) <img src='images/logo_PolyU.webp' style='width: 1.1em;'>, supervised by [IEEE Fellow Prof. Qing Li](https://scholar.google.com/citations?user=D1LEg-YAAAAJ), co-supervised by [Prof. Wenqi Fan](https://scholar.google.com/citations?user=SQ9UbHIAAAAJ). I obtained a master's degree at the [University of Chinese Academy of Sciences (UCAS)](https://english.ucas.ac.cn/) <img src='images/logo_UCAS.png' style='width: 1.1em;'> ([learn more about UCAS](https://en.wikipedia.org/wiki/University_of_the_Chinese_Academy_of_Sciences)) under the supervision of [Prof. Xinyu Wu](https://people.ucas.ac.cn/~wuxinyu?language=en) and [Prof. Zhengkun Yi](https://people.ucas.ac.cn/~zhengkunyi?language=en). Before that, I graduated from the School of Mechanical and Electrical Engineering, [Central South University (CSU)](https://en.csu.edu.cn/), [Project 985](https://en.wikipedia.org/wiki/Project_985), [Project 211](https://en.wikipedia.org/wiki/Project_211) <img src='images/logo_CSU.jpg' style='width: 1.1em;'> with a bachelor’s degree.

My research interests focus on **Generative Recommendation (RecAgents)**, **Long-Horizon Agent Memory Architectures**, and **LLM Inference Efficiency & Trustworthy AI**.

# 🔥 News
- *2026.12*: Our new preprint, [LaMR: Latent Memory for Long-Horizon Recommendation Agents](https://arxiv.org/abs/2612.50101), is now available on arXiv. 📄
- *2026.12*: Our new preprint, [Prefill-Only Inference-Cost Attacks and Defenses in Reasoning RAG via Conflict-Induced Hesitation](https://arxiv.org/abs/2612.50090), is now available on arXiv. 📄
- *2026.08*: Our new preprint, [From Solo Control to Enterprise Scale Through Agentic AI: A Survey of One-Person Agentic Company (OPAC)](https://www.preprints.org/manuscript/202608.1414), is now available on Preprints.org. 📄
- *2026.01*: One first-author paper is accepted by TheWebConf (WWW) 2026! 🎉
- *2024.01*: One co-author paper is accepted by IEEE ICRA 2024! 🎉
- *2023.10*: I am awarded a China postgraduate national scholarship! 🏆
- *2023.05*: One first-author paper is accepted by IEEE TIM! 🎉
- *2023.04*: One first-author paper is accepted by IEEE RCAR 2023! 🎉
- *2022.07*: I am honored with the title of Outstanding Student Leader of [UCAS](https://english.ucas.ac.cn/)! 🏅
- *2022.07*: I am honored with the title of Three Good Student of [UCAS](https://english.ucas.ac.cn/)! 🏅
- *2021.05*: I am honored with the title of Outstanding Graduate of [CSU](https://en.csu.edu.cn/)! 🏅
- *2021.05*: I am honored with the title of Outstanding Graduate of Hunan Province! 🏅
- *2021.03*: I have joined [SIAT, CAS](https://english.siat.ac.cn/) as a research assistant and will spend my final undergraduate year here! 🔬
- *2020.12*: I am awarded a Shanhe Elite First-class Education Scholarship! 🏆
- *2020.11*: I am awarded a [CSU](https://en.csu.edu.cn/) Second-Class Excellent Student Scholarship! 🏆
- *2020.09*: I acquire a qualification of postgraduate recommendation, and decide to pursue my master’s degree in [UCAS](https://english.ucas.ac.cn/)! 👨‍🎓
- *2019.12*: I am awarded a Weiqiao Aluminum Electricity Scholarship! 🏆
- *2019.11*: I am awarded a [CSU](https://en.csu.edu.cn/) First-Class Excellent Student Scholarship! 🏆
- *2018.11*: I am awarded a [CSU](https://en.csu.edu.cn/) Second-Class Excellent Student Scholarship! 🏆


# 📝 Publications

### Preprints
- [LaMR: Latent Memory for Long-Horizon Recommendation Agents](https://arxiv.org/abs/2612.50101), **Chengliang Liu**, Haohao Qu, Wenqi Fan, Qing Li, *arXiv preprint arXiv:2612.50101*, 2026
- [Prefill-Only Inference-Cost Attacks and Defenses in Reasoning RAG via Conflict-Induced Hesitation](https://arxiv.org/abs/2612.50090), **Chengliang Liu**, Liang-Bo Ning, Wenqi Fan, Qing Li, *arXiv preprint arXiv:2612.50090*, 2026

### Peer-Reviewed Papers
- [Inference Cost Attacks for Retrieval-Augmented Large Language Models](https://dl.acm.org/doi/10.1145/3774904.3792683), **Chengliang Liu**<sup>*</sup>, Liangbo Ning<sup>*</sup>, Yujuan Ding, Wenqi Fan, TheWebConf (WWW) 2026
- [A Deep Learning Method Based on Triplet Network Using Self-Attention for Tactile Grasp Outcomes Prediction](https://ieeexplore.ieee.org/document/10152475), **Chengliang Liu**, Zhengkun Yi, Binhua Huang, Zhenning Zhou, Senlin Fang, Xiaoyu Li, Yupo Zhang, Xinyu Wu, IEEE Transactions on Instrumentation and Measurement (TIM)
- [A Self-supervised Contrastive Learning Method for Grasp Outcomes Prediction](https://ieeexplore.ieee.org/document/10249649), **Chengliang Liu**, Binhua Huang, Yiwen Liu, Yuanzhe Su, Ke Mai, Yupo Zhang, Zhengkun Yi, Xinyu Wu, 2023 IEEE International Conference on Real-time Computing and Robotics (RCAR)
- [Probabilistic Spiking Neural Network for Robotic Tactile Continual Learning](https://ieeexplore.ieee.org/document/10610553), Senlin Fang, Yiwen Liu, **Chengliang Liu**, Jingnan Wang, Yuanzhe Su, Yupo Zhang, Hoiio Kong, Zhengkun Yi, Xinyu Wu, 2024 IEEE International Conference on Robotics and Automation (ICRA)
- [Evaluation of Continual Learning Methods for Object Hardness Recognition](https://ieeexplore.ieee.org/document/10249594), Yiwen Liu, Senlin Fang, **Chengliang Liu**, Jingnan Wang, Ke Mai, Yupo Zhang, Zhengkun Yi, Xinyu Wu, 2023 IEEE International Conference on Real-time Computing and Robotics (RCAR)
- [Attention-enhanced BLSTM Network for Liquid Volume Estimation based on Tactile Sensing](https://ieeexplore.ieee.org/document/10250000/), Yuanzhe Su, Jingnan Wang, Binhua Huang, Xiaoyu Li, Yiwen Liu, **Chengliang Liu**, Zhenning Zhou, Zhengkun Yi, Xinyu Wu, 2023 IEEE International Conference on Real-time Computing and Robotics (RCAR)
- [TGCN-P: A TCN-GCN Network With Weighted Graph Constructed by Pearson Correlation Coefficient for Human Motion Tracking](https://ieeexplore.ieee.org/document/10249259/), Xiaoyu Li, Jingnan Wang, Binhua Huang, **Chengliang Liu**, Yiwen Liu, Yupo Zhang, Zhengkun Yi, Xinyu Wu, 2023 IEEE International Conference on Real-time Computing and Robotics (RCAR)
- [Methods to Recognize Depth of Hard Inclusions in Soft Tissue Using Ordinal Classification for Robotic Palpation](https://ieeexplore.ieee.org/document/9856694), Zhenning Zhou, Binhua Huang, Runzhi Zhang, Meng Yin, **Chengliang Liu**, Yiwen Liu, Zhengkun Yi, Xinyu Wu, IEEE Transactions on Instrumentation and Measurement (TIM, JCR Q1, IF-5.6), 2022
- [TactCapsNet: Tactile Capsule Network for Object Hardness Recognition](https://ieeexplore.ieee.org/document/9517551), Senlin Fang, Tingting Mi, Zhenning Zhou, Chaoxiang Ye, **Chengliang Liu**, Hancheng Wu, Zhengkun Yi, Xinyu Wu, 2021 IEEE International Conference on Real-time Computing and Robotics (RCAR)
- [Tactile Grasp Stability Classification Based on Graph Convolutional Networks](https://ieeexplore.ieee.org/document/9517085), Tingting Mi, Dashun Que, Senlin Fang, Zhenning Zhou, Chaoxiang Ye, **Chengliang Liu**, Zhengkun Yi, Xinyu Wu, 2021 IEEE International Conference on Real-time Computing and Robotics (RCAR)


# 👨‍💻 Experience
---

<div class='exp-box'><div class='exp-box-image'><div><img src='images/logo_SIAT_CAS.png' alt="sym" width="100%"></div></div>
<div class='exp-box-text' markdown="1">

[SIAT, CAS](https://english.siat.ac.cn/), Shenzhen, China

**Research Assistant** @ Intelligent Systems and Robot Learning Lab (ISRL)

*2021.03 - 2021.08*

**Teaching Assistant** @ Introduction to Robotics

*2023.02 - 2023.06*

</div>
</div>

# 🏆 Selected Awards
- *2024.02* &ensp; SIAT President’s Special Scholarship
- *2023.10* &ensp; China postgraduate national scholarship
- *2021 - 2024* &ensp; UCAS Postgraduate Fellowship
- *2020.12* &ensp; Shanhe Elite First-class Education Scholarship
- *2020.11* &ensp; Second-Class Excellent Student Scholarship
- *2019.12* &ensp; Weiqiao Aluminum Electricity Scholarship
- *2019.11* &ensp; First-Class Excellent Student Scholarship
- *2018.11* &ensp; Second-Class Excellent Student Scholarship

# 🏅 Selected Honors
- *2022.07* &ensp; Outstanding Student Leader of University of Chinese Academy of Sciences
- *2022.07* &ensp; Three Good Student of University of Chinese Academy of Sciences
- *2021.05* &ensp; Outstanding Graduate of Central South University
- *2021.05* &ensp; Outstanding Graduate of Hunan Province
- *2018 - 2020* &ensp; Merit Student of Central South University
