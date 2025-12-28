# CAEX 基础详解

## 🎯 学习目标

学完本节，您将能够：
- 理解 CAEX 的基本概念和作用
- 掌握 CAEX 文件的基本结构
- 学会创建简单的 CAEX 文档
- 理解 CAEX 与 AutomationML 的关系

---

## 📖 什么是 CAEX？

### 基本概念

**CAEX** 全称是 **Computer Aided Engineering Exchange**（计算机辅助工程交换）。

CAEX 是 AutomationML 的技术基础，就像英语语法是英语的基础一样。

### 历史背景

- **1990年代末**：德国 Fraunhofer 研究所开始研究
- **2000年代初**：CAEX 标准正式建立
- **2010年左右**：成为 AutomationML 的核心技术
- **至今**：不断发展和完善

### 核心作用

CAEX 的主要作用是：
1. **定义数据结构** - 规定如何描述自动化系统
2. **保证互操作性** - 确保不同工具间的兼容性
3. **提供标准化** - 统一的数据交换格式

---

## 🏗️ CAEX 文件结构

### 基本框架

每个 CAEX 文件都有标准的结构：

```xml
<?xml version="1.0" encoding="utf-8"?>
<CAEXFile xmlns="http://www.dke.de/CAEX"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://www.dke.de/CAEX CAEX_ClassModel_V.3.0.xsd"
          FileName="我的工厂系统"
          SchemaVersion="3.0"
          Timestamp="2024-12-21T10:00:00">

  <!-- 文件内容在这里 -->

</CAEXFile>
```

### 核心元素详解

#### 1. 根元素：CAEXFile

这是整个文件的根元素，包含基本信息：

```xml
<CAEXFile xmlns="http://www.dke.de/CAEX"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://www.dke.de/CAEX CAEX_ClassModel_V.3.0.xsd"
          FileName="工厂描述"
          SchemaVersion="3.0"
          Timestamp="2024-12-21T10:00:00">
```

**属性说明**：
- `xmlns` - XML 命名空间
- `xsi:schemaLocation` - 模式文件位置
- `FileName` - 文件名
- `SchemaVersion` - CAEX 版本
- `Timestamp` - 创建时间戳

#### 2. 实例层次：InstanceHierarchy

描述具体的系统实例：

```xml
<InstanceHierarchy Name="我的工厂">
  <!-- 具体的设备和系统描述 -->
</InstanceHierarchy>
```

#### 3. 系统单元类：SystemUnitClassLib

定义可重用的模板：

```xml
<SystemUnitClassLib Name="设备模板库">
  <!-- 设备模板定义 -->
</SystemUnitClassLib>
```

#### 4. 接口类：InterfaceClassLib

定义通信接口：

```xml
<InterfaceClassLib Name="通信接口库">
  <!-- 接口定义 -->
</InterfaceClassLib>
```

#### 5. 角色类：RoleClassLib

定义组件的角色：

```xml
<RoleClassLib Name="角色定义库">
  <!-- 角色定义 -->
</RoleClassLib>
```

---

## 📝 完整示例

### 简单工厂描述

```xml
<?xml version="1.0" encoding="utf-8"?>
<CAEXFile xmlns="http://www.dke.de/CAEX"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://www.dke.de/CAEX CAEX_ClassModel_V.3.0.xsd"
          FileName="简单工厂"
          SchemaVersion="3.0"
          Timestamp="2024-12-21T10:00:00">

  <!-- 实例层次结构 -->
  <InstanceHierarchy Name="装配车间">
    <InternalElement Name="工作站1" ID="WS001">
      <RoleRequirements>
        <RoleRequirement RefBaseRoleClassPath="AutomationMLBaseRoleClassLib/AutomationMLBaseRole/ProductionSystem">
          <Attribute Name="位置X">
            <Value>1000</Value>
            <Unit>mm</Unit>
          </Attribute>
          <Attribute Name="位置Y">
            <Value>500</Value>
            <Unit>mm</Unit>
          </Attribute>
        </RoleRequirement>
      </RoleRequirements>

      <!-- 嵌套的设备 -->
      <InternalElement Name="机器人" ID="ROBOT001">
        <RoleRequirements>
          <RoleRequirement RefBaseRoleClassPath="AutomationMLBaseRoleClassLib/AutomationMLBaseRole/HandlingSystem">
            <Attribute Name="负载能力">
              <Value>10</Value>
              <Unit>kg</Unit>
            </Attribute>
          </RoleRequirement>
        </RoleRequirements>
      </InternalElement>
    </InternalElement>
  </InstanceHierarchy>

  <!-- 系统单元类库 -->
  <SystemUnitClassLib Name="标准设备库">
    <SystemUnitClass Name="通用机器人" ID="GENERIC_ROBOT">
      <Attribute Name="品牌">
        <Value>未指定</Value>
      </Attribute>
      <Attribute Name="型号">
        <Value>未指定</Value>
      </Attribute>
    </SystemUnitClass>
  </SystemUnitClassLib>

  <!-- 接口类库 -->
  <InterfaceClassLib Name="通信接口">
    <InterfaceClass Name="Ethernet接口" ID="ETHERNET_IF">
      <Attribute Name="速度">
        <Value>100</Value>
        <Unit>Mbps</Unit>
      </Attribute>
    </InterfaceClass>
  </InterfaceClassLib>

  <!-- 角色类库 -->
  <RoleClassLib Name="设备角色">
    <RoleClass Name="生产设备" ID="PRODUCTION_EQUIPMENT">
      <Attribute Name="设备类型">
        <Value>生产设备</Value>
      </Attribute>
    </RoleClass>
  </RoleClassLib>

</CAEXFile>
```

