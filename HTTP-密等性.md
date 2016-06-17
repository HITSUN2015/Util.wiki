Web API + RIA（富互联网应用）：Web API专注于提供业务服务，RIA专注于用户界面和交互设计

# 密等性(Idempotence)
## 概念

* (HTTP/1.1):

		Methods can also have the property of "idempotence" in that (aside from error or expiration issues) the side-effects of N > 0 identical requests is the same as for a single request.

* my word:

		多次请求，效果一样