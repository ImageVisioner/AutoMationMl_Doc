# 什么是 AutomationML？

## 🎯 学习目标

学完本节，您将能够：
- 理解 AutomationML 的基本概念
- 认识 AutomationML 的技术本质
- 了解 AutomationML 的核心优势
- 区分 AutomationML 与其他相关技术

---

## 📖 基础概念解释

### AutomationML 是什么？

**AutomationML** 全称是 **Automation Markup Language**（自动化标记语言）。

想象您正在参观一个大型汽车制造厂：
- 数控机床轰鸣作响
- 机器人手臂精准抓取零件
- PLC 控制器监控着整个生产过程
- SCADA 系统实时显示生产数据

这些设备来自不同的厂商，用不同的软件设计，用不同的语言编程。如果没有一个统一的"语言"来描述和管理这些设备，那该多么混乱啊！

**AutomationML 就是工厂的"世界语"**，让所有设备都能用同一种方式"交流"。

### 技术本质

AutomationML 是一个基于 **XML** 的开放标准，主要用于：

1. **数据交换**：在不同自动化工具之间传递工程数据
2. **系统描述**：完整描述工厂自动化系统的结构和行为
3. **互操作性**：让不同厂商的设备和软件能够"对话"

```xml
<!-- 这就是一个简单的 AutomationML 文件 -->
<?xml version="1.0" encoding="utf-8"?>
<CAEXFile xmlns="http://www.dke.de/CAEX"
          FileName="我的工厂"
          SchemaVersion="3.0">
  <InstanceHierarchy Name="生产车间">
    <InternalElement Name="焊接机器人" ID="ROBOT001">
      <Attribute Name="品牌">
        <Value>ABB</Value>
      </Attribute>
      <Attribute Name="型号">
        <Value>IRB 2600</Value>
      </Attribute>
      <Attribute Name="负载能力">
        <Value>20</Value>
        <Unit>kg</Unit>
      </Attribute>
      <Attribute Name="工作半径">
        <Value>1650</Value>
        <Unit>mm</Unit>
      </Attribute>
      <Attribute Name="重复定位精度">
        <Value>0.05</Value>
        <Unit>mm</Unit>
      </Attribute>
      <Attribute Name="安装日期">
        <Value>2024-01-15</Value>
      </Attribute>
    </InternalElement>
  </InstanceHierarchy>
</CAEXFile>
```

**用 C# 创建这个 AML 文件：**

```csharp
using Aml.Engine;
using Aml.Engine.CAEX;

class AMLCreator
{
    static void Main()
    {
        // 创建新的 CAEX 文档
        CAEXDocument document = CAEXDocument.New_CAEXDocument();

        // 设置文档基本信息
        document.CAEXFile.FileName = "我的工厂";
        document.CAEXFile.SchemaVersion = "3.0";

        // 创建生产车间层次结构
        InstanceHierarchyType workshop = document.CAEXFile.InstanceHierarchy.Append("生产车间");

        // 添加焊接机器人
        InternalElementType robot = workshop.InternalElement.Append("焊接机器人");
        robot.ID = "ROBOT001";

        // 添加机器人属性
        AddAttribute(robot, "品牌", "ABB");
        AddAttribute(robot, "型号", "IRB 2600");
        AddAttribute(robot, "负载能力", "20", "kg");
        AddAttribute(robot, "工作半径", "1650", "mm");
        AddAttribute(robot, "重复定位精度", "0.05", "mm");
        AddAttribute(robot, "安装日期", "2024-01-15");

        // 保存文件
        document.SaveToFile("我的工厂.aml");

        Console.WriteLine("AML 文件创建成功！");
    }

    static void AddAttribute(InternalElementType element, string name, string value, string unit = null)
    {
        var attribute = element.Attribute.Append(name);
        attribute.Value = value;
        if (!string.IsNullOrEmpty(unit))
        {
            attribute.Unit = unit;
        }
    }
}
```

**用 Python 创建相同的 AML 文件：**

