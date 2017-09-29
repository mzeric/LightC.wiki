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

# SSA 构造算法之Lua实现

# 参考算法论文
* SSA 论文合计 106篇论文：http://www.dcs.gla.ac.uk/~jsinger/ssa.html
1. 经典的 Cytron SSA构造实现
1. ssa-recons实现 book：Static Single Assignment Book.pdf
	基于DF的重构算法，来源：

	ong Choi, Vivek Sarkar, and Edith Schonberg. Incremental computation of static single assignment form. In Compiler Construction, pages 223–237. IBM T.J. Watson Research Center P. O. Box 704 10598 Yorktown Heights NY P. O. Box 704 10598 Yorktown Heights NY, Springer Berlin / Heidelberg, 1996. 66

	缺点是可能面对，cfg被优化过后，DF已经不同的情况，这时一个increment的DF/D-Tree的构造方式就很有用

	G Ramalingam and Thomas Reps. An Incremental Algorithm for Maintaining the Dom- inator Tree of a Reducible Flowgraph. In Proceedings of the 21st ACM SIGPLAN-SIGACT symposium osn Principles of programming languages - POPL ’94, pages 287–296, New York, New York, USA, 1994. ACM Press. 67

	Vugranam C. Sreedhar, Guang R. Gao, and Yong-fong Lee. Incremental computation of
	dominator trees. In Papers from the 1995 ACM SIGPLAN workshop on Intermediate repre- sentations, pages 1–12, New York, NY, USA, 1995. ACM. 67

Why Lua
其实是想把Lua的code直接嵌入到C里面，这样Lua的code可以用来方便调试算法

## 一个好的数据结构和框架，才能高效的进行数据流分析DFA

## Data Structures
 - S(*) is an array of stacks, one stack for each variable V. The stacks can hold integers. The integer i at the top of S(V) is used to construct the variable Vi that should replace a use of V.

 - C(*) is an array of integers, One for each variable V. The countelc value C’(V) tells how many assignments to V have been processed.

 - WhichPred( X, Y) is an integer telling which predecessor of Y in CFG is X. The jth operand of a phi-function in Y corresponds to the jth predecessor of Y from the listing of the inedges of Y.

 - Each assignment statement A has the form


## Compute the DF()
### 先计算 Doms-Tree

## rename() 过程

```lua
for each variable V do
	c(v) <- o
	S(V) <- Empty Stack
end
call SEARCH (Entry)

```
rename过程：
```
/* 伪代码 */
SEARCH(X) :
	for each statement A in X do /* first-step */
		if A is an ordinary assignment
		  then
			for each variable V used In RHS(A) do
				replace use of V by use of Vi, where i = Top(S(V))
			end
		for each V in LHS(A) do
			i <- C(v) /* or C(v)++ */
			replace V by new Vi in LHS(A)
			push i onto S(V)
			C(V) <- i + 1
		end
	end /* of first loop +/
	for each Y in SUCC(X) do  /* 2-step */
		j <- WhichPred(Y, X)

		for each phi-function F in Y do
			replace the j-th operand V in RHS(F) by Vi, where i = Top(S(V))
		end
	end
	
	for each Y in Children(X) do /* 3-step */
		call SEARCH(Y)
	end
	for each assignment A in X do  /* 4-step 包含phi节点的def */
		for each V in oldLHS(A) do
			pop S(V)
		end
	end
end SEARCH
```

总结下来，rename分为下面几个步骤：
1. 对于非phi的statement
    1. 替换每个RHS的use为当前stack的Vi
    2. LHS里每个def，push一个递增的count到stack里作为新的Vi 
2. 对于phi函数，
    1. 每个RHS里的use采用pred分支的最后的Vi代替
    2. LHS里的处理同一般statement一样
3. 对于phi函数RHS的处理，由于需要pred的最后Vi，所以放在pred的rename里处理，这里rename处理的很巧妙
4. 再最后，要POP出LHS新定义的同样数量的Vi，这样才能保持平衡，在DF树里做近似depth-first遍历

计算顺序：dom->idom(d-tree)->d-frontier

## 计算 Control Dependence (CDG)

just the dominance frontier of the *reverse graph* of CFG

X dom y， 所有经过y的路径都要经过 X，反方向（就是在reverse graph），所有从y流出的都要经过x，也就是 X 不 dependent y

如果是，y 是 X的dominance frontier, y = DF(X)，就是说，所有经过 y的pred的path，都要经过X，但从y处开始有来自其他path的交汇，反过来，

y 的一个succ必经过X（在原图里，X dom y 的一个pred），由于是交汇（原图DF(X) = y，reverse graph 里 ），必然有某个y的succ不经过X，即 X has dependence on y
	
所以 CDG 就是 原图的reverse 图，再求DF



## SSA 重构算法