---

## 🔧 核心元素详解

### InternalElement（内部元素）

InternalElement 是 CAEX 中最常用的元素，用于描述具体的设备或系统组件。

#### 基本结构

```xml
<InternalElement Name="元素名称" ID="唯一标识符">
  <!-- 角色要求 -->
  <RoleRequirements>
    <!-- 角色定义 -->
  </RoleRequirements>

  <!-- 属性 -->
  <Attribute Name="属性名">
    <Value>属性值</Value>
    <Unit>单位</Unit>
  </Attribute>

  <!-- 子元素 -->
  <InternalElement Name="子元素">
    <!-- 子元素内容 -->
  </InternalElement>
</InternalElement>
```

#### 重要属性

- **Name**：元素名称（给人看的）
- **ID**：唯一标识符（给机器用的）

### Attribute（属性）

Attribute 用于描述元素的特性或参数。

#### 基本结构

```xml
<Attribute Name="温度">
  <Value>25.5</Value>
  <Unit>°C</Unit>
  <Attribute Name="最小值">
    <Value>0</Value>
  </Attribute>
  <Attribute Name="最大值">
    <Value>100</Value>
  </Attribute>
</Attribute>
```

#### 嵌套属性

属性可以嵌套，形成复杂的参数结构：

```xml
<Attribute Name="电机参数">
  <Attribute Name="额定功率">
    <Value>5.5</Value>
    <Unit>kW</Unit>
  </Attribute>
  <Attribute Name="额定转速">
    <Value>1500</Value>
    <Unit>rpm</Unit>
  </Attribute>
  <Attribute Name="效率">
    <Value>85</Value>
    <Unit>%</Unit>
  </Attribute>
</Attribute>
```

### RoleRequirements（角色要求）

定义元素应该具有的角色或功能。

#### 基本结构

```xml
<RoleRequirements>
  <RoleRequirement RefBaseRoleClassPath="AutomationMLBaseRoleClassLib/AutomationMLBaseRole/HandlingSystem">
    <Attribute Name="自定义属性">
      <Value>自定义值</Value>
    </Attribute>
  </RoleRequirement>
</RoleRequirements>
```

### SystemUnitClass（系统单元类）

定义可重用的设备模板。

#### 基本结构

```xml
<SystemUnitClass Name="模板名称" ID="模板ID">
  <Attribute Name="通用属性">
    <Value>默认值</Value>
  </Attribute>
  <!-- 可以包含 InternalElement -->
</SystemUnitClass>
```

### InterfaceClass（接口类）

定义设备间的连接方式。

#### 基本结构

```xml
<InterfaceClass Name="接口名称" ID="接口ID">
  <Attribute Name="接口属性">
    <Value>属性值</Value>
  </Attribute>
</InterfaceClass>
```

---

## 🛠️ 实际操作指南

### 创建第一个 CAEX 文件

#### 步骤1：准备工具
- 文本编辑器（VS Code、Notepad++）
- CAEX 模式文件（用于验证）

#### 步骤2：创建基础结构

```xml
<?xml version="1.0" encoding="utf-8"?>
<CAEXFile xmlns="http://www.dke.de/CAEX"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://www.dke.de/CAEX CAEX_ClassModel_V.3.0.xsd"
          FileName="我的第一个CAEX文件"
          SchemaVersion="3.0"
          Timestamp="2024-12-21T10:00:00">
</CAEXFile>
```

#### 步骤3：添加实例层次

```xml
<InstanceHierarchy Name="我的系统">
  <InternalElement Name="PLC控制器" ID="PLC001">
    <RoleRequirements>
      <RoleRequirement RefBaseRoleClassPath="AutomationMLBaseRoleClassLib/AutomationMLBaseRole/ControlSystem">
        <Attribute Name="品牌">
          <Value>Siemens</Value>
        </Attribute>
        <Attribute Name="型号">
          <Value>S7-1500</Value>
        </Attribute>
      </RoleRequirement>
    </RoleRequirements>
  </InternalElement>
</InstanceHierarchy>
```

#### 步骤4：保存文件

