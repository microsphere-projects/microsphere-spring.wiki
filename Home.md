# Microsphere Spring - API Documentation

Welcome to the **Microsphere Spring** wiki! This documentation is auto-generated from the project source code and provides detailed information about each Java component.

## Project Information

- **Current Version:** `0.2.32-SNAPSHOT`
- **Java Compatibility:** Java 17, Java 21, Java 25
- **License:** Apache License 2.0
- **Repository:** [microsphere-projects/microsphere-spring](https://github.com/microsphere-projects/microsphere-spring)

## Modules

### microsphere-spring-context

**`io.microsphere.spring.beans`**

- 🔢 [BeanSource](io-microsphere-spring-beans-BeanSource) - Enum - Since 1.0.0
- 📦 [BeanUtils](io-microsphere-spring-beans-BeanUtils) - Class - Since 1.0.0
- 📦 [PropertyValuesUtils](io-microsphere-spring-beans-PropertyValuesUtils) - Class - Since 1.0.0

**`io.microsphere.spring.beans.factory`**

- 📦 [AbstractInjectionPointDependencyResolver](io-microsphere-spring-beans-factory-AbstractInjectionPointDependencyResolver) - Class - Since 1.0.0
- 🔌 [BeanDependencyResolver](io-microsphere-spring-beans-factory-BeanDependencyResolver) - Interface - Since 1.0.0
- 📦 [BeanFactoryUtils](io-microsphere-spring-beans-factory-BeanFactoryUtils) - Class - Since 1.0.0
- 📦 [BeanMethodInjectionPointDependencyResolver](io-microsphere-spring-beans-factory-BeanMethodInjectionPointDependencyResolver) - Class - Since 1.0.0
- 📦 [ConstructionInjectionPointDependencyResolver](io-microsphere-spring-beans-factory-ConstructionInjectionPointDependencyResolver) - Class - Since 1.0.0
- 📦 [DefaultBeanDependencyResolver](io-microsphere-spring-beans-factory-DefaultBeanDependencyResolver) - Class - Since 1.0.0
- 📦 [DelegatingFactoryBean](io-microsphere-spring-beans-factory-DelegatingFactoryBean) - Class - Since 1.0.0
- 📦 [Dependency](io-microsphere-spring-beans-factory-Dependency) - Class - Since 1.0.0
- 📦 [DependencyTreeWalker](io-microsphere-spring-beans-factory-DependencyTreeWalker) - Class - Since 1.0.0
- 🔌 [InjectionPointDependencyResolver](io-microsphere-spring-beans-factory-InjectionPointDependencyResolver) - Interface - Since 1.0.0
- 📦 [InjectionPointDependencyResolvers](io-microsphere-spring-beans-factory-InjectionPointDependencyResolvers) - Class - Since 1.0.0

**`io.microsphere.spring.beans.factory.annotation`**

- 📦 [AnnotatedInjectionBeanPostProcessor](io-microsphere-spring-beans-factory-annotation-AnnotatedInjectionBeanPostProcessor) - Class - Since 1.0.0
- 📦 [AnnotatedInjectionPointDependencyResolver](io-microsphere-spring-beans-factory-annotation-AnnotatedInjectionPointDependencyResolver) - Class - Since 1.0.0
- 📦 [AnnotationBeanDefinitionRegistryPostProcessor](io-microsphere-spring-beans-factory-annotation-AnnotationBeanDefinitionRegistryPostProcessor) - Class - Since 1.0.0
- 📦 [AutowiredInjectionPointDependencyResolver](io-microsphere-spring-beans-factory-annotation-AutowiredInjectionPointDependencyResolver) - Class - Since 1.0.0
- 📦 [ConfigurationBeanBindingPostProcessor](io-microsphere-spring-beans-factory-annotation-ConfigurationBeanBindingPostProcessor) - Class - Since 1.0.0
- 📦 [ConfigurationBeanBindingRegistrar](io-microsphere-spring-beans-factory-annotation-ConfigurationBeanBindingRegistrar) - Class - Since 1.0.0
- 📦 [ConfigurationBeanBindingsRegister](io-microsphere-spring-beans-factory-annotation-ConfigurationBeanBindingsRegister) - Class - Since 1.0.0
- 🏷️ [EnableConfigurationBeanBinding](io-microsphere-spring-beans-factory-annotation-EnableConfigurationBeanBinding) - Annotation - Since 1.0.0
- 🏷️ [EnableConfigurationBeanBindings](io-microsphere-spring-beans-factory-annotation-EnableConfigurationBeanBindings) - Annotation - Since 1.0.0
- 📦 [ResourceInjectionPointDependencyResolver](io-microsphere-spring-beans-factory-annotation-ResourceInjectionPointDependencyResolver) - Class - Since 1.0.0

**`io.microsphere.spring.beans.factory.config`**

- 📦 [BeanDefinitionUtils](io-microsphere-spring-beans-factory-config-BeanDefinitionUtils) - Class - Since 1.0.0
- 📦 [GenericBeanPostProcessorAdapter](io-microsphere-spring-beans-factory-config-GenericBeanPostProcessorAdapter) - Class - Since 1.0.0
- 📦 [NamedBeanHolderComparator](io-microsphere-spring-beans-factory-config-NamedBeanHolderComparator) - Class - Since 1.0.0

**`io.microsphere.spring.beans.factory.filter`**

- 📦 [ResolvableDependencyTypeFilter](io-microsphere-spring-beans-factory-filter-ResolvableDependencyTypeFilter) - Class - Since 1.0.0

**`io.microsphere.spring.beans.factory.support`**

- 🔌 [AutowireCandidateResolvingListener](io-microsphere-spring-beans-factory-support-AutowireCandidateResolvingListener) - Interface - Since 1.0.0
- 📦 [BeanRegistrar](io-microsphere-spring-beans-factory-support-BeanRegistrar) - Class - Since 1.0.0
- 📦 [CompositeAutowireCandidateResolvingListener](io-microsphere-spring-beans-factory-support-CompositeAutowireCandidateResolvingListener) - Class - Since 1.0.0
- 🔌 [ConfigurationBeanAliasGenerator](io-microsphere-spring-beans-factory-support-ConfigurationBeanAliasGenerator) - Interface - Since 1.0.0
- 📦 [DefaultConfigurationBeanAliasGenerator](io-microsphere-spring-beans-factory-support-DefaultConfigurationBeanAliasGenerator) - Class - Since 1.0.0
- 📦 [GenericBeanNameGenerator](io-microsphere-spring-beans-factory-support-GenericBeanNameGenerator) - Class - Since 1.0.0
- 📦 [HyphenAliasGenerator](io-microsphere-spring-beans-factory-support-HyphenAliasGenerator) - Class - Since 1.0.0
- 📦 [JoinAliasGenerator](io-microsphere-spring-beans-factory-support-JoinAliasGenerator) - Class - Since 1.0.0
- 📦 [ListenableAutowireCandidateResolver](io-microsphere-spring-beans-factory-support-ListenableAutowireCandidateResolver) - Class - Since 1.0.0
- 📦 [ListenableAutowireCandidateResolverInitializer](io-microsphere-spring-beans-factory-support-ListenableAutowireCandidateResolverInitializer) - Class - Since 1.0.0
- 📦 [LoggingAutowireCandidateResolvingListener](io-microsphere-spring-beans-factory-support-LoggingAutowireCandidateResolvingListener) - Class - Since 1.0.0
- 📦 [UnderScoreJoinAliasGenerator](io-microsphere-spring-beans-factory-support-UnderScoreJoinAliasGenerator) - Class - Since 1.0.0

**`io.microsphere.spring.cache`**

- 📦 [TTLContext](io-microsphere-spring-cache-TTLContext) - Class - Since 1.0.0

**`io.microsphere.spring.cache.annotation`**

- 🏷️ [EnableTTLCaching](io-microsphere-spring-cache-annotation-EnableTTLCaching) - Annotation - Since 1.0.0
- 🏷️ [TTLCachePut](io-microsphere-spring-cache-annotation-TTLCachePut) - Annotation - Since 1.0.0
- 🏷️ [TTLCacheable](io-microsphere-spring-cache-annotation-TTLCacheable) - Annotation - Since 1.0.0
- 📦 [TTLCachingConfiguration](io-microsphere-spring-cache-annotation-TTLCachingConfiguration) - Class - Since 1.0.0

**`io.microsphere.spring.cache.intereptor`**

- 📦 [TTLCacheResolver](io-microsphere-spring-cache-intereptor-TTLCacheResolver) - Class - Since 1.0.0

**`io.microsphere.spring.config`**

- 📦 [CollectingConfigurationPropertyListener](io-microsphere-spring-config-CollectingConfigurationPropertyListener) - Class - Since 1.0.0
- 📦 [ConfigurationPropertyRepository](io-microsphere-spring-config-ConfigurationPropertyRepository) - Class - Since 1.0.0

**`io.microsphere.spring.config.context.annotation`**

- 📦 [AnnotatedPropertySourceLoader](io-microsphere-spring-config-context-annotation-AnnotatedPropertySourceLoader) - Class - Since 1.0.0
- 🏷️ [DefaultPropertiesPropertySource](io-microsphere-spring-config-context-annotation-DefaultPropertiesPropertySource) - Annotation - Since 1.0.0
- 📦 [DefaultPropertiesPropertySourceLoader](io-microsphere-spring-config-context-annotation-DefaultPropertiesPropertySourceLoader) - Class - Since 1.0.0
- 🏷️ [DefaultPropertiesPropertySources](io-microsphere-spring-config-context-annotation-DefaultPropertiesPropertySources) - Annotation - Since 1.0.0
- 📦 [DefaultPropertiesPropertySourcesLoader](io-microsphere-spring-config-context-annotation-DefaultPropertiesPropertySourcesLoader) - Class - Since 1.0.0
- 🏷️ [PropertySourceExtension](io-microsphere-spring-config-context-annotation-PropertySourceExtension) - Annotation - Since 1.0.0
- 📦 [PropertySourceExtensionAttributes](io-microsphere-spring-config-context-annotation-PropertySourceExtensionAttributes) - Class - Since 1.0.0
- 📦 [PropertySourceExtensionLoader](io-microsphere-spring-config-context-annotation-PropertySourceExtensionLoader) - Class - Since 1.0.0
- 🏷️ [ResourcePropertySource](io-microsphere-spring-config-context-annotation-ResourcePropertySource) - Annotation - Since 1.0.0
- 📦 [ResourcePropertySourceLoader](io-microsphere-spring-config-context-annotation-ResourcePropertySourceLoader) - Class - Since 1.0.0
- 🏷️ [ResourcePropertySources](io-microsphere-spring-config-context-annotation-ResourcePropertySources) - Annotation - Since 1.0.0
- 📦 [ResourcePropertySourcesLoader](io-microsphere-spring-config-context-annotation-ResourcePropertySourcesLoader) - Class - Since 1.0.0

**`io.microsphere.spring.config.env`**

- 🔌 [EnvironmentEnabled](io-microsphere-spring-config-env-EnvironmentEnabled) - Interface - Since 1.0.0
- 📦 [ImmutableMapPropertySource](io-microsphere-spring-config-env-ImmutableMapPropertySource) - Class - Since 1.0.0

**`io.microsphere.spring.config.env.annotation`**

- 🏷️ [JsonPropertySource](io-microsphere-spring-config-env-annotation-JsonPropertySource) - Annotation - Since 1.0.0
- 🏷️ [YamlPropertySource](io-microsphere-spring-config-env-annotation-YamlPropertySource) - Annotation - Since 1.0.0

**`io.microsphere.spring.config.env.config`**

- 📦 [ResourceYamlProcessor](io-microsphere-spring-config-env-config-ResourceYamlProcessor) - Class - Since 1.0.0

**`io.microsphere.spring.config.env.event`**

- 📦 [PropertySourceChangedEvent](io-microsphere-spring-config-env-event-PropertySourceChangedEvent) - Class - Since 1.0.0
- 📦 [PropertySourcesChangedEvent](io-microsphere-spring-config-env-event-PropertySourcesChangedEvent) - Class - Since 1.0.0

**`io.microsphere.spring.config.env.support`**

- 📦 [DefaultResourceComparator](io-microsphere-spring-config-env-support-DefaultResourceComparator) - Class - Since 1.0.0
- 📦 [JsonPropertySourceFactory](io-microsphere-spring-config-env-support-JsonPropertySourceFactory) - Class - Since 1.0.0
- 📦 [YamlPropertySourceFactory](io-microsphere-spring-config-env-support-YamlPropertySourceFactory) - Class - Since 1.0.0

**`io.microsphere.spring.constants`**

- 🔌 [PropertyConstants](io-microsphere-spring-constants-PropertyConstants) - Interface - Since 1.0.0

**`io.microsphere.spring.context`**

- 📦 [ApplicationContextUtils](io-microsphere-spring-context-ApplicationContextUtils) - Class - Since 1.0.0
- 📦 [ConfigurableApplicationContextInitializer](io-microsphere-spring-context-ConfigurableApplicationContextInitializer) - Class - Since 1.0.0

**`io.microsphere.spring.context.annotation`**

- 📦 [AnnotatedBeanCapableImportBeanDefinitionRegistrar](io-microsphere-spring-context-annotation-AnnotatedBeanCapableImportBeanDefinitionRegistrar) - Class - Since 1.0.0
- 📦 [AnnotatedBeanCapableImportCandidate](io-microsphere-spring-context-annotation-AnnotatedBeanCapableImportCandidate) - Class - Since 1.0.0
- 📦 [AnnotatedBeanCapableImportSelector](io-microsphere-spring-context-annotation-AnnotatedBeanCapableImportSelector) - Class - Since 1.0.0
- 📦 [AnnotatedBeanDefinitionRegistryUtils](io-microsphere-spring-context-annotation-AnnotatedBeanDefinitionRegistryUtils) - Class - Since 1.0.0
- 📦 [AutoRegistrationBeanInitializer](io-microsphere-spring-context-annotation-AutoRegistrationBeanInitializer) - Class - Since 1.0.0
- 📦 [AutoRegistrationBeanRegistrar](io-microsphere-spring-context-annotation-AutoRegistrationBeanRegistrar) - Class - Since 1.0.0
- 📦 [BeanCapableImportCandidate](io-microsphere-spring-context-annotation-BeanCapableImportCandidate) - Class - Since 1.0.0
- 📦 [ConfigurationPropertyOverrideAnnotationAttributesStrategy](io-microsphere-spring-context-annotation-ConfigurationPropertyOverrideAnnotationAttributesStrategy) - Class - Since 1.0.0
- 🏷️ [EnableAutoRegistrationBean](io-microsphere-spring-context-annotation-EnableAutoRegistrationBean) - Annotation - Since 1.0.0
- 📦 [ExposingClassPathBeanDefinitionScanner](io-microsphere-spring-context-annotation-ExposingClassPathBeanDefinitionScanner) - Class - Since 1.0.0
- 🏷️ [ImportOptional](io-microsphere-spring-context-annotation-ImportOptional) - Annotation - Since 1.0.0
- 📦 [ImportOptionalSelector](io-microsphere-spring-context-annotation-ImportOptionalSelector) - Class - Since 1.0.0
- 🏷️ [OverrideAnnotationAttributes](io-microsphere-spring-context-annotation-OverrideAnnotationAttributes) - Annotation - Since 1.0.0
- 🔌 [OverrideAnnotationAttributesStrategy](io-microsphere-spring-context-annotation-OverrideAnnotationAttributesStrategy) - Interface - Since 1.0.0

**`io.microsphere.spring.context.config`**

- 🔌 [AutoRegistrationBean](io-microsphere-spring-context-config-AutoRegistrationBean) - Interface - Since 1.0.0
- 🔌 [ConfigurationBeanBinder](io-microsphere-spring-context-config-ConfigurationBeanBinder) - Interface - Since 1.0.0
- 🔌 [ConfigurationBeanCustomizer](io-microsphere-spring-context-config-ConfigurationBeanCustomizer) - Interface - Since 1.0.0
- 📦 [DefaultConfigurationBeanBinder](io-microsphere-spring-context-config-DefaultConfigurationBeanBinder) - Class - Since 1.0.0

**`io.microsphere.spring.context.event`**

- 🔌 [ApplicationEventInterceptor](io-microsphere-spring-context-event-ApplicationEventInterceptor) - Interface - Since 1.0.0
- 🔌 [ApplicationEventInterceptorChain](io-microsphere-spring-context-event-ApplicationEventInterceptorChain) - Interface - Since 1.0.0
- 🔌 [ApplicationListenerInterceptor](io-microsphere-spring-context-event-ApplicationListenerInterceptor) - Interface - Since 1.0.0
- 🔌 [ApplicationListenerInterceptorChain](io-microsphere-spring-context-event-ApplicationListenerInterceptorChain) - Interface - Since 1.0.0
- 🔌 [BeanFactoryListener](io-microsphere-spring-context-event-BeanFactoryListener) - Interface - Since 1.0.0
- 🔌 [BeanFactoryListenerAdapter](io-microsphere-spring-context-event-BeanFactoryListenerAdapter) - Interface - Since 1.0.0
- 📦 [BeanFactoryListeners](io-microsphere-spring-context-event-BeanFactoryListeners) - Class - Since 1.0.0
- 🔌 [BeanListener](io-microsphere-spring-context-event-BeanListener) - Interface - Since 1.0.0
- 🔌 [BeanListenerAdapter](io-microsphere-spring-context-event-BeanListenerAdapter) - Interface - Since 1.0.0
- 📦 [BeanListeners](io-microsphere-spring-context-event-BeanListeners) - Class - Since 1.0.0
- 📦 [BeanPropertyChangedEvent](io-microsphere-spring-context-event-BeanPropertyChangedEvent) - Class - Since 1.0.0
- 📦 [BeanTimeStatistics](io-microsphere-spring-context-event-BeanTimeStatistics) - Class - Since 1.0.0
- 📦 [DefaultApplicationEventInterceptorChain](io-microsphere-spring-context-event-DefaultApplicationEventInterceptorChain) - Class - Since 1.0.0
- 📦 [DefaultApplicationListenerInterceptorChain](io-microsphere-spring-context-event-DefaultApplicationListenerInterceptorChain) - Class - Since 1.0.0
- 📦 [DependencyAnalysisBeanFactoryListener](io-microsphere-spring-context-event-DependencyAnalysisBeanFactoryListener) - Class - Since 1.0.0
- 🏷️ [EnableEventExtension](io-microsphere-spring-context-event-EnableEventExtension) - Annotation - Since 1.0.0
- 📦 [EventExtensionAttributes](io-microsphere-spring-context-event-EventExtensionAttributes) - Class - Since 1.0.0
- 📦 [EventExtensionRegistrar](io-microsphere-spring-context-event-EventExtensionRegistrar) - Class - Since 1.0.0
- 📦 [EventPublishingBeanAfterProcessor](io-microsphere-spring-context-event-EventPublishingBeanAfterProcessor) - Class - Since 1.0.0
- 📦 [EventPublishingBeanBeforeProcessor](io-microsphere-spring-context-event-EventPublishingBeanBeforeProcessor) - Class - Since 1.0.0
- 📦 [EventPublishingBeanInitializer](io-microsphere-spring-context-event-EventPublishingBeanInitializer) - Class - Since 1.0.0
- 🔌 [GenericApplicationListenerAdapter](io-microsphere-spring-context-event-GenericApplicationListenerAdapter) - Interface - Since 1.0.0
- 📦 [InterceptingApplicationEventMulticaster](io-microsphere-spring-context-event-InterceptingApplicationEventMulticaster) - Class - Since 1.0.0
- 📦 [InterceptingApplicationEventMulticasterProxy](io-microsphere-spring-context-event-InterceptingApplicationEventMulticasterProxy) - Class - Since 1.0.0
- 📦 [InterceptingApplicationListener](io-microsphere-spring-context-event-InterceptingApplicationListener) - Class - Since 1.0.0
- 📦 [JavaBeansPropertyChangeListenerAdapter](io-microsphere-spring-context-event-JavaBeansPropertyChangeListenerAdapter) - Class - Since 1.0.0
- 📦 [LoggingBeanFactoryListener](io-microsphere-spring-context-event-LoggingBeanFactoryListener) - Class - Since 1.0.0
- 📦 [LoggingBeanListener](io-microsphere-spring-context-event-LoggingBeanListener) - Class - Since 1.0.0
- 📦 [OnceApplicationContextEventListener](io-microsphere-spring-context-event-OnceApplicationContextEventListener) - Class - Since 1.0.0
- 📦 [ParallelPreInstantiationSingletonsBeanFactoryListener](io-microsphere-spring-context-event-ParallelPreInstantiationSingletonsBeanFactoryListener) - Class - Since 1.0.0

**`io.microsphere.spring.context.lifecycle`**

- 📦 [AbstractSmartLifecycle](io-microsphere-spring-context-lifecycle-AbstractSmartLifecycle) - Class - Since 1.0.0
- 📦 [LoggingSmartLifecycle](io-microsphere-spring-context-lifecycle-LoggingSmartLifecycle) - Class - Since 1.0.0

**`io.microsphere.spring.core`**

- 📦 [MethodParameterUtils](io-microsphere-spring-core-MethodParameterUtils) - Class - Since 1.0.0
- 🔢 [SpringVersion](io-microsphere-spring-core-SpringVersion) - Enum - Since 1.0.0

**`io.microsphere.spring.core.annotation`**

- 📦 [AnnotationUtils](io-microsphere-spring-core-annotation-AnnotationUtils) - Class - Since 1.0.0
- 📦 [GenericAnnotationAttributes](io-microsphere-spring-core-annotation-GenericAnnotationAttributes) - Class - Since 1.0.0
- 📦 [ResolvablePlaceholderAnnotationAttributes](io-microsphere-spring-core-annotation-ResolvablePlaceholderAnnotationAttributes) - Class - Since 1.0.0

**`io.microsphere.spring.core.convert`**

- 📦 [ConversionServiceUtils](io-microsphere-spring-core-convert-ConversionServiceUtils) - Class - Since 1.0.0
- 📦 [SpringConverterAdapter](io-microsphere-spring-core-convert-SpringConverterAdapter) - Class - Since 1.0.0

**`io.microsphere.spring.core.convert.annotation`**

- 🏷️ [EnableSpringConverterAdapter](io-microsphere-spring-core-convert-annotation-EnableSpringConverterAdapter) - Annotation - Since 1.0.0
- 📦 [EnableSpringConverterAdapterRegistrar](io-microsphere-spring-core-convert-annotation-EnableSpringConverterAdapterRegistrar) - Class - Since 1.0.0

**`io.microsphere.spring.core.convert.support`**

- 📦 [ConversionServiceResolver](io-microsphere-spring-core-convert-support-ConversionServiceResolver) - Class - Since 1.0.0

**`io.microsphere.spring.core.env`**

- 🔌 [EnvironmentListener](io-microsphere-spring-core-env-EnvironmentListener) - Interface - Since 1.0.0
- 📦 [EnvironmentUtils](io-microsphere-spring-core-env-EnvironmentUtils) - Class - Since 1.0.0
- 📦 [ListenableConfigurableEnvironment](io-microsphere-spring-core-env-ListenableConfigurableEnvironment) - Class - Since 1.0.0
- 📦 [ListenableConfigurableEnvironmentInitializer](io-microsphere-spring-core-env-ListenableConfigurableEnvironmentInitializer) - Class - Since 1.0.0
- 📦 [LoggingEnvironmentListener](io-microsphere-spring-core-env-LoggingEnvironmentListener) - Class - Since 1.0.0
- 🔌 [ProfileListener](io-microsphere-spring-core-env-ProfileListener) - Interface - Since 1.0.0
- 🔌 [PropertyResolverListener](io-microsphere-spring-core-env-PropertyResolverListener) - Interface - Since 1.0.0
- 📦 [PropertyResolverUtils](io-microsphere-spring-core-env-PropertyResolverUtils) - Class - Since 1.0.0
- 📦 [PropertySourcesUtils](io-microsphere-spring-core-env-PropertySourcesUtils) - Class - Since 1.0.0

**`io.microsphere.spring.core.io`**

- 📦 [ResourceLoaderUtils](io-microsphere-spring-core-io-ResourceLoaderUtils) - Class - Since 1.0.0
- 📦 [ResourceUtils](io-microsphere-spring-core-io-ResourceUtils) - Class - Since 1.0.0

**`io.microsphere.spring.core.io.support`**

- 📦 [PropertiesUtils](io-microsphere-spring-core-io-support-PropertiesUtils) - Class - Since 1.0.0
- 📦 [SpringFactoriesLoaderUtils](io-microsphere-spring-core-io-support-SpringFactoriesLoaderUtils) - Class - Since 1.0.0

**`io.microsphere.spring.net`**

- 📦 [AbstractSpringResourceURLConnection](io-microsphere-spring-net-AbstractSpringResourceURLConnection) - Class - Since 1.0.0
- 📦 [SpringDelegatingBeanProtocolURLConnectionFactory](io-microsphere-spring-net-SpringDelegatingBeanProtocolURLConnectionFactory) - Class - Since 1.0.0
- 📦 [SpringEnvironmentURLConnectionFactory](io-microsphere-spring-net-SpringEnvironmentURLConnectionFactory) - Class - Since 1.0.0
- 📦 [SpringProfilesURLConnectionAdapter](io-microsphere-spring-net-SpringProfilesURLConnectionAdapter) - Class - Since 1.0.0
- 📦 [SpringPropertySourcesURLConnectionAdapter](io-microsphere-spring-net-SpringPropertySourcesURLConnectionAdapter) - Class - Since 1.0.0
- 📦 [SpringProtocolURLStreamHandler](io-microsphere-spring-net-SpringProtocolURLStreamHandler) - Class - Since 1.0.0
- 📦 [SpringResourceURLConnection](io-microsphere-spring-net-SpringResourceURLConnection) - Class - Since 1.0.0
- 📦 [SpringResourceURLConnectionAdapter](io-microsphere-spring-net-SpringResourceURLConnectionAdapter) - Class - Since 1.0.0
- 📦 [SpringResourceURLConnectionFactory](io-microsphere-spring-net-SpringResourceURLConnectionFactory) - Class - Since 1.0.0
- 📦 [SpringSubProtocolURLConnectionFactory](io-microsphere-spring-net-SpringSubProtocolURLConnectionFactory) - Class - Since 1.0.0

**`io.microsphere.spring.util`**

- 🔢 [FilterMode](io-microsphere-spring-util-FilterMode) - Enum - Since 1.0.0
- 📦 [MimeTypeUtils](io-microsphere-spring-util-MimeTypeUtils) - Class - Since 1.0.0
- 📦 [SpringVersionUtils](io-microsphere-spring-util-SpringVersionUtils) - Class - Since 1.0.0

### microsphere-spring-guice

**`io.microsphere.spring.guice.annotation`**

- 🏷️ [EnableGuice](io-microsphere-spring-guice-annotation-EnableGuice) - Annotation - Since 1.0.0
- 📦 [GuiceConfiguration](io-microsphere-spring-guice-annotation-GuiceConfiguration) - Class - Since 1.0.0
- 📦 [GuiceInjectAnnotationBeanPostProcessor](io-microsphere-spring-guice-annotation-GuiceInjectAnnotationBeanPostProcessor) - Class - Since 1.0.0

### microsphere-spring-jdbc

**`io.microsphere.spring.jdbc.p6spy`**

- 📦 [NoOpP6LoadableOptions](io-microsphere-spring-jdbc-p6spy-NoOpP6LoadableOptions) - Class - Since 1.0.0
- 📦 [PropertySourcesP6LoadableOptionsAdapter](io-microsphere-spring-jdbc-p6spy-PropertySourcesP6LoadableOptionsAdapter) - Class - Since 1.0.0

**`io.microsphere.spring.jdbc.p6spy.annotation`**

- 🏷️ [EnableP6DataSource](io-microsphere-spring-jdbc-p6spy-annotation-EnableP6DataSource) - Annotation - Since 1.0.0
- 📦 [P6DataSourceBeanDefinitionRegistrar](io-microsphere-spring-jdbc-p6spy-annotation-P6DataSourceBeanDefinitionRegistrar) - Class - Since 1.0.0

**`io.microsphere.spring.jdbc.p6spy.beans.factory`**

- 📦 [CompoundJdbcEventListenerFactory](io-microsphere-spring-jdbc-p6spy-beans-factory-CompoundJdbcEventListenerFactory) - Class - Since 1.0.0

**`io.microsphere.spring.jdbc.p6spy.beans.factory.config`**

- 📦 [P6DataSourceBeanPostProcessor](io-microsphere-spring-jdbc-p6spy-beans-factory-config-P6DataSourceBeanPostProcessor) - Class - Since 1.0.0

**`io.microsphere.spring.jdbc.p6spy.net`**

- 📦 [SpringP6SpyURLConnectionFactory](io-microsphere-spring-jdbc-p6spy-net-SpringP6SpyURLConnectionFactory) - Class - Since 1.0.0

### microsphere-spring-test

**`io.microsphere.spring.test.context.annotation`**

- 📦 [AnnotatedTypeMetadataTestFactory](io-microsphere-spring-test-context-annotation-AnnotatedTypeMetadataTestFactory) - Class - Since 1.0.0
- 📦 [TestConditionContext](io-microsphere-spring-test-context-annotation-TestConditionContext) - Class - Since 1.0.0

**`io.microsphere.spring.test.domain`**

- 📦 [User](io-microsphere-spring-test-domain-User) - Class - Since 1.0.0

**`io.microsphere.spring.test.jdbc.embedded`**

- 📦 [EmbeddedDataBaseBeanDefinitionRegistrar](io-microsphere-spring-test-jdbc-embedded-EmbeddedDataBaseBeanDefinitionRegistrar) - Class - Since 1.0.0
- 📦 [EmbeddedDataBaseBeanDefinitionsRegistrar](io-microsphere-spring-test-jdbc-embedded-EmbeddedDataBaseBeanDefinitionsRegistrar) - Class - Since 1.0.0
- 🔢 [EmbeddedDatabaseType](io-microsphere-spring-test-jdbc-embedded-EmbeddedDatabaseType) - Enum - Since 1.0.0
- 🏷️ [EnableEmbeddedDatabase](io-microsphere-spring-test-jdbc-embedded-EnableEmbeddedDatabase) - Annotation - Since 1.0.0
- 🏷️ [EnableEmbeddedDatabases](io-microsphere-spring-test-jdbc-embedded-EnableEmbeddedDatabases) - Annotation - Since 1.0.0

**`io.microsphere.spring.test.junit.jupiter`**

- 🏷️ [SpringLoggingTest](io-microsphere-spring-test-junit-jupiter-SpringLoggingTest) - Annotation - Since 1.0.0

**`io.microsphere.spring.test.tomcat.embedded`**

- 🏷️ [EmbeddedTomcatConfiguration](io-microsphere-spring-test-tomcat-embedded-EmbeddedTomcatConfiguration) - Annotation - Since 1.0.0
- 📦 [EmbeddedTomcatContextLoader](io-microsphere-spring-test-tomcat-embedded-EmbeddedTomcatContextLoader) - Class - Since 1.0.0
- 📦 [EmbeddedTomcatMergedContextConfiguration](io-microsphere-spring-test-tomcat-embedded-EmbeddedTomcatMergedContextConfiguration) - Class - Since 1.0.0
- 📦 [EmbeddedTomcatTestContextBootstrapper](io-microsphere-spring-test-tomcat-embedded-EmbeddedTomcatTestContextBootstrapper) - Class - Since 1.0.0

**`io.microsphere.spring.test.util`**

- 📦 [ServletTestUtils](io-microsphere-spring-test-util-ServletTestUtils) - Class - Since 1.0.0
- 📦 [SpringTestUtils](io-microsphere-spring-test-util-SpringTestUtils) - Class - Since 1.0.0
- 📦 [SpringTestWebUtils](io-microsphere-spring-test-util-SpringTestWebUtils) - Class - Since 1.0.0

**`io.microsphere.spring.test.web`**

- 📦 [WebTestUtils](io-microsphere-spring-test-web-WebTestUtils) - Class - Since 1.0.0

**`io.microsphere.spring.test.web.context.request`**

- 📦 [MockServletWebRequest](io-microsphere-spring-test-web-context-request-MockServletWebRequest) - Class - Since 1.0.0

**`io.microsphere.spring.test.web.controller`**

- 📦 [TestController](io-microsphere-spring-test-web-controller-TestController) - Class - Since 1.0.0

**`io.microsphere.spring.test.web.servlet`**

- 📦 [TestFilter](io-microsphere-spring-test-web-servlet-TestFilter) - Class - Since 1.0.0
- 📦 [TestFilterRegistration](io-microsphere-spring-test-web-servlet-TestFilterRegistration) - Class - Since 1.0.0
- 📦 [TestServlet](io-microsphere-spring-test-web-servlet-TestServlet) - Class - Since 1.0.0
- 📦 [TestServletContext](io-microsphere-spring-test-web-servlet-TestServletContext) - Class - Since 1.0.0
- 📦 [TestServletContextListener](io-microsphere-spring-test-web-servlet-TestServletContextListener) - Class - Since 1.0.0
- 📦 [TestServletRegistration](io-microsphere-spring-test-web-servlet-TestServletRegistration) - Class - Since 1.0.0

**`io.microsphere.spring.test.webflux`**

- 📦 [AbstractWebFluxTest](io-microsphere-spring-test-webflux-AbstractWebFluxTest) - Class - Since 1.0.0
- 📦 [PersonHandler](io-microsphere-spring-test-webflux-PersonHandler) - Class - Since 1.0.0
- 📦 [RouterFunctionTestConfig](io-microsphere-spring-test-webflux-RouterFunctionTestConfig) - Class - Since 1.0.0
- 📦 [SimpleUrlHandlerMappingTestConfig](io-microsphere-spring-test-webflux-SimpleUrlHandlerMappingTestConfig) - Class - Since 1.0.0

**`io.microsphere.spring.test.webmvc`**

- 📦 [AbstractWebMvcTest](io-microsphere-spring-test-webmvc-AbstractWebMvcTest) - Class - Since 1.0.0
- 📦 [PersonHandler](io-microsphere-spring-test-webmvc-PersonHandler) - Class - Since 1.0.0
- 📦 [RouterFunctionTestConfig](io-microsphere-spring-test-webmvc-RouterFunctionTestConfig) - Class - Since 1.0.0
- 📦 [SimpleUrlHandlerMappingTestConfig](io-microsphere-spring-test-webmvc-SimpleUrlHandlerMappingTestConfig) - Class - Since 1.0.0

**`io.microsphere.spring.test.zookeeper.embedded`**

- 🏷️ [EmbeddedZookeeperServer](io-microsphere-spring-test-zookeeper-embedded-EmbeddedZookeeperServer) - Annotation - Since 1.0.0
- 📦 [EmbeddedZookeeperServerTestExecutionListener](io-microsphere-spring-test-zookeeper-embedded-EmbeddedZookeeperServerTestExecutionListener) - Class - Since 1.0.0

### microsphere-spring-web

**`io.microsphere.spring.web.annotation`**

- 🏷️ [EnableWebExtension](io-microsphere-spring-web-annotation-EnableWebExtension) - Annotation - Since 1.0.0
- 📦 [WebExtensionBeanDefinitionRegistrar](io-microsphere-spring-web-annotation-WebExtensionBeanDefinitionRegistrar) - Class - Since 1.0.0

**`io.microsphere.spring.web.constants`**

- 🔌 [PropertyConstants](io-microsphere-spring-web-constants-PropertyConstants) - Interface - Since 1.0.0

**`io.microsphere.spring.web.event`**

- 📦 [HandlerMethodArgumentsResolvedEvent](io-microsphere-spring-web-event-HandlerMethodArgumentsResolvedEvent) - Class - Since 1.0.0
- 📦 [WebEndpointMappingsReadyEvent](io-microsphere-spring-web-event-WebEndpointMappingsReadyEvent) - Class - Since 1.0.0
- 📦 [WebEventPublisher](io-microsphere-spring-web-event-WebEventPublisher) - Class - Since 1.0.0

**`io.microsphere.spring.web.metadata`**

- 📦 [AbstractWebEndpointMappingFactory](io-microsphere-spring-web-metadata-AbstractWebEndpointMappingFactory) - Class - Since 1.0.0
- 📦 [CompositeWebEndpointMappingRegistry](io-microsphere-spring-web-metadata-CompositeWebEndpointMappingRegistry) - Class - Since 1.0.0
- 📦 [FilterRegistrationWebEndpointMappingFactory](io-microsphere-spring-web-metadata-FilterRegistrationWebEndpointMappingFactory) - Class - Since 1.0.0
- 📦 [FilteringWebEndpointMappingRegistry](io-microsphere-spring-web-metadata-FilteringWebEndpointMappingRegistry) - Class - Since 1.0.0
- 📦 [HandlerMetadata](io-microsphere-spring-web-metadata-HandlerMetadata) - Class - Since 1.0.0
- 📦 [HandlerMethodMetadata](io-microsphere-spring-web-metadata-HandlerMethodMetadata) - Class - Since 1.0.0
- 📦 [Jackson2WebEndpointMappingFactory](io-microsphere-spring-web-metadata-Jackson2WebEndpointMappingFactory) - Class - Since 1.0.0
- 📦 [RegistrationWebEndpointMappingFactory](io-microsphere-spring-web-metadata-RegistrationWebEndpointMappingFactory) - Class - Since 1.0.0
- 📦 [ServletRegistrationWebEndpointMappingFactory](io-microsphere-spring-web-metadata-ServletRegistrationWebEndpointMappingFactory) - Class - Since 1.0.0
- 📦 [ServletWebEndpointMappingResolver](io-microsphere-spring-web-metadata-ServletWebEndpointMappingResolver) - Class - Since 1.0.0
- 📦 [SimpleWebEndpointMappingRegistry](io-microsphere-spring-web-metadata-SimpleWebEndpointMappingRegistry) - Class - Since 1.0.0
- 📦 [SmartWebEndpointMappingFactory](io-microsphere-spring-web-metadata-SmartWebEndpointMappingFactory) - Class - Since 1.0.0
- 📦 [WebEndpointMapping](io-microsphere-spring-web-metadata-WebEndpointMapping) - Class - Since 1.0.0
- 🔌 [WebEndpointMappingFactory](io-microsphere-spring-web-metadata-WebEndpointMappingFactory) - Interface - Since 1.0.0
- 🔌 [WebEndpointMappingFilter](io-microsphere-spring-web-metadata-WebEndpointMappingFilter) - Interface - Since 1.0.0
- 📦 [WebEndpointMappingRegistrar](io-microsphere-spring-web-metadata-WebEndpointMappingRegistrar) - Class - Since 1.0.0
- 🔌 [WebEndpointMappingRegistry](io-microsphere-spring-web-metadata-WebEndpointMappingRegistry) - Interface - Since 1.0.0
- 🔌 [WebEndpointMappingResolver](io-microsphere-spring-web-metadata-WebEndpointMappingResolver) - Interface - Since 1.0.0

**`io.microsphere.spring.web.method.support`**

- 📦 [DelegatingHandlerMethodAdvice](io-microsphere-spring-web-method-support-DelegatingHandlerMethodAdvice) - Class - Since 1.0.0
- 🔌 [HandlerMethodAdvice](io-microsphere-spring-web-method-support-HandlerMethodAdvice) - Interface - Since 1.0.0
- 🔌 [HandlerMethodArgumentInterceptor](io-microsphere-spring-web-method-support-HandlerMethodArgumentInterceptor) - Interface - Since 1.0.0
- 🔌 [HandlerMethodInterceptor](io-microsphere-spring-web-method-support-HandlerMethodInterceptor) - Interface - Since 1.0.0

**`io.microsphere.spring.web.rule`**

- 📦 [AbstractNameValueExpression](io-microsphere-spring-web-rule-AbstractNameValueExpression) - Class - Since Spring Framework 3.1
- 📦 [AbstractWebRequestRule](io-microsphere-spring-web-rule-AbstractWebRequestRule) - Class - Since 1.0.0
- 📦 [CompositeWebRequestRule](io-microsphere-spring-web-rule-CompositeWebRequestRule) - Class - Since 1.0.0
- 📦 [ConsumeMediaTypeExpression](io-microsphere-spring-web-rule-ConsumeMediaTypeExpression) - Class - Since 1.0.0
- 📦 [GenericMediaTypeExpression](io-microsphere-spring-web-rule-GenericMediaTypeExpression) - Class - Since 3.1
- 🔌 [MediaTypeExpression](io-microsphere-spring-web-rule-MediaTypeExpression) - Interface - Since 3.1
- 🔌 [NameValueExpression](io-microsphere-spring-web-rule-NameValueExpression) - Interface - Since Spring Framework 3.1
- 📦 [ProduceMediaTypeExpression](io-microsphere-spring-web-rule-ProduceMediaTypeExpression) - Class - Since 1.0.0
- 📦 [WebRequestConsumesRule](io-microsphere-spring-web-rule-WebRequestConsumesRule) - Class - Since 1.0.066
- 📦 [WebRequestHeaderExpression](io-microsphere-spring-web-rule-WebRequestHeaderExpression) - Class - Since 1.0.0
- 📦 [WebRequestHeadersRule](io-microsphere-spring-web-rule-WebRequestHeadersRule) - Class - Since 1.0.066
- 📦 [WebRequestMethodsRule](io-microsphere-spring-web-rule-WebRequestMethodsRule) - Class - Since 1.0.0
- 📦 [WebRequestParamExpression](io-microsphere-spring-web-rule-WebRequestParamExpression) - Class - Since 1.0.0
- 📦 [WebRequestParamsRule](io-microsphere-spring-web-rule-WebRequestParamsRule) - Class - Since 1.0.0
- 📦 [WebRequestPattensRule](io-microsphere-spring-web-rule-WebRequestPattensRule) - Class - Since 1.0.0
- 📦 [WebRequestProducesRule](io-microsphere-spring-web-rule-WebRequestProducesRule) - Class - Since 1.0.0
- 🔌 [WebRequestRule](io-microsphere-spring-web-rule-WebRequestRule) - Interface - Since 1.0.0

**`io.microsphere.spring.web.util`**

- 📦 [HttpUtils](io-microsphere-spring-web-util-HttpUtils) - Class - Since 1.0.0
- 📦 [MediaTypeUtils](io-microsphere-spring-web-util-MediaTypeUtils) - Class - Since 1.0.0
- 📦 [RequestAttributesUtils](io-microsphere-spring-web-util-RequestAttributesUtils) - Class - Since 1.0.0
- 🔢 [RequestContextStrategy](io-microsphere-spring-web-util-RequestContextStrategy) - Enum - Since 1.0.0
- 🔌 [SpringWebHelper](io-microsphere-spring-web-util-SpringWebHelper) - Interface - Since 1.0.0
- 🔢 [SpringWebType](io-microsphere-spring-web-util-SpringWebType) - Enum - Since 1.0.0
- 📦 [UnknownSpringWebHelper](io-microsphere-spring-web-util-UnknownSpringWebHelper) - Class - Since 1.0.0
- 📦 [WebRequestUtils](io-microsphere-spring-web-util-WebRequestUtils) - Class - Since 1.0.0
- 🔢 [WebScope](io-microsphere-spring-web-util-WebScope) - Enum - Since 1.0.0
- 🔢 [WebSource](io-microsphere-spring-web-util-WebSource) - Enum - Since 1.0.0
- 🔢 [WebTarget](io-microsphere-spring-web-util-WebTarget) - Enum - Since 1.0.0
- 🔢 [WebType](io-microsphere-spring-web-util-WebType) - Enum - Since 1.0.0
- 📦 [WebUtils](io-microsphere-spring-web-util-WebUtils) - Class - Since 1.0.0

### microsphere-spring-webflux

**`io.microsphere.spring.web.util`**

- 📦 [MonoUtils](io-microsphere-spring-web-util-MonoUtils) - Class - Since 1.0.0
- 🔢 [WebServerScope](io-microsphere-spring-web-util-WebServerScope) - Enum - Since 1.0.0
- 📦 [WebServerUtils](io-microsphere-spring-web-util-WebServerUtils) - Class - Since 1.0.0

**`io.microsphere.spring.webflux.annotation`**

- 🏷️ [EnableWebFluxExtension](io-microsphere-spring-webflux-annotation-EnableWebFluxExtension) - Annotation - Since 1.0.0
- 📦 [WebFluxExtensionBeanDefinitionRegistrar](io-microsphere-spring-webflux-annotation-WebFluxExtensionBeanDefinitionRegistrar) - Class - Since 1.0.0
- 📦 [WebFluxExtensionInitializer](io-microsphere-spring-webflux-annotation-WebFluxExtensionInitializer) - Class - Since 1.0.0

**`io.microsphere.spring.webflux.context.event`**

- 📦 [ServerRequestHandledEvent](io-microsphere-spring-webflux-context-event-ServerRequestHandledEvent) - Class - Since 1.0.0

**`io.microsphere.spring.webflux.context.request`**

- 📦 [ServerWebRequest](io-microsphere-spring-webflux-context-request-ServerWebRequest) - Class - Since 1.0.0

**`io.microsphere.spring.webflux.function.server`**

- 📦 [ConsumingWebEndpointMappingAdapter](io-microsphere-spring-webflux-function-server-ConsumingWebEndpointMappingAdapter) - Class - Since 1.0.0
- 🔢 [RequestPredicateKind](io-microsphere-spring-webflux-function-server-RequestPredicateKind) - Enum - Since 1.0.0
- 🔌 [RequestPredicateVisitorAdapter](io-microsphere-spring-webflux-function-server-RequestPredicateVisitorAdapter) - Interface - Since 1.0.0
- 🔌 [RouterFunctionVisitorAdapter](io-microsphere-spring-webflux-function-server-RouterFunctionVisitorAdapter) - Interface - Since 1.0.0

**`io.microsphere.spring.webflux.handler`**

- 📦 [ReversedProxyHandlerMapping](io-microsphere-spring-webflux-handler-ReversedProxyHandlerMapping) - Class - Since 1.0.0

**`io.microsphere.spring.webflux.metadata`**

- 📦 [HandlerMappingWebEndpointMappingFactory](io-microsphere-spring-webflux-metadata-HandlerMappingWebEndpointMappingFactory) - Class - Since 1.0.0
- 📦 [HandlerMappingWebEndpointMappingResolver](io-microsphere-spring-webflux-metadata-HandlerMappingWebEndpointMappingResolver) - Class - Since 1.0.0
- 📦 [HandlerMetadataWebEndpointMappingFactory](io-microsphere-spring-webflux-metadata-HandlerMetadataWebEndpointMappingFactory) - Class - Since 1.0.0
- 📦 [RequestMappingMetadataWebEndpointMappingFactory](io-microsphere-spring-webflux-metadata-RequestMappingMetadataWebEndpointMappingFactory) - Class - Since 1.0.0

**`io.microsphere.spring.webflux.method`**

- 📦 [InterceptingHandlerMethodProcessor](io-microsphere-spring-webflux-method-InterceptingHandlerMethodProcessor) - Class - Since 1.0.0
- 📦 [StoringRequestBodyArgumentInterceptor](io-microsphere-spring-webflux-method-StoringRequestBodyArgumentInterceptor) - Class - Since 1.0.0
- 📦 [StoringResponseBodyReturnValueInterceptor](io-microsphere-spring-webflux-method-StoringResponseBodyReturnValueInterceptor) - Class - Since 1.0.0

**`io.microsphere.spring.webflux.server.filter`**

- 📦 [CompositeWebFilter](io-microsphere-spring-webflux-server-filter-CompositeWebFilter) - Class - Since 1.0.0
- 📦 [DelegatingWebFilter](io-microsphere-spring-webflux-server-filter-DelegatingWebFilter) - Class - Since 1.0.0
- 📦 [RequestContextWebFilter](io-microsphere-spring-webflux-server-filter-RequestContextWebFilter) - Class - Since 1.0.0
- 📦 [RequestHandledEventPublishingWebFilter](io-microsphere-spring-webflux-server-filter-RequestHandledEventPublishingWebFilter) - Class - Since 1.0.0

**`io.microsphere.spring.webflux.util`**

- 📦 [SpringWebFluxHelper](io-microsphere-spring-webflux-util-SpringWebFluxHelper) - Class - Since 1.0.0

### microsphere-spring-webmvc

**`io.microsphere.spring.web.servlet.filter`**

- 📦 [ContentCachingFilter](io-microsphere-spring-web-servlet-filter-ContentCachingFilter) - Class - Since 1.0.0

**`io.microsphere.spring.web.servlet.function`**

- 📦 [ConsumingWebEndpointMappingAdapter](io-microsphere-spring-web-servlet-function-ConsumingWebEndpointMappingAdapter) - Class - Since 1.0.0
- 🔌 [RequestPredicateVisitorAdapter](io-microsphere-spring-web-servlet-function-RequestPredicateVisitorAdapter) - Interface - Since 1.0.0
- 🔌 [RouterFunctionVisitorAdapter](io-microsphere-spring-web-servlet-function-RouterFunctionVisitorAdapter) - Interface - Since 1.0.0

**`io.microsphere.spring.web.servlet.listener`**

- 📦 [EnableWebMvcExtensionListener](io-microsphere-spring-web-servlet-listener-EnableWebMvcExtensionListener) - Class - Since 1.0.0

**`io.microsphere.spring.web.servlet.util`**

- 📦 [WebUtils](io-microsphere-spring-web-servlet-util-WebUtils) - Class - Since 1.0.0

**`io.microsphere.spring.webmvc.advice`**

- 📦 [RequestBodyAdviceAdapter](io-microsphere-spring-webmvc-advice-RequestBodyAdviceAdapter) - Class - Since 1.0.0
- 📦 [ResponseBodyAdviceAdapter](io-microsphere-spring-webmvc-advice-ResponseBodyAdviceAdapter) - Class - Since 1.0.0
- 📦 [StoringRequestBodyArgumentAdvice](io-microsphere-spring-webmvc-advice-StoringRequestBodyArgumentAdvice) - Class - Since 1.0.0
- 📦 [StoringResponseBodyReturnValueAdvice](io-microsphere-spring-webmvc-advice-StoringResponseBodyReturnValueAdvice) - Class - Since 1.0.0

**`io.microsphere.spring.webmvc.annotation`**

- 🏷️ [EnableWebMvcExtension](io-microsphere-spring-webmvc-annotation-EnableWebMvcExtension) - Annotation - Since 1.0.0
- 📦 [WebMvcExtensionBeanDefinitionRegistrar](io-microsphere-spring-webmvc-annotation-WebMvcExtensionBeanDefinitionRegistrar) - Class - Since 1.0.0
- 📦 [WebMvcExtensionConfiguration](io-microsphere-spring-webmvc-annotation-WebMvcExtensionConfiguration) - Class - Since 1.0.0

**`io.microsphere.spring.webmvc.config`**

- 📦 [ConfigurableContentNegotiationManagerWebMvcConfigurer](io-microsphere-spring-webmvc-config-ConfigurableContentNegotiationManagerWebMvcConfigurer) - Class - Since 1.0.0

**`io.microsphere.spring.webmvc.constants`**

- 🔌 [PropertyConstants](io-microsphere-spring-webmvc-constants-PropertyConstants) - Interface - Since 1.0.0

**`io.microsphere.spring.webmvc.context`**

- 📦 [ExclusiveViewResolverApplicationListener](io-microsphere-spring-webmvc-context-ExclusiveViewResolverApplicationListener) - Class - Since 1.0.0

**`io.microsphere.spring.webmvc.handler`**

- 📦 [ReversedProxyHandlerMapping](io-microsphere-spring-webmvc-handler-ReversedProxyHandlerMapping) - Class - Since 1.0.0

**`io.microsphere.spring.webmvc.interceptor`**

- 📦 [AbstractPageRenderContextHandlerInterceptor](io-microsphere-spring-webmvc-interceptor-AbstractPageRenderContextHandlerInterceptor) - Class - Since 1.0.0
- 📦 [AnnotatedMethodHandlerInterceptor](io-microsphere-spring-webmvc-interceptor-AnnotatedMethodHandlerInterceptor) - Class - Since 1.0.0
- 📦 [LazyCompositeHandlerInterceptor](io-microsphere-spring-webmvc-interceptor-LazyCompositeHandlerInterceptor) - Class - Since 1.0.0
- 📦 [LoggingMethodHandlerInterceptor](io-microsphere-spring-webmvc-interceptor-LoggingMethodHandlerInterceptor) - Class - Since 1.0.0
- 📦 [LoggingPageRenderContextHandlerInterceptor](io-microsphere-spring-webmvc-interceptor-LoggingPageRenderContextHandlerInterceptor) - Class - Since 1.0.0
- 📦 [MethodHandlerInterceptor](io-microsphere-spring-webmvc-interceptor-MethodHandlerInterceptor) - Class - Since 1.0.0

**`io.microsphere.spring.webmvc.metadata`**

- 📦 [HandlerMappingWebEndpointMappingFactory](io-microsphere-spring-webmvc-metadata-HandlerMappingWebEndpointMappingFactory) - Class - Since 1.0.0
- 📦 [HandlerMappingWebEndpointMappingResolver](io-microsphere-spring-webmvc-metadata-HandlerMappingWebEndpointMappingResolver) - Class - Since 1.0.0
- 📦 [HandlerMetadataWebEndpointMappingFactory](io-microsphere-spring-webmvc-metadata-HandlerMetadataWebEndpointMappingFactory) - Class - Since 1.0.0
- 📦 [RequestMappingMetadata](io-microsphere-spring-webmvc-metadata-RequestMappingMetadata) - Class - Since 1.0.0
- 📦 [RequestMappingMetadataWebEndpointMappingFactory](io-microsphere-spring-webmvc-metadata-RequestMappingMetadataWebEndpointMappingFactory) - Class - Since 1.0.0

**`io.microsphere.spring.webmvc.method.support`**

- 🔌 [HandlerMethodArgumentResolverAdvice](io-microsphere-spring-webmvc-method-support-HandlerMethodArgumentResolverAdvice) - Interface - Since 1.0.0
- 📦 [InterceptingHandlerMethodProcessor](io-microsphere-spring-webmvc-method-support-InterceptingHandlerMethodProcessor) - Class - Since 1.0.0
- 📦 [LoggingHandlerMethodArgumentResolverAdvice](io-microsphere-spring-webmvc-method-support-LoggingHandlerMethodArgumentResolverAdvice) - Class - Since 1.0.0

**`io.microsphere.spring.webmvc.util`**

- 📦 [SpringWebMvcHelper](io-microsphere-spring-webmvc-util-SpringWebMvcHelper) - Class - Since 1.0.0
- 📦 [ViewResolverUtils](io-microsphere-spring-webmvc-util-ViewResolverUtils) - Class - Since 1.0.0
- 📦 [ViewUtils](io-microsphere-spring-webmvc-util-ViewUtils) - Class - Since 1.0.0
- 📦 [WebMvcUtils](io-microsphere-spring-webmvc-util-WebMvcUtils) - Class - Since 1.0.0

## Quick Links

- [Getting Started](https://github.com/microsphere-projects/microsphere-spring#getting-started)
- [Building from Source](https://github.com/microsphere-projects/microsphere-spring#building-from-source)
- [Contributing](https://github.com/microsphere-projects/microsphere-spring#contributing)
- [JavaDoc](https://javadoc.io/doc/io.github.microsphere-projects)

---

*This wiki is auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring). To update, trigger the `wiki-publish` workflow.*
