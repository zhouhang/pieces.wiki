# simple-search分享


## 一.意义
***
### 1.啥是simple-search
> simple-search是一个封装了lucene和elasticsearch的sdk，用来给调用方提供搜索服务。包括lucene的文档增删改查、分词。elasticsearch中文档的增删改查、文本分词、分页搜索和加入了sql转查询json的操作。


### 2.lucene

> lucene是一套用于全文检索和搜索的开放源代码程序库，由Apache软件基金会支持和提供。lucene提供了一个简单却强大的应用程序接口，能够做全文索引和搜索

### 3.elasticsearch

> Elasticsearch是一个基于Apache Lucene(TM)的开源搜索引擎。Elasticsearch也使用Java开发并使用Lucene作为其核心来实现所有索引和搜索的功能，但是它的目的是通过简单的RESTful API来隐藏Lucene的复杂性，从而让全文搜索变得简单。


## 二.simple-search详解
***
### 1.lucene相关

- cn.mucang.simple.search.data包

类名 | 意义
----|------
SearchDocument | 搜索文档  
SearchField | 搜索域
SearchParams | 搜索参数定义 


- cn.mucang.simple.search.lucense包

类名 | 意义
----|------
IKTokenizer | IK中文分词器
MyAnalyzer | 集成ik分词器的Analyzer
SynonymousWordFilter | 同义词过滤器

- cn.mucang.simple.search包

类名 | 意义
----|------
SearchManager | 搜索管理器，用map来区分，一个region对应一个searchManager和他们各自的创建与销毁，以及封裝了lucene的文档增删改查、文本分词操作，
SearchResult | 搜索结果的对象
MyCustomScoreQuery | 自定义打分的Query
MyCustomScoreProvider | 自定义打分的Provider
DirectoryGenerator | 目录的生成器，根据传入的region，生成相应的目录地址




### 2.elasticsearch相关

- cn.mucang.simple.search.es包下面提供了使用ElasticSearch的API，包括增删改查，分析文本等功能

