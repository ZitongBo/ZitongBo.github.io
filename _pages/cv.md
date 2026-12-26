---
layout: archive
title: "Experience"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include lang-style.html %}
{% include base_path %}

<div class="lang-block-en" markdown="1">

## Education

* Ph.D, Institute of Software, Chinese Academy of Sciences, 2018–2024
  * Real-time Systems, Embedded AI
  * Advisor: Prof. [Ying Qiao](https://people.ucas.ac.cn/~yqiao)
* B.S., School of Computer & Communication Engineering, University of Science & Technology Beijing, 2014–2018

## Work Experience

### Xiaomi Robotics Lab · Senior Algorithm Engineer

**Future Star Talent Program · January 2025–present**

I develop algorithms for mobile manipulators, from collecting demonstrations and training vision-language-action models to building agents that learn from real-world execution.

* **Self-improving robot agents (May 2026–present)** — I lead the design of a Code-as-Policy system in which a coding agent writes robot programs, analyzes failures and revises its code after each attempt. We tested the system in simulation and on real robots for tasks such as weighing objects, practicing handwriting and charging batteries.
* **Embodied agent system (October 2025–present)** — I designed a hierarchical agent that breaks instructions into steps, tracks progress and handles failures. Working with the navigation and manipulation teams, I integrated VLN and VLA policies as tools and validated the system on six real-world tasks, including clearing a table and pouring tea.
* **Embodied vision-language model (June–October 2025)** — I led development of the data and training pipeline, from pretraining through supervised fine-tuning and GRPO. The model outperformed open-source baselines on eight benchmarks. We cut the time needed to integrate new datasets from days to hours.
* **Ego-UMI and Mask VLA (January–July 2025)** — I designed an egocentric data collection setup and a hierarchical policy that uses visual masks to guide grasping and placement. I trained a vision-language model to estimate task progress and provide dense rewards for reinforcement learning. The robot handled objects it had never seen during training.

## Research Internship

* 2017–2018: Institute of Automation, Chinese Academy of Sciences
  * Research Intern, State Key Laboratory of Pattern Recognition · Intelligent Game Research Group
  * Reinforcement Learning and Genetic Algorithms for Real-Time Strategy Games
  * Advisor: Prof. [Junliang Xing](https://pi.cs.tsinghua.edu.cn/lab/people/jlxing/en/)

## Awards

* StarCraft: multiple-time champion and runner-up in the Collegiate Star League (高校星联赛) and the National Open (全民实力赛)
* 4th place (team), 2018 AIIDE StarCraft AI Competition

## Publications

<ul>{% for post in site.publications reversed %}
  {% include archive-single-cv.html %}
{% endfor %}</ul>

</div>

<div class="lang-block-zh" markdown="1">

## 教育经历

* 博士，中国科学院软件研究所，2018–2024
  * 研究方向：实时系统、嵌入式 AI
  * 导师：[乔颖](https://people.ucas.ac.cn/~yqiao) 研究员
* 学士，北京科技大学计算机与通信工程学院，2014–2018

## 工作经历
{: #work-zh}

### 小米机器人实验室 · 高级算法工程师

**未来星人才计划 · 2025 年 1 月至今**

负责移动操作机器人的具身智能算法研发，涵盖 UMI 数据采集、VLM/VLA 训练、具身智能体开发与真机策略优化。

* **具身自进化系统（2026.05 至今）** — 牵头设计基于 Code-as-Policy 的系统，让编程智能体生成机器人控制代码，根据执行反馈分析失败原因并修改策略。通过仿真和真机实验，完成称重、练字、电池充电等任务。
* **具身 Agent 系统（2025.10 至今）** — 牵头设计分层智能体架构，由智能体拆解指令、维护记忆、监控进度并处理异常。与导航和操作团队合作，将 VLN 导航与 VLA 操作策略封装为可调用的工具，在桌面整理、倒茶等 6 项真机任务中完成验证。
* **具身 VLM 基模（2025.06–2025.10）** — 牵头搭建数据处理、预训练、监督微调、GRPO 后训练与评测流程，将新数据接入时间从数天缩短至数小时。模型在 8 项基准测试中超过开源基线。
* **Ego-UMI 与 Mask VLA 操作架构（2025.01–2025.07）** — 设计第一视角数据采集方案和分层操作架构，用视觉掩码引导抓取与放置。利用 UMI 视频训练 VLM 评估任务进度，为强化学习后训练提供稠密奖励。真机测试中，机器人能够操作训练时未见过的物体。

## 科研实习

* 2017–2018：中国科学院自动化研究所
  * 科研实习生，模式识别国家重点实验室 · 智能博弈课题组
  * 研究方向：即时战略游戏强化学习、遗传算法
  * 合作导师：[兴军亮](https://pi.cs.tsinghua.edu.cn/lab/people/jlxing/en/) 研究员

## 获奖经历

* 星际争霸：多次获得高校星联赛、全民实力赛的冠军、亚军
* 2018 AIIDE 星际争霸 AI 挑战赛第四名（所在团队）

## 论文发表

<ul>{% for post in site.publications reversed %}
  {% include archive-single-cv.html %}
{% endfor %}</ul>

</div>