```python
import xml.etree.ElementTree as ET
from datetime import datetime

def create_aml_file():
    # 创建根元素
    root = ET.Element("CAEXFile")
    root.set("xmlns", "http://www.dke.de/CAEX")
    root.set("FileName", "我的工厂")
    root.set("SchemaVersion", "3.0")

    # 创建实例层次结构
    instance_hierarchy = ET.SubElement(root, "InstanceHierarchy")
    instance_hierarchy.set("Name", "生产车间")

    # 创建内部元素（机器人）
    robot = ET.SubElement(instance_hierarchy, "InternalElement")
    robot.set("Name", "焊接机器人")
    robot.set("ID", "ROBOT001")

    # 添加属性
    attributes = [
        ("品牌", "ABB", None),
        ("型号", "IRB 2600", None),
        ("负载能力", "20", "kg"),
        ("工作半径", "1650", "mm"),
        ("重复定位精度", "0.05", "mm"),
        ("安装日期", datetime.now().strftime("%Y-%m-%d"), None)
    ]

    for attr_name, attr_value, unit in attributes:
        attr_element = ET.SubElement(robot, "Attribute")
        attr_element.set("Name", attr_name)

        value_element = ET.SubElement(attr_element, "Value")
        value_element.text = attr_value

        if unit:
            unit_element = ET.SubElement(attr_element, "Unit")
            unit_element.text = unit

    # 创建XML树并保存
    tree = ET.ElementTree(root)
    tree.write("我的工厂_python.aml", encoding="utf-8", xml_declaration=True)

    print("AML 文件创建成功！")

if __name__ == "__main__":
    create_aml_file()
```

**用 JavaScript/Node.js 创建 AML 文件：**

```javascript
const fs = require('fs');
const { create } = require('xmlbuilder2');

function createAMLFile() {
    const root = create({ version: '1.0', encoding: 'UTF-8' })
        .ele('CAEXFile', {
            xmlns: 'http://www.dke.de/CAEX',
            FileName: '我的工厂',
            SchemaVersion: '3.0'
        })
        .ele('InstanceHierarchy', { Name: '生产车间' })
        .ele('InternalElement', { Name: '焊接机器人', ID: 'ROBOT001' });

    // 添加属性
    const attributes = [
        { name: '品牌', value: 'ABB' },
        { name: '型号', value: 'IRB 2600' },
        { name: '负载能力', value: '20', unit: 'kg' },
        { name: '工作半径', value: '1650', unit: 'mm' },
        { name: '重复定位精度', value: '0.05', unit: 'mm' },
        { name: '安装日期', value: new Date().toISOString().split('T')[0] }
    ];

    attributes.forEach(attr => {
        const attrElement = root.ele('Attribute', { Name: attr.name });
        attrElement.ele('Value').txt(attr.value);
        if (attr.unit) {
            attrElement.ele('Unit').txt(attr.unit);
        }
    });

    // 生成XML字符串
    const xml = root.end({ prettyPrint: true });

    // 保存文件
    fs.writeFileSync('我的工厂_js.aml', xml);

    console.log('AML 文件创建成功！');
}

createAMLFile();
```

---

## 🔍 深入理解

### XML 基础

AutomationML 使用 **XML（可扩展标记语言）** 作为基础技术。

XML 的特点：
- **人类可读**：用普通的文本编辑器就能阅读
- **结构化**：有清晰的层次结构
- **可扩展**：可以自定义标签和属性
- **标准化**：国际标准，广泛支持

```xml
<!-- XML 基本结构 -->
<根元素 属性名="属性值">
  <子元素>内容</子元素>
  <另一个子元素 属性="值">
    <孙子元素>更多内容</孙子元素>
  </另一个子元素>
</根元素>
```

### CAEX 标准

AutomationML 基于 **CAEX（Computer Aided Engineering Exchange）** 标准。

CAEX 的作用就像英语语法规则：
- 定义了标准的"词汇"（元素名称）
- 规定了标准的"语法"（结构规则）
- 确保所有 AutomationML 文件都能被正确理解

### 版本演进

