欢迎来到Wing！希望这个框架能赋予你在DB世界中翱翔的能力（确信）

你的第一个project是写一个B+Tree。在Wing里，所有的table和index都用B+tree存储。由于现在还没有index，所以你只需要关注table就好了。table的存储有一些特别的性质：

* key是unique的。也就是说，如果你碰到存在和正在插入的key相同的key的话，你应该返回错误并且不改动B+tree的任何地方。
* key可以是字符串、整数（int32/int64）、浮点数（float64）。字符串的key长度小于等于255。
* value的长度不超过1024。所以key和value的总长度不超过1279。你不需要处理overflow page，也不用关心inner page里结点数不够多的情况。

Wing自带一个用`std::map`模拟的存储，可以在`catalog/db.cpp`里的`DB::Impl::StorageBackend`切换。你可以用它来检查正确性。

## Prerequisite

你也许需要熟悉如下一些C++特性：`std::optional`、`std::string_view`、`std::weak_ordering`。

## 0. Iterator、ModifyHandle和SearchHandle

这一部分和这个project无关，只是补充一些背景知识。

定义可见`storage/storage.hpp`。这是上层世界和存储引擎之间的接口。
考虑所有的SQL操作最后都会归结到（1）scan整个表/表的一个range（2）Insert/Delete/Update表（3）点查询表

（1）对应`Iterator<const uint8_t*>`，我们现在默认用这个模板参数。你可以查看`execution/seqscan_executor.hpp`得知它的用法。我们期望它每次至少会持有一个只读的page，
然后它依次地扫描page里的slot。扫描完毕后，就根据next page id得到下一个page。如果忽略磁盘上的random access的话，这应该是一个很快的过程。

（2）对应`ModifyHandle`。你可以查看`execution/insert_executor.hpp`和`execution/delete_executor.hpp`。我们期望它原子地进行Insert/Update/Delete操作。

（3）对应`SearchHandle`。你可以在`execution/pk_checker.hpp`和`execution/fk_checker.hpp`找到它的用法。其实它本来是用来点查询index的，但是由于现在没有index，
所以就只能拿来作检查primary key和foreign key之用。它与（1）的不同之处在于它可以不持有一个page，因为它很大概率马上就要跳到一个毫不相干的page上。

现在`storage/bplus-tree-storage.hpp`已经实现了`BPlusTreeStorage`返回满足符合上述要求的东西。当然，前提是你必须实现`storage/bplus-tree.hpp`和`storage/page-manager.hpp`。

## 1. 实现SortedPage

为了方便，我们强制规定B+tree里除了metadata page以外的page都是sorted而且compact的。我们已经为你规定好了这个page的格式，见`storage/page-manager.hpp`。
简要来说，sorted page的前2个byte是tuple数量。接下来2个byte是special空间的offset。这个special空间可以存一些特殊的东西，比如leaf page里可能要存next和prev。
special空间的大小可以自定义。接下来有若干个2 byte的offset，指向各个tuple位置。这些tuple之间没有空隙，而且是倒着存储的。
这种格式的不便之处是每次插入删除时最坏情况必须移动所有tuple。不过我们不卡这个。

当然，你如果觉得这个格式不好，你也可以自行实现一种格式。你可以用PlainPage来实现，这样你就还是能利用PageManager的free/allocate page功能。
但要注意的是，在scan或range scan的时候，`Iterator<const uint8_t*>`不应该返回任何它不应该返回的东西，
比如range外的key，或一个空key（你如果写了一个free slot management但是没写对的话有可能会出现这种情况）。

没有直接测试SortedPage的test，不强制要求实现内部所有标有`Not implemented`的接口。你只需要保证你实现的接口能让B+tree通过测试。你甚至可以不实现任何接口，直接在B+tree里操作裸内存。但不推荐这样做。

## 2. 实现B+tree

`wing::BPlusTree`是一个class template。它接受一个模板参数`Compare`，要求`Compare`类型的变量有一个`operator()(std::string_view, std::string_view)`返回`std::weak_ordering`。`Compare`用来对key进行比较。为了方便，所有key、value都当做是字符串，用std::string_view读，用std::string返回结果。

你可以对B+树的实现做如下简化。

(1) 不考虑叶子节点分裂成3个的情况

在往叶子节点中插入tuple时，如果叶子节点满了，则需要将叶子节点分裂。如果要插入的tuple太大，比如这一个tuple就需要占据整个页，那么此时需要将叶子节点分裂成3个才能容纳这个tuple，其中左边的叶子容纳插入点左边的tuple，中间的叶子容纳新插入的tuple，右边的叶子容纳插入点右边的tuple。

本实验保证插入的tuple大小（<= 1279B）不超过叶子节点容量的一半（约2000B），在这种情况下，叶子分裂成2个即可容纳新插入的tuple。因为假如无法容纳的话，新插入的tuple必然在分裂后中间的叶子，而由于该tuple的大小不超过叶子容量的一半，它必然可以被插入到左边的叶子或者右边的叶子，因此假设不成立。

(2) 简化的删除

我们建议采用与Postgres相似的简化的删除逻辑，即当叶子节点中所有slot都被删除之后才将叶子删除，当中间节点的所有孩子节点都被删除之后才将中间节点删除。

此外，我们还提供了打印B+树的函数`BPlusTree::Print`，助教在开发过程中使用此函数调出了几个很难缠的BUG，希望它也能帮到同学们。其输出格式如下。

