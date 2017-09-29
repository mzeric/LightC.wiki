# Cytron Algorithm

最早也是最常用的SSA构造算法

cytron的算法提出了一种新的数据结构dominance frontier

这个算法很关键，它是为了理解`SSA Re-Construct`算法的改进

## 何为最小SSA

1. 不是所有的 live variables 都要在joint block里插入phi函数
1. 只有一个path有定义的也不算，只有含有multiple outstanding defs的定义才需要

## when do we insert phi funcs？

1. insert a phi for variable A in block Z iff:
    1. A was defined more then once before
    1. Z is the first block that joins the paths from X to Z and Y to Z
1. Entry block implicitly defines of all vars
1. A = phi(...) is also a def of A

## Using Dominance Frontier to compute SSA

其实，DF(a)就是a下面(a dom的点（或者a自身）的succ出现path-convergence交汇的点)，也就是需要插入Phi的地方，这就是DF点