AutomationML 有多个版本：
- **Version 1.x**：早期版本，基础功能
- **Version 2.x**：增加更多功能和工具支持
- **Version 3.x**（当前）**：最新版本，功能最完善

---

## 🌟 核心优势

### 1. 开放性

**不依赖特定厂商**的技术栈：
- 不是西门子的专利
- 不是 ABB 的专有格式
- 任何人都可以免费使用

### 2. 标准化

基于国际标准 **IEC 62714**：
- 获得国际认可
- 长期稳定发展
- 广泛的行业支持

### 3. 可扩展性

可以描述各种类型的自动化系统：
- 离散制造（汽车、电子产品）
- 过程工业（化工、制药）
- 物流系统（仓库、配送中心）
- 能源管理（智能电网）

### 4. 互操作性

打破"信息孤岛"：
- CAD 软件可以导出 AML
- PLC 编程工具可以导入 AML
- SCADA 系统可以读取 AML
- ERP 系统可以集成 AML

---

## 📊 与其他技术的比较

### AutomationML vs CAD 文件

| 方面 | AutomationML | CAD 文件 |
|------|-------------|----------|
| 主要用途 | 描述功能和行为 | 描述几何形状 |
| 数据类型 | 系统结构、参数、逻辑 | 三维模型、尺寸、公差 |
| 使用场景 | 系统集成、仿真、维护 | 设计绘图、制造加工 |
| 可读性 | 人类可读的 XML | 二进制或专用格式 |

**简单说**：
- CAD 文件告诉您"这个东西长什么样"
- AML 文件告诉您"这个东西怎么工作"

### AutomationML vs PLC 程序

| 方面 | AutomationML | PLC 程序 |
|------|-------------|----------|
| 语言类型 | 描述性语言 | 编程语言 |
| 主要功能 | 数据交换 | 控制逻辑 |
| 执行方式 | 不执行，只描述 | 可在 PLC 中运行 |
| 使用阶段 | 设计、集成阶段 | 运行、控制阶段 |

**简单说**：
- PLC 程序是"做什么"
- AML 是"系统里有什么"

### AutomationML vs OPC UA

| 方面 | AutomationML | OPC UA |
|------|-------------|----------|
| 主要用途 | 静态数据交换 | 实时通信 |
| 数据类型 | 工程数据、配置 | 运行时数据、状态 |
| 传输方式 | 文件交换 | 网络通信 |
| 使用场景 | 系统设计、离线配置 | 实时监控、控制 |

**简单说**：
- AML 是"设计图纸"
- OPC UA 是"实时对话"

---

## 🎨 实际应用场景

### 1. 工厂规划 - 完整生产线建模

**XML 描述：**
```xml
<!-- 描述整个工厂布局 -->
<InstanceHierarchy Name="汽车装配厂">
  <InternalElement Name="冲压车间">
    <InternalElement Name="冲压机1" ID="PRESS001">
      <Attribute Name="吨位"><Value>500</Value><Unit>吨</Unit></Attribute>
      <Attribute Name="冲压速度"><Value>60</Value><Unit>次/分钟</Unit></Attribute>
      <Attribute Name="安装位置X"><Value>1000</Value><Unit>mm</Unit></Attribute>
      <Attribute Name="安装位置Y"><Value>500</Value><Unit>mm</Unit></Attribute>
    </InternalElement>
  </InternalElement>

  <InternalElement Name="焊接车间">
    <InternalElement Name="焊接机器人" ID="WELD001">
      <Attribute Name="品牌"><Value>FANUC</Value></Attribute>
      <Attribute Name="型号"><Value>ARC Mate 120iC</Value></Attribute>
      <Attribute Name="负载能力"><Value>25</Value><Unit>kg</Unit></Attribute>
    </InternalElement>
  </InternalElement>
</InstanceHierarchy>
```

**C# 工厂规划代码：**