文件名：`我的第一个CAEX文件.xml` 或 `我的第一个CAEX文件.aml`

### 验证 CAEX 文件

#### 方法1：使用 XML 验证器
- 上传到在线 XML 验证器
- 检查是否有语法错误

#### 方法2：使用 AutomationML Editor
- 打开文件
- 查看是否有验证错误

#### 方法3：使用编程方式

```csharp
using Aml.Engine;
using Aml.Engine.CAEX;

// 加载和验证文件
CAEXDocument document = CAEXDocument.LoadFromFile("myfile.aml");
var validationResult = document.Validate();

if (validationResult.IsValid)
{
    Console.WriteLine("✅ CAEX 文件验证通过");
}
else
{
    Console.WriteLine("❌ 发现验证错误：");
    foreach (var error in validationResult.Errors)
    {
        Console.WriteLine($"  - {error.Message}");
    }
}
```

**完整的 C# CAEX 处理示例：**

```csharp
using Aml.Engine;
using Aml.Engine.CAEX;
using System;
using System.Linq;

public class CAEXProcessor
{
    public static void DemonstrateCAEXOperations()
    {
        Console.WriteLine("=== CAEX 核心操作演示 ===\n");

        // 1. 创建 CAEX 文档
        var document = CreateCAEXDocument();
        Console.WriteLine("✅ CAEX 文档创建完成");

        // 2. 构建实例层次结构
        BuildInstanceHierarchy(document);
        Console.WriteLine("✅ 实例层次结构构建完成");

        // 3. 添加系统单元类库
        AddSystemUnitClassLibrary(document);
        Console.WriteLine("✅ 系统单元类库添加完成");

        // 4. 定义接口类
        AddInterfaceClassLibrary(document);
        Console.WriteLine("✅ 接口类库定义完成");

        // 5. 创建角色类库
        AddRoleClassLibrary(document);
        Console.WriteLine("✅ 角色类库创建完成");

        // 6. 演示高级操作
        DemonstrateAdvancedOperations(document);

        // 7. 保存文档
        SaveAndValidateDocument(document);
    }

    private static CAEXDocument CreateCAEXDocument()
    {
        var document = CAEXDocument.New_CAEXDocument();

        // 设置文档基本信息
        document.CAEXFile.FileName = "智能制造系统_CAEX示例";
        document.CAEXFile.SchemaVersion = "3.0";
        document.CAEXFile.Timestamp = DateTime.Now;

        return document;
    }

    private static void BuildInstanceHierarchy(CAEXDocument document)
    {
        // 创建工厂层次结构
        var factory = document.CAEXFile.InstanceHierarchy.Append("上海智能工厂");

        // 添加生产线
        var productionLine = factory.InternalElement.Append("主装配线");
        productionLine.ID = "LINE_001";

        // 设置生产线属性
        AddAttribute(productionLine, "生产线类型", "汽车总装");
        AddAttribute(productionLine, "设计产能", "50", "辆/小时");
        AddAttribute(productionLine, "占地面积", "2000", "平方米");
        AddAttribute(productionLine, "操作员数量", "12", "人");

        // 添加工作站
        var workstation1 = productionLine.InternalElement.Append("车身装配站");
        workstation1.ID = "WS_BODY_001";
        AddAttribute(workstation1, "位置X", "0", "mm");
        AddAttribute(workstation1, "位置Y", "0", "mm");

        var workstation2 = productionLine.InternalElement.Append("动力总成装配站");
        workstation2.ID = "WS_POWERTRAIN_001";
        AddAttribute(workstation2, "位置X", "5000", "mm");
        AddAttribute(workstation2, "位置Y", "0", "mm");

        // 为每个工作站添加设备
        AddDevicesToWorkstation(workstation1);
        AddDevicesToWorkstation(workstation2);
    }

    private static void AddDevicesToWorkstation(InternalElementType workstation)
    {
        // 添加机器人
        var robot = workstation.InternalElement.Append("ABB_IRB6700");
        robot.ID = $"{workstation.ID}_ROBOT";
        AddAttribute(robot, "品牌", "ABB");
        AddAttribute(robot, "型号", "IRB 6700");
        AddAttribute(robot, "负载能力", "300", "kg");
        AddAttribute(robot, "工作半径", "3200", "mm");

        // 添加PLC
        var plc = workstation.InternalElement.Append("Siemens_S7_1500");
        plc.ID = $"{workstation.ID}_PLC";
        AddAttribute(plc, "品牌", "Siemens");
        AddAttribute(plc, "系列", "S7-1500");
        AddAttribute(plc, "CPU型号", "CPU 1516-3 PN/DP");
        AddAttribute(plc, "数字I/O点数", "128");

        // 添加传感器
        var sensor = workstation.InternalElement.Append("视觉检测系统");
        sensor.ID = $"{workstation.ID}_VISION";
        AddAttribute(sensor, "传感器类型", "工业相机");
        AddAttribute(sensor, "分辨率", "2448x2048", "像素");
        AddAttribute(sensor, "检测精度", "0.1", "mm");
    }

    private static void AddSystemUnitClassLibrary(CAEXDocument document)
    {
        var library = document.CAEXFile.SystemUnitClassLib.Append("标准设备模板库");

        // 创建机器人模板
        var robotTemplate = library.SystemUnitClass.Append("工业机器人模板");
        robotTemplate.ID = "ROBOT_TEMPLATE";
        AddAttribute(robotTemplate, "品牌", "未指定");
        AddAttribute(robotTemplate, "型号", "未指定");
        AddAttribute(robotTemplate, "负载能力", "0", "kg");
        AddAttribute(robotTemplate, "工作半径", "0", "mm");
        AddAttribute(robotTemplate, "自由度", "6");

        // 添加控制器子组件
        var controller = robotTemplate.InternalElement.Append("机器人控制器");
        controller.ID = "ROBOT_CONTROLLER";
        AddAttribute(controller, "CPU类型", "未指定");
        AddAttribute(controller, "内存", "0", "MB");

        // 创建PLC模板
        var plcTemplate = library.SystemUnitClass.Append("PLC控制器模板");
        plcTemplate.ID = "PLC_TEMPLATE";
        AddAttribute(plcTemplate, "品牌", "未指定");
        AddAttribute(plcTemplate, "系列", "未指定");
        AddAttribute(plcTemplate, "CPU型号", "未指定");
        AddAttribute(plcTemplate, "数字输入点数", "0");
        AddAttribute(plcTemplate, "数字输出点数", "0");
        AddAttribute(plcTemplate, "模拟输入点数", "0");
        AddAttribute(plcTemplate, "模拟输出点数", "0");

        // 创建传感器模板
        var sensorTemplate = library.SystemUnitClass.Append("传感器模板");
        sensorTemplate.ID = "SENSOR_TEMPLATE";
        AddAttribute(sensorTemplate, "传感器类型", "未指定");
        AddAttribute(sensorTemplate, "量程下限", "0");
        AddAttribute(sensorTemplate, "量程上限", "0");
        AddAttribute(sensorTemplate, "精度", "0");
        AddAttribute(sensorTemplate, "响应时间", "0", "ms");
    }

    private static void AddInterfaceClassLibrary(CAEXDocument document)
    {
        var interfaceLib = document.CAEXFile.InterfaceClassLib.Append("通信接口库");

        // Profinet接口
        var profinetIf = interfaceLib.InterfaceClass.Append("Profinet接口");
        profinetIf.ID = "PROFINET_IF";
        AddAttribute(profinetIf, "协议版本", "2.4");
        AddAttribute(profinetIf, "传输速率", "100", "Mbps");
        AddAttribute(profinetIf, "最大设备数", "256");
        AddAttribute(profinetIf, "实时等级", "IRT");

        // EtherNet/IP接口
        var ethernetIPIf = interfaceLib.InterfaceClass.Append("EtherNetIP接口");
        ethernetIPIf.ID = "ETHERNETIP_IF";
        AddAttribute(ethernetIPIf, "协议版本", "1.1");
        AddAttribute(ethernetIPIf, "传输速率", "1000", "Mbps");
        AddAttribute(ethernetIPIf, "QoS支持", "是");

        // OPC UA接口
        var opcUaIf = interfaceLib.InterfaceClass.Append("OPCUA接口");
        opcUaIf.ID = "OPCUA_IF";
        AddAttribute(opcUaIf, "协议版本", "1.04");
        AddAttribute(opcUaIf, "安全策略", "Basic256Sha256");
        AddAttribute(opcUaIf, "认证方式", "用户名密码");
        AddAttribute(opcUaIf, "发布间隔", "100", "ms");

        // Modbus TCP接口
        var modbusIf = interfaceLib.InterfaceClass.Append("ModbusTCP接口");
        modbusIf.ID = "MODBUS_TCP_IF";
        AddAttribute(modbusIf, "协议版本", "Modbus TCP");
        AddAttribute(modbusIf, "端口号", "502");
        AddAttribute(modbusIf, "最大连接数", "10");
    }

    private static void AddRoleClassLibrary(CAEXDocument document)
    {
        var roleLib = document.CAEXFile.RoleClassLib.Append("设备角色库");

        // 生产设备角色
        var productionRole = roleLib.RoleClass.Append("生产设备");
        productionRole.ID = "PRODUCTION_EQUIPMENT";
        AddAttribute(productionRole, "设备分类", "生产设备");
        AddAttribute(productionRole, "维护等级", "A级");

        // 控制设备角色
        var controlRole = roleLib.RoleClass.Append("控制设备");
        controlRole.ID = "CONTROL_EQUIPMENT";
        AddAttribute(controlRole, "控制类型", "逻辑控制");
        AddAttribute(controlRole, "响应时间要求", "10", "ms");

        // 检测设备角色
        var sensorRole = roleLib.RoleClass.Append("检测设备");
        sensorRole.ID = "SENSOR_EQUIPMENT";
        AddAttribute(sensorRole, "检测类型", "物理量检测");
        AddAttribute(sensorRole, "精度等级", "工业级");

        // 传输设备角色
        var transportRole = roleLib.RoleClass.Append("传输设备");
        transportRole.ID = "TRANSPORT_EQUIPMENT";
        AddAttribute(transportRole, "传输类型", "物料传输");
        AddAttribute(transportRole, "负载能力", "0", "kg");
    }

    private static void DemonstrateAdvancedOperations(CAEXDocument document)
    {
        Console.WriteLine("\n=== 高级操作演示 ===");

        // 1. 使用模板实例化设备
        InstantiateFromTemplate(document);

        // 2. 添加角色要求
        AddRoleRequirements(document);

        // 3. 创建内部链接
        CreateInternalLinks(document);

        // 4. 查询和分析
        QueryAndAnalyze(document);
    }

    private static void InstantiateFromTemplate(CAEXDocument document)
    {
        var factory = document.CAEXFile.InstanceHierarchy.First();
        var productionLine = factory.InternalElement.First();

        // 从模板创建具体设备实例
        var robotTemplate = document.CAEXFile.SystemUnitClassLib
            .First().SystemUnitClass.First(suc => suc.ID == "ROBOT_TEMPLATE");

        var concreteRobot = productionLine.InternalElement.Append("具体机器人实例");
        concreteRobot.ID = "CONCRETE_ROBOT_001";

        // 从模板继承属性
        CopyAttributesFromTemplate(robotTemplate, concreteRobot);

        // 覆盖具体值
        UpdateAttribute(concreteRobot, "品牌", "FANUC");
        UpdateAttribute(concreteRobot, "型号", "M-710iC/50");
        UpdateAttribute(concreteRobot, "负载能力", "50");

        Console.WriteLine("✅ 从模板实例化设备完成");
    }

    private static void AddRoleRequirements(CAEXDocument document)
    {
        var robots = document.CAEXFile.InstanceHierarchy
            .Descendants<InternalElementType>()
            .Where(e => e.Name.Contains("机器人"));

        foreach (var robot in robots)
        {
            var roleReq = robot.RoleRequirements;
            var roleReqItem = roleReq.RoleRequirement.Append(
                "设备角色库.生产设备");

            // 添加角色特定的属性
            AddAttribute(roleReqItem, "操作模式", "自动模式");
            AddAttribute(roleReqItem, "安全等级", "SIL 2");
        }

        Console.WriteLine("✅ 角色要求添加完成");
    }

    private static void CreateInternalLinks(CAEXDocument document)
    {
        // 这里可以创建设备间的内部链接
        // 例如：机器人连接到PLC，传感器连接到机器人等
        var workstations = document.CAEXFile.InstanceHierarchy
            .Descendants<InternalElementType>()
            .Where(e => e.Name.Contains("站"));

        foreach (var workstation in workstations)
        {
            var robot = workstation.InternalElement.FirstOrDefault(e => e.Name.Contains("机器人"));
            var plc = workstation.InternalElement.FirstOrDefault(e => e.Name.Contains("PLC"));

            if (robot != null && plc != null)
            {
                // 在实际应用中，这里会创建InternalLink元素
                Console.WriteLine($"  链接建立: {robot.Name} <-> {plc.Name}");
            }
        }

        Console.WriteLine("✅ 内部链接创建完成");
    }

    private static void QueryAndAnalyze(CAEXDocument document)
    {
        // 统计分析
        var allElements = document.CAEXFile.InstanceHierarchy
            .Descendants<InternalElementType>();

        var allAttributes = document.CAEXFile.InstanceHierarchy
            .Descendants<AttributeType>();

        Console.WriteLine($"📊 文档统计:");
        Console.WriteLine($"  - 总元素数: {allElements.Count()}");
        Console.WriteLine($"  - 总属性数: {allAttributes.Count()}");
        Console.WriteLine($"  - 设备类型数: {allElements.Where(e => e.ID != null && e.ID.Contains("ROBOT")).Count()}");

        // 按品牌统计设备
        var brands = allElements
            .Where(e => e.Attribute.Any(a => a.Name == "品牌"))
            .GroupBy(e => e.Attribute.First(a => a.Name == "品牌").Value)
            .Select(g => new { Brand = g.Key, Count = g.Count() });

        Console.WriteLine("  - 设备品牌分布:");
        foreach (var brand in brands)
        {
            Console.WriteLine($"    {brand.Brand}: {brand.Count} 台");
        }
    }

    private static void SaveAndValidateDocument(CAEXDocument document)
    {
        // 验证文档
        var validationResult = document.Validate();
        if (validationResult.IsValid)
        {
            // 保存文档
            document.SaveToFile("智能制造系统_CAEX示例.aml");
            Console.WriteLine("✅ CAEX 文档保存成功: 智能制造系统_CAEX示例.aml");

            // 显示文件统计
            var elementCount = document.CAEXFile.InstanceHierarchy
                .Descendants<InternalElementType>().Count();
            var attributeCount = document.CAEXFile.InstanceHierarchy
                .Descendants<AttributeType>().Count();

            Console.WriteLine($"📈 文件统计: {elementCount} 个元素, {attributeCount} 个属性");
        }
        else
        {
            Console.WriteLine("❌ 文档验证失败:");
            foreach (var error in validationResult.Errors)
            {
                Console.WriteLine($"  - {error.Message}");
            }
        }
    }

    // 辅助方法
    private static void AddAttribute(InternalElementType element, string name, string value, string unit = null)
    {
        var attribute = element.Attribute.Append(name);
        attribute.Value = value;
        if (!string.IsNullOrEmpty(unit))
            attribute.Unit = unit;
    }

    private static void UpdateAttribute(InternalElementType element, string name, string value)
    {
        var attribute = element.Attribute.FirstOrDefault(a => a.Name == name);
        if (attribute != null)
        {
            attribute.Value = value;
        }
    }

    private static void CopyAttributesFromTemplate(SystemUnitClassType template, InternalElementType target)
    {
        foreach (var attr in template.Attribute)
        {
            var newAttr = target.Attribute.Append(attr.Name);
            newAttr.Value = attr.Value;
            if (!string.IsNullOrEmpty(attr.Unit))
                newAttr.Unit = attr.Unit;
        }
    }

    public static void RunDemo()
    {
        try
        {
            DemonstrateCAEXOperations();
            Console.WriteLine("\n🎉 CAEX 核心操作演示完成！");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"❌ 演示过程中出错: {ex.Message}");
        }
    }
}
```

