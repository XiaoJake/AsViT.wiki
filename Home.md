当前 Vision Transformers （ViT）领域有两个主要的痛点：1、缺少对 ViT 进行设计和扩展的有效方法；2、训练 ViT 的计算成本比卷积网络要大得多。

为了解决这两个问题，来自得克萨斯大学奥斯汀分校、悉尼科技大学和谷歌的研究者提出了 As-ViT（Auto-scaling Vision Transformers），这是一个无需训练的 ViT 自动扩展框架，它能以高效且有原则的方式自动设计和扩展 ViT。

体来说，研究人员首先利用无训练搜索过程设计了 ViT 拓扑的「种子」，这种极快的搜索是通过对 ViT 网络复杂性的全面研究来实现的，从而产生了与真实准确度的强 Kendall-tau 相关性。其次，从「种子」拓扑开始，通过将宽度 / 深度增加到不同的 ViT 层来自动化 ViT 的扩展规则，实现了在一次运行中具有不同数量参数的一系列架构。最后，基于 ViT 在早期训练阶段可以容忍粗粒度 tokenization 的经验，该研究提出了一种渐进式 tokenization 策略来更快、更节约地训练 ViT。

作为统一的框架，As-ViT 在分类（ImageNet-1k 上 83.5% 的 top1）和检测（COCO 上 52.7% 的 mAP）任务上实现了强大的性能，无需任何手动调整或扩展 ViT 架构，端到端模型设计和扩展过程在一块 V100 GPU 上只需 12 小时。

https://mp.weixin.qq.com/s?__biz=MzUxNjcxMjQxNg==&mid=2247544630&idx=3&sn=f1a3dc9712a62ab5de46ec87e93e71cc&chksm=f9a15db9ced6d4afe0fc55aed7f0f8bd52f30dc3fd079fbbd2b96da2ab3cd20e72b2ff8c5739&mpshare=1&scene=1&srcid=0426i3DOGeMiMsqP4uD6uoWZ&sharer_sharetime=1650976226842&sharer_shareid=27659cfc69b2d1e23cce8713b78021ba&version=4.0.6.6516&platform=win#rd