```csharp
using Aml.Engine;
using Aml.Engine.CAEX;

class FactoryPlanner
{
    public static CAEXDocument CreateFactoryLayout()
    {
        var document = CAEXDocument.New_CAEXDocument();
        document.CAEXFile.FileName = "汽车装配厂布局";
        document.CAEXFile.SchemaVersion = "3.0";

        var factory = document.CAEXFile.InstanceHierarchy.Append("汽车装配厂");

        // 添加冲压车间
        var stampingShop = factory.InternalElement.Append("冲压车间");
        var press1 = stampingShop.InternalElement.Append("冲压机1");
        press1.ID = "PRESS001";

        AddAttribute(press1, "吨位", "500", "吨");
        AddAttribute(press1, "冲压速度", "60", "次/分钟");
        AddAttribute(press1, "安装位置X", "1000", "mm");
        AddAttribute(press1, "安装位置Y", "500", "mm");
        AddAttribute(press1, "设备状态", "运行中");

        // 添加焊接车间
        var weldingShop = factory.InternalElement.Append("焊接车间");
        var robot1 = weldingShop.InternalElement.Append("焊接机器人");
        robot1.ID = "WELD001";

        AddAttribute(robot1, "品牌", "FANUC");
        AddAttribute(robot1, "型号", "ARC Mate 120iC");
        AddAttribute(robot1, "负载能力", "25", "kg");
        AddAttribute(robot1, "工作半径", "1813", "mm");
        AddAttribute(robot1, "安装位置X", "5000", "mm");
        AddAttribute(robot1, "安装位置Y", "800", "mm");

        return document;
    }

    public static void ExportToSimulation(CAEXDocument document)
    {
        // 导出为仿真软件格式
        var simulationData = new
        {
            FactoryName = document.CAEXFile.InstanceHierarchy.First().Name,
            Equipment = document.CAEXFile.InstanceHierarchy
                .Descendants<InternalElementType>()
                .Where(e => e.ID != null)
                .Select(e => new
                {
                    Id = e.ID,
                    Name = e.Name,
                    PositionX = e.Attribute.FirstOrDefault(a => a.Name == "安装位置X")?.Value,
                    PositionY = e.Attribute.FirstOrDefault(a => a.Name == "安装位置Y")?.Value,
                    Type = GetEquipmentType(e)
                })
        };

        // 这里可以序列化为 JSON 发送给仿真软件
        Console.WriteLine($"导出 {simulationData.Equipment.Count()} 台设备到仿真系统");
    }

    private static string GetEquipmentType(InternalElementType element)
    {
        if (element.Name.Contains("冲压")) return "press";
        if (element.Name.Contains("机器人")) return "robot";
        return "other";
    }

    private static void AddAttribute(InternalElementType element, string name, string value, string unit = null)
    {
        var attribute = element.Attribute.Append(name);
        attribute.Value = value;
        if (!string.IsNullOrEmpty(unit))
            attribute.Unit = unit;
    }
}
```

### 2. 设备维护管理系统

**XML 维护记录：**
```xml
<!-- 记录设备维护信息 -->
<InternalElement Name="维护管理系统" ID="MAINT_SYSTEM">
  <InternalElement Name="设备维护档案" ID="MAINT001">
  <Attribute Name="设备型号"><Value>IRB 2600</Value></Attribute>
    <Attribute Name="设备ID"><Value>ROBOT001</Value></Attribute>
  <Attribute Name="维护周期"><Value>6</Value><Unit>月</Unit></Attribute>
    <Attribute Name="上次维护日期"><Value>2024-01-15</Value></Attribute>
    <Attribute Name="下次维护日期"><Value>2024-07-15</Value></Attribute>
  <Attribute Name="更换零件">
      <Attribute Name="轴承型号"><Value>SKF 6205</Value></Attribute>
      <Attribute Name="润滑油型号"><Value>Shell Tonna S2 M</Value></Attribute>
      <Attribute Name="滤芯型号"><Value>Pall HC8314</Value></Attribute>
    </Attribute>
    <Attribute Name="维护历史">
      <Attribute Name="2024-01-15">
        <Attribute Name="维护类型"><Value>定期保养</Value></Attribute>
        <Attribute Name="维护内容"><Value>更换润滑油、检查轴承</Value></Attribute>
        <Attribute Name="维护人员"><Value>张三</Value></Attribute>
      </Attribute>
  </Attribute>
  </InternalElement>
</InternalElement>
```

