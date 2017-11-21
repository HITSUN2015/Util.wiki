##Registry

interface：

	public interface SingletonBeanRegistry {
		void registerSingleton(String beanName, Object singletonObject);
		Object getSingleton(String beanName);
		boolean containsSingleton(String beanName);
		String[] getSingletonNames();
		int getSingletonCount();
		Object getSingletonMutex();
	}

implement：

	protected final Log logger = LogFactory.getLog(getClass());
	//Object对象 有 getClass()方法

	private final Set<String> singletonsCurrentlyInCreation =
		Collections.newSetFromMap(new ConcurrentHashMap<>(16));	
	//Collections.newSetFromMap()让set集合 具有其他集合的特性：Concurrent
	//newSetFromMap内部实现会维护一个map，以后想有类似功能 也可以如此实现

	private final Map<String, Object> singletonObjects = new ConcurrentHashMap<>(256);

	private final Map<String, ObjectFactory<?>> singletonFactories = new HashMap<>(16);

	private final Map<String, Object> earlySingletonObjects = new HashMap<>(16);

	protected void addSingleton(String beanName, Object singletonObject) {
		synchronized (this.singletonObjects) {
			this.singletonObjects.put(beanName, singletonObject);
			this.singletonFactories.remove(beanName);
			this.earlySingletonObjects.remove(beanName);
			this.registeredSingletons.add(beanName);
		}
	}
	//有人说这是 三级缓存，也有人说 是 类似状态转移，可见，多级缓存和 状态转移 应该是一回事。
	//这里，我没太分析明白 single 和 其他俩的本质关系
	//但是我知道 single 最主要 他是concurrent实现，其他两个是普通的hash，然后对这一组状态、或者缓存操作时，锁住concurrent 应该是一个套路，没总结出来。。。
	//也有一种说法 只是 用这个 当锁用。。。
	在FactoryBeanRegistrySupport里有如下代码，我认为 应该放在这个类里，感觉是把锁 给所有孩子用
	/**
	 * Exposes the singleton mutex to subclasses and external collaborators.
	 * <p>Subclasses should synchronize on the given Object if they perform
	 * any sort of extended singleton creation phase. In particular, subclasses
	 * should <i>not</i> have their own mutexes involved in singleton creation,
	 * to avoid the potential for deadlocks in lazy-init situations.
	 */
	public final Object getSingletonMutex() {
		return this.singletonObjects;
	}
	
	
	private Set<Exception> suppressedExceptions;
	/**
	 * Register an Exception that happened to get suppressed during the creation of a
	 * singleton bean instance, e.g. a temporary circular reference resolution problem.
	 * @param ex the Exception to register
	 */
	protected void onSuppressedException(Exception ex) {
		synchronized (this.singletonObjects) {
			if (this.suppressedExceptions != null) {
				this.suppressedExceptions.add(ex);
			}
		}
	}
	//这里 存储了 实例创建过程中的 exception 用来 解决 某些方法 没有 异常抛出的 问题
	//所以 整个 singleton生命周期 要维护 这个set的 初始化、赋值、回初始态的流程
	//其中这个类：BeanCreationException
	//实现了 addRelatedCause 方法
	//public void addRelatedCause(Throwable ex) {
	//	if (this.relatedCauses == null) {
	//		this.relatedCauses = new LinkedList<>();
	//	}
	//	this.relatedCauses.add(ex);
	//}
	
	//这个类还有 一些 public 的 关于 dependentBean 的方法 感觉没有接口，但是是 子类的共有方法，好像是后加进去的那。。。另外 ，可能 不需要 该接口的 多态调用，所以 没有声明该接口？
	