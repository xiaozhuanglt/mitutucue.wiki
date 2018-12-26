# TMS改造一期1
## 包裹异常处理系分
---
### 一、异常单生成（APP 端）
**1.接口定义**

/tmsAPI/abnormal/createAbnormalOrder

**2.入参**

|字段名|字段类型|描述|是否必传|			
|:--:|:--:|:--:|:--:|							
|logisticsNo|String|物流单号|是|							
|abnormalType|int|异常原因（1 = 拒收 2 = 错发 3 = 漏发 4=二次配送）|否|	
|abnormalReason|String|自备注异常原因|否|
|picUrl|list<String>|上传回单图片地址URL|是|
|driverId|int|司机ID|是|

**3.出参**

|字段名|字段类型|描述|			
|:--:|:--:|:--:|						
|isSuccess|boolean|提交是否成功|
|exceptionReason|String|提交失败原因|

---
***表与基础表合并，只做参考***
**4. tms_abnormal_order 表结构（存储异常单信息）**

|字段名|字段类型|描述|												
|:--:|:--:|:--:|											
|id|int|主键id|												
|logistics_no|varchar|异常物流单号|									
|dispatch_order_code|varchar|配送单号|							
|abnormal_type|tinyint|异常类型（司机端标记的异常原因）|								
|abnormal_reason|varchar|自备注异常原因|								
|abnormal_time|datetime|异常单生成时间|								
|abnormal_item_id|int|异常单对应异常商品，关联tms_abnormal_item|		
|abnormal_PIC_id|int|异常单对应上传PIC地址URL，关联tms_abnormal_PIC|	
|order_status|tinyint|物流单状态（正常签收、部分签收、异常）|
|order_operation_status|tinyint|运单处理状态（1.未处理,2.寄回仓库（创建退货售后寄回），3.二次配送（重新创建派送任务）），4.线下处理并完结|
|send_back_entrepot_id|int|寄回仓库（关联仓库id）|
|deal_opinion|varchar|处理意见|
|create_time|datetime|创建时间|										
|update_time|datetime|更新时间|
|create_person|varchar|创建人|
|update_person|varchar|修改人|

**tms_abnormal_item**

|字段名|字段类型|描述|
|:--:|:--:|:--:|
|id|int|主键id|	
|abnormal_order_id|int|异常单id，关联tms_abnormal_order|
|sku_code|varchar|商品编码|
|sku_name|varchar|商品名称|
|dispatch_num|int|派送数量|
|sign_num|int|已签收数量|
|not_sign_num|int|未签收数量|
|create_time|datetime|创建时间|
|update_time|datetime|更新时间|
|create_person|varchar|创建人|
|update_person|varchar|修改人|

**tms_abnormal_PIC**

|字段名|字段类型|描述|
|:--:|:--:|:--:|
|id|int|主键id|	
|abnormal_order_id|int|异常单id，关联tms_abnormal_order|
|url|varchar|PIC上传路径|
|create_time|datetime|创建时间|
|update_time|datetime|更新时间|
|create_person|varchar|创建人|
|update_person|varchar|修改人|

**tms_abnormal_operation**
|字段名|字段类型|描述|
|:--:|:--:|:--:|
|id|int|主键id|	
---

**5. 部分签收**

部分签收属于正常签收，有正常签收做判断，后端调用生成异常单方法做数据保存

---

###二、异常单查询（PC端）
**1.接口定义**

/tmsAPI/abnormal/getAbnormalOrder

**2.入参**

|字段名|字段类型|描述|是否必传|			
|:--:|:--:|:--:|:--:|							
|logisticsNo|String|物流单号|否|	
|tradeNo|String|第三方单号|否|
|orderStatus|int|单据状态（0：已取消，1：异常）|否|
|operateStatus|int|异常单处理状态，0：已处理，1：未处理|否|
|mangeId|int|管理员ID|是|

**3.出参**

|字段名|字段类型|描述|			
|:--:|:--:|:--:|						
|operateTime|string|异常单创建时间|
|logisticsNo|String|物流单号|
|carrierName|String|承运商|
|tradeNo|String|第三方订单号|
|orderStatus|String|单据状态|
|abnormalType|String|异常类型|
|operateStatus|String|处理状态|
|sendBackEntrepot|String|寄回仓库|
|dealOpinion|String|备注（处理意见）|

###三、异常单处理（PC端）
**1.接口定义**

/tmsAPI/abnormal/operateAbnormalOrder

**2.入参**

|字段名|字段类型|描述|是否必传|			
|:--:|:--:|:--:|:--:|
|logisticsNo|String|物流单号|是|	
|dealOpinion|String|处理意见|是|
|operateType|int|处理类型（1.寄回仓库（创建退货售后寄回），2.二次配送（重新创建派送任务）），3.线下处理并完结）|是|
|sendBackEntrepotId|int|寄回仓库Id|否|	

###四、异常单查询（APP）
**1.接口定义**

/appTmsAPI/abnormal/getAbnormalOrder

**2.入参**

|字段名|字段类型|描述|是否必填|
|:--:|:--:|:--:|:--:|
|driverId|int|司机ID|是|

**3.出参(集合)**

|字段名|字段类型|描述|
|:--:|:--:|:--:|
|logisticsNo|String|物流单号|
|recieverName|String|联系人姓名|
|recieverMobile|String|联系人电话|
|storeName|String|店铺名称|
|address|String|收货地址|
|weight|String|总重量|
|volume|String|总体积|
|abnormalReason|String|异常原因|

---

###五、异常单详情查询（APP）
**1.接口定义**

/appTmsAPI/abnormal/getAbnormalOrderDetail

**2.入参**

|字段名|字段类型|描述|是否必填|
|:--:|:--:|:--:|:--:|
|logisticsNo|String|物流单号|是|

**3.出参（商品部分为集合）**

|字段名|字段类型|描述|
|:--:|:--:|:--:|
|logisticsNo|String|物流单号|
|recieverName|String|联系人姓名|
|recieverMobile|String|联系人电话|
|storeName|String|店铺名称|
|address|String|收货地址|
|weight|String|总重量|
|volume|String|总体积|
|abnormalReason|String|异常原因|
|originLogisticsNo|String|原物流单号|
|deliveryPointName|String|配送站点|
|sku_code|varchar|商品编码|
|sku_name|varchar|商品名称|
|dispatch_num|int|派送数量|


###六、售后
**售后物流单 从售后接受推送消息，处理流程与正向流程一样滴滴滴**