**C# 维护管理系统：**

```csharp
using Aml.Engine;
using Aml.Engine.CAEX;
using System.Collections.Generic;

class MaintenanceManager
{
    private readonly CAEXDocument _maintenanceDoc;

    public MaintenanceManager()
    {
        _maintenanceDoc = CAEXDocument.New_CAEXDocument();
        _maintenanceDoc.CAEXFile.FileName = "设备维护管理系统";
        InitializeMaintenanceSystem();
    }

    private void InitializeMaintenanceSystem()
    {
        var maintenanceSystem = _maintenanceDoc.CAEXFile.InstanceHierarchy
            .Append("设备维护管理系统");
    }

    public void AddEquipmentMaintenanceRecord(string equipmentId, string model,
        int maintenanceIntervalMonths, Dictionary<string, string> spareParts)
    {
        var maintenanceSystem = _maintenanceDoc.CAEXFile.InstanceHierarchy.First();

        var record = maintenanceSystem.InternalElement.Append($"维护档案_{equipmentId}");
        record.ID = $"MAINT_{equipmentId}";

        AddAttribute(record, "设备ID", equipmentId);
        AddAttribute(record, "设备型号", model);
        AddAttribute(record, "维护周期", maintenanceIntervalMonths.ToString(), "月");
        AddAttribute(record, "上次维护日期", DateTime.Now.AddMonths(-maintenanceIntervalMonths).ToString("yyyy-MM-dd"));
        AddAttribute(record, "下次维护日期", DateTime.Now.ToString("yyyy-MM-dd"));

        // 添加备件信息
        if (spareParts.Any())
        {
            var sparePartsAttr = record.Attribute.Append("更换零件");
            foreach (var part in spareParts)
            {
                AddAttribute(sparePartsAttr, part.Key, part.Value);
            }
        }
    }

    public void RecordMaintenanceActivity(string equipmentId, string maintenanceType,
        string description, string technician)
    {
        var record = FindMaintenanceRecord(equipmentId);
        if (record == null) return;

        var historyAttr = record.Attribute.FirstOrDefault(a => a.Name == "维护历史");
        if (historyAttr == null)
        {
            historyAttr = record.Attribute.Append("维护历史");
        }

        var today = DateTime.Now.ToString("yyyy-MM-dd");
        var activity = historyAttr.Attribute.Append(today);

        AddAttribute(activity, "维护类型", maintenanceType);
        AddAttribute(activity, "维护内容", description);
        AddAttribute(activity, "维护人员", technician);
        AddAttribute(activity, "维护时间", DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss"));

        // 更新下次维护日期
        UpdateNextMaintenanceDate(record);
    }

    public List<MaintenanceAlert> GetUpcomingMaintenanceAlerts(int daysAhead = 30)
    {
        var alerts = new List<MaintenanceAlert>();
        var maintenanceSystem = _maintenanceDoc.CAEXFile.InstanceHierarchy.First();

        foreach (var record in maintenanceSystem.InternalElement)
        {
            var nextMaintenance = record.Attribute.FirstOrDefault(a => a.Name == "下次维护日期");
            if (nextMaintenance != null && DateTime.TryParse(nextMaintenance.Value, out DateTime nextDate))
            {
                var daysUntilMaintenance = (nextDate - DateTime.Now).Days;
                if (daysUntilMaintenance <= daysAhead && daysUntilMaintenance >= 0)
                {
                    alerts.Add(new MaintenanceAlert
                    {
                        EquipmentId = record.Attribute.First(a => a.Name == "设备ID").Value,
                        DaysUntilMaintenance = daysUntilMaintenance,
                        NextMaintenanceDate = nextDate
                    });
                }
            }
        }

        return alerts.OrderBy(a => a.DaysUntilMaintenance).ToList();
    }

    private InternalElementType FindMaintenanceRecord(string equipmentId)
    {
        var maintenanceSystem = _maintenanceDoc.CAEXFile.InstanceHierarchy.First();
        return maintenanceSystem.InternalElement
            .FirstOrDefault(e => e.Attribute.Any(a =>
                a.Name == "设备ID" && a.Value == equipmentId));
    }

    private void UpdateNextMaintenanceDate(InternalElementType record)
    {
        var intervalAttr = record.Attribute.FirstOrDefault(a => a.Name == "维护周期");
        if (intervalAttr != null && int.TryParse(intervalAttr.Value, out int months))
        {
            var nextDate = DateTime.Now.AddMonths(months);
            var nextMaintenanceAttr = record.Attribute.FirstOrDefault(a => a.Name == "下次维护日期");
            if (nextMaintenanceAttr != null)
            {
                nextMaintenanceAttr.Value = nextDate.ToString("yyyy-MM-dd");
            }
            else
            {
                AddAttribute(record, "下次维护日期", nextDate.ToString("yyyy-MM-dd"));
            }
        }
    }

    private void AddAttribute(InternalElementType element, string name, string value, string unit = null)
    {
        var attribute = element.Attribute.Append(name);
        attribute.Value = value;
        if (!string.IsNullOrEmpty(unit))
            attribute.Unit = unit;
    }

    public void SaveMaintenanceData()
    {
        _maintenanceDoc.SaveToFile("设备维护管理系统.aml");
        Console.WriteLine("维护数据已保存");
    }
}

class MaintenanceAlert
{
    public string EquipmentId { get; set; }
    public int DaysUntilMaintenance { get; set; }
    public DateTime NextMaintenanceDate { get; set; }
}

// 使用示例
class MaintenanceExample
{
    static void Main()
    {
        var maintenanceManager = new MaintenanceManager();

        // 添加设备维护记录
        var spareParts = new Dictionary<string, string>
        {
            ["轴承型号"] = "SKF 6205",
            ["润滑油型号"] = "Shell Tonna S2 M",
            ["滤芯型号"] = "Pall HC8314"
        };

        maintenanceManager.AddEquipmentMaintenanceRecord(
            "ROBOT001", "IRB 2600", 6, spareParts);

        // 记录维护活动
        maintenanceManager.RecordMaintenanceActivity(
            "ROBOT001", "定期保养", "更换润滑油、检查轴承", "张三");

        // 检查即将到期的维护
        var alerts = maintenanceManager.GetUpcomingMaintenanceAlerts(30);
        foreach (var alert in alerts)
        {
            Console.WriteLine($"设备 {alert.EquipmentId} 还有 {alert.DaysUntilMaintenance} 天需要维护");
        }

        maintenanceManager.SaveMaintenanceData();
    }
}
```

