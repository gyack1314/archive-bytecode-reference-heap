# 档案脚本的引用图与移动式内存整理

合成虚拟机以字为单位。外部显示只通过 acquire 和 return 观察固定页。候选字节码记录用于检验加载边界，和源脚本分别提供。 槽使用从底到顶的零基编号。候选代码 ALLOC 在栈顶压入对象引用，PUSH_INT 压入数值。片段地址是闭开区间的起点和长度。

## 准备资料

`inputs` 保存本地合成源文本与独立运行场景。输入采用 UTF-8。JSON 资料记录目标能力、输入样本或演练事件。清单把每份文件与其内容绑定。

本机使用 Python 3.11 与标准库。资料清点与入口检查可直接运行。

```sh
python3 inventory.py inputs
python3 -m unittest discover -s tests -v
```
