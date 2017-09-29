# current_decl_context & block->decl_context & block->decl_current 的区别和作用

block->decl_context 只是current_decl_context的保存，decl_current在get_def查询是使用

block的信息在init_bb时保存

current_decl_context在parse的时候（parse.y里）每parse到一个decl，就push_decl将decl放入decl_stack里 current_declspaces


也就是说：b->decl_context保存的是parse时前面block的定义信息，当前block里前面stmt里如果有decl语句，则要重新计算，计算的结果作为浮动指针保存在decl_current里

这样 declspace_stack只记忆block级别的保存，并不用记录具体stmt，虽然这样做是可行的，只需要在每个stmt里记录decl_current的值就可以


# How to Parse Lexical Scope of C

## data struct
```

typedef struct _decl_list{
		decl_list *next;
		void *var
}*decl_list



int d = 0;
if (i > 0){
	int d = 3;
	printf("d = %d\n", d);
}else{
	printf("d = %d\n", d);
}


```

## when parse '{' or '}'


## when parse declarations 


### manipulate the declarations :
 insert tmp vars declar,remove dead code



# We Need Lower First

```
a = b + 5

==> also cool

T1 = b + 5
a = T1 

```

事实上，lower的过程是compiler行为解释的蓝本，是语言规范最终的解释，

lower之后的语句就只有几条及其简单，没有歧义，没有复杂过程的线性化的语句

最优先实现的应该是lower_modify_expr，最终不再reduce的是：
  	
`a = b + x`

### 最简单的方式是保留tree的code不变，只做最简、无嵌套保证、首先保证线性化

### lalue & rvalue meet self_modify_lus

gcc 中的left value 有两种情况，(is_addressable ||  解引用(*表达式) )

参加源码