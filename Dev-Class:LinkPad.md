# General Function<br>
## New<br>
> linkPad = LinkPad.New(rangeReference, groupNameWaitForPlayerToEnter)<br>
> > 用于创建一个数据链实例<br>
> + 返回<br>
>    + LinkPad linkPad<br>
>        > 创建的数据链实例索引<br>
> + 参数定义<br>
>    + [RangeReference](https://github.com/KradNosnatef/EnhancedRadioDatalink/wiki#rangereference) rangeReference<br>
>        > 详见结构体RangeReference<br>
>    + string groupNameWaitForPlayerToEnter<br>
>        > 当且仅当你欲创建的这个数据链实例从属于一个组群，这个组群需要玩家在“选择角色”中操作选中才能出生时，你需要填写这个字段<br>
## insertOnlineGroupController 移交控制权<br>
> linkPad.public:insertOnlineGroupController(onlineGroupController)<br>
> > 用于将一个刚创建的、尚未移交给任何组群控制的在链群组控制器移交给本数据链实例<br>
> + 参数定义<br>
>    + [OnlineGroupController](https://github.com/KradNosnatef/EnhancedRadioDatalink/wiki/Class:OnlineGroupController) onlineGroupController<br>
>        > 被移交给本数据链控制的在链群组控制器对象<br>