### 3. 系统集成与接口管理

**XML 系统集成描述：**
```xml
<!-- 描述不同系统间的接口 -->
<InterfaceClassLib Name="通信接口">
  <InterfaceClass Name="Profinet接口" ID="PN_IF">
    <Attribute Name="协议版本"><Value>2.4</Value></Attribute>
    <Attribute Name="传输速率"><Value>100</Value><Unit>Mbps</Unit></Attribute>
    <Attribute Name="最大节点数"><Value>256</Value></Attribute>
    <Attribute Name="响应时间"><Value>10</Value><Unit>ms</Unit></Attribute>
  </InterfaceClass>

  <InterfaceClass Name="OPCUA接口" ID="OPCUA_IF">
    <Attribute Name="协议版本"><Value>1.04</Value></Attribute>
    <Attribute Name="安全策略"><Value>Basic256Sha256</Value></Attribute>
    <Attribute Name="认证方式"><Value>用户名密码</Value></Attribute>
  </InterfaceClass>
</InterfaceClassLib>

<InstanceHierarchy Name="系统集成">
  <InternalElement Name="MES系统" ID="MES001">
    <Attribute Name="系统类型"><Value>制造执行系统</Value></Attribute>
    <Attribute Name="集成接口">
      <Attribute Name="数据库接口"><Value>SQL Server</Value></Attribute>
      <Attribute Name="WebAPI"><Value>RESTful</Value></Attribute>
    </Attribute>
  </InternalElement>
</InstanceHierarchy>
```

