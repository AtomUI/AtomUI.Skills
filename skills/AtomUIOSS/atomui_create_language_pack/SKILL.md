---
name: atomui-create-language-pack
description: Creates, updates and verifies static XLIFF 2.1 NuGet language packs when adding a locale or syncing translations for third-party or official components that use AtomUI Localization and standard PackageReference integration.
license: MIT
---

# 创建与维护 AtomUI 多语言包

## 何时使用

为采用 `AtomUI.Localization` 的第三方组件、业务类库或官方组件创建、更新、检查静态 I18n NuGet 包。
从源码、组件 NuGet 或已有 XLIFF 开始。独立作者只需目标组件的契约和兼容的构建工具，不依赖 AtomUI 源码仓库。

交付标准是已有 AtomUI 应用仅增加普通 `PackageReference`、声明支持语言，就能通过原有 XAML 和 `ILocalizer` 读取译文并切换语言。保留应用已有的组件注册。

## 何时不使用

- 仅翻译应用或 Gallery 自身的页面文案时，维护应用 Catalog。仅替换个别控件文案时使用 `AtomUILanguageOverride`。
- 只配置语言切换、设计语言、主题或运行时下载词典时，不创建静态语言包。
- 如果目标库只有 RESX、JSON 或硬编码文案，且没有兼容 Catalog，先列出缺少的契约和接入步骤。未经要求不改造组件。仅将文件转成 XLIFF 无法让应用发现组件。

## 工作流程

### 1. 识别组件契约和发行范围

从请求和项目确定目标语言、组件版本、模块范围、发行者、输出位置，以及本次是创建、同步还是只检查。只询问无法从上下文确定且影响结果的信息。检查模式将导出和打包放入临时目录。

- 使用规范 BCP 47 标签。将标签投影为包名后缀时保留语言、文字和地区的边界，如 `de-DE` 对应 `DeDE`，`sr-Latn-RS` 对应 `SrLatnRS`。显式保存语言标签，不能从包名反推。核实宿主可解析语言定义、格式化区域和文字方向。
- 分开记录组件 `PackageId`、`AtomUILanguageModuleId`、译包 `PackageId`。一个模块包只包含一个模块的一种语言，包名采用 `{发行作用域}.I18n.{语言后缀}`。第三方发行者使用自己的作用域。
- 按 `(ModuleId, file id)` 匹配 Catalog。`file id` 是公开 `[LanguageCatalog]` 枚举的完整 CLR 元数据名，`unit id` 是稳定成员名。目录名、文件名、包名和显示文案都不能替代它们。
- 列出目标模块拥有的全部 Catalog、有效 Key 数、已有译文及待审项。排除依赖模块、应用文案、测试夹具、构建输出和空模块。不要预设模块名单、目录结构或语言数量。

| 可用输入 | 取得契约的方法 |
|---|---|
| 组件 NuGet 或本地组件包 | 检查实际版本的 `buildTransitive/*.props` 及其指向的 `en-US.xlf`。读取 `ModuleBuiltIn` 条目的模块 ID。以组件包 ID 添加制作期引用。 |
| 组件源码 | 检查各项目求值后的 `AtomUILanguageModuleId`、枚举和完整 `en-US.xlf`。用普通 `ProjectReference` 请求组件契约，或先将组件打到临时源再按 NuGet 路径处理。 |
| 仅有目标语言 XLIFF | 核实原始 Module ID、目标语言和文件来源。契约完全不可得时可走 `Deferred`，不能从译文反造权威源文。缺少模块身份或没有可用译文时列出所需输入。 |

组件作者要提供公开的 Catalog 枚举、完整英文源、生成的模块注册和可供制作方读取的契约资产。确认组件正常注册自身模块。若用户只要求制作译包，保持这些组件 API 不变。

### 2. 创建或复用模块工程

已有工程直接复用。新工程优先使用与目标应用工具链兼容的 `AtomUI.LanguagePack.Template`，先核对本机 `dotnet new atomui-language-pack --help`。以下示例中组件包是 `Acme.Controls`，实际模块 ID 是 `Acme.Widgets`，发行者是 `Fabrikam`。

