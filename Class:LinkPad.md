# Function
> ## LinkPad.New
> linkPad = LinkPad.New(rangeReference, groupNameWaitForPlayerToEnter)
> > 用于创建一个数据链实例
> + 返回
>    + LinkPad linkPad
>        > 创建的数据链实例索引
> + 参数定义
>    + [RangeReference](https://github.com/KradNosnatef/EnhancedRadioDatalink/wiki#rangereference) rangeReference
>        > 详见结构体RangeReference
>    + string groupNameWaitForPlayerToEnter
>        > 当且仅当你欲创建的这个数据链实例从属于一个组群，这个组群需要玩家在“选择角色”中操作选中才能出生时，你需要填写这个字段
> ## LinkPad.public.insertOnlineGroupController
> > linkPad.public:insertOnlineGroupController(self, onlineGroupController)
> 用于将一个刚创建的、尚未移交给任何组群控制的在链群组控制器移交给本数据链实例
> + 参数定义
>    + [OnlineGroupController](https://github.com/KradNosnatef/EnhancedRadioDatalink/wiki/Class:OnlineGroupController) onlineGroupController
>        > 被移交给本数据链控制的在链群组控制器对象