**C# 系统集成代码：**

```csharp
using Aml.Engine;
using Aml.Engine.CAEX;

class SystemIntegrationManager
{
    private readonly CAEXDocument _integrationDoc;

    public SystemIntegrationManager()
    {
        _integrationDoc = CAEXDocument.New_CAEXDocument();
        _integrationDoc.CAEXFile.FileName = "系统集成配置";
        InitializeInterfaceLibrary();
    }

    private void InitializeInterfaceLibrary()
    {
        // 创建接口类库
        var interfaceLib = _integrationDoc.CAEXFile.InterfaceClassLib.Append("通信接口");

        // 添加 Profinet 接口
        var profinetIf = interfaceLib.InterfaceClass.Append("Profinet接口");
        profinetIf.ID = "PN_IF";
        AddAttribute(profinetIf, "协议版本", "2.4");
        AddAttribute(profinetIf, "传输速率", "100", "Mbps");
        AddAttribute(profinetIf, "最大节点数", "256");
        AddAttribute(profinetIf, "响应时间", "10", "ms");

        // 添加 OPC UA 接口
        var opcuaIf = interfaceLib.InterfaceClass.Append("OPCUA接口");
        opcuaIf.ID = "OPCUA_IF";
        AddAttribute(opcuaIf, "协议版本", "1.04");
        AddAttribute(opcuaIf, "安全策略", "Basic256Sha256");
        AddAttribute(opcuaIf, "认证方式", "用户名密码");
    }

    public void AddIntegratedSystem(string systemName, string systemType,
        Dictionary<string, string> interfaces)
    {
        var integrationHierarchy = _integrationDoc.CAEXFile.InstanceHierarchy
            .FirstOrDefault(h => h.Name == "系统集成");

        if (integrationHierarchy == null)
        {
            integrationHierarchy = _integrationDoc.CAEXFile.InstanceHierarchy
                .Append("系统集成");
        }

        var system = integrationHierarchy.InternalElement.Append(systemName);
        system.ID = $"{systemType.ToUpper()}_{DateTime.Now:yyyyMMddHHmmss}";

        AddAttribute(system, "系统类型", systemType);

        if (interfaces.Any())
        {
            var interfacesAttr = system.Attribute.Append("集成接口");
            foreach (var interface_ in interfaces)
            {
                AddAttribute(interfacesAttr, interface_.Key, interface_.Value);
            }
        }
    }

    public bool ValidateSystemIntegration(string systemId)
    {
        var system = FindSystemById(systemId);
        if (system == null) return false;

        // 检查必要的接口
        var interfaces = system.Attribute.FirstOrDefault(a => a.Name == "集成接口");
        if (interfaces == null) return false;

        // 检查数据库接口
        var dbInterface = interfaces.Attribute.FirstOrDefault(a => a.Name.Contains("数据库"));
        if (dbInterface == null) return false;

        // 检查通信接口
        var commInterface = interfaces.Attribute.FirstOrDefault(a => a.Name.Contains("通信"));
        if (commInterface == null) return false;

        return true;
    }

    public void GenerateIntegrationReport()
    {
        var integrationHierarchy = _integrationDoc.CAEXFile.InstanceHierarchy
            .FirstOrDefault(h => h.Name == "系统集成");

        if (integrationHierarchy == null)
        {
            Console.WriteLine("没有找到系统集成配置");
            return;
        }

        Console.WriteLine("=== 系统集成报告 ===");
        Console.WriteLine($"集成系统数量: {integrationHierarchy.InternalElement.Count()}");

        foreach (var system in integrationHierarchy.InternalElement)
        {
            var systemType = system.Attribute.FirstOrDefault(a => a.Name == "系统类型")?.Value ?? "未知";
            var isValid = ValidateSystemIntegration(system.ID);

            Console.WriteLine($"- {system.Name} ({systemType}): {(isValid ? "集成正常" : "需要检查")}");

            var interfaces = system.Attribute.FirstOrDefault(a => a.Name == "集成接口");
            if (interfaces != null)
            {
                Console.WriteLine("  接口配置:");
                foreach (var interface_ in interfaces.Attribute)
                {
                    Console.WriteLine($"    {interface_.Name}: {interface_.Value}");
                }
            }
        }
    }

    private InternalElementType FindSystemById(string systemId)
    {
        return _integrationDoc.CAEXFile.InstanceHierarchy
            .Descendants<InternalElementType>()
            .FirstOrDefault(e => e.ID == systemId);
    }

    private void AddAttribute(InternalElementType element, string name, string value, string unit = null)
    {
        var attribute = element.Attribute.Append(name);
        attribute.Value = value;
        if (!string.IsNullOrEmpty(unit))
            attribute.Unit = unit;
    }

    public void SaveIntegrationConfig()
    {
        _integrationDoc.SaveToFile("系统集成配置.aml");
        Console.WriteLine("集成配置已保存");
    }
}

// 使用示例
class IntegrationExample
{
    static void Main()
    {
        var integrationManager = new SystemIntegrationManager();

        // 添加MES系统
        var mesInterfaces = new Dictionary<string, string>
        {
            ["数据库接口"] = "SQL Server 2019",
            ["WebAPI"] = "RESTful",
            ["消息队列"] = "RabbitMQ"
        };
        integrationManager.AddIntegratedSystem("MES系统", "制造执行系统", mesInterfaces);

        // 添加ERP系统
        var erpInterfaces = new Dictionary<string, string>
        {
            ["数据库接口"] = "Oracle 19c",
            ["Web服务"] = "SOAP",
            ["文件交换"] = "SFTP"
        };
        integrationManager.AddIntegratedSystem("ERP系统", "企业资源规划", erpInterfaces);

        // 生成集成报告
        integrationManager.GenerateIntegrationReport();

        // 保存配置
        integrationManager.SaveIntegrationConfig();
    }
}
```