**Python 实现 CAEX 处理：**

```python
import xml.etree.ElementTree as ET
from datetime import datetime
import uuid

class CAEXProcessorPython:
    def __init__(self):
        self.ns = {'caex': 'http://www.dke.de/CAEX'}

    def create_caex_document(self):
        """创建CAEX文档"""
        # 创建根元素
        root = ET.Element('CAEXFile')
        root.set('xmlns', 'http://www.dke.de/CAEX')
        root.set('xmlns:xsi', 'http://www.w3.org/2001/XMLSchema-instance')
        root.set('xsi:schemaLocation', 'http://www.dke.de/CAEX CAEX_ClassModel_V.3.0.xsd')
        root.set('FileName', 'Python创建的CAEX文档')
        root.set('SchemaVersion', '3.0')
        root.set('Timestamp', datetime.now().isoformat())

        return ET.ElementTree(root)

    def add_instance_hierarchy(self, tree):
        """添加实例层次结构"""
        root = tree.getroot()

        # 创建实例层次
        instance_hierarchy = ET.SubElement(root, 'InstanceHierarchy')
        instance_hierarchy.set('Name', 'Python工厂系统')

        # 添加生产线
        production_line = ET.SubElement(instance_hierarchy, 'InternalElement')
        production_line.set('Name', '自动化生产线')
        production_line.set('ID', 'LINE_PYTHON_001')

        # 添加设备
        self.add_device_to_line(production_line, 'Python机器人', 'ROBOT_PY_001', '机器人')
        self.add_device_to_line(production_line, 'PythonPLC', 'PLC_PY_001', 'PLC')

        return tree

    def add_device_to_line(self, line_element, name, device_id, device_type):
        """为生产线添加设备"""
        device = ET.SubElement(line_element, 'InternalElement')
        device.set('Name', name)
        device.set('ID', device_id)

        # 添加属性
        if device_type == '机器人':
            self.add_attribute(device, '品牌', 'PythonBot')
            self.add_attribute(device, '负载能力', '50', 'kg')
            self.add_attribute(device, '编程语言', 'Python')
        elif device_type == 'PLC':
            self.add_attribute(device, '品牌', 'PythonPLC')
            self.add_attribute(device, 'I/O点数', '128')
            self.add_attribute(device, '编程语言', 'Python')

    def add_attribute(self, parent, name, value, unit=None):
        """添加属性元素"""
        attr = ET.SubElement(parent, 'Attribute')
        attr.set('Name', name)

        value_elem = ET.SubElement(attr, 'Value')
        value_elem.text = str(value)

        if unit:
            unit_elem = ET.SubElement(attr, 'Unit')
            unit_elem.text = unit

    def add_system_unit_class_library(self, tree):
        """添加系统单元类库"""
        root = tree.getroot()

        library = ET.SubElement(root, 'SystemUnitClassLib')
        library.set('Name', 'Python设备模板库')

        # 创建机器人模板
        robot_template = ET.SubElement(library, 'SystemUnitClass')
        robot_template.set('Name', 'Python机器人模板')
        robot_template.set('ID', 'PYTHON_ROBOT_TEMPLATE')

        self.add_attribute(robot_template, '品牌', '默认品牌')
        self.add_attribute(robot_template, '编程语言', 'Python')

        return tree

    def save_document(self, tree, filename):
        """保存CAEX文档"""
        tree.write(filename, encoding='utf-8', xml_declaration=True)
        print(f"✅ CAEX文档已保存: {filename}")

    def demonstrate_operations(self):
        """演示CAEX操作"""
        print("=== Python CAEX 处理演示 ===\n")

        # 创建文档
        tree = self.create_caex_document()
        print("✅ CAEX文档创建完成")

        # 添加实例层次
        tree = self.add_instance_hierarchy(tree)
        print("✅ 实例层次结构添加完成")

        # 添加模板库
        tree = self.add_system_unit_class_library(tree)
        print("✅ 系统单元类库添加完成")

        # 保存文档
        self.save_document(tree, 'python_caex_example.aml')

        # 统计信息
        root = tree.getroot()
        elements = root.findall('.//InternalElement')
        attributes = root.findall('.//Attribute')

        print(f"📊 文档统计: {len(elements)} 个元素, {len(attributes)} 个属性")

def main():
    processor = CAEXProcessorPython()
    processor.demonstrate_operations()
    print("\n🎉 Python CAEX 处理演示完成！")

if __name__ == "__main__":
    main()
```