Data Structures
	1. block_defs[basic_block_t].vector<anode_ssa_name* defs>
		要严格按照stmt的顺序插入才有意义，rename时无法保证，所以 这个结构没有用
	2. IDF 所有受插入ssa指令影响的 DF 既是 DF(DF(DF(....DF(v))))的极限
		迭代计算DF到不动点


### 基于Dom-Tree 的算法
    对于每个use（所有不同version，相同var 的引用）
	1. 现在当前block查找最近的定义，如果有就返回，当前use的算法结束
	2. 如果当前block内没有就沿着Dom-Tree 上溯，或沿着phi前溯

```
rebuild 例程
```

```
for-each use(u, index) of v do
	new_d = NULL;
	b = u.block;

	if u 在phi语句:
		b = u.block.pred(index); phi里index对应的父节点
		new_d = find_def_from_end(b); 在phi的父节点里查找
	else

		new_d = find_last_def(b,u); 最靠近 u的定义,包括phi里的定义,只在当前block内查找

		if not new_d /* 当前block内没有任何定义 */

			d = find_def_from_begin(b);

	rewrite(u, index) = d; 将u改找到的定义 new_d，new_d可能和u里的不变

```
find_def_from_end 例程
找到当前block内最后一个定义，如果没有，就用from_begin()寻找
```
	if d = find_last_def(b, u) then 
		return d

	else
		return find_def_from_begin(b)


```
find_def_from_begin() 例程
当前block不含block时，调用，分情况是否是 IDF
```

if b is IDF then
	新建phi节点（因为当前block已经判断没有 任何的def，当前没有phi）
	new_d = new_phi(b)

	for-each p <- b.preds do
		o = find_def_from_end(p)
		set corresponding operand of d = o;
else
	new_d = find_def_from_end(b.idom) 在dom-tree里的父节点查找

return new_d
```


# DF 算法
Data-Flow Analysis 算法主要是代码优化和，Register Alloc 时需要liveness
使用了3个

	1. 计算每个basic block的 use、def，use 是 any use before def
		即对block外定义变量的引用
	2. 根据1 计算每个basic block的 in、out 的活跃变量
		根据 DFA迭代的公式，迭代至fixed point：

		out(block) = in(block->succ) || in(block->succ)
		in(block) = use(block) || (out(block) - def(block))
		其中 use(block)对应1种的use，def对应1中的def

	3. 根据2，计算每个 stmt的liveness
		计算公式：
		liveness(n) = liveness(n-1) + gen(n) - kill(n)
		gen(n) = use(stmt n) + def(stmt n)
		kill(n) = gen(n)中 与def定义的var重复且不同于def的变量


	最后计算得到的stmt的liveness保存在每个block->stmt_live的map里，供RA查询





## Dead Code Elimination
Dead Code 不全是 SSA构造时引入的，有专门的针对所有Dead Code的消除算法



## 与 SSA相对的DAG algorithms

 use dependence graphic to generate code

## Lower Guide
```
int a = d + c /* 禁止 get_use 不识别 */
int a,e; /* DELC_STMT的 operand是一个chain 的链表 */
```
## low level api

## PHI节点的表示

 phi_edge 加速 查找 var-phi(..., j, ...)中j对应的edge，用的phi_edge这个map来保存，否则需要实时计算按pred->next的顺序对应phi里的chain顺序

 ssa_table是什么鬼?

anode_phi是由phi引用的值(代表phi等式的右边)，anode_ssa_name是ssa变换后的变量形式

最直接的表示方式是basic_block_t->phi链表记录所有的phi表达式，每个phi表达式都是一个anode_phi节点,
phi节点的意义在于，作为包含use_def的表达式，参与DFA的各种计算（liveness），phi的表达形式兼顾rename和recons过程
anode_phi->{var, def_name, targets}, targets 是个anode_list 需用ANODE_VALUE来访问，这样允许ssa_name在rename之前为NULL
phi节点应该由有效的anode_ssa_name组成
anode_ssa_name {code = IR_SSA_NAME, version, var(指向的var_decl)}

place_phi的时候所有的targets链表均已经初始化，这是没有设置version号

 * 给定一个 ssa_name，需用判断是否是在phi里，根据anode_ssa_name->phi是否为空得出

 * IDENTIFIER_NODE (anode_identifier)只在vAR_DECL里作为->name出现，不会单独创建,可以用decl_name(VAR_DECL)来引用
 	可验证

    1. Z is the first block that joins the paths from X to Z and Y to Z
1. Entry block implicitly defines of all vars
1. A = phi(...) is also a def of A

## Using Dominance Frontier to compute SSA

其实，DF(a)就是a下面(a dom的点（或者a自身）的succ出现path-convergence交汇的点)，也就是需要插入Phi的地方，这就是DF点