---

## 🛠️ 常用工具

### 1. 文本编辑器
- **VS Code**：免费，支持 XML 语法高亮
- **Notepad++**：轻量级，支持 XML 格式化
- **XML Notepad**：微软官方 XML 编辑器

### 2. 专用编辑器
- **AutomationML Editor**：官方图形化编辑器
- **Eclipse AutomationML**：基于 Eclipse 的开发环境

### 3. 编程库
- **AMLEngine2.1**：.NET 编程接口
- **AMLToolkit**：UI 组件库

---

## 💡 最佳实践

### 1. 文件命名
- 使用描述性名称：`汽车装配线.aml`
- 包含版本信息：`生产线_v2.1.aml`
- 避免特殊字符：只使用字母、数字、下划线

### 2. 结构组织
- 保持层次清晰：工厂 → 车间 → 设备
- 使用有意义的 ID：`ROBOT_001` 而不是 `ABC123`
- 添加注释说明重要部分

### 3. 属性定义
- 为数值添加单位：`<Unit>kg</Unit>`
- 使用一致的命名约定
- 添加描述性注释

---

## 📚 相关链接

- [AutomationML 官网](https://www.automationml.org/)
- [CAEX 规范文档](https://www.dke.de/en/standards-committees/caex)
- [IEC 62714 标准](https://www.iec.ch/)
- [GitHub 组织](https://github.com/automationml)

---

## 🎯 小结

恭喜您完成了 AutomationML 的基础概念学习！

**关键要点回顾**：
- ✅ AutomationML 是工厂的"世界语"
- ✅ 基于 XML 和 CAEX 标准
- ✅ 主要用于数据交换和系统描述
- ✅ 具有开放性、标准化、可扩展性
- ✅ 区别于 CAD 文件、PLC 程序、OPC UA

**下一步**：继续学习[为什么需要 AutomationML](为什么需要AutomationML.md)，了解它的实际价值！

---

*本节内容基于 AutomationML 官方文档编写*
