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
    part(name: ID!, filter: PartFilter) : Part!

    """
    查询部件版本详情
    """
    partVersion(name: ID!, options: String, filter: PartVersionFilter) : PartVersion!

    """
    导出部件版本详情
    """
    exportPartVersion(name: ID!, options: String, filter: PartVersionFilter) : PartVersion!
}

type Mutation {
    """
    创建部件。创建后将包括唯一的部件版本
    """
    createPart(
        # 类型
        kind: String
        # 显示名
        text: String
        # 描述
        description: String
        # 标签
        tags: String
        # 扩展属性，JSON格式
        attributes: String
        # 应用信息
        client: ClientInput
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
        name: ID!
        # 显示名
        text: String
        # 描述
        description: String
        # 标签
        tags: String
        # 扩展属性，JSON格式
        attributes: String
        # 应用信息
        client: ClientInput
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
        name: ID!
        # 过滤器
        filter: PartFilter
    ) : Part!

    """
    复制部件
    """
    clonePart(
        # 被复制部件标识
        name: ID!
        # 显示名
        text: String
        # 扩展属性，JSON格式
        attributes: String
        # 复制深度
        # @description("可选，shallow（默认）、deep")
        depth: String
        # 应用信息
        client: ClientInput
        # 车间信息
        workshop: WorkshopInput
        # 过滤器
        filter: PartFilter
    ) : Part!

    """
    克隆部件版本
    """
    createPartVersion(
        # 源版本标识
        name: ID!
        # 过滤器
        filter: PartVersionFilter
    ): PartVersion!

    """
    更新部件版本
    @description("可更新源代码、插槽、依赖中的一个或多个")
    """
    updatePartVersion(
        # 组件版本标识
        name: ID!
        # 要更新的源代码
        sources: [ PartSourceInput! ]
        # 要更新的插槽
        slots: [ PartSlotInput! ]
        # 要更新的依赖
        dependencies: [ DependencyInput! ]
        # 增量更新（默认：true），仅对 sources 有效，不删除不存在的 source
        incremental: Boolean
        # 强制更新（默认：false），跳过不兼容检测
        force: Boolean
        # 过滤器
        filter: PartVersionFilter
    ) : PartVersion!

    """
    导入部件版本
    """
    importPartVersion(
        # 组件版本标识
        # 要更新的源代码
        sources: [ PartSourceInput! ]
        # 过滤器
        filter: PartVersionFilter
    ) : PartVersion!

    """
    删除部件版本，当最后一个版本删除后，该部件被删除
    """
    deletePartVersion(
        # 组件版本标识
        name: ID!
        # 过滤器
        # @description("用于DataFilter数据权限控制")
        filter: PartVersionFilter
    ): PartVersion!

    """
    给部件版本增加或删除补丁
    """
    patchPartVersion(
        # 组件版本标识
        name: ID!
        # 补丁列表，delete表示删除
        patches: [ PartSourcePatchInput! ]
        # 过滤器
        filter: PartVersionFilter
    ) : PartVersion!

}

"""
产线配置
"""
type AssembleConfiguration {
    # 产线支持 AssembleAPI 版本
    apiVersion: Int
    # 产线支持的部件类型
    partKinds: [ AssemblePartKind! ]
}

"""
产线部件类型
"""
type AssemblePartKind {
    # 枚举：QCanvas、QWorkflow、QSurvey、QFunction
    name: ID!
    # 人读名称
    text: String
    # 支持的功能列表，枚举
    #   versions: 支持多版本
    #   commits: 支持变更历史（暂未定义）
    #   patches: 支持补丁方式更新
    #   oauth_client: 该部件类型需要关联 oauth 应用
    features: [ String! ]
}