```bash
dotnet new atomui-language-pack --name Fabrikam.Acme.Controls.I18n.DeDE --packageId Fabrikam.Acme.Controls.I18n.DeDE --moduleId Acme.Widgets --languageTag de-DE --languageTagIdentifier DeDE
```

检查生成的 `AtomUI.Generator` 版本，模板支持时可用 `--atomUIVersion` 指定。模板不会自动添加目标组件。没有模板时按下列等价 SDK 工程创建。所有示例版本均按实际依赖和中央版本管理替换。

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>netstandard2.0</TargetFramework>
    <LangVersion>12.0</LangVersion>
    <IsPackable>true</IsPackable>
    <IncludeBuildOutput>false</IncludeBuildOutput>
    <SuppressDependenciesWhenPacking>true</SuppressDependenciesWhenPacking>
    <PackageId>Fabrikam.Acme.Controls.I18n.DeDE</PackageId>
    <PackageVersion>1.0.0</PackageVersion>
    <AtomUIBuildLanguagePackage>true</AtomUIBuildLanguagePackage>
    <AtomUILanguageTag>de-DE</AtomUILanguageTag>
    <AtomUILanguageModuleId>Acme.Widgets</AtomUILanguageModuleId>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="AtomUI.Generator" Version="6.4.0-preview.2" PrivateAssets="all" />
    <PackageReference Include="Acme.Controls" Version="1.0.0" PrivateAssets="all" />
  </ItemGroup>