**Java 实现 CAEX 文档处理：**

```java
import org.w3c.dom.Document;
import org.w3c.dom.Element;
import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.transform.Transformer;
import javax.xml.transform.TransformerFactory;
import javax.xml.transform.dom.DOMSource;
import javax.xml.transform.stream.StreamResult;
import java.io.File;
import java.time.LocalDateTime;

public class CAEXProcessorJava {

    private Document document;
    private DocumentBuilderFactory docFactory;
    private DocumentBuilder docBuilder;

    public CAEXProcessorJava() throws Exception {
        docFactory = DocumentBuilderFactory.newInstance();
        docBuilder = docFactory.newDocumentBuilder();
        document = docBuilder.newDocument();
    }

    public void createCAEXDocument() {
        // 创建根元素
        Element rootElement = document.createElement("CAEXFile");
        rootElement.setAttribute("xmlns", "http://www.dke.de/CAEX");
        rootElement.setAttribute("xmlns:xsi", "http://www.w3.org/2001/XMLSchema-instance");
        rootElement.setAttribute("xsi:schemaLocation",
            "http://www.dke.de/CAEX CAEX_ClassModel_V.3.0.xsd");
        rootElement.setAttribute("FileName", "Java创建的CAEX文档");
        rootElement.setAttribute("SchemaVersion", "3.0");
        rootElement.setAttribute("Timestamp", LocalDateTime.now().toString());

        document.appendChild(rootElement);
    }

    public void addInstanceHierarchy() {
        Element root = document.getDocumentElement();

        // 创建实例层次
        Element instanceHierarchy = document.createElement("InstanceHierarchy");
        instanceHierarchy.setAttribute("Name", "Java工厂系统");
        root.appendChild(instanceHierarchy);

        // 添加生产线
        Element productionLine = document.createElement("InternalElement");
        productionLine.setAttribute("Name", "Java自动化生产线");
        productionLine.setAttribute("ID", "LINE_JAVA_001");
        instanceHierarchy.appendChild(productionLine);

        // 添加机器人
        addDeviceToLine(productionLine, "Java机器人", "ROBOT_JAVA_001", "机器人");

        // 添加PLC
        addDeviceToLine(productionLine, "JavaPLC", "PLC_JAVA_001", "PLC");
    }

    private void addDeviceToLine(Element lineElement, String name, String deviceId, String deviceType) {
        Element device = document.createElement("InternalElement");
        device.setAttribute("Name", name);
        device.setAttribute("ID", deviceId);
        lineElement.appendChild(device);

        // 添加属性
        if ("机器人".equals(deviceType)) {
            addAttribute(device, "品牌", "JavaBot");
            addAttribute(device, "负载能力", "75", "kg");
            addAttribute(device, "编程语言", "Java");
        } else if ("PLC".equals(deviceType)) {
            addAttribute(device, "品牌", "JavaPLC");
            addAttribute(device, "I/O点数", "256");
            addAttribute(device, "编程语言", "Java");
        }
    }

    private void addAttribute(Element parent, String name, String value, String unit) {
        Element attribute = document.createElement("Attribute");
        attribute.setAttribute("Name", name);
        parent.appendChild(attribute);

        Element valueElement = document.createElement("Value");
        valueElement.setTextContent(value);
        attribute.appendChild(valueElement);

        if (unit != null) {
            Element unitElement = document.createElement("Unit");
            unitElement.setTextContent(unit);
            attribute.appendChild(unitElement);
        }
    }

    private void addAttribute(Element parent, String name, String value) {
        addAttribute(parent, name, value, null);
    }

    public void addSystemUnitClassLibrary() {
        Element root = document.getDocumentElement();

        Element library = document.createElement("SystemUnitClassLib");
        library.setAttribute("Name", "Java设备模板库");
        root.appendChild(library);

        // 创建PLC模板
        Element plcTemplate = document.createElement("SystemUnitClass");
        plcTemplate.setAttribute("Name", "JavaPLC模板");
        plcTemplate.setAttribute("ID", "JAVA_PLC_TEMPLATE");
        library.appendChild(plcTemplate);

        addAttribute(plcTemplate, "品牌", "默认品牌");
        addAttribute(plcTemplate, "编程语言", "Java");
        addAttribute(plcTemplate, "I/O点数", "0");
    }

    public void saveDocument(String filename) throws Exception {
        TransformerFactory transformerFactory = TransformerFactory.newInstance();
        Transformer transformer = transformerFactory.newTransformer();
        transformer.setOutputProperty("indent", "yes");
        transformer.setOutputProperty("{http://xml.apache.org/xslt}indent-amount", "2");

        DOMSource source = new DOMSource(document);
        StreamResult result = new StreamResult(new File(filename));

        transformer.transform(source, result);
        System.out.println("✅ CAEX文档已保存: " + filename);
    }

    public void demonstrateOperations() throws Exception {
        System.out.println("=== Java CAEX 处理演示 ===\n");

        // 创建文档
        createCAEXDocument();
        System.out.println("✅ CAEX文档创建完成");

        // 添加实例层次
        addInstanceHierarchy();
        System.out.println("✅ 实例层次结构添加完成");

        // 添加模板库
        addSystemUnitClassLibrary();
        System.out.println("✅ 系统单元类库添加完成");

        // 保存文档
        saveDocument("java_caex_example.aml");

        System.out.println("\n🎉 Java CAEX 处理演示完成！");
    }

    public static void main(String[] args) {
        try {
            CAEXProcessorJava processor = new CAEXProcessorJava();
            processor.demonstrateOperations();
        } catch (Exception e) {
            System.err.println("处理过程中出错: " + e.getMessage());
            e.printStackTrace();
        }
    }
}
```

