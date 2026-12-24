# 古永丰的公开资料

资料更新于 2026 年 12 月。下文的“我”指古永丰。

## 我是谁

我叫古永丰，论文署名 Yongfeng Gu，也用 Wynn Koo。可以叫我 Wynn。

我是[天津大学](https://pmti.tju.edu.cn/) 2027 届硕士研究生，师从[任永杰老师](https://faculty.tju.edu.cn/096175/zh_CN/index.htm)，研究视觉测量，具体做激光精密测量。目前在深圳的 [MindLab](https://www.mindlab.im/) 担任研究员，方向是 RSI（Recursive Self-Improvement，递归自我改进）。

主页上那句 “Making AI remember, work and grow like humans.” 可以用我做过的三个问题来解释。

- 记忆。一个 Agent 做完任务之后，下次遇到类似情况，怎么把上次有用的经验找回来？
- 协作。一个任务需要几个 Agent、工具和人一起做，谁来接手，怎么把结果交给下一个人？
- 改进。跑完一轮实验，怎么让评测里发现的问题影响下一轮训练，再看看改动到底有没有用？

## 工作和项目

### 2026.09 至今 · 研究员 · MindLab · 深圳｜RSI

2026 年 9 月 7 日加入 MindLab，参与构建 [MindRecursive](https://mindrecursive.mindlab.im/)。

[MindRecursive SDK](https://mindrecursive.mindlab.im/) 让开发者用同一套接口准备数据、训练模型、部署推理和运行评测，再用评测结果指导下一轮训练。比如某类题一直做错，就可以针对这类问题调整训练数据，重新训练后再测一次。

我负责数据管线建设和训练集成。一方面，Agent 做任务会留下多轮对话和工具调用，需要整理出模型在每一步实际看到了什么、做了什么。另一方面，不同训练算法启动任务、接收数据、交付结果的方式各不相同，我参与把这些接口统一起来，让算法能接入训练平台。

### 2026.03 至 2026.08 · 算法实习生 · [DeepWisdom](https://www.deepwisdom.ai/) · 深圳｜AutoResearch、Multi Agent

我做过让 Agent 自动开展实验的研究，也做过多智能体协作系统。一个具体问题是，Agent 连续试了很多种办法以后，怎么利用已有结果决定下一次实验该改什么？这和下面的 AEvo 工作有关。

- [Foundation Protocol](https://github.com/FoundationAgents/foundation-protocol) 是一个多智能体协作项目。我是核心贡献者，参与协议架构设计、SDK 和应用开发。我们给人、Agent 和工具统一的寻址方式，让它们能找到彼此、传递消息、协作完成任务。2026 年 7 月 24 日，我受邀在 [DataFun Agentic AI 大会](https://www.bagevent.com/event/9200274?bag_track=109)分享了这个项目。
- [AI Link Net](https://github.com/FoundationAgents/ai-link-net) 用统一协议把 Agent、人和工具组织成能一起工作的 AI 团队。我是核心贡献者。
- 我还做过开放式任务和推理数据的构建。比如一道工程题有很多可行解，就需要设计能自动检查结果的程序，比较不同方案做得怎么样。

### 2025.07 至 2026.02 · 算法实习生 · [Karis](https://karis.im/) · 北京｜Agent Harness

我参与搭建面向营销任务的 Agent Harness，也就是让模型能调用工具、连续执行任务、记录过程的一套运行环境。重点做上下文压缩和多层级 Agent Memory，也参与了评测平台开发。

上下文压缩解决的是“这次任务太长，接下来还得留着哪些信息”。长期记忆解决的是“下次做类似的事，有哪些经验值得再用”。我做过记忆的存储、检索和定期整理，把有用的经验提炼出来，归档旧内容，淘汰重复信息。

举个例子，假设用户只在一次活动中要求文案活泼一点。Agent 如果把它当成长期偏好，下次写正式公告就容易用错语气。记忆里要保留这个要求适用于什么场景。

## 在天津大学做的研究

本科（2020.09 至 2024.07）读智能感知工程，硕士（2024.09 入学，预计 2027 年毕业）读仪器科学与技术，都在天津大学精密仪器与光电子工程学院。

[激光基准线点定位系统（DCPAM）](https://github.com/yongfenggu/dcpam) 用于大型转动设备的轴系对中。我负责测量算法和上位机开发。我们用激光建立一条参考直线，再用两台相机观察光斑，结合镜面虚像重建，比较不同测点到这条线的垂直距离。

举例来说，假设两个点到基准线的距离分别为 10 mm 和 12 mm，以第一个点为参考，第二个点的垂距差就是 2 mm。

初版设备已交付现场使用，项目共获授权 6 项专利，主页列有[其中一项专利](http://epub.cnipa.gov.cn/cred/CN121855399B)。

2024 年暑假，我还在天津市儿童医院参与了[儿童肺炎研究项目](https://github.com/yongfenggu/CLASSIFIER_NRRD)，训练卷积神经网络分析胸部 X 光片，搭建了模型推理应用。

## 论文与预印本

- [Harnessing Agentic Evolution（AEvo）](https://arxiv.org/abs/2605.13821)。我是第二作者，论文获 NeurIPS 2026 Main Track 接收，展示形式为 Poster。我们让一个负责改进流程的 Agent 查看前几轮实验记录，编辑下一轮用的工作流或执行任务的 Agent。比如连续几轮都漏掉了验证环节，就可以给解题流程加上检查步骤。论文在 ARC-AGI-2 和 Terminal-Bench 等任务上做了评测。
- [Foundation Protocol: A Coordination Layer for Agentic Society](https://huggingface.co/papers/2605.23218)。我是第二作者，2026 年 5 月发布预印本。文章讨论人、Agent、工具和机构如何在同一套协议下相互识别、通信与协作。上面的同名开源项目提供了具体实现。
- [Organic Neuromorphic Vision Devices with Multilevel Memory for Palmprint Identification](https://pubs.rsc.org/en/content/articlelanding/2026/sc/d5sc07902k)。我是第二作者，2026 年发表于 Chemical Science。我参与掌纹识别算法工作，把图像分块处理，结合器件的光电响应提取特征。在这项研究的五类掌纹分类实验中，最高准确率为 99.02%。

## 技术、校园经历与兴趣

- 常用 Python、JavaScript / TypeScript 和 C/C++。测量系统用到了 OpenCV、SciPy、FastAPI、React 和 Three.js，也用过 PyTorch、ONNX Runtime、Vue、Docker、ESP32 和 ESP-IDF。
- 在校期间做过校学生会新闻媒体部部长和班长，参加过 iCAN 大学生创新创业大赛，获天津赛区三等奖。
- 我关注具身智能、空间智能和世界模型，这些是兴趣方向。
- 我玩《英雄联盟》，喜欢海克斯大乱斗，喜欢玩杰斯和蒙多。平时也会游泳、健身，练过拳击。
- 常听陶喆、方大同、周杰伦和卢广仲，喜欢卢广仲的《一百种生活》。

## 公开联系方式

[邮箱](mailto:yongfenggu@tju.edu.cn) · [个人主页](https://yongfenggu.github.io/) · [GitHub](https://github.com/yongfenggu) · [Google Scholar](https://scholar.google.com/citations?user=BwrMcW0AAAAJ)