类名 | 意义
----|------
ESClient | 客户端请求封装，对于es的连接及文档的增删改查方法、文本分词和分页搜索的封装
ESHttpscroller | 用Http的方式调用scroll的方法
ESUtils | 提供了更多的搜索引擎（关键字抽取、字典列表(http://internal.es.mucang.cn/api/open/dictionary/get.htm) 和sql转json）的组合功能



- cn.mucang.simple.simple.search.es.query一些关于文档field、过滤器及builder、高亮参数、查询请求构建的封装


### 3.使用

- 定义一个beanUserDocument，这里面包含了用户的属性，主要包含（姓名，性别，年龄，爱好，ID等等），因为并不是所有属性都有索引的必要。

> ESClient<UserDocument> client = new ESClient<>(servers, clusterName, indexName, username, password, typeName, UserDocument.class);



## 三.关于elasticsearch
***
### 1.概念
在Elasticsearch中，文档归属于一种类型(type),而这些类型存在于索引(index)中，类比传统关系型数据库：

Relational DB -> Databases -> Tables -> Rows -> Columns

Elasticsearch -> Indices -> Types -> Documents -> Fields

Elasticsearch集群可以包含多个索引(indices)（数据库），每一个索引可以包含多个类型(types)（表），每一个类型包含多个文档(documents)（行），然后每个文档包含多个字段(Fields)（列）。

### 2.Analyzer

es文档中的数据是如何转变成倒排索引的，以及查询语句是如何转换成一个个词(Term)使高效率文本搜索变得可行，这种转换数据的过程就称为文本分析(analysis)。而文本分析(analysis)工作由analyzer(分析器)组件负责。

Analyzer 一般由三部分构成，character filters、tokenizers、token filters。

1. 字符过滤（Character filter）
2. 分词 （Tokenization）
3. Token 过滤（Token filtering）

![image](http://git.mucang.cn/weizhang-service/docs/raw/20037544199ffda0b598216eb128f51602f16b3f/2014-09-07-flow.png)

举例：
```
PUT /my-index/_settings
{
  "index": {
    "analysis": {
      "analyzer": {
        "customHTMLSnowball": {
         "type": "custom",
          "char_filter": [
            "html_strip"
          ],
          "tokenizer": "standard",
          "filter": [
            "lowercase",
            "stop",
            "snowball"
          ]
        }
      }
    }
  }
}
```

以上自定义的 Analyzer名为 customHTMLSnowball， 代表的含义

```
移除 html 标签 （html_strip character filter），比如 <p> <a> <div> 。
分词，去除标点符号（standard tokenizer）
把大写的单词转为小写（lowercase token filter）
过滤停用词（stop token filter），比如 「the」 「they」 「i」 「a」 「an」 「and」。
提取词干（snowball token filter，snowball是提取英文词干最常用的一种算法。）
cats -> cat
catty -> cat
stemmer -> stem
stemming -> stem
stemmed -> stem
```



### 3.原理

#### a.关于分布式
##### 1)集群中master

elasticsearch集群按节点划分，每个节点包含诺干shard分片，文档就存储在shard中，集群中每个节点都知道各个文档的位置，并能够将我们的请求直接转发到拥有我们想要的数据的节点。集群中一个节点会被选举为master节点用于管理所有node。

master在ES中只负责集群范畴的变更，如创建或者删除索引，添加节点或者删除节点，而文档的级别的操作在任何节点都可以进行，因此master不会成为性能瓶颈。
 

##### 2)节点和分片

elasticsearch集群中数据存储在节点中的shard（分片），shard分为primary shard（主存储），replicate shard（复制集）

现在我们创建一个索引

```
PUT /blogs
{
   "settings" : {
      "number_of_shards" : 3,
      "number_of_replicas" : 1
   }
}
```
现在，我们的集群看起来就像下图所示了有索引的单节点集群，这三个主分片都被分配在 Node 1。

![image](http://git.mucang.cn/weizhang-service/docs/raw/20037544199ffda0b598216eb128f51602f16b3f/02-02_one_node.png)

现在我们创建一个新的节点，cluserter.name和第一个相同

![image](http://git.mucang.cn/weizhang-service/docs/raw/7e5a45a55577a37d97543d15f2b9a3a062670cb3/865216-20161113165041170-1578578384.png)

当第二个节点加入后，就产生了三个 从分片(replica shards) ，它们分别于三个主分片一一对应。也就意味着即使有一个节点发生了损坏，我们可以保证数据的完整性。

所有被索引的新文档都会先被存储在主分片中，之后才会被平行复制到关联的从分片上。这样可以确保我们的文档在主节点和从节点上都能被检索。

 

##### 3)横向扩展
随着应用需求的增长，我们该如何扩展？如果我们启动第三个节点，集群内会自动重组，这时便成为了三节点集群(cluster-three-nodes)

![image](http://git.mucang.cn/weizhang-service/docs/raw/20037544199ffda0b598216eb128f51602f16b3f/02-04_three_nodes.png)

分片已经被重新分配以平衡负载： 

在 Node 1 和 Node 2 中分别会有一个分片被移动到 Node 3 上，这样一来，每个节点上就都只有两个分片了。这意味着每个节点的硬件资源（CPU、RAM、I/O）被更少的分片共享，所以每个分片就会有更好的性能表现。

分片本身就是一个非常成熟的搜索引擎，它可以使用单个节点的所有资源。我们一共有6个分片（3个主分片和3个从分片），因此最多可以扩展到6个节点，每个节点上有一个分片，这样每个分片都可以使用到所在节点100%的资源了。

##### 4)故障恢复
前文我们已经提到过 Elasticsearch 可以应对节点故障。让我们来尝试一下。如果我们把第一个节点杀掉，我们的集群就会如下图所示：

![image](http://git.mucang.cn/weizhang-service/docs/raw/094f45122c9776eedffe288f291da3619395eedc/02-06_node_failure.png)

- 被杀掉的节点是主节点。而为了集群的正常工作必须需要一个主节点，所以首先进行的进程就是从各节点中选择了一个新的主节点：Node 2。

- 主分片 1 和 2 在我们杀掉 Node 1 后就丢失了，我们的索引在丢失主节点的时候是不能正常工作的。

丢失的两个主分片的完整拷贝在存在于其他的节点上，所以新的主节点所完成的第一件事情就是将这些在 Node 2 和 Node 3 上的从分片提升为主分片。

- 如果我们重启 Node 1，集群就能够重新分配丢失的从分片，这样结果就会与三节点两从集群一致。如果Node 1 依旧还有旧节点的内容，系统会尝试重新利用他们，并只会复制在故障期间的变更数据。


#### b.关于增删改查
##### 1)路由
当对一个文档建立索引时，在拥有多个主分片时候ES是它的的路由算法来判定要存到哪一个primary shard：

> shard = hash(routing) % numberofprimary_shards

routing的值可以是文档的id，也可以是用户自己设置的一个值。hash将会根据routing算出一个数值然后%primaryshards的数量。这也是为什么primary_shards在index创建时就不能修改的原因。如果主分片的数量在未来改变了，所有先前的路由值就失效了，文档也就永远找不到了。

所有的文档API（get、index、delete、bulk、update、mget）都接收一个routing参数，它用来自定义文档到分片的映射。自定义路由值可以确保所有相关文档——例如属于同一个人的文档——被保存在同一分片上。

##### 2)分片交互
在如下集群中，可以向这个集群的任何一台NODE发送请求，每一个NODE都有能力处理请求。每一个NODE都知道每一个文档所在的位置所以可以直接将请求路由过去。

![image](http://git.mucang.cn/weizhang-service/docs/raw/20037544199ffda0b598216eb128f51602f16b3f/02-04_three_nodes.png)

##### 3)新建、索引和删除
新建、索引和删除请求都是写(write)操作，它们必须在主分片上成功完成才能复制到相关的复制分片上。

![image](http://git.mucang.cn/weizhang-service/docs/raw/7e5a45a55577a37d97543d15f2b9a3a062670cb3/865216-20161207104235085-1687921480.png)

文档在主分片和复制分片上成功新建、索引或删除一个文档必要的顺序步骤：

1. 客户端给Node 1发送新建、索引或删除请求。
2. 节点使用文档的_id确定文档属于分片0。它转发请求到Node 3，分片0位于这个节点上。
3. Node 3在主分片上执行请求，如果成功，它转发请求到相应的位于Node 1和Node 2的复制节点上。当所有的复制节点报告成功，Node 3报告成功到请求的节点，请求的节点再报告给客户端。
4. 客户端接收到成功响应的时候，文档的修改已经被应用于主分片和所有的复制分片。你的修改生效了。

有很多可选的请求参数允许你更改这一过程。你可能想牺牲一些安全来提高性能。这一选项很少使用因为Elasticsearch已经足够快，不过为了内容的完整我们将做一些阐述。

- replication

复制默认的值是sync。这将导致主分片得到复制分片的成功响应后才返回。

如果你设置replication为async，请求在主分片上被执行后就会返回给客户端。它依旧会转发请求给复制节点，但你将不知道复制节点成功与否。

上面的这个选项不建议使用。默认的sync复制允许Elasticsearch强制反馈传输。async复制可能会因为在不等待其它分片就绪的情况下发送过多的请求而使Elasticsearch过载。

- consistency

默认情况下，主分片在尝试写入时需要规定数量(quorum)或过半的分片（可以是主节点或复制节点）可用。这是防止数据被写入到错的网络分区。规定的数量计算公式如下：

> int( (primary + number_of_replicas) / 2 ) + 1

consistency允许的值为one（只有一个主分片），all（所有主分片和复制分片）或者默认的quorum或过半分片。

注意number_of_replicas是在索引中的的设置，用来定义复制分片的数量，而不是现在活动的复制节点的数量。如果你定义了索引有3个复制节点，那规定数量是：

> int( (primary + 3 replicas) / 2 ) + 1 = 3

但如果你只有2个节点，那你的活动分片不够规定数量，也就不能索引或删除任何文档。

- timeout

当分片副本不足时会怎样？Elasticsearch会等待更多的分片出现。默认等待一分钟。如果需要，你可以设置timeout参数让它终止的更早：100表示100毫秒，30s表示30秒。

##### 4)检索文档

![image](http://git.mucang.cn/weizhang-service/docs/raw/7e5a45a55577a37d97543d15f2b9a3a062670cb3/865216-20161207104759772-1156442327.png)

下面我们罗列在主分片或复制分片上检索一个文档必要的顺序步骤：

1. 客户端给Node 1发送get请求。
2. 节点使用文档的_id确定文档属于分片0。分片0对应的复制分片在三个节点上都有。此时，它转发请求到Node 2。
3. Node 2返回文档(document)给Node 1然后返回给客户端。
4. 对于读请求，为了平衡负载，请求节点会为每个请求选择不同的分片——它会循环所有分片副本。

可能的情况是，一个被索引的文档已经存在于主分片上却还没来得及同步到复制分片上。这时复制分片会报告文档未找到，主分片会成功返回文档。一旦索引请求成功返回给用户，文档则在主分片和复制分片都是可用的。

 

##### 5)局部更新
update API 结合了之前提到的读和写的模式。

![image](http://git.mucang.cn/weizhang-service/docs/raw/7e5a45a55577a37d97543d15f2b9a3a062670cb3/865216-20161207104949632-382585304.png)

下面我们罗列执行局部更新必要的顺序步骤：

1. 客户端给Node 1发送更新请求。
2. 它转发请求到主分片所在节点Node 3。
3. Node 3从主分片检索出文档，修改_source字段的JSON，然后在主分片上重建索引。如果有其他进程修改了文档，它以retry_on_conflict设置的次数重复步骤3，都未成功则放弃。
4. 如果Node 3成功更新文档，它同时转发文档的新版本到Node 1和Node 2上的复制节点以重建索引。当所有复制节点报告成功，Node 3返回成功给请求节点，然后返回给客户端。



#### c.索引原理
##### per-segment机制
es写到磁盘的倒排索引是不变的，即如果已经建立了倒排索引并且持久化之后就不能更新。

如果索引有更新操作呢？用空间换时间... 通过新的segment来记录更新数据。

Lucene引入了per-segment搜索的机制。一个segment(片段)是一个完整倒排索引的片段，即子集，用一系列的segments来分割整个倒排索引，每个segment都包含一些提交点(commit point)。

新的文档建立时，都是基于内存操作，写入buffer，最后再被写入到磁盘的segment中。每个1s进行同步，这也是es称自己修改操作有1s延迟的原因。

![image](http://git.mucang.cn/weizhang-service/docs/raw/7e5a45a55577a37d97543d15f2b9a3a062670cb3/865216-20161113173444920-662994345.png)

![image](http://git.mucang.cn/weizhang-service/docs/raw/7e5a45a55577a37d97543d15f2b9a3a062670cb3/865216-20161113173449030-265826688.png)

- 操作首先都在内存中进行，再使用定时的同步策略
- 每隔一段时间，buffer将会被提交： 一个新的segment(一个额外的新的倒排索引)将被写到磁盘 一个新的提交点(commit point)被写入磁盘，将包含新的segment的名称。 磁盘fsync，所有在内核文件系统中的数据等待被写入到磁盘，来保障它们被物理写入。
- 新的segment被打开，使它包含的文档可以被索引。
- 内存中的buffer将被清理，准备接收新的文档。

当一个新的请求来时，会遍历所有的segments。词条分析程序会聚合所有的segments来保障每个文档和词条相关性的准确。通过这种方式，新的文档轻量的可以被添加到对应的索引中。

segments是不变的，所以文档不能从旧的segments中删除，也不能在旧的segments中更新来映射一个新的文档版本，逻辑删除即可。每一个提交点都会包含一个.del文件，列举了哪一个segmen的哪一个文档已经被删除了。 当一个文档被”删除”了，它仅仅是在.del文件里被标记了一下。被”删除”的文档依旧可以被索引到，但是它将会在最终结果返回时被移除掉。

文档的更新同理：当文档更新时，旧版本的文档将会被标记为删除，新版本的文档在新的segment中建立索引。也许新旧版本的文档都会被检索到，但是旧版本的文档会在最终结果返回时被移除。
 

##### 3)合并段机制

通过每秒自动刷新创建新的段，用不了多久段的数量就爆炸了。有太多的段是一个问题，每个段消费文件句柄，内存，cpu资源。更重要的是，每次搜索请求都需要依次检查每个段，段越多，查询越慢。
ES通过后台合并段解决这个问题。小段被合并成大段，再合并成更大的段。然后删除旧的文档。这个过程你不必做什么。当你在索引和搜索时ES会自动处理。索引过程中，refresh会创建新的段，并打开它。
合并过程会在后台选择一些小的段合并成大的段，这个过程不会中断索引和搜索。
合并后的操作大致如下：

1. 新的段flush到了硬盘
2. 新的提交点写入新的段，排除旧的段
3. 新的段打开供搜索
4. 旧的段被删除

合并大的段会消耗很多IO和CPU，如果不检查会影响到搜素性能。默认情况下，ES会限制合并过程，这样搜索就可以有足够的资源进行。



##### 4.扩展

- 前缀suggestion、拼音前缀  double tires


