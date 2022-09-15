# Class
> ## [LinkPad](https://github.com/KradNosnatef/EnhancedRadioDatalink/wiki/Class:LinkPad)
> ## [OnlineGroupController](https://github.com/KradNosnatef/EnhancedRadioDatalink/wiki/Class:OnlineGroupController)
# Struct
> ## RangeReference
> 用于定义数据链实例的控制权的结构体
> + 参数定义:  
>     + number:range
>         > 枚举数值，填1说明控制权属于某一阵营，填2说明控制权属于某一组群
>     + any:reference
>         > 这一字段的含义受range影响而不同，当range==1时这一字段应当是enum [coalition](https://wiki.hoggitworld.com/view/DCS_singleton_coalition).side（参考值：coalition.side["RED"] or coalition.side["BLUE"]），当range==2时这一字段应当是Simulator Scripting Engine 的 [Group](https://wiki.hoggitworld.com/view/DCS_Class_Group) 对象
> ## ReconCapability
> 在声明区域侦查能力时需要用到的结构体
> + 参数定义:
>     + number:distance
>         > 能探测到多远的目标？
>     + number:radius
>         > 一次探测能探测以探测点为中心，多大半径内的范围？