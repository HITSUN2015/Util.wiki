不好再123上直接写 在这里梳理下

|页面|jsp|功能|类|父类|持有Service|主要方法|细节|
|---|---|---|---|---|---|---|---|
||||AfterSaleController|TemplateFilterSetController|AfterSaleService|insert|
|||||||list|
|||||||addToBlackList|
|||||||queryList|
|新增售后单|addaftersale|查询左侧列表|OrderSearchController|TemplateFilterSetController|OrderService，TemplatePlainService|queryOrderByQuickFilter|v_sale_order
|新增售后单||点击左侧列表一项|AfterSaleDetailController|TemplateController|AfterSaleDetailService|queryWithSku
|||||||staticticsCustomer|根据buyer_nick查询，after_sale_type(2,3),receive_send_type(1)都啥意思
|新增后单||选了左面+点号生成SKU列表|SaleOrderDetailController|TemplateController|templateService|query|decode=>true v_sale_order_detail
|新增后单||点击保存|AfterSaleController|TemplateFilterSetController|afterSaleService|insert|前台传入子对象，后台封装
|售后单处理|aftersale|查询|||queryList|
|付款单|paybill|查询|PayBillController|TemplateFilterSetController|payBillService|QueryList
||其他功能未实现
|收款单|receivebill|进入页面有前台bug|ReceiveBillController|TemplateFilterSetController|receiveBillService|queryList|搜索有bug





Egenie常用工具
Map<String, Object> params = WebHelper.parseParam(body)
StringUtils.isBlank()
WebHelper.parseJsonBody(json,需要decode，null值就忽略该字段《null就忽略该key》)实现：map = new com.fasterxml.jackson.databind.ObjectMapper().readValue(body, Map.class);
FilterSetHelper.query4Page(service,tenantId,userId,params<查询条件>，COLUMNS《v as》，voObject，this)
(value instanceof Timestamp) {
                    entry.setValue(DateHelper.getTimePrecSec((Timestamp) value))

CommonVoHelper.transform(getEntityName(), List<Map<String, Object>>)//将List<Map>转为List<CommonVo>
CommonVo[] orderArr = new CommonVo[orderVos.size()];
Translator.translate(CommonVo[])
SecurityUtil.blur
String.format() %[argument_index$][flags][width][.precision]conversion
CommonVoHelper.retransform()List<CommonVo>转为List<Map>
BigDecimal.intValue()
this.getService().getBaseService()
                    .findByIds(fetchUserId(), null, false, Identities.of(BaseTableConstants.BASE_SKU, skuMap.keySet()), fetchTenantId());

trs[i].style.display = "none"; //这里获取的trs[i]是DOM对象而不是jQuery对象，因此不能直接使用hide()方法
jQuery("#" + frameId).contents().find(listGrid)
n.fn.init {context: document, selector: "#505"}
 $.getScript(url_base_js, function (data, textStatus, jqXHR) {
if (confirm('确定将该订单中的客户加入黑名单吗？'))