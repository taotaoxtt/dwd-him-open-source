# 代码开源说明

本目录用于提供论文《中文社交媒体情感分析的动态知识演化方法》对应的可复现实验材料。当前目录已经整理好数据集、预训练模型资源和一键运行脚本，脚本内部的相对路径均已设置完成，直接运行即可完成训练、测试和知识库更新。

## 目录内容

“数据集/公开数据集”中提供了五个公开数据集的训练集和测试集，分别为Chn、Chn_all、Weibo、Waimai和Shop。

“数据集/自建数据集”中提供了两个自建数据集的训练集和测试集，分别为Bili和Douyin。

“模型资源及代码/chinese-roberta-wwm-ext”中提供了中文RoBERTa预训练资源，包括config.json、pytorch_model.bin、tokenizer.json、tokenizer_config.json和vocab.txt。

“模型资源及代码/模型代码”中提供了二分类脚本Dwd-HIM.py和三分类脚本Dwd-HIM_triclass.py。目录中同时保留了运行过程中生成的knowledge_base.tsv、knowledge_base_triclass.tsv、error_predictions.tsv、error_predictions_triclass.tsv和evaluation_results.txt，这些文件分别用于保存知识库内容、高置信错例记录和结果输出。

## 数据集说明

公开数据集均来自ChineseNlpCorpus（项目地址：https://github.com/SophonPlus/ChineseNlpCorpus）。ChnSentiCorp（Chn）主要覆盖书籍阅读和电子产品评论，文本相对较长。ChnSentiCorp_htl_all（Chn_all）主要来自酒店评论，长评比例较高。weibo_senti_extract（Weibo）来自微博，口语化表达、网络热词和噪声较多。waimai_10k（Waimai）主要是外卖评价，文本较短，情绪表达直接。online_shopping_10_cats（Shop）覆盖十个电商品类，共 62773 条评论，类别跨度最大，适合检验模型在多领域公开评论场景中的迁移能力。

自建数据集来自抖音和Bilibili平台的人工智能主题评论。Douyin文本更短，长度分布更集中。Bili文本离散度更高，长尾更明显，标签边界也更模糊。两个自建数据集均为三分类任务，标签由人工标注后整理得到。当前脚本统一使用TSV格式输入，字段为text_a和label。

## 模型代码说明

Dwd-HIM.py对应二分类版本，适用于公开数据集。脚本默认以Shop_train.tsv和Shop_test.tsv作为一键运行入口。模型主体由RoBERTa多层语义融合、线性投影、CNN-BiLSTM 和层次注意力组成，随后接入动态知识库、精确匹配修正和语义相似修正。

Dwd-HIM_triclass.py对应三分类版本，适用于自建数据集。脚本默认以Bili_train.tsv和Bili_test.tsv作为一键运行入口。整体思路与二分类版本一致，但知识库、预测概率和标签映射均已按三分类任务进行调整。

两个脚本都会在评估后筛选高置信错例，并将满足条件的样本写入知识库文件。继续在同一目录下运行时，历史错例经验会被后续轮次继续使用，因此模型结果会随着知识库内容增加而逐步改善。在论文的Bili连续五轮实验中，F1 从0.5292提升到0.9214，高置信错例数从515降到1，这一结果可以直观看到知识积累带来的帮助。

## 运行方式

建议进入“模型资源及代码/模型代码”目录后直接运行脚本。

二分类任务可运行：

python Dwd-HIM.py

三分类任务可运行：

python Dwd-HIM_triclass.py

脚本已经配置好相对路径，运行时会自动读取对应数据集、自动加载当前目录中的 RoBERTa 资源，并在训练结束后完成评估、错例记录和知识库更新。如果需要切换到其他数据集，只需修改脚本末尾默认读取的训练集和测试集文件名即可。

## 训练环境

当前实现的主要训练框架为PyTorch 2.0，CUDA版本为11.8。脚本依赖的核心Python库包括torch、transformers、numpy、pandas和scikit-learn。建议在支持CUDA的NVIDIA GPU环境中运行，以获得更稳定的训练和评估速度。
