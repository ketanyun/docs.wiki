# Abstract/概述
* 定义泛问卷应用，目前包括 `考试(exam)` `签到(checkin)` 两类  

# QSurvey 定义

* [完整定义](https://github.com/ketanyun/docs/blob/main/src/main/resources/crd/QSurvey.yaml) 
* 摘要：

```yaml
apiVersion: enum("ketanyun.cn/v1alpha1")
kind: enum("QSurvey")
metadata:
  name: str()
  namespace: str(required=False)
  labels:
    # 指定处理 QSurvey 资源的 Bootstrap 服务 
    service: enum("answer")
spec:
  designer:
    name: enum("SurveyDesigner")
    version: str(required=False)
  content:
    kind: enum("Exam", "Survey", "CheckIn")
    name: str()  # 机读标识
    text: str()  # 标题
    description: str(required=False)

    # 多视图设置，尚无需支持。参考：https://github.com/infoplus/docs/wiki/ViewPage
    views: # list()
      - name: str()
        text: str(required=False)
        renders:
          - name: str()   # 控件ID（字段名），Content 内唯一
            # 控件类型 
            kind: >
              enum( "Option", "CheckList", "Select", "PictureOption", "PictureCheckList",
                "Edit", "TextArea", "EditList",
                "HorizontalRule", "PageBreak", "SectionBreak",
                "File" )
            text: str()                       # 正文
            description: str(required=False)
            explained: str(required=False)    # 解析
            required: bool()                  # 必填
            indexing: bool(requrired=False)   # 显示序号
            ## 评分规则
            # Exactly: 全对得分（填空、简答、单选、多选）
            # Contain: 包含得分（填空、简答）
            # EachExactly：每个选项单独计分（单选、多选、多填）
            # EachContain：每个选项单独计分（多选、多填）
            scoring: enum("Exactly", "Contain", "EachExactly", "EachContain")
            items:
              - name: str() # 值ID，对于选择题随机生成，填空题（含多项）不需要
                text: str() # 显示值
                external: bool(required=False) # 可补充填写
                answer:
                  correct: bool()
                  text: str(required=False)    # 填空答案
                  score: int(required=False)

    # 批次设置
    batches:
      - name: str()
        startTime:  # 第一个人可以答题的时间
          date: str(required=False)  # "2021-03-12"
          time: int(required=False)  # 到当天凌晨的秒数
        dueTime:    # 第一个人可以交卷的时间
          date: str(required=False)
          time: int(required=False)
        limitTime:    # 最后一个人可以交卷的时间
          date: str(required=False)
          time: int(required=False)
        repeat:
          strategy: enum("None", "Day", "Week", "Month")

    # 填写限制
    limits:
      maxTime: int(required=False)  # 秒数，单次填写最大允许时间
      maxIdle: int(required=False)  # 秒数，多久不操作自动提交
      maxBlur: int(required=False)  # 次数，最多允许的切屏（失去焦点）次数
      maxFill: int(required=False)  # 次数，每批次每人最多允许填写次数，默认=1

    # 抽题
    selection:
      enable: bool()    # 是否启用"抽题"
      rules:
        - range: str()  # 格式举例："10-20"，从多少题到多少题
          select: int() # 选取几道
          strategy: enum("Random")   # 选取策略

    # 事件
    events:
      done: # 提交后事件
        commands:
          - kind: enum("Transcript", "Prompt", "Navigate")  # 成绩单、提示语、跳转
            text: str(required=False) # 提示内容
            uri: str(required=False)  # 转跳URL

    # 成绩单设置
    transcript:
      score: bool()   # 显示总分，默认false
      answer: bool()  # 显示答案，默认false
      reviews:
        - range: str()  # 形如 "80-100"
          text: str()   # 评语内容

    # 入口 
    entries:
    - name: str()
      uri: str()
      screens: enum("desktop", "mobile", "wechat", "wechat_pc", "ios", "android") 
      # 用户范围，参考[UserFilter](https://github.com/infoplus/docs/wiki/UserFilter)
      userFilters: array()

```