# General Function<br>
## New<br>
> onlineGroupController = OnlineGroupController.New(onlineGroup)<br>
> > 用于创建一个在链群组控制器实例<br>
> + 返回<br>
>    + OnlineGroupController onlineGroupController<br>
>        > 创建的在链群组控制器实例<br>
> + 参数定义<br>
>    + [Group](https://wiki.hoggitworld.com/view/DCS_Class_Group) onlineGroup<br>
>        > 希望在其上创建在链群组控制器的群组对象<br>
# Init Function<br>
## initAreaRecon 区域侦查<br>
> onlineGroupController.public:initAreaRecon(reconCapability)<br>
> > 声明组群有区域侦查能力<br>
> + 命令行为说明<br>
>    + 当数据链控制者下达这一能力对应的指令时，组群将围绕SPI附近一定范围进行区域侦查，侦查到的目标将被上行至数据链的主菜单下的侦查目标选择菜单，玩家可以在这个菜单中选择一个目标来将其设置为SPI数据源<br>
> + 参数定义<br>
>    + [ReconCapability](https://github.com/KradNosnatef/EnhancedRadioDatalink/wiki#reconcapability) reconCapability<br>
>        > 侦查能力参数<br>
## initLaserSpotting 激光照射<br>
> onlineGroupController.public:initLaserSpotting(distanceLimitation, laserCode, overHeatedTime)<br>
> > 声明组群可以进行激光照射，这个能力的声明不依赖于群组单位装备了激光指示器<br>
> + 命令行为说明<br>
>    + 当数据链控制者下达这一能力对应的指令时，群组中的当前长机会试图向SPI发射一束激光束，直到因各种原因无法继续照射SPI为止，数据链控制者可以通过同一个能力的选项卡手动关闭照射<br>
> + 参数定义<br>
>    + (Optional) number distanceLimitation<br>
>        > 激光器照射的距离限制，单位米，缺省值40000<br>
>    + (Optional) number laserCode<br>
>        > 激光编码，必须为1111到1688的整数（含边界），缺省值1688<br>
>    + (Optional) number overHeatedTime<br>
>        > 激光过热时间（秒），激光连续照射达到这个时间就会停止，缺省值60<br>
## initHighAltitudeHorizontalBombing 高空水平定点轰炸<br>
> onlineGroupController.public:initHighAltitudeHorizontalBombing(bombingParams)<br>
> > 声明组群可以进行高空水平定点轰炸，这个能力的声明依赖于群组可以设置“执行任务-轰炸”，如：群组的任务主类型是“对地攻击”或“精确打击”<br>
> + 命令行为说明<br>
>    + 当数据链控制者下达这一能力对应的指令时，群组会试图向下达命令时刻的SPI位置进行一次高空水平轰炸（意即：不能攻击动目标）<br>
> + 参数定义<br>
>    + (Optional) table bombingParams<br>
>        > 点击[这里](https://wiki.hoggitworld.com/view/DCS_task_bombing)查看此table的字段定义，本参数只保留了<br>
>        > + weaponType = nil<br>
>        > + expend = AI.Task.WeaponExpend["ONE"]<br>
>        > + groupAttack = false<br>
>        > + altitude = mist.utils.feetToMeters(30000)<br>
>        > + altitudeEnabled = true<br>
>        > 这几个字段可以填写，等于号右边是缺省值<br>
## initArtilleryShelling 炮击（地面单位或舰船使用）<br>
> onlineGroupController.public:initArtilleryShelling(shellingParams)<br>
> > 声明组群可以进行炮击，这个能力的声明依赖于组群是具有炮击能力的地面群组或舰队群组<br>
> + 命令行为说明<br>
>    + 当数据链控制者下达这一能力对应的指令时，群组会试图向下达命令时刻的SPI位置进行一轮炮击（意即：不能攻击动目标）<br>
> + 参数定义<br>
>    + (Optional) table shellingParams<br>
>        > 点击[这里](https://wiki.hoggitworld.com/view/DCS_task_fireAtPoint)查看此table的字段定义，本参数只保留了<br>
>        > + weaponType = nil<br>
>        > + expendQty = 1<br>
>        > 这几个字段可以填写，等于号右边是缺省值<br>
## initSearchAndHunting 近距离搜索和猎歼<br>
> onlineGroupController.public:initSearchAndHunting(zoneRadius)<br>
> > 声明组群可以进行近距离搜索和猎歼，这个能力的声明依赖于群组的任务主类型是“近距离空中支援”，此外，如果不想让群组无视指挥自行作战的话，编辑器创建群组、设置任务主类型后应该在航路点动作列表里删除系统自动填入的“近距离空中支援”这一航路点动作，这一能力的行使对群组的感知能力有要求，例如：不具备对地光电观察设备的组群可能会因找不到任何目标而无法进攻<br>
> + 命令行为说明<br>
>    + 当数据链控制者下达这一能力对应的指令时，群组会试图歼灭SPI附近一个小范围里的目标<br>
> + 参数定义<br>
>    + (Optional) number zoneRadius<br>
>        > 围绕SPI搜索猎歼的半径，单位米，缺省值800<br>