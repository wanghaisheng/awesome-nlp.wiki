Welcome to the awesome-nlp wiki!


* 中文语言模型的训练
    * [n-gram](http://weibo.com/p/2304187ecef6200102wirm)
    * RNN
https://www.tensorflow.org/versions/master/tutorials/recurrent/index.html#recurrent-neural-networks
https://github.com/dmlc/mxnet/blob/f786095665790ba3b877e8e3f7916361e6e2e3b1/docs/system/rnn_interface.md
    * 语料来源 中文维基百科+北大人民日报+豆瓣影评，总共6亿多字吧         
http://www.sogou.com/labs/resource/list_yuliao.php            
http://sighan.cs.uchicago.edu/bakeoff2005/
https://github.com/IntelLabs/rnnlm/tree/master/data
https://github.com/yandex/faster-rnnlm
(1).中科院自动化所的中英文新闻语料库 http://www.datatang.com/data/13484
中文新闻分类语料库从凤凰、新浪、网易、腾讯等版面搜集。英语新闻分类语料库为Reuters-21578的ModApte版本。
(2).搜狗的中文新闻语料库 http://www.sogou.com/labs/dl/c.html
包括搜狐的大量新闻语料与对应的分类信息。有不同大小的版本可以下载。
(3).李荣陆老师的中文语料库 http://www.datatang.com/data/11968
压缩后有240M大小
(4).谭松波老师的中文文本分类语料 http://www.datatang.com/data/11970
不仅包含大的分类，例如经济、运动等等，每个大类下面还包含具体的小类，例如运动包含篮球、足球等等。能够作为层次分类的语料库，非常实用。这个网址免积分(谭松波老师的主页)：http://www.searchforum.org.cn/tansongbo/corpus1.php
(5).网易分类文本数据 http://www.datatang.com/data/11965
包含运动、汽车等六大类的4000条文本数据。
(6).中文文本分类语料 http://www.datatang.com/data/11963
包含Arts、Literature等类别的语料文本。
(7).更全的搜狗文本分类语料 http://www.sogou.com/labs/dl/c.html
搜狗实验室发布的文本分类语料，有不同大小的数据版本供免费下载
(8).2002年中文网页分类训练集 http://www.datatang.com/data/15021
2002年秋天北京大学网络与分布式实验室天网小组通过动员不同专业的几十个学生，人工选取形成了一个全新的基于层次模型的大规模中文网页样本集。它包括11678个训练网页实例和3630个测试网页实例，分布在11个大类别中。
http://www.blogjava.net/wangxinsh55/archive/2016/01/13/429028.aspx

微博词
https://github.com/StevenLOL/chinese-weibo-noun/tree/8c802b4f6139cecad96e907a0632244cbc17dab8

中英文维基百科语料上的Word2Vec实验 http://www.52nlp.cn/%e4%b8%ad%e8%8b%b1%e6%96%87%e7%bb%b4%e5%9f%ba%e7%99%be%e7%a7%91%e8%af%ad%e6%96%99%e4%b8%8a%e7%9a%84word2vec%e5%ae%9e%e9%aa%8c

http://licstar.net/archives/262
维基百科简体中文语料的获取
https://github.com/dsindex/syntaxnet    
https://github.com/tensorflow/models/tree/master/syntaxnet    

[Comparison of FastText and Word2Vec](http://nbviewer.jupyter.org/github/jayantj/gensim/blob/683720515165a332baed8a2a46b6711cefd2d739/docs/notebooks/Word2Vec_FastText_Comparison.ipynb)


TopWORDS1是近期在PNAS发表的一种方法，它在没有任何先验知识的条件下，快速地从大规模中文语料里学习出一个排序的词典以及语料文本的分词结构。
http://qf6101.github.io/machine%20learning/2016/07/01/TopWORDS

https://mp.weixin.qq.com/s?__biz=MzAxMzA2MDYxMw==&mid=2651555619&idx=1&sn=4cdc0e19cf259845825f6a95707e1105
 【干货】邓柯：基于统计学模型的无指导中文文本分析 


 在谷歌最新的深度学习论文中，Oriol Vinyals与Geoff Hinton等人把LSTM用到了NLP的Parsing问题上，并且得到了不错的结果。O
http://arxiv.org/pdf/1412.7449v1.pdf


我们在NAACL-16 上的Tutorial:  Recent Progress on DL 4 NLP 的slides  [O网页链接](http://t.cn/R5Ca6W0) ,   以及我在QA workshop上的talk: Towards Neural-Net-based QA 的slides  [O网页链接](http://t.cn/R5Ca6Wp)
"Deep Learning For Natural Language Processing"上周日在香港城市大学 Seminar on DL4NLP ( O
http://lt.cityu.edu.hk/Research/cel/
http://nlp.fudan.edu.cn/xpqiu/slides/20160618_DL4NLP@CityU.pdf
自然语言处理前沿技术研讨会 暨清华大学“计算未来”硕博论坛顺利召开

http://www.cipsc.org.cn/qngw/?p=800

Language Understanding for Text-based Games using Deep Reinforcement Learning #PaperWeekly#
http://rsarxiv.github.io/2016/06/27/Language-Understanding-for-Text-based-Games-using-Deep-Reinforcement-Learning-PaperWeekly/



【哈工大讯飞联合实验室在零指代消解问题上取得进展】

在自然语言理解的零代词消解问题上，人工标注的训练数据非常有限，深度学习的能力无法发挥出来。哈工大讯飞联合实验室的研究人员们提出了一种自动构造大规模“伪训练数据”的方法：在一篇文本中，如果一个名词出现了两次，则将后面出现的一次变成空槽（零代词），从而构成一个“零代词消解”实例，而这个零代词的先行词（即应该填入空槽的答案）就是该名词本身。如此，可以构造无限量的“伪训练数据”，这些数据与真实数据的特征不完全一致，但数量巨大，可以用来做预训练，然后再结合数量很有限的“真实训练数据”，在统一的深度学习模型框架下，很快取得了超过现有最好的中文零指代消解指标5个百分点的进步。此方法简洁纯净，易于领域移植，且未来还有很大的提升空间。

论文已经放在了arXiv上：[O网页链接](http://arxiv.org/abs/1606.01603)，作者：刘挺、崔一鸣、尹庆宇、王士进、张伟男、胡国平，欢迎同行们批评指正。

零指代问题举例：“小明去找他妈妈了，【】一直没回来”，到底是“谁没回来”，应该是“小明”，而不是“妈妈”


 当前国内外在自然语言处理领域的研究热点和难点？
https://www.zhihu.com/question/30305058


facebook fasttext
https://github.com/facebookresearch/fastText
https://github.com/kemaswill/fasttext_torch

我觉得这个工作的最有意思的地方是，能够为实体找到最有信息量的句子，这些句子往往是该实体的定义或描述。这样，在构建知识图谱时，我们就可以自动为新增的实体构建对应的文本描述信息了。[微笑]
 #cs.CL daily#  当前知识表示存在两个挑战：1、如何更好地利用entity的context；2、如何发现与entity相关的句子；针对这两个问题，本文提出了一种从多个句子中学习表示的模型。 Knowledge Representation via Joint Learning of Sequential Text and Knowledge Graphs O
http://arxiv.org/abs/1609.07075
