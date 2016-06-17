Web API + RIA（富互联网应用）：Web API专注于提供业务服务，RIA专注于用户界面和交互设计

# 密等性(Idempotence)
## 概念

* (HTTP/1.1):

		Methods can also have the property of "idempotence" in that (aside from error or expiration issues) the side-effects of N > 0 identical requests is the same as for a single request.

* my word:

		多次请求，效果一样

## 作用
	和分布式事务相比，幂等设计的优势在于它的轻量级，容易适应异构环境，以及性能和可用性方面。在某些性能要求比较高的应用，幂等设计往往是唯一的选择