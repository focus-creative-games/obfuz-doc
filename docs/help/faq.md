# 常见问题

## 构建或者手动混淆时发生异常

### `ArgumentExcption: An item with same key has already  been added. Key:object Item. - Obfuz.ObfusPasses.SymbolObfus.RenameRecordMap:LoadPropertyMapping`

旧版本如果定义了几个相同名字的带参Property（如`operator []`）时会产生这个问题。请更新到最新版本，同时**删除旧的`symbol-mapping.xml`文件**（默认在`Assets/Obfuz/symbol-mapping.xml`）。

### il2cpp 构建过程中打印错误日志，某些类型、字段、函数、property、event找不到。这些找不到的元数据的名称是原始的未混淆的名称

应该是出错的程序集引用了被混淆程序集，但你没有把它加入到`ObfuzSettings.AssemblySettings.NonObfuscatedButReferenceingObfuscatedAssemblies`列表。
如果不加到此列表，被混淆的元数据修改时不会同步修改这些引用了它的程序集中的引用符号，导致出错。详细文档见[程序集](../manual/assembly)和[符号混淆](../manual/symbol-obfuscation)。

### 构建过程中混淆成功了，但il2cpp生成代码过程中出现错误

有几个原因：

1. Obfuz生成的混淆dll有bug
2. il2cpp对dll中元数据的名称有要求而obfuz未满足其隐式要求而出错。
3. Obfuz解决了此问题，但旧版本obfuz生成的symbol-mapping.xml文件仍然迫使它使用了一个非法或与il2cpp不兼容的混淆

解决办法：

1. 删除symbol-mapping.xml
2. 更新Obfuz到最新版本

还无法解决，请构造出复现工程，向我们报告。

### `[ReflectionCompatiblityDetector] Refleciton compatility issue in ...`

Symbol Obfusaction Pass会检测混淆符号名称后潜在的反射或者其他逻辑上可能出现错误的代码。Obfuz无法准确判断某种潜在出错的代码是不是真的有问题。
对于这种错误或者警告，请人工核实。如果确实无问题，可以忽略这个错误或者警告日志。

如果已经检查了所有代码都没有问题，不想看到这些日志，你可以在ObfuzSettings.SybmolObfusSettings中禁用反射兼容性检测，详细文档见[符号混淆](../manual/symbol-obfuscation)。

## 运行过程中发生异常

### TypeLoadException: Could not resolve type with token 010001ec from typeref (expected class '$a.$d`1' in assembly 'Obfuz.Runtime, Version=0.0.0.0, Culture=neutral, PublicKeyToken=null')

**不要在Editor下**测试运行混淆后的代码。

在Editor下已经存在被混淆的程序集（包括Obfuz.Runtime）的原始未混淆的代码。混淆程序集引用的是混淆后的类型和函数，
运行时会出现找不到类的错误！

如果你一定要测试，请禁用Obfuz.Runtime的混淆，然后将混淆后的程序集以dll的形式复制到一个新的Unity工程，该工程移除了被混淆程序集的原始代码。

### `exception:The type initializer for '$$Obfuz$RVA$' threw an exception., stack:  at ...`

如果混淆后的代码在 `EncryptionService<T>.Encryptor` 初始化之前执行了加解密操作，就可能出现此异常。请先初始化对应加密作用域的 Encryptor。详见[初始化 Encryptor](../manual/encryption.md#初始化encryptor)。

#### 预加载资源触发的初始化异常 {#preloaded-assets}

如果异常发生在首个场景加载前，请检查 **Project Settings > Player > Preloaded Assets**。Unity 在启动时加载这些资源及其依赖项，可能在 Obfuz 的 `AfterAssembliesLoaded` 初始化回调之前执行脚本的构造函数或字段初始化器。例如，预加载的 `ScriptableObject` 可能引用带有这类脚本的 Prefab。该情况在 Unity 6000.2.6f2 上有报告，见 [Issue #39](https://github.com/focus-creative-games/obfuz/issues/39)。

- 资源可以延后加载时，将其从 **Preloaded Assets** 移除，并在 Encryptor 初始化完成后显式加载。
- 资源必须预加载时，将依赖 Encryptor 的逻辑移出构造函数、字段初始化器及其调用的方法，在 Encryptor 初始化完成后再执行。

## 其他

### obfuz 对代码有什么限制吗？

没有。

### obfuz能混淆中文类型名或者字段吗？

能。

## obfuz 对性能有多大影响？

除了符号混淆外的混淆Pass都对性能有影响，但具体影响大小无法简单一概而论。如果测试发现性能下降较多，可以考虑禁用掉一些不必要的pass或者使用规则对某些代码的禁用混淆。
