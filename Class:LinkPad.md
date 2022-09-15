# Function
> ## LinkPad LinkPad.New(RangeReference rangeReference, string groupNameWaitForPlayerToEnter)
> 用于创建一个数据链实例
> + 返回
>    > 创建的数据链实例索引
> + 参数定义
>    + rangeReference
>        > 详见结构体RangeReference
>    + groupNameWaitForPlayerToEnter
>        > 当且仅当你欲创建的这个数据链实例从属于一个组群，这个组群需要玩家在“选择角色”中操作选中才能出生时，你需要填写这个字段
> ## nil LinkPad.public.insertOnlineGroupController(Self self, OnlineGroupController onlineGroupController)
> 用于将一个刚创建的、尚未移交给任何组群控制的在链群组控制器移交给本数据链实例
> + 参数定义
>    + onlineGroupController
>        > 被移交给本数据链控制的[在链群组控制器](https://github.com/KradNosnatef/EnhancedRadioDatalink/wiki/Class:OnlineGroupController)对象