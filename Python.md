# 函数及常用方法
> - `torch.matmul()`: 矩阵乘法

> - `yield`: 生成器  
> yield VS return
> 1. return 作为结尾的普通函数直接返回所有结果，程序终止不再运行，并销毀局部变量。
> 2. yield 会产生一个断点，暂停西数，挂起函数，保存当前状态。并且在 yiela 处返回某个值，返回之后程序就不再往下运行了。
> 3. yield 与return 他们都在函数中使用，并履行着返回某种结果的职责。

> - `*<Parameter>`: 将参数转化为元祖
> - `**<Parameter>`: 将参数转化为字典

> - `iter()`: 迭代器。当我们调用iter()函数时，它会返回一个迭代器对象，这个迭代器对象可以通过next()西数来获取可迭代对象中的下一个元素，如果没有更多的元素可以迭代了，它会抛出Stoplteration异常，表示迭代已经结束。

# Tensorboard
> 
> --samples_per_plugin=images=100000