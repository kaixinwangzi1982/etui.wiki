房源上架
接口说明
系统新上架房源，将调用e推平台提供的上架接口，将此房源的接口访问地址推送给e推平台，平台通过这个地址，加上token参数来获取此房源的详细信息。
接口地址
系统会发送这个地址到e推接口中。
接口方式
http post/get
接口参数
 token：固定值 eeetui
返回结果示例
[{"priceCompany":"","hall":"1","remark":"","yeZhuXingTai":"","villaType":"多层","unitPrice":"","currentFloor":"2","type":"1","undergroundArea":"","toward":"南北","totalFloor":"2","description":"精装修，低楼层，家具家电齐全","house_picture":"[{\"name\":\"http://wx.jcfyht.cc/Contract/swfupload/files/efbdeb4ce0c544feb497fe70034184fe.jpg\",\"pic_order\":\"1523176349076\",\"category\":\"fy\",\"cover\":\"yes\"},{\"name\":\"http://wx.jcfyht.cc/Contract/swfupload/files/5d194f9bf4934062bb2d00f3089a93d7.jpg\",\"pic_order\":\"1523176017284\",\"category\":\"fy\",\"cover\":\"no\"},{\"name\":\"http://wx.jcfyht.cc/Contract/swfupload/files/54b49664297e449ea7172a1dd365e674.jpg\",\"pic_order\":\"1523176014007\",\"category\":\"fy\",\"cover\":\"no\"},{\"name\":\"http://wx.jcfyht.cc/Contract/swfupload/files/ecbc8b614b7b48e8ab3d7e8b5fa0268f.jpg\",\"pic_order\":\"1523176010535\",\"category\":\"fy\",\"cover\":\"no\"},{\"name\":\"http://wx.jcfyht.cc/Contract/swfupload/files/3cb9f24628594d408f42ecf8387af291.jpg\",\"pic_order\":\"1523175996151\",\"category\":\"hxt\",\"cover\":\"no\"}]","gardenArea":"","trafficInfo":"","commissionauto":"","facadeType":"","businessType":"","faicilities":"","buildingvalue":"","code":"58","kitchen":"1","buildYear":"","housenumber":"6","officeLevel":"","fitment":"精装","districtName":"门头沟","category":"1","price":"3000","fuWuJieShao":"","propFee":"","officeType":"","payType":"","communityName":"山美庭","room":"3","propertyPrice":"","liveArea":"","propertyRight":"村证（可更名）","rentType":"","title":"山美庭","toilet":"1","unittype":"","balcony":"","xiaoQuPeiTao":"","buildingtype":"","zhouBianPeiTao":"","unit":"","shopType":"私盘","propertyType":"","areaName":"军庄","buildArea":"112","businessStatus":""}]
 

房源下架
接口说明
系统新下架房源，将调用e推平台提供的下架接口，将此房源的id、token及房源类型发送给e推平台, e推平台根据情况下架即可。
接口地址
Http://api.bjetui.com/jcfy/deleteHouse.html?code=532&type=1&token=eetui
接口方式
http post/get
接口参数
 id:房源id
type:房源类型（1出售2出租）
token：固定值 eeetui
返回结果示例
无返回值


房源同步价格
接口说明
系统修改房源，将调用e推平台提供的下架接口，将此房源的id、token及房源类型发送给e推平台, e推平台根据情况同步端口里的房源价格。
接口地址
Http://api.bjetui.com/jcfy/syncHousePrice.html?code=532&type=1&token=eetui&price=
接口方式
http post/get
接口参数
 id:房源id
type:房源类型（1出售2出租）
token：固定值 eeetui
返回结果示例
无返回值




