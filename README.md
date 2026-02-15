# D033 neo4j知识图谱在线学习系统vue+django+neo4j 【可以二次开发定制】


>完整项目收费，可联系QQ: 81040295 微信: mmdsj186011 注明从github来的，谢谢！
也可以关注我的B站： 麦麦大数据 https://space.bilibili.com/1583208775
关注B站，有好处！ 【可以二次开发定制】

🤍编号：D033
🤍智能问答(检索式)：知识点所包含知识点、学习路线、预习知识、知识点概念
🤍支持预习知识点问答、学习路径问答（基于neo4j进行关系路径查找）
🤍C语言知识图谱：基于整理的数据构建知识图谱
🤍知识图谱可视化：利用echarts可视化支持模糊查询
🤍个人设置：修改信息、修改头像、短信找回密码
🤍vue+django前后端分离架构 + neo4j图数据库
## 1 视频

[video(video-aluth4My-1740891661431)(type-bilibili)(url-https://player.bilibili.com/player.html?aid=113704930646060)(image-https://i-blog.csdnimg.cn/img_convert/1186dbe1f3e05bbda1e62c433da589e1.jpeg)(title-neo4j 编程语言知识图谱学习系统|基于知识图谱+vue+django)]

## 2 背景
本研究针对编程教育领域知识碎片化问题，设计并实现了一套以C语言为核心的智能问答系统（编号D033）。系统采用Vue+Django前后端分离架构，通过RESTful API实现数据交互，结合Neo4j图数据库构建多层级知识关联网络。基于自构建的C语言知识图谱数据，系统支持检索式问答。系统是一个基于Vue、Django和Neo4j构建的知识图谱在线学习系统，旨在为C语言学习者提供智能化的学习支持。系统核心功能包括知识点管理、智能问答、学习路径规划以及用户个性化设置等模块。系统提供丰富的知识点信息浏览、检索式智能问答功能，支持预习知识点和学习路径的查询，基于Neo4j知识图谱构建C语言知识网络，并通过可视化技术展示知识点间的关系。同时，系统还具备个人设置功能，包括个人信息修改、头像上传以及短信找回密码，确保用户体验的便捷性。通过前后端分离架构和图数据库的高效支持，本系统能够高效地帮助用户获取所需知识并优化学习路径。
本系统采用典型的B/S架构模式，用户通过浏览器访问由Vue.js构建的前端界面，该前端利用HTML、CSS、JavaScript以及Vue生态系统中的Vuex和Vue Router进行状态管理和路由导航。Echarts用于实现知识图谱的可视化展示。前端通过RESTful API与Django后端交互，后端负责业务逻辑处理，并利用Neo4j图数据库存储和查询C语言知识点之间的关系数据。系统还集成了智能问答模块，支持基于知识图谱的预习知识点查询、学习路径规划等功能。另外，系统配备了数据爬取模块，用于抓取并整理相关知识点数据，通过数据预处理后导入Neo4j数据库，为系统提供数据支持。
## 2 功能模块图 和 架构图
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/09e48068a94a4d0db7a974252322a1f8.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/75fabe04b39a4a5ba5d91791e13d6570.png)
## 3 功能介绍
### 3.1 智能问答
🤍智能问答(检索式)：知识点所包含知识点、学习路线、预习知识、知识点概念
🤍支持预习知识点问答、学习路径问答（基于neo4j进行关系路径查找）
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/e03c9a8d5edb4b45afc7a88cb4a300d3.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/3d8ec1a4493240c289694937801cd6a8.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/1d4f4036e101436697c175d1fe507e68.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/64952de56394499b892d061a237c9bc3.png)
### 3.2 知识图谱可视化
🤍知识图谱可视化：利用echarts可视化支持模糊查询
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/2c6fb3b5e7f647819adc7252610e0d4f.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/e29f530368a94e66be34b26d98729f93.png)
### 3.3 知识管理、关系管理
🤍知识管理、关系管理
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/df6408a8b5ae4bac9df503e0b468c383.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/ebe031b88d5d42e7bb722c97ab3ad755.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/4e4fbb701dab4fa69f1eac355dabe493.png)
### 3.4 个人设置
🤍个人设置：修改信息、修改头像、短信找回密码
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/d466fa94536f459fb63073fa38bb797a.png)

## 4 核心代码
### 4.1 流程图
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/be35cfb8441641538f1c2fa4d130fab9.png)

### 4.2 核心代码

```python
from py2neo import Graph, Node, Relationship

# 连接Neo4j数据库
graph = Graph("bolt://localhost:7687", auth=("neo4j", "password"))

# 创建知识点节点
def createKnowledgeNode(name, description):
    node = Node("KnowledgeNode", name=name, description=description)
    graph.create(node)
    return node

# 创建知识点之间的关系
def createRelation(start_node, end_node, relation_type):
    relation = Relationship(start_node, relation_type, end_node)
    graph.create(relation)
    return relation

# 查询知识点的关系路径
def queryLearningPath(start_point, end_point):
    query = f"""
        MATCH p=shortestPath((a:KnowledgeNode {{name: '{start_point}'}})-[*..5]-(b:KnowledgeNode {{name: '{end_point}'}}))
        RETURN p
    """
    results = graph.run(query)
    paths = []
    for result in results:
        paths.append(result["p"])
    return paths

# 示例使用
if __name__ == "__main__":
    # 创建示例节点和关系
    node1 = createKnowledgeNode("指针", "C语言中的指针概念")
    node2 = createKnowledgeNode("数组", "C语言中的数组概念")
    node3 = createKnowledgeNode("内存管理", "C语言中的内存管理")
    
    createRelation(node1, node2, "关联")
    createRelation(node2, node3, "依赖")
    
    # 查询学习路径
    print("学习路径如下：")
    paths = queryLearningPath("指针", "内存管理")
    for path in paths:
        print(path)
```
