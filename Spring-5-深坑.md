### 1.BeanUtils.copyProperties的坑
问题
beta环境中（升级了spring5），在调用BeanConvert2Util.convertListModels方法将List<ParticipantsRDTO>转换成List<ParticipantsPDTO>时，发现属性participantDatas的值变成了null（原本List<ParticipantsRDTO>中这个属性不为null）；但是线上（未升级spring5）没有问题，两个环境的代码一样。
![6e3e24eae03f9c06259e52d4c81db9d](https://user-images.githubusercontent.com/28863872/170404918-325e708e-8daf-4405-93db-b021024f77be.jpg)
![3aa2109ec0e82538c685d6bfa672095](https://user-images.githubusercontent.com/28863872/170404940-97435a28-9ad9-4acd-942d-f99c5c766521.jpg)
![b4424b2b6559c6da53d7d1ddbd6a095](https://user-images.githubusercontent.com/28863872/170404951-0ef832d0-e093-4d36-8210-d799cf32a538.jpg)

分析
比较发现，虽然两个类中都有participantDatas属性，且都是List类型，但对应的泛型类不一样，其中ParticipantDetail是ParticipantDetailRDTO的父类。BeanConvert2Util.convertListModels方法底层实际是调用了Spring的BeanUtils.copyProperties方法进行的属性拷贝操作。Spring4.x的版本中，是否执行拷贝的判断依据是，目标属性的类型跟同名的源属性的类型相同，或者是其父类或父接口。如果属性类型有泛型，则只考虑原始类型，不考虑泛型。而Spring5.3.x的版本中则会考虑泛型。由于List<ParticipantDetail>不是List<ParticipantDetailRDTO>的父类，所以没有执行属性拷贝操作。
![352e0187d6bf797cbfb60cd8c4185a9](https://user-images.githubusercontent.com/28863872/170404956-7469f18f-001a-4657-8cc4-0f7ae06f7b5b.jpg)
![83a213ac4ee9121f0eb66bafed53447](https://user-images.githubusercontent.com/28863872/170404974-5c19e1e8-c266-4fea-b558-9dde6a904cb9.jpg)

扩展
涉及泛型的继承关系比较隐晦，我把常见的几种场景整理了一下。如果你不知道如何判断两个泛型类是否有继承关系，参考下面几条就完事了：

如果A是B的父类，那么X<A>和X<B>没有任何关系。比如，List<Object>不是List<String>的父类；
如果X是Y的父类，那么X<A>是Y<A>的父类。比如，Collection<String>是List<String>的父类；
X<?>是X<A>、X<B>等等所有泛型类的父类；
如果A是B的父类，那么X<? extends A>是X<A>、X<B>的父类。比如，List<? extends Number>是List<Number>、List<Integer>的父类；
如果A是B的父类，那么X<? super B>是X<A>、X<B>的父类。比如，List<? super Integer>是List<Number>、List<Integer>的父类。

### 2.@RequestParam的坑
问题
beta环境中（升级了spring5），请求接口/api/notice/email/account/getById?menuCode=objectApprovalManager&id=报错（id参数没有传任何值），但是线上（未升级spring5）没有问题，两个环境的代码一样。
![06c2e831889d04a17b2533beb35110c](https://user-images.githubusercontent.com/28863872/170405364-9880e54f-8fb0-48ca-9913-23be75edda4d.jpg)
![06c2e831889d04a17b2533beb35110c](https://user-images.githubusercontent.com/28863872/170405397-f206fa83-4e79-4c8a-bbbf-0a27eb181183.jpg)
![153e0730db5d0ecdc423cd6fa36a3ef](https://user-images.githubusercontent.com/28863872/170405408-cab41ac6-2955-4043-91c8-915a5d523363.jpg)
分析
controller的对应方法中，在id参数上使用了@RequestParam注解。@RequestParam注解有个required参数，其作用是要求请求中必须出现id参数（可以没有值），默认值是true。这里请求中确实传了id参数，不应该报错（因此线上没有问题）。Spring解析参数的逻辑主要在org.springframework.web.method.annotation.RequestParamMethodArgumentResolver中，翻看源码可以发现，当某个参数为null，@RequestParam中required为true且没有设置defaultValue参数时，spring4.3.9版本中什么都不做，而在spring5.3.15版本中，会调用handleMissingValueAfterConversion()方法，RequestParamMethodArgumentResolver对这个方法的实现是，直接抛出异常。


解决
有很多解决方法，只要让「当某个参数为null，@RequestParam中required为true且没有设置defaultValue参数时」这个条件不满足即可，比如给@RequestParam指定required=false。

以上资料来源一位大佬指导
