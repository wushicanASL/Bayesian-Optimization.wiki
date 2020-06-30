# 1、贝叶斯优化
---
**介绍**


1.Kernel是什么？Kernel是一个函数，一个二元函数，一个从
$\sum_{i=0}^N{X_i}$
的二元函数。至于什么是二元函数，这个。。。这个就不用解释了吧，你懂的。。。   
2.关于Kernel的一些。。。首先如kernel直接翻译过来一样就是核心，而kernel就是machine learning中最核心的部分的东西。它有效的描述了点和点之间的关系，或者说是距离，当然这里的距离严格的说应该是广义的距离。所以按照其作用kernel原本的名字应该叫“covariance function”. 有人会问，明明字母都不像么，为什么是一样的呢？其实这就好像，一个人叫张三，然后做了公司老板，你可以叫他老板，而且你叫习惯了，因为在公司中就是无可替代的老板，但是他的真名就是张三。可能有人还是不明白，为什么这是一致的。那么下一个直观的问题是，什么是machine learning中最要的部分呢，也就是核心呢？Of course, training & learning! 那什么是training&learning中最重要的呢？对，那就是点与点之间的关系，无论是training点之间的关系还是training与learning点之间的关系都是这整个过程的必不可少的信息。好的，那我们再来看看covariance function 的意义吧。wiki上说，在概率论与统计学中，covariance是一种两个变量如何相关变化的度量，而covariance function 是自然就是描述对应协方差的函数喽！OK，现在看着应该很像了吧，不是像，应该说是一样的嘛