</Project>
```

- 保留 Generator 的构建资产。组件引用上的 `PrivateAssets="all"` 限于制作工程，避免将组件运行时传递给译包用户。
- 源码模式将示例的组件引用换成普通 `ProjectReference`。由标准 targets 处理契约读取，不手写引用识别元数据。遇到 `NU1201` 时对齐制作项目与组件支持的目标框架，或先打组件包再引用。保持 `IncludeBuildOutput=false`。
- 若独立模板的 `netstandard2.0` 默认使用 C# 7.3，生成代码可能报 `CS8370`。仅在需要时为制作工程指定工具链支持的语言版本，如示例的 C# 12。
- 仅在完全没有组件契约且已有双语文件时省略组件引用。应看到 `ATOMUILOC010` 和 `Deferred`。已发现部分契约、模块 ID 拼错、缺少 Catalog 或普通项目引用取不到契约时，先修复输入，不能删除引用来规避校验。

### 3. 导出与增量同步

已有目标语言 XLIFF 且完全没有权威源时，跳过导出，直接检查现有文件。有权威源时，先在模块语言包工程目录中还原制作期引用并检查输入。

```bash
dotnet restore
dotnet msbuild -getItem:AtomUILanguage
```

项目引用在目标执行时解析，必要时用 `dotnet msbuild -t:AtomUIResolveLanguageContractProjectReferences -getItem:AtomUILanguage` 查看。

1. 以 `en-US.xlf` 为唯一源文。标准目标读取可见的英文资产，先检查是否混入依赖模块或发生输出路径冲突。对目录不一致、同名文件或已有翻译，先在临时目录预演，使用 `-p:AtomUILanguageTemplateOutputRootDirectory=<临时目录>`。
2. 预演时先按模块和 `file id` 把已有目标文件放到对应的导出相对路径，再执行合并。若不同模块会写到同一路径，隔离目标模块的源输入后分别导出。沿用既有目录，避免重复文件。

确认输入与输出位置后执行导出。预演时给命令追加上面的临时输出目录参数。

```bash
dotnet msbuild -t:AtomUIExportLanguageTemplates -p:AtomUITargetLanguage=de-DE
```

- 核对差异。新增项待翻译，源文变化时保留旧译文并回到 `initial`，未变化项保留状态和备注，删除项保留为 obsolete（`translate="no"`）。改名按删除与新增处理。整个 Catalog 消失时单独报告并核对迁移，不能静默丢弃译文。
- 再次导出相同输入，确认没有新增差异。仅将归属确认的合并结果写回 `Localization/**/*.xlf`。不要编辑 NuGet 缓存、手填源指纹或手工更新目标文件中的 `source` 来消除错误。

### 4. 翻译和审校

- 使用 XLIFF 2.1，命名空间为 `urn:oasis:names:tc:xliff:document:2.0`，`srcLang="en-US"`，`trgLang` 与工程标签一致。只维护 `target`、状态和备注，保留原始身份与源文。
- 结合源文、译者备注、已有术语及可用的组件使用位置判断按钮、菜单、提示和校验语境。缺少源码时记录歧义。保留有意义的空格、换行、转义和格式说明，按目标语言调整词序。
- 保持 .NET 复合格式参数索引集合一致，检查花括号转义和实际格式化结果。非空源文不能对应空白译文。源文为空时可保留明确存在的空 `target`。
- 将状态写在 `target` 上，如 `<target state="translated">Sie haben {0} Einträge.</target>`。以初稿交付新译文，按模块、Catalog、Key 列出待审内容。仅对人工审校通过的条目标记 `final`。保留未受影响的 `final`，不批量提升状态。
- 所有有效条目均须达到 `final` 且无 `needs-*` 待处理子状态才能交付正式包。未通过时交付工程、差异和审校清单，标明尚未完成打包验收。

### 5. 打包并验证包内容

在审校完成的模块工程目录运行，输出到隔离的本地 NuGet 源。以实际归档内容和消费结果判定成功，单独的 `dotnet build` 无法证明打包门禁已通过。

```bash
dotnet pack -c Release -o ../local-feed
```

打开每个 `.nupkg`，检查以下约束。

- 模块包包含 `contentFiles/any/any/AtomUI.LanguagePack.xml`、同一根下的目标 XLIFF 和 `buildTransitive/<PackageId>.props`。以 manifest 的路径为准，包内未必保留项目的 `Localization/` 前缀。
- 由工具生成 manifest 和 props。逐个核对包 ID、目标语言、模块、Catalog、路径和源指纹。props 中 `AtomUILanguageSourceKind` 为 `StaticLanguagePack`，`AtomUILanguageSourceIdentity` 为译包 ID，`AtomUILanguageContractValidation` 为预期的 `Verified` 或 `Deferred`。
- 不含运行时 DLL、分析器、构建任务、额外执行逻辑或对组件运行时和 Generator 的包依赖。组件由应用按需引用。

多模块统一发行时，每个模块先分别通过上述检查。创建独立的 SDK 聚合工程，设置 `IncludeBuildOutput=false`，不启用 `AtomUIBuildLanguagePackage`。通过 `NuspecFile` 选择自定义 nuspec，使用 `NuspecProperties` 传入 `version=$(PackageVersion)`。在 nuspec 的 `metadata` 中使用 `<version>$version$</version>` 及精确依赖，文件列表使用空的 `<files />` 或仅列包说明和图标。

```xml
<dependencies>
  <dependency id="Fabrikam.Acme.Controls.I18n.DeDE" version="[$version$]" />
  <dependency id="Fabrikam.Acme.Options.I18n.DeDE" version="[$version$]" />