"""
用户
"""
type AssembleUser {
    # 用户账号
    openid: String!
    # 显示名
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
OAuth 应用信息
"""
type Client {
    # client_id
    name: ID!
    # 中文名
    text: String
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
    # 创建时间戳，精确到毫秒
    created: Timestamp
    # 更新时间戳，精确到毫秒
    updated: Timestamp
    # 扩展属性，JSON格式
    attributes: String
    # OAuth 应用信息，可选
    client: Client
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
    # 创建时间戳，精确到毫秒
    created: Timestamp
    # 更新时间戳，精确到毫秒
    updated: Timestamp
    # 源代码列表
    sources: [ PartSource! ]
    # 根部件项，描述部件版本自身
    item: PartItem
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
    # 该部件项的插槽
    slots: [ PartSlot! ]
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
    # 补丁列表
    patches: [ PartSourcePatch! ]
    # 更新时间戳，精确到毫秒
    updated: Timestamp
}

"""
一次手工操作
"""
type PartSourcePatch {
    # 机读标识
    name: ID!
    # 操作内容
    text: String
    # 操作人
    operator: AssembleUser
    # 创建时间戳，精确到毫秒
    created: Timestamp
    # 更新时间戳，精确到毫秒
    updated: Timestamp
    # 删除时间戳，精确到毫秒
    deleted: Timestamp
    # 原子操作列表
    ops: [ PartSourcePatchOp! ]!
}

"""
一次原子操作
"""
type PartSourcePatchOp {
    # 操作名
    # @description("add, remove, replace, move, copy")
    op: String!
    # 对象位置查询
    # @description("语法参考：https://github.com/ketanyun/docs/wiki/QPatch")
    # @description("add: 在 path 处增加一个值，path需选中唯一节点")
    # @description("remove: 删除 path 选中的所有值")
    # @description("replace: 替换 path 选中的指，等价于 remove(path) & add(path, value)")
    # @description("move: 将 from 移动到 path，等价于 add(path, value=remove(from))")
    # @description("copy: 将 from 复制到 path，等价于 add(path, value=select(from))")
    path: String!
    # 操作位置，仅对 add（和隐含 add 的 move/copy）有效，不设置时要求 path 不存在。
    # @description("after, before, child")
    pos: String
    # 操作对象
    # @description("JSON格式；在某些情况下如果类型和要操作位置的类型不匹配，产生 type_mismatch 错误")
    value: String
    # 仅当 move/copy 必须
    from: String
}

"""
部件链接
"""
type PartAction {
    # 链接类型
    # @description("open（默认）、design、configure")
    kind: String
    # 文字描述
    text: String
    # 链接地址
    uri: String
}

"""
部件插槽
"""
type PartSlot {
    # 插槽标识
    name: ID!
    # 插槽类型
    # @description("link")
    kind: String
    # 文字描述
    text: String
    # 插槽取值
    # @description("因插槽类型而异；支持变量，格式 ${VAR}，变量内容需根据实际环境从网关按 label=assemble 读取")
    value: String
}

"""
依赖
"""
type Dependency {
    # 机读标识，用于更新
    name: ID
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
OAuth 应用信息
"""
input ClientInput {
    # client_id
    name: ID!
    # 中文名
    text: String
}

"""
组件依赖输入
"""
input DependencyInput {
    # 机读标识，用于更新
    name: ID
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
    # 更新时间戳，精确到毫秒
    updated: Timestamp
    # 是否删除，仅用于增量模式，默认 false
    delete: Boolean
}

"""
部件源码补丁输入
"""
input PartSourcePatchInput {
    # 机读标识，用于删除
    name: ID
    # 被补丁的源代码标识
    source: String
    # 操作内容
    text: String
    # 原子操作列表
    ops: [ PartSourcePatchOpInput! ]
    # 是否删除，默认 false
    delete: Boolean
}

"""
一次原子操作输入
"""
input PartSourcePatchOpInput {
    # 操作名
    # @description("add, remove, replace, move, copy")
    op: String!
    # 操作内容，人读
    text: String
    # 对象位置查询
    # @description("语法参考：https://github.com/ketanyun/docs/wiki/QPatch")
    path: String!
    # 操作位置，仅对 add 有效，不设置时要求 path 不存在。
    # @description("after, before, child")
    pos: String
    # 操作对象
    # @description("JSON格式；在某些情况下如果类型和要操作位置的类型不匹配，产生 type_mismatch 错误")
    value: String
    # 仅当 move/copy 必须
    from: String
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
部件插槽输入
"""
input PartSlotInput {
    # 插槽标识
    name: ID
    # 插槽类型
    # @description("link")
    kind: String
    # 文字描述
    text: String
    # 插槽取值
    # @description("因插槽类型而异；支持变量，格式 ${VAR}，变量内容需根据实际环境从网关按 label=assemble 读取")
    value: String
}


"""
部件过滤器
"""
input PartFilter {
    # 数据过滤器
    # @description("用于 DataFilter 数据权限控制，目前仅支持按 workshop 过滤")
    data: StringFilter
    # 按主管部门过滤
    dept: StringFilter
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
    # 按主管部门过滤
    dept: StringFilter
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

# 长整型时间戳，精确到毫秒
scalar Timestamp
```