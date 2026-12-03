---
title: SOLE and PPI Co-organized the Third Academic Exchange Forum
author: Jiaxuan Li
tags: event
---

On October 31, 2026, the Third PPI&SOLE Workshop on Compilation and System Optimization was successfully held at the Yuan Tianfan Huimin Campus of Fudan University. Jointly organized by the Parallel Processing Institute (PPI) of Fudan University and the System Optimization Laboratory (SOLE) of East China Normal University, the workshop showcased recent research in compilation technology and system optimization and fostered academic exchange and collaboration between the two universities.

2026年10月31日，PPI&SOLE第三届编译与系统优化研讨会在复旦大学袁天凡慧敏校园顺利举行。本次研讨会由复旦大学并行处理研究所（PPI）与华东师范大学系统优化实验室（SOLE）联合主办，旨在展示双方在编译技术与系统优化领域的最新研究成果，促进两校师生之间的学术交流与合作。

{% include figure.html image="images/news/3rdPPI-SOLE/01.jpg" caption="研讨会现场" width="80%" %}

本次会议围绕编译技术、系统软件与性能优化等主题，设置了一个主题报告环节和两个科研分享环节，共邀请到1位老师和6位同学进行了精彩的学术报告。与会师生围绕报告中分享的研究成果进行了充分交流讨论，并进一步探讨了相关领域的技术进展与未来研究方向。

{% include figure.html image="images/news/3rdPPI-SOLE/02.jpg" caption="研讨会会场及活动展示" width="80%" %}
{% include figure.html image="images/news/3rdPPI-SOLE/03.jpg" caption="复旦大学大数据研究院" width="80%" %}

在主题报告环节，吴明瑜老师以《面向超节点架构的语言虚拟机研究》为题，分享了面向新型计算架构的语言虚拟机优化研究。报告围绕超节点架构下的资源利用与数据共享问题，重点介绍了分离式垃圾回收和无序列化数据共享两项研究工作，展示了如何通过跨节点协同优化垃圾回收过程、减少数据传输开销，从而提升语言虚拟机的运行效率。

{% include figure.html image="images/news/3rdPPI-SOLE/04.jpg" caption="主题报告：面向超节点架构的语言虚拟机研究" width="80%" %}

Session 1科研分享环节围绕二进制翻译与优化、GPU数据结构等研究方向展开。汤越同学首先介绍了动态二进制翻译系统Dr.avx。该系统通过动态指令转换，使不支持AVX-512指令集的处理器也能够执行相关程序，并有效降低动态翻译带来的性能开销；赵传磊同学介绍了面向请求的并发GPU B+树Eirene，通过优化并发请求处理与数据访问方式，提升GPU B+树的执行效率和可扩展性；邹越溪同学分享了面向RISC-V向量扩展版本兼容的二进制重写工具RVV-Morpher。该工具通过对不同版本向量指令进行语义分析与转换，使面向新版本向量扩展编译的程序能够在旧版本硬件上运行，并尽可能保留向量化带来的性能收益。

{% capture col1 %} {% include figure.html image="images/news/3rdPPI-SOLE/05.jpg" caption="报告：动态二进制翻译系统Dr.avx" width="100%" %} {% endcapture %}
{% capture col2 %} {% include figure.html image="images/news/3rdPPI-SOLE/06.jpg" caption="报告：面向请求的并发GPU B+树Eirene" width="100%" %} {% endcapture %}
{% include cols.html col1=col1 col2=col2 %}

{% include figure.html image="images/news/3rdPPI-SOLE/07.jpg" caption="报告：面向RISC-V向量扩展版本兼容的二进制重写工具RVV-Morpher" width="80%" %}

Session 2科研分享环节围绕操作系统安全、运行时优化与异构计算等研究方向展开。戴华昇同学首先介绍了面向高安全的多内核操作系统的设计与实现。该系统通过构建动态异构冗余架构，结合多内核协同运行与共识裁决机制，提升操作系统的安全性与主动防御能力；李雨峰同学介绍了面向动态变化工作负载的在线持续优化系统AutoCO。该系统通过感知数据库运行过程中的负载变化，持续调整和优化程序代码，使系统能够适应不同运行阶段的性能需求；刘博同学分享了多级压缩存储的异构加速量子动力学模拟框架，通过结合多级数据压缩与CPU-GPU异构计算技术，有效降低大规模量子动力学模拟的内存开销，并显著提升模拟效率。

{% capture col1 %} {% include figure.html image="images/news/3rdPPI-SOLE/08.jpg" caption="报告：面向高安全的多内核操作系统的设计与实现" width="100%" %} {% endcapture %}
{% capture col2 %} {% include figure.html image="images/news/3rdPPI-SOLE/09.jpg" caption="报告：面向动态变化工作负载的在线持续优化系统AutoCO" width="100%" %} {% endcapture %}
{% include cols.html col1=col1 col2=col2 %}

{% include figure.html image="images/news/3rdPPI-SOLE/10.jpg" caption="报告：多级压缩存储的异构加速量子动力学模拟框架" width="80%" %}

本次研讨会展示了复旦大学与华东师范大学在编译与系统优化领域的前沿研究成果，也为与会师生提供了交流学术思想、分享研究经验的平台，促进了双方的学术交流与合作。期待未来双方继续加强交流，共同探索编译与系统优化领域的新技术与新方向。

{% capture col1 %} {% include figure.html image="images/news/3rdPPI-SOLE/11.jpg" caption="与会师生交流合影" width="100%" %} {% endcapture %}
{% capture col2 %} {% include figure.html image="images/news/3rdPPI-SOLE/12.jpg" caption="与会师生交流参观" width="100%" %} {% endcapture %}
{% include cols.html col1=col1 col2=col2 %}