</dependencies>
```

检查聚合包最终只精确依赖同语言、同版本的模块译包，不含组件依赖、XLIFF、manifest、props 或 DLL。工程引用仅用于构建顺序。

### 6. 用标准 AtomUI 应用验收

1. 创建独立的临时消费应用，沿用目标版本正常工作的 AtomUI 启动配置，包括设计语言和组件注册。确认最终宿主已启用 `AtomUI.Generator`，译包不会传递它。具体 `Application` 类须为可由生成器扩展的 `partial` 类。先确认源语言基线正常。
2. 用临时 NuGet 源和独立包缓存还原实际生成的包。检查 `project.assets.json` 及包内容，防止同 ID、同版本的缓存掩盖错误。将语言包作为普通 `PackageReference` 加到最终应用，无需添加自定义 targets、`AdditionalFiles`、复制 XLIFF、手写翻译注册或运行时加载器。
3. 在原有 `UseAtomUI` 配置中合并 `UseLanguages` 的支持集合，保留默认语言和原有语言。确认全部已注册 Catalog 都有对应覆盖。语言标签存在不代表译文已安装，非英语目标仅回退到最终英文不算覆盖。
4. 执行还原、构建和启动。用同一 `ILocalizer` 及已挂载的 XAML 控件验证源语言 → 目标语言 → 源语言。断言具体译文、带参数的格式化结果、已有控件刷新，以及适用的格式区域和文字方向。缺少运行环境时区分已验证与未验证项。
5. 聚合包至少验证完整引用、移除可选组件、重新引入可选组件以及聚合包与同版本模块包并用。未安装组件时不应引入其 DLL，加入后其译文应生效，显式重复引用同一包身份不应产生重复来源。
6. 发布要求含 NativeAOT 时，实际发布、启动并切换语言。检查输出不含运行时 XLIFF、Generator 或构建任务。清理临时消费工程和缓存，保留用户要求的交付物。

## 示例

用户要求“给组件包 `Acme.Controls` 制作德语包，由 Fabrikam 发行”。从组件 props 读到 `Acme.Widgets`，生成 `Fabrikam.Acme.Controls.I18n.DeDE`。审校通过后，在已有 AtomUI 应用中使用如下引用。

```xml
<ItemGroup>
  <PackageReference Include="Acme.Controls" Version="1.0.0" />
  <PackageReference Include="Fabrikam.Acme.Controls.I18n.DeDE" Version="1.0.0" />
</ItemGroup>
```

以下片段位于已有的 `UseAtomUI` 回调中。`UseAcmeControls()` 代表示例组件自身的注册入口，实际使用组件已有的 API。

```csharp
builder.UseLanguages(LanguageTags.EnUS, [LanguageTags.EnUS, LanguageTags.DeDE]);
builder.UseAcmeControls();
```

在示例中，`loc` 指向组件 Catalog 所在的 CLR 命名空间，已挂载的文本控件使用 `Text="{loc:WelcomeLangResource Greeting}"`。若样例源文为 `Welcome` 和 `You have {0} items.`，执行 `manager.ChangeLanguage(LanguageTags.DeDE)` 后，检查 XAML 与 `localizer.Get(WelcomeLangResourceKind.Greeting)` 均返回 `Willkommen`，且 `localizer.Format(WelcomeLangResourceKind.ItemCount, 3)` 返回 `Sie haben 3 Einträge.`。切回英语后再次断言原文。

## 边界情况与交付

- `Verified/Deferred` 表示制作时能否取得权威契约。`Active/Dormant` 取决于消费编译时目标模块是否可见。未引用模块也须通过文件、元数据和自身指纹校验。模块可见后两类包都必须匹配真实契约。
- `ATOMUILOC006` 先检查模块、Catalog、Key、源文和指纹。`ATOMUILOC007` 检查目标内容、状态和格式参数。`ATOMUILOC010` 若出现在预期的 Verified 工程中，应核对作者期组件版本、模块 ID 和契约资产，不能当作验证通过。
- 两个不同译包对同一 Catalog、语言和 Key 提供相同优先级译文会冲突。保留唯一来源，不依赖安装顺序。静态包必须覆盖整个模块，单条覆盖放到应用层。
- 在组件仓库内按其现有规则维护解决方案、打包清单和针对性测试。仅在用户明确要求时扩展 Gallery 或宿主应用的自有文案。
- 汇报目标标签、模块与包 ID、版本、Catalog 和有效条目数、增量变化、待审项、契约校验级别、产物位置、标准引用片段和实测结果。缺少消费验证时明确说明。创建包不包含推送 NuGet 或提交代码。

## 参考

- [静态语言包协议](https://github.com/AtomUI/AtomUI/blob/release/6.0/docs/architecture/systems/localization/language-packs.md)
- [Catalog 与 XLIFF](https://github.com/AtomUI/AtomUI/blob/release/6.0/docs/reference/localization/catalog-and-xliff.md)
- [本地化公共 API](https://github.com/AtomUI/AtomUI/blob/release/6.0/docs/reference/localization/public-api.md)
