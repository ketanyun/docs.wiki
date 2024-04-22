# 概述
* AssembleAPI（产线接口）定义应用开发工具的接口标准，这包括：
  * 应用开发工具与[应用工厂](Factory)产线集成的标准
  * 应用开发工具与应用部件设计器的接口标准。比如 `流程平台` 与 `流程设计器`

# 接口标准

```graphql
schema {
    query : Query
    mutation: Mutation
}

type Query {
    """
    产线配置
    @defaultQuery
    """
    configuration: AssembleConfiguration

    """
    查询所有部件
    """
    parts(filter: PartFilter) : [ Part! ]

    """
    查询部件详情
    """
    part(name: String!, filter: PartFilter) : Part!

    """
    查询部件版本详情
    """
    partVersion(name: String!, filter: PartVersionFilter) : PartVersion!
}

type Mutation {
    """
    创建部件。创建后将包括唯一的部件版本
    """
    createPart(
        # 类型
        kind: String
        # 描述
        description: String
        # 标签
        tags: String
        # 车间信息
        workshop: WorkshopInput
        # 过滤器
        filter: PartFilter
    ) : Part!

    """
    更新部件
    """
    updatePart(
        # 部件标识
        name: String!
        # 描述
        description: String
        # 标签
        tags: String
        # 车间信息
        workshop: WorkshopInput
        # 版本上下线
        environment: PartEnvironmentInput
        # 过滤器
        filter: PartFilter
    ) : Part!

    """
    删除部件
    """
    deletePart(
        # 部件标识
        name: String!
        # 过滤器
        filter: PartFilter
    ) : Part!

    """
    克隆部件版本
    """
    createPartVersion(
        # 源版本标识
        name: String!
        # 过滤器
        filter: PartVersionFilter
    ): PartVersion!

    """
    更新部件版本
    """
    updatePartVersion(
        # 组件版本标识
        name: String!
        # 要更新的源代码
        sources: [ PartSourceInput! ]
        # 增量更新（默认：true）
        incremental: Boolean
        # 过滤器
        filter: PartVersionFilter
    ) : PartVersion!

    """
    删除部件版本，当最后一个版本删除后，该部件被删除
    """
    deletePartVersion(
        # 组件版本标识
        name: String!
        # 过滤器
        # @description("用于DataFilter数据权限控制")
        filter: PartVersionFilter
    ): PartVersion!

}

"""
产线配置
"""
type AssembleConfiguration {
    # 产线支持 AssembleAPI 版本
    apiVersion: Int
    # 产线支持的部件类型
    partKinds: [ AssemblePartKind! ]
    # 支持的功能列表，枚举
    #   versions: 支持多版本
    #   commits: 支持变更历史（暂未定义）
    #   patches: 支持补丁方式更新
    features: [ String! ]
}

"""
产线部件类型
"""
type AssemblePartKind {
    # 枚举：QCanvas、QWorkflow、QSurvey、QFunction
    name: String
    # 人读名称
    text: String
}

"""
车间，可以装配多个部件
"""
type Workshop {
    # 机读标识
    name: ID!
    # 车间管理员
    userFilters: [ String! ]
    # 该车间可使用的依赖资源列表
    dependencies: [ Dependency! ]
}

"""
部件：可以独立运行的微服务/微应用
"""
type Part {
    # 组件编码，UUID，租户内唯一
    name: ID!
    # 显示名
    text: String
    # 描述
    description: String
    # 标签
    tags: String
    # 类型，包含于 AssembleConfiguration.partKinds
    kind: String
    # 所属车间，无车间组件视为遗留组件
    workshop : Workshop
    # 各环境当前发布版
    environments: [ PartEnvironment! ]
    # 所有版本
    versions: [ PartVersion! ]
}

"""
部件版本
"""
type PartVersion {
    # 机读标识
    name: ID!
    # 创建时间戳
    created: Int
    # 更新时间戳
    updated: Int
    # 该部件的各种链接信息
    actions: [ PartAction! ]
    # 源代码列表
    sources: [ PartSource! ]
    # 部件项
    items: [ PartItem! ]
}

"""
部件项，更细粒度的部件内构成，树结构
"""
type PartItem {
    # 机读标记
    name: ID!
    # 人读显示名称
    text: String!
    # 构件类型。如：
    # node ：流程节点
    # menu ：菜单项
    # function: 函数
    kind: String
    # 该部件项的各种链接信息
    actions: [ PartAction! ]
    # 可选，父构件标识（name）
    parent: String
    # 该部件项的依赖
    dependencies: [ Dependency! ]
}

"""
部件环境，记录生产/开发环境分别使用那个版本的部件
"""
type PartEnvironment {
    # 枚举，production/正式环境，development/开发环境
    kind: String
    # 该环境使用的部件版本
    version: PartVersion
}

"""
源码：一个特定的程序文件
"""
type PartSource {
    name: ID!
    # 类型。如 java、vue、QForm、QPatch
    kind: String
    # 源码内容
    content: String
}

"""
部件链接
"""
type PartAction {
    # 链接类型：open（默认）、design、configure
    kind: String
    # 文字描述
    text: String
    # 链接地址
    uri: String
}

"""
依赖
"""
type Dependency {
    # 类型，枚举；
    #   UserFilter：用户筛选器，参考：https://github.com/infoplus/docs/wiki/UserFilter
    #   TypeFilter：服务筛选器，参考：https://github.com/ketanyun/docs/wiki/TypeFilter
    kind: String
    # 人读信息
    text: String
    # 依赖值
    value: String!
}


"""
车间输入
"""
input WorkshopInput {
    # 机读标识，空串标识移出车间
    name: ID
    # 车间管理员
    userFilters: [ String! ]
    # 该车间可使用的依赖资源列表
    dependencies: [ DependencyInput! ]
}

"""
组件依赖输入
"""
input DependencyInput {
    # 类型：UserFilter、TypeFilter
    kind: String
    # 人读信息
    text: String
    # 依赖值
    value: String!
}

"""
部件源码输入
"""
input PartSourceInput {
    name: ID!
    # 类型。如 java、vue、QForm
    kind: String
    # 源码内容，内容未空表示删除此源码
    content: String
}

"""
部件环境/版本映射输入
"""
input PartEnvironmentInput {
    # 枚举，production/正式环境，development/开发环境
    kind: String
    # 该环境使用的部件版本标识，空串标识移除
    version: String
}

"""
部件过滤器
"""
input PartFilter {
    # 数据过滤器
    # @description("用于 DataFilter 数据权限控制，目前仅支持按 workshop 过滤")
    data: StringFilter
    # 网关过滤器 
    _ORs: [ PartFilter ]
}

"""
部件版本过滤器
"""
input PartVersionFilter {
    # 数据过滤器
    # @description("用于 DataFilter 数据权限控制，目前仅支持按 workshop 过滤")
    data: StringFilter
    # 网关过滤器 
    _ORs: [ PartVersionFilter ]
}

"""
字符串过滤器
"""
input StringFilter {
    # 等于运算符
    eq: String
    # 包含运算符
    in: [ String! ]
}
```