* 空的叶子

```text
{Empty}
```

* 不为空的叶子

打印其中的最小值和最大值：

```text
{smallest:xxxx,largest:xxxx}
```

* 中间节点

假设中间节点的内容为`child1 separator1 child2 separator2 child3 separator3 child4`，那么按照如下格式打印：

```text
<separator1>-<child1>
<separator2>-<child2>
<separator3>-<child3>
|------------<child4>
```

其中子节点如果是叶子节点，则按叶子节点的格式打印，如果是中间节点，则按中间节点的格式递归打印。例如假如树有两层，则打印出来是这样的：

```text
<separator1>-<separator1.1>-<child1.1>
|            <separator1.2>-<child1.2>
|            |--------------<child1.3>
<separator2>-<separator2.1>-<child2.1>
|            <separator2.2>-<child2.2>
|            |--------------<child2.3>
|------------<seperator3.1>-<child3.1>
             <seperator3.2>-<child3.2>
             |--------------<child3.3>
```

key的打印通过调用参数中提供的`key_printer`实现。我们提供了四种printer：

* `printer_str`: 直接按照字符串打印。适用于key是可打印字符的情况。
* `printer_oct`: 逐字节打印为8进制数。适用于key不是可打印字符的情况。你可以直接用打印出来的8进制表示的字符串粘贴到代码中作为字符串字面量。
* `printer_hex`: 逐字节打印为16进制数。适用于key不是可打印字符的情况。打印出来的字符串比8进制的短一倍。
* `printer_mock`： 不打印。适用于并不关心key的具体内容的情况。

## 3. 打分

本实验根据GTest测试点给分。各测试点分值如下：

| 文件 | 测试 | 分值 |
| ---- | ---- | ---- |
| `bplus-tree.cpp` | Basic1 | 1 |
| `bplus-tree.cpp` | RandInsertGet* | 1 |
| `bplus-tree.cpp` | SeqInsertGetValue16B* | 0.5 |
| `bplus-tree.cpp` | SeqInsertGetValue1024B* | 0.5 |
| `bplus-tree.cpp` | RandInsertUpdateGet* | 1 |
| `bplus-tree.cpp` | Delete1 | 0.2 |
| `bplus-tree.cpp` | RandInsertGetDelete* | 0.8 |
| `bplus-tree.cpp` | RandInsertDeleteAll* | 1 |
| `bplus-tree.cpp` | Scan1 | 0.2 |
| `bplus-tree.cpp` | RandInsertScanAll* | 0.8 |
| `bplus-tree.cpp` | SeqInsertScanAllValue16B* | 0.5 |
| `bplus-tree.cpp` | SeqInsertScanAllValue1024B* | 0.5 |
| `bplus-tree.cpp` | SeqInsertScanAllValueMax1024B* | 1 |
| `bplus-tree.cpp` | LowerBound1 | 0.2 |
| `bplus-tree.cpp` | RandInsertLowerBound* | 0.8 |
| `bplus-tree.cpp` | UpperBound1 | 0.2 |
| `bplus-tree.cpp` | RandInsertUpperBound* | 0.8 |
| `bplus-tree.cpp` | RandInsertScan* | 1 |
| `bplus-tree.cpp` | RandInsertDestroy* | 1 |
| `bplus-tree.cpp` | RandAllOperations* | 1 |
| `test_basic.cpp` | * | 1 |

其中星号`*`表示通配符，`RandInsertGet* 1`表示只有同时通过`RandInsertGet1e1`到`RandInsertGet1e6`这6个测试才能拿1分。

`test/test_basic.cpp`是对wing数据库的end-to-end的测试，你需要通过其中所有的测试才能拿到1分。一般来讲如果你其他测试过了应该没有问题。你在测试之前必须在`src/catalog/db.cpp`中将`DB::Impl::StorageBackend`设为`BPlusTreeStorage`，我们会在测试时删除`src/storage/memory_storage.hpp`。

`RandInsertCloseOpenScan*`和`RandInsertBlobCloseOpenScanDestroy*`用于测试我们写的持久化的部分。如果其他测试过了而这些测试没过，请联系我们。

## 4. 提交

[Autolab](https://autolabproject.com/) 是由CMU开发并开源的自动评测系统，功能和使用体验比github classroom好很多。

登录autolab.db.iiis.io，使用网络学堂-个人联系方式中的邮箱地址来登录Autolab。我们已为你提前注册了账号，请通过`Forgot your password?`来重置自己的密码。若网络学堂中设置的邮箱不使用或丢失，请将自己的学号及邮箱发给助教。

在Autolab中P1-B+tree的作业窗口中提交作业。你只需要提交要求修改的文件并将其打包压缩为p1-submission.zip。

只需要修改并提交的文件为：

```text
"src/catalog/db.cpp"
"src/storage/bplus-tree.cpp"
"src/storage/bplus-tree.hpp"
"src/storage/page-manager.cpp"
"src/storage/page-manager.hpp"
```

注意，打包时需保留目录结构。`unzip -o p1-submission.zip`应解压出src文件夹。

我们提供了一键打包的快捷命令（推荐使用，确保打包的步骤不会出错）：

```shell
cd build
cmake ..
make submit-p1
# p1-submission.zip will be generated here. Submit this.
```

Autolab只供评测使用，不应作为调试的手段。我们限制每人在Autolab上的提交次数为30次。