---

## 📊 CAEX 版本对比

| 版本 | 发布时间 | 主要特性 | 兼容性 |
|------|----------|----------|--------|
| CAEX 2.15 | 2012 | 基础功能 | 向下兼容 |
| CAEX 3.0 | 2016 | 增强功能，新的元素类型 | 不完全兼容2.15 |

### 从 2.15 升级到 3.0 的变化

1. **新的元素类型**：增加了更多预定义的类
2. **增强的属性系统**：更灵活的属性定义
3. **改进的接口定义**：更好的通信接口描述
4. **扩展的角色系统**：更丰富的角色分类

---

## 💡 最佳实践

### 1. 文件组织
- 使用有意义的名称和ID
- 保持层次结构清晰
- 添加适当的注释

### 2. 属性定义
- 为数值属性添加单位
- 使用一致的命名约定
- 合理使用嵌套属性

### 3. 模板使用
- 创建可重用的 SystemUnitClass
- 合理组织模板库
- 定期更新模板

### 4. 版本管理
- 在文件名中包含版本号
- 记录变更历史
- 保持向后兼容

---

## 🔍 常见错误及解决

### 错误1：XML 语法错误

**现象**：文件无法打开或解析
**原因**：标签不匹配、属性格式错误
**解决**：使用 XML 验证器检查语法

### 错误2：模式验证失败

**现象**：AutomationML Editor 显示验证错误
**原因**：不符合 CAEX 模式要求
**解决**：检查元素结构和属性定义

### 错误3：ID 冲突

**现象**：相同 ID 的元素
**原因**：ID 重复
**解决**：确保所有 ID 唯一

### 错误4：引用错误

**现象**：找不到引用的角色类或接口类
**原因**：路径错误或目标不存在
**解决**：检查引用路径的正确性

---

## 📚 相关链接

- [CAEX 规范文档](https://www.dke.de/en/standards-committees/caex)
- [CAEX 模式文件](https://www.dke.de/CAEX)
- [AutomationML CAEX 指南](https://www.automationml.org/caex-guide/)

---

## 🎯 小结

CAEX 是 AutomationML 的核心技术基础，掌握 CAEX 就掌握了 AutomationML 的本质。

**关键要点**：
- ✅ CAEX 定义了标准的 XML 结构
- ✅ 包含实例层次、模板、接口等核心元素
- ✅ 保证了不同工具间的互操作性
- ✅ 版本不断演进，功能持续增强

**下一步**：学习[实例层次结构](实例层次结构.md)，深入了解系统组织方式！

---

*本节内容基于 CAEX 3.0 规范编写*
