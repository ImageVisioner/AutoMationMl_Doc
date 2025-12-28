# AutomationML 完整使用指南



## 🎯 前言

**亲爱的初学者朋友们**，欢迎来到 AutomationML 的世界！如果您是第一次听说 AutomationML，不要担心，我们会从最基础的概念开始，一步步带您深入了解这个神奇的技术。

想象一下：您正在管理一个大型工厂，有成百上千台机器、复杂的生产线，还有各种自动化设备。如果没有一个统一的"语言"来描述和管理这些设备，那该多么混乱啊！

AutomationML 就像工厂的"世界语"，让所有设备都能用同一种方式"交流"。这不是科幻电影，这是工业4.0的现实！



---

本文档基于 AutomationML 官方 GitHub 组织 (https://github.com/automationml) 的资源编写
最后更新时间：2025年12月21日  

作者邮箱：imagevisioner@outlook.com
## 📖 目录

1. [什么是 AutomationML？](#什么是-automationml)
2. [为什么需要 AutomationML？](#为什么需要-automationml)
3. [核心组件详解](#核心组件详解)
4. [开发工具介绍](#开发工具介绍)
5. [实战教程](#实战教程)
6. [扩展应用](#扩展应用)
7. [学习资源](#学习资源)
8. [常见问题](#常见问题)

---

## 🔍 什么是 AutomationML？

### 基础概念解释

**AutomationML** 全称是 **Automation Markup Language**（自动化标记语言）。

> 打个比方：如果把工厂比作一个大型乐团，那么：
> - 传统的 PLC 编程语言就像乐谱
> - CAD 软件就像乐器设计图
> - 而 AutomationML 就像乐团的总谱，它告诉每个人该怎么配合演奏！

### 技术本质

AutomationML 是一个基于 XML 的开放标准，主要用于：

- **数据交换**：在不同自动化工具之间传递工程数据
- **系统描述**：完整描述工厂自动化系统的结构和行为
- **互操作性**：让不同厂商的设备和软件能够"对话"

### 核心优势

1. **开放性**：不依赖特定厂商的技术
2. **标准化**：基于国际标准 CAEX (Computer Aided Engineering Exchange)
3. **可扩展**：可以描述各种类型的自动化系统
4. **易理解**：基于人类可读的 XML 格式

---

## 🤔 为什么需要 AutomationML？

### 传统工厂的痛点

想象您是一家汽车制造厂的老板：

- 您用 **Siemens** 的 PLC 控制生产线
- 用 **ABB** 的机器人抓取零件
- 用 **Rockwell** 的 SCADA 系统监控
- 用 **PTC** 的软件设计产品

**问题来了**：这些系统"说"不同的"语言"，数据无法共享！

### AutomationML 的解决方案

```xml
<!-- 这就是 AutomationML 的"魔力" -->
<CAEXFile xmlns="http://www.dke.de/CAEX">
  <InstanceHierarchy Name="我的汽车工厂">
    <InternalElement Name="Siemens_PLC" ID="PLC001">
      <RoleRequirements>
        <RoleRequirement RefBaseRoleClassPath="AutomationMLBaseRoleClassLib/AutomationMLBaseRole/ControlSystem">
          <Attribute Name="品牌">
            <Value>Siemens</Value>
          </Attribute>
        </RoleRequirement>
      </RoleRequirements>
    </InternalElement>

    <InternalElement Name="ABB_机器人" ID="ROBOT001">
      <RoleRequirements>
        <RoleRequirement RefBaseRoleClassPath="AutomationMLBaseRoleClassLib/AutomationMLBaseRole/HandlingSystem">
          <Attribute Name="品牌">
            <Value>ABB</Value>
          </Attribute>
        </RoleRequirement>
      </RoleRequirements>
    </InternalElement>
  </InstanceHierarchy>
</CAEXFile>
```

现在，所有设备都能"听懂"彼此的"语言"了！

### 实际应用场景

1. **工厂规划**：设计师可以用 AML 描述整个工厂布局
2. **设备集成**：新设备加入工厂时，可以直接导入 AML 描述
3. **维护管理**：维修人员可以查看设备的 AML 文档了解结构
4. **仿真测试**：工程师可以用 AML 数据进行虚拟测试

---

## 🏗️ 核心组件详解

### 1. CAEX (Computer Aided Engineering Exchange)

CAEX 是 AutomationML 的基础，就像英语语法规则一样。

```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- 这是 XML 声明，告诉计算机这是 XML 文件 -->
<CAEXFile xmlns="http://www.dke.de/CAEX"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://www.dke.de/CAEX CAEX_ClassModel_V.3.0.xsd"
          FileName="我的工厂"
          SchemaVersion="3.0"
          Timestamp="2024-12-21T10:00:00">
  <!-- 这里放我们的工厂描述 -->
</CAEXFile>
```

### 2. InstanceHierarchy（实例层次结构）

这是工厂的"组织架构图"。

```xml
<InstanceHierarchy Name="北京工厂">
  <!-- 顶级元素：整个工厂 -->
  <InternalElement Name="总装车间" ID="WORKSHOP001">
    <!-- 子元素：生产线 -->
    <InternalElement Name="生产线A" ID="LINE001">
      <!-- 孙子元素：具体设备 -->
      <InternalElement Name="焊接机器人" ID="ROBOT001">
        <RoleRequirements>
          <RoleRequirement RefBaseRoleClassPath="AutomationMLBaseRoleClassLib/AutomationMLBaseRole/HandlingSystem">
            <Attribute Name="负载能力">
              <Value>50</Value>
              <Unit>kg</Unit>
            </Attribute>
            <Attribute Name="工作半径">
              <Value>2000</Value>
              <Unit>mm</Unit>
            </Attribute>
          </RoleRequirement>
        </RoleRequirements>
      </InternalElement>
    </InternalElement>
  </InternalElement>
</InstanceHierarchy>
```

### 3. SystemUnitClass（系统单元类）

这是设备的"模板"或"图纸"。

```xml
<SystemUnitClassLib Name="我的设备库">
  <SystemUnitClass Name="通用机器人模板" ID="ROBOT_TEMPLATE">
    <Attribute Name="品牌">
      <Value>未指定</Value>
    </Attribute>
    <Attribute Name="型号">
      <Value>未指定</Value>
    </Attribute>
    <InternalElement Name="控制器" ID="CONTROLLER">
      <Attribute Name="CPU型号">
        <Value>未指定</Value>
      </Attribute>
    </InternalElement>
  </SystemUnitClass>
</SystemUnitClassLib>
```

### 4. InterfaceClass（接口类）

描述设备如何与其他设备"连接"。

```xml
<InterfaceClassLib Name="通信接口">
  <InterfaceClass Name="Ethernet接口" ID="ETHERNET_IF">
    <Attribute Name="协议">
      <Value>Ethernet/IP</Value>
    </Attribute>
    <Attribute Name="速度">
      <Value>100</Value>
      <Unit>Mbps</Unit>
    </Attribute>
  </InterfaceClass>

  <InterfaceClass Name="数字输入" ID="DIGITAL_IN">
    <Attribute Name="电压等级">
      <Value>24</Value>
      <Unit>VDC</Unit>
    </Attribute>
  </InterfaceClass>
</InterfaceClassLib>
```

---

## 🛠️ 开发工具介绍

### 1. AMLEngine2.1 - .NET 编程接口

**这是什么？**
想象您是一位程序员，想用 C# 代码来读写 AML 文件。AMLEngine 就是您的"翻译官"！

**主要功能：**
- 读取和写入 AML 文件
- 验证 AML 数据结构
- 提供面向对象的 API

**安装方法：**
```bash
# 使用 NuGet 包管理器
Install-Package Aml.Engine
```

**使用示例：**

```csharp
using Aml.Engine;  // 引入 AutomationML 引擎
using Aml.Engine.CAEX;
using System;
using System.Linq;

class Program
{
    static void Main()
    {
        Console.WriteLine("=== AutomationML 工厂管理系统 ===\n");

        try
        {
            // 1. 创建工厂模型
            var factory = CreateFactoryModel();
            Console.WriteLine("✅ 工厂模型创建成功");

            // 2. 添加生产线设备
            AddProductionLine(factory);
            Console.WriteLine("✅ 生产线设备添加成功");

            // 3. 配置设备参数
            ConfigureDevices(factory);
            Console.WriteLine("✅ 设备参数配置成功");

            // 4. 验证并保存
            ValidateAndSave(factory);

            // 5. 演示查询功能
            DemonstrateQueries(factory);

            Console.WriteLine("\n🎉 工厂建模完成！");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"❌ 处理过程中出错: {ex.Message}");
        }
    }

    static CAEXDocument CreateFactoryModel()
    {
        var document = CAEXDocument.New_CAEXDocument();
        document.CAEXFile.FileName = "智能制造工厂";
        document.CAEXFile.SchemaVersion = "3.0";
        document.CAEXFile.Timestamp = DateTime.Now;

        return document;
    }

    static void AddProductionLine(CAEXDocument document)
    {
        var factory = document.CAEXFile.InstanceHierarchy.Append("北京现代汽车工厂");

        // 添加总装车间
        var assemblyShop = factory.InternalElement.Append("总装车间");
        assemblyShop.ID = "ASSEMBLY_001";

        // 添加焊接生产线
        var weldingLine = assemblyShop.InternalElement.Append("焊接生产线");
        weldingLine.ID = "WELDING_LINE_001";

        // 添加具体设备
        var robot1 = weldingLine.InternalElement.Append("ABB_IRB6700");
        robot1.ID = "ROBOT_W001";

        var robot2 = weldingLine.InternalElement.Append("KUKA_KR_QUANTEC");
        robot2.ID = "ROBOT_W002";

        var plc = weldingLine.InternalElement.Append("Siemens_S7_1500");
        plc.ID = "PLC_W001";
    }

    static void ConfigureDevices(CAEXDocument document)
    {
        var factory = document.CAEXFile.InstanceHierarchy.First();

        // 配置机器人参数
        ConfigureRobot(factory, "ROBOT_W001", "ABB_IRB6700", 300, 3.2);
        ConfigureRobot(factory, "ROBOT_W002", "KUKA_KR_QUANTEC", 240, 2.8);

        // 配置PLC参数
        var plc = factory.Descendants<InternalElementType>()
            .First(e => e.ID == "PLC_W001");

        AddAttribute(plc, "品牌", "Siemens");
        AddAttribute(plc, "型号", "S7-1516-3 PN/DP");
        AddAttribute(plc, "CPU类型", "1516-3 PN/DP");
        AddAttribute(plc, "内存", "5", "MB");
        AddAttribute(plc, "I/O模块数", "32");
        AddAttribute(plc, "PROFIBUS接口", "是");
        AddAttribute(plc, "PROFINET接口", "是");
        AddAttribute(plc, "通信速率", "1000", "Mbps");
    }

    static void ConfigureRobot(InstanceHierarchyType factory, string robotId,
                              string model, double payload, double reach)
    {
        var robot = factory.Descendants<InternalElementType>()
            .First(e => e.ID == robotId);

        AddAttribute(robot, "品牌", model.Split('_')[0]);
        AddAttribute(robot, "型号", model.Split('_')[1]);
        AddAttribute(robot, "负载能力", payload.ToString(), "kg");
        AddAttribute(robot, "工作半径", reach.ToString(), "m");
        AddAttribute(robot, "重复定位精度", "0.05", "mm");
        AddAttribute(robot, "自由度", "6");
        AddAttribute(robot, "安装方式", "地面安装");
        AddAttribute(robot, "防护等级", "IP67");
        AddAttribute(robot, "工作温度", "-10 到 45", "°C");
    }

    static void AddAttribute(InternalElementType element, string name,
                           string value, string unit = null)
    {
        var attribute = element.Attribute.Append(name);
        attribute.Value = value;
        if (!string.IsNullOrEmpty(unit))
            attribute.Unit = unit;
    }

    static void ValidateAndSave(CAEXDocument document)
    {
        // 验证文档
        var validationResult = document.Validate();
        if (validationResult.IsValid)
        {
            Console.WriteLine("✅ AML 文档验证通过");
            document.SaveToFile("智能制造工厂.aml");
            Console.WriteLine("✅ 文件保存成功: 智能制造工厂.aml");
        }
        else
        {
            Console.WriteLine("❌ 验证失败:");
            foreach (var error in validationResult.Errors)
            {
                Console.WriteLine($"  - {error.Message}");
            }
        }
    }

    static void DemonstrateQueries(CAEXDocument document)
    {
        Console.WriteLine("\n=== 查询演示 ===");

        var factory = document.CAEXFile.InstanceHierarchy.First();

        // 查询所有机器人
        var robots = factory.Descendants<InternalElementType>()
            .Where(e => e.Name.Contains("ROBOT"));

        Console.WriteLine($"机器人数量: {robots.Count()}");
        foreach (var robot in robots)
        {
            var payload = robot.Attribute.FirstOrDefault(a => a.Name == "负载能力");
            Console.WriteLine($"  - {robot.Name}: 负载 {payload?.Value ?? "未知"} {payload?.Unit ?? ""}");
        }

        // 查询高负载设备
        var heavyDevices = factory.Descendants<InternalElementType>()
            .Where(e => e.Attribute.Any(a =>
                a.Name == "负载能力" &&
                double.TryParse(a.Value, out double load) &&
                load > 250));

        Console.WriteLine($"重载设备数量: {heavyDevices.Count()}");

        // 统计设备类型
        var deviceStats = factory.Descendants<InternalElementType>()
            .Where(e => e.InternalElement.Any()) // 有子设备的元素
            .GroupBy(e => GetDeviceCategory(e))
            .Select(g => new { Category = g.Key, Count = g.Count() });

        Console.WriteLine("设备类别统计:");
        foreach (var stat in deviceStats)
        {
            Console.WriteLine($"  - {stat.Category}: {stat.Count} 台");
        }
    }

    static string GetDeviceCategory(InternalElementType element)
    {
        if (element.Name.Contains("ROBOT")) return "工业机器人";
        if (element.Name.Contains("PLC")) return "可编程控制器";
        if (element.Name.Contains("生产线")) return "生产线";
        return "其他设备";
    }
}
```

**跨语言集成示例：**

```python
# Python 与 AML 集成示例
import requests
import json

class AMLWebServiceClient:
    def __init__(self, base_url="http://localhost:5000/api"):
        self.base_url = base_url

    def create_factory(self, factory_name):
        """创建工厂模型"""
        data = {
            "name": factory_name,
            "description": f"{factory_name} - 智能制造工厂"
        }
        response = requests.post(f"{self.base_url}/factories", json=data)
        return response.json()

    def add_device(self, factory_id, device_data):
        """添加设备到工厂"""
        response = requests.post(
            f"{self.base_url}/factories/{factory_id}/devices",
            json=device_data
        )
        return response.json()

    def get_devices_by_type(self, factory_id, device_type):
        """按类型查询设备"""
        response = requests.get(
            f"{self.base_url}/factories/{factory_id}/devices",
            params={"type": device_type}
        )
        return response.json()

# 使用示例
if __name__ == "__main__":
    client = AMLWebServiceClient()

    # 创建工厂
    factory = client.create_factory("上海工厂")
    factory_id = factory["id"]

    # 添加机器人设备
    robot_data = {
        "name": "FANUC_M_710iC",
        "type": "robot",
        "attributes": {
            "brand": "FANUC",
            "model": "M-710iC",
            "payload": 70,
            "reach": 2.05,
            "accuracy": 0.08
        }
    }

    robot = client.add_device(factory_id, robot_data)
    print(f"添加机器人成功: {robot}")

    # 查询所有机器人
    robots = client.get_devices_by_type(factory_id, "robot")
    print(f"工厂中的机器人: {len(robots)} 台")
```

```java
// Java 与 AML 集成示例
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.net.URI;
import com.fasterxml.jackson.databind.ObjectMapper;

public class AMLJavaClient {
    private final HttpClient httpClient;
    private final ObjectMapper objectMapper;
    private final String baseUrl;

    public AMLJavaClient(String baseUrl) {
        this.httpClient = HttpClient.newHttpClient();
        this.objectMapper = new ObjectMapper();
        this.baseUrl = baseUrl;
    }

    public String createFactory(String factoryName) throws Exception {
        var factoryData = Map.of(
            "name", factoryName,
            "description", factoryName + " - 智能工厂",
            "location", "China"
        );

        String jsonData = objectMapper.writeValueAsString(factoryData);

        var request = HttpRequest.newBuilder()
            .uri(URI.create(baseUrl + "/factories"))
            .header("Content-Type", "application/json")
            .POST(HttpRequest.BodyPublishers.ofString(jsonData))
            .build();

        var response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());

        if (response.statusCode() == 201) {
            var responseMap = objectMapper.readValue(response.body(), Map.class);
            return responseMap.get("id").toString();
        } else {
            throw new RuntimeException("创建工厂失败: " + response.statusCode());
        }
    }

    public void addProductionLine(String factoryId, String lineName) throws Exception {
        var lineData = Map.of(
            "name", lineName,
            "type", "production_line",
            "capacity", 100,
            "efficiency", 0.95
        );

        String jsonData = objectMapper.writeValueAsString(lineData);

        var request = HttpRequest.newBuilder()
            .uri(URI.create(baseUrl + "/factories/" + factoryId + "/lines"))
            .header("Content-Type", "application/json")
            .POST(HttpRequest.BodyPublishers.ofString(jsonData))
            .build();

        var response = httpClient.send(request, HttpResponse.BodyHandlers.ofString());

        if (response.statusCode() != 201) {
            throw new RuntimeException("添加生产线失败: " + response.statusCode());
        }
    }
}
```

**Node.js 微服务集成：**

```javascript
// Node.js AML 微服务
const express = require('express');
const { AMLService } = require('./aml-service');

const app = express();
const amlService = new AMLService();

app.use(express.json());

// 获取工厂设备树
app.get('/api/factories/:id/devices/tree', async (req, res) => {
  try {
    const factoryId = req.params.id;
    const deviceTree = await amlService.getDeviceTree(factoryId);

    res.json({
      factoryId,
      deviceTree,
      timestamp: new Date().toISOString()
    });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// 实时设备监控数据
app.get('/api/devices/:id/telemetry', async (req, res) => {
  try {
    const deviceId = req.params.id;
    const telemetry = await amlService.getDeviceTelemetry(deviceId);

    res.json({
      deviceId,
      telemetry,
      timestamp: new Date().toISOString()
    });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// 批量导入设备配置
app.post('/api/factories/:id/devices/batch', async (req, res) => {
  try {
    const factoryId = req.params.id;
    const devices = req.body.devices;

    const results = await amlService.batchImportDevices(factoryId, devices);

    res.json({
      factoryId,
      imported: results.successful,
      failed: results.failed,
      errors: results.errors
    });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// 设备状态监控 WebSocket
const WebSocket = require('ws');
const wss = new WebSocket.Server({ port: 8080 });

wss.on('connection', (ws) => {
  console.log('客户端连接到设备监控服务');

  ws.on('message', async (message) => {
    try {
      const data = JSON.parse(message.toString());
      if (data.type === 'subscribe_device') {
        const deviceId = data.deviceId;

        // 订阅设备状态变化
        const unsubscribe = amlService.subscribeToDevice(deviceId, (status) => {
          ws.send(JSON.stringify({
            type: 'device_status',
            deviceId,
            status,
            timestamp: new Date().toISOString()
          }));
        });

        ws.on('close', unsubscribe);
      }
    } catch (error) {
      ws.send(JSON.stringify({ error: error.message }));
    }
  });
});

app.listen(3000, () => {
  console.log('AML 微服务运行在端口 3000');
  console.log('WebSocket 监控服务运行在端口 8080');
});
```

**扩展应用：**
- 批量处理 AML 文件
- 自动生成工厂布局文档
- 与 ERP 系统集成
- 数据验证和质量检查

### 2. AMLToolkit - 用户界面工具包

**这是什么？**
如果 AMLEngine 是"发动机"，那么 AMLToolkit 就是"仪表盘"和"方向盘"！

**主要组件：**
- AML 树形视图控件
- 属性编辑器
- 可视化设计器
- 拖拽操作支持

**使用场景：**
- 开发 AML 编辑器
- 创建自定义的 AML 查看器
- 集成到现有应用程序中

### 3. AutomationMLEditor - 官方编辑器

**这是什么？**
这是 AutomationML 官方提供的图形化编辑器，就像 Word 文档编辑器一样！

**主要特点：**
- 所见即所得的编辑界面
- 支持拖拽操作
- 内置模板库
- 验证和错误检查

**下载地址：**
https://github.com/automationml/AutomationMLEditor

### 4. AMLEditorPlugin - 插件开发框架

**这是什么？**
想为 AutomationML Editor 添加新功能吗？这正是您需要的！

**开发流程：**
1. 引用插件契约 DLL
2. 实现插件接口
3. 打包发布

**示例插件代码：**

```csharp
using Aml.Editor.Plugin.Contract;

public class MyCustomPlugin : IEditorPlugin
{
    public string PluginName => "我的自定义插件";

    public void Initialize(IEditorContext context)
    {
        // 插件初始化代码
        Console.WriteLine("插件已加载！");
    }

    public void Execute()
    {
        // 插件执行逻辑
        MessageBox.Show("Hello from my plugin!");
    }
}
```

### 5. AML-UA-XSLT - 与 OPC UA 的桥梁

**这是什么？**
OPC UA 是工业物联网的标准通信协议，AML-UA-XSLT 让 AML 和 OPC UA 能够"对话"！

**转换示例：**
```xml
<!-- AML 描述 -->
<InternalElement Name="温度传感器">
  <Attribute Name="当前值">
    <Value>25.5</Value>
    <Unit>°C</Unit>
  </Attribute>
</InternalElement>

<!-- 通过 XSLT 转换为 OPC UA -->
<UAVariable NodeId="ns=1;s=TemperatureSensor.Value">
  <DisplayName>当前值</DisplayName>
  <Value>25.5</Value>
</UAVariable>
```

---

## 🎯 实战教程

### 教程1：创建您的第一个 AML 文件

**目标：** 描述一个简单的自动化工作站

**步骤：**

1. **创建基础结构**
```xml
<?xml version="1.0" encoding="utf-8"?>
<CAEXFile xmlns="http://www.dke.de/CAEX"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://www.dke.de/CAEX CAEX_ClassModel_V.3.0.xsd"
          FileName="简单工作站"
          SchemaVersion="3.0"
          Timestamp="2024-12-21T10:00:00">
</CAEXFile>
```

2. **添加实例层次结构**
```xml
<InstanceHierarchy Name="我的工作站">
  <InternalElement Name="装配工作站" ID="WS001">
    <RoleRequirements>
      <RoleRequirement RefBaseRoleClassPath="AutomationMLBaseRoleClassLib/AutomationMLBaseRole/ProductionSystem">
        <Attribute Name="描述">
          <Value>产品装配工作站</Value>
        </Attribute>
      </RoleRequirement>
    </RoleRequirements>
  </InternalElement>
</InstanceHierarchy>
```

3. **添加设备组件**
```xml
<InternalElement Name="装配工作站" ID="WS001">
  <!-- 工作站属性 -->
  <RoleRequirements>
    <RoleRequirement RefBaseRoleClassPath="AutomationMLBaseRoleClassLib/AutomationMLBaseRole/ProductionSystem">
      <Attribute Name="描述">
        <Value>产品装配工作站</Value>
      </Attribute>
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

  <!-- 机器人组件 -->
  <InternalElement Name="装配机器人" ID="ROBOT001">
    <RoleRequirements>
      <RoleRequirement RefBaseRoleClassPath="AutomationMLBaseRoleClassLib/AutomationMLBaseRole/HandlingSystem">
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
      </RoleRequirement>
    </RoleRequirements>
  </InternalElement>

  <!-- 传送带组件 -->
  <InternalElement Name="传送带" ID="CONVEYOR001">
    <RoleRequirements>
      <RoleRequirement RefBaseRoleClassPath="AutomationMLBaseRoleClassLib/AutomationMLBaseRole/TransportSystem">
        <Attribute Name="长度">
          <Value>3000</Value>
          <Unit>mm</Unit>
        </Attribute>
        <Attribute Name="速度">
          <Value>0.5</Value>
          <Unit>m/s</Unit>
        </Attribute>
      </RoleRequirement>
    </RoleRequirements>
  </InternalElement>
</InternalElement>
```

### 教程2：使用 C# 编程处理 AML

**目标：** 用代码读取和修改 AML 文件

```csharp
using Aml.Engine;
using Aml.Engine.CAEX;
using System;
using System.Linq;
using System.Collections.Generic;

class AMLProcessor
{
    public static void Main()
    {
        Console.WriteLine("=== AML 智能工厂管理系统 ===\n");

        try
        {
            // 1. 创建智能工厂模型
            var document = CreateSmartFactory();

            // 2. 添加多条生产线
            AddProductionLines(document);

            // 3. 配置物联网设备
            ConfigureIoTDevices(document);

            // 4. 实施质量控制系统
            ImplementQualityControl(document);

            // 5. 添加维护管理系统
            AddMaintenanceSystem(document);

            // 6. 生成生产报告
            GenerateProductionReport(document);

            // 7. 保存完整的工厂模型
            SaveFactoryModel(document);

            Console.WriteLine("\n🎉 智能工厂建模完成！");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"❌ 处理过程中出错: {ex.Message}");
        }
    }

    static CAEXDocument CreateSmartFactory()
    {
        var document = CAEXDocument.New_CAEXDocument();
        document.CAEXFile.FileName = "智能制造工厂完整模型";
        document.CAEXFile.SchemaVersion = "3.0";
        document.CAEXFile.Timestamp = DateTime.Now;

        var factory = document.CAEXFile.InstanceHierarchy.Append("上海智能制造工厂");
        AddAttribute(factory, "占地面积", "50000", "平方米");
        AddAttribute(factory, "员工数量", "1200", "人");
        AddAttribute(factory, "年产量", "500000", "台");
        AddAttribute(factory, "自动化程度", "85", "%");

        return document;
    }

    static void AddProductionLines(CAEXDocument document)
    {
        var factory = document.CAEXFile.InstanceHierarchy.First();

        // 添加冲压生产线
        var stampingLine = factory.InternalElement.Append("冲压生产线");
        ConfigureProductionLine(stampingLine, "STAMPING_001", "冲压", 150, 120);

        // 添加焊接生产线
        var weldingLine = factory.InternalElement.Append("焊接生产线");
        ConfigureProductionLine(weldingLine, "WELDING_001", "焊接", 200, 95);

        // 添加涂装生产线
        var paintingLine = factory.InternalElement.Append("涂装生产线");
        ConfigureProductionLine(paintingLine, "PAINTING_001", "涂装", 100, 85);

        // 添加总装生产线
        var assemblyLine = factory.InternalElement.Append("总装生产线");
        ConfigureProductionLine(assemblyLine, "ASSEMBLY_001", "总装", 80, 98);
    }

    static void ConfigureProductionLine(InternalElementType line, string id,
                                     string type, int capacity, double efficiency)
    {
        line.ID = id;
        AddAttribute(line, "生产线类型", type);
        AddAttribute(line, "设计产能", capacity.ToString(), "件/小时");
        AddAttribute(line, "当前效率", efficiency.ToString(), "%");
        AddAttribute(line, "设备数量", "25", "台");
        AddAttribute(line, "操作员数量", "8", "人");
    }

    static void ConfigureIoTDevices(CAEXDocument document)
    {
        var factory = document.CAEXFile.InstanceHierarchy.First();

        // 为每条生产线添加物联网设备
        foreach (var line in factory.InternalElement)
        {
            AddIoTDevicesToLine(line);
        }
    }

    static void AddIoTDevicesToLine(InternalElementType line)
    {
        // 添加温度传感器
        var tempSensor = line.InternalElement.Append("温度传感器网络");
        tempSensor.ID = $"{line.ID}_TEMP";
        ConfigureSensor(tempSensor, "温度", "°C", -20, 100, 0.1);

        // 添加振动传感器
        var vibSensor = line.InternalElement.Append("振动监测传感器");
        vibSensor.ID = $"{line.ID}_VIB";
        ConfigureSensor(vibSensor, "振动", "mm/s", 0, 50, 0.01);

        // 添加能耗监测设备
        var energyMonitor = line.InternalElement.Append("能耗监测系统");
        energyMonitor.ID = $"{line.ID}_ENERGY";
        AddAttribute(energyMonitor, "监测类型", "三相电能");
        AddAttribute(energyMonitor, "电压等级", "380", "V");
        AddAttribute(energyMonitor, "最大电流", "200", "A");
        AddAttribute(energyMonitor, "通信协议", "Modbus TCP");
    }

    static void ConfigureSensor(InternalElementType sensor, string type,
                              string unit, double min, double max, double accuracy)
    {
        AddAttribute(sensor, "传感器类型", type);
        AddAttribute(sensor, "测量单位", unit);
        AddAttribute(sensor, "量程下限", min.ToString());
        AddAttribute(sensor, "量程上限", max.ToString());
        AddAttribute(sensor, "精度", accuracy.ToString());
        AddAttribute(sensor, "采样频率", "100", "Hz");
        AddAttribute(sensor, "通信协议", "OPC UA");
    }

    static void ImplementQualityControl(CAEXDocument document)
    {
        var factory = document.CAEXFile.InstanceHierarchy.First();

        var qcSystem = factory.InternalElement.Append("质量控制系统");
        qcSystem.ID = "QC_SYSTEM_001";

        // 添加视觉检测设备
        var visionSystem = qcSystem.InternalElement.Append("机器视觉检测系统");
        visionSystem.ID = "VISION_001";
        AddAttribute(visionSystem, "检测类型", "外观缺陷检测");
        AddAttribute(visionSystem, "分辨率", "5", "MP");
        AddAttribute(visionSystem, "检测精度", "0.1", "mm");
        AddAttribute(visionSystem, "处理速度", "10", "件/分钟");

        // 添加尺寸测量设备
        var cmm = qcSystem.InternalElement.Append("三坐标测量机");
        cmm.ID = "CMM_001";
        AddAttribute(cmm, "测量范围X", "1200", "mm");
        AddAttribute(cmm, "测量范围Y", "800", "mm");
        AddAttribute(cmm, "测量范围Z", "600", "mm");
        AddAttribute(cmm, "精度", "0.002", "mm");
    }

    static void AddMaintenanceSystem(CAEXDocument document)
    {
        var factory = document.CAEXFile.InstanceHierarchy.First();

        var maintenanceSystem = factory.InternalElement.Append("设备维护管理系统");
        maintenanceSystem.ID = "MAINTENANCE_001";

        // 添加预测性维护AI系统
        var aiMaintenance = maintenanceSystem.InternalElement.Append("AI预测维护系统");
        aiMaintenance.ID = "AI_MAINT_001";
        AddAttribute(aiMaintenance, "AI算法", "深度学习");
        AddAttribute(aiMaintenance, "预测精度", "92", "%");
        AddAttribute(aiMaintenance, "支持设备类型", "50", "种");

        // 添加备件管理系统
        var spareParts = maintenanceSystem.InternalElement.Append("备件库存系统");
        spareParts.ID = "SPARE_PARTS_001";
        AddAttribute(spareParts, "备件种类", "1200", "种");
        AddAttribute(spareParts, "自动化补货", "是");
        AddAttribute(spareParts, "最低库存预警", "是");
    }

    static void GenerateProductionReport(CAEXDocument document)
    {
        var factory = document.CAEXFile.InstanceHierarchy.First();

        Console.WriteLine("=== 工厂生产报告 ===");
        Console.WriteLine($"工厂名称: {factory.Name}");

        var lines = factory.InternalElement;
        Console.WriteLine($"生产线数量: {lines.Count()}");

        foreach (var line in lines)
        {
            var lineType = line.Attribute.First(a => a.Name == "生产线类型").Value;
            var capacity = line.Attribute.First(a => a.Name == "设计产能").Value;
            var efficiency = line.Attribute.First(a => a.Name == "当前效率").Value;

            Console.WriteLine($"  - {lineType}线: 产能 {capacity} 件/小时, 效率 {efficiency}%");
        }

        // 计算总产能
        var totalCapacity = lines.Sum(l =>
            int.Parse(l.Attribute.First(a => a.Name == "设计产能").Value));

        Console.WriteLine($"总设计产能: {totalCapacity} 件/小时");
    }

    static void SaveFactoryModel(CAEXDocument document)
    {
        // 验证文档
        var validationResult = document.Validate();
        if (validationResult.IsValid)
        {
            document.SaveToFile("智能制造工厂完整模型.aml");
            Console.WriteLine("✅ 工厂模型保存成功: 智能制造工厂完整模型.aml");

            // 显示统计信息
            var elementCount = document.CAEXFile.InstanceHierarchy
                .Descendants<InternalElementType>().Count();
            var attributeCount = document.CAEXFile.InstanceHierarchy
                .Descendants<AttributeType>().Count();

            Console.WriteLine($"📊 模型统计: {elementCount} 个元素, {attributeCount} 个属性");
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

    static void AddAttribute(InternalElementType element, string name,
                           string value, string unit = null)
    {
        var attribute = element.Attribute.Append(name);
        attribute.Value = value;
        if (!string.IsNullOrEmpty(unit))
            attribute.Unit = unit;
    }
}
```

**高级数据处理示例：**

```csharp
// 实时数据集成和分析
using System.Collections.Concurrent;
using System.Threading.Tasks;

public class AMLRealTimeProcessor
{
    private readonly ConcurrentDictionary<string, DeviceData> _deviceCache = new();
    private readonly CAEXDocument _factoryModel;

    public AMLRealTimeProcessor(CAEXDocument factoryModel)
    {
        _factoryModel = factoryModel;
    }

    // 处理实时传感器数据
    public async Task ProcessSensorDataAsync(string deviceId, SensorData data)
    {
        try
        {
            // 1. 查找设备配置
            var device = FindDeviceInModel(deviceId);
            if (device == null)
            {
                Console.WriteLine($"警告: 设备 {deviceId} 在模型中不存在");
                return;
            }

            // 2. 验证数据范围
            if (!ValidateSensorData(device, data))
            {
                Console.WriteLine($"警告: 设备 {deviceId} 数据超出正常范围");
                await TriggerAlarmAsync(deviceId, "数据异常");
            }

            // 3. 更新设备状态
            UpdateDeviceStatus(deviceId, data);

            // 4. 执行预测性维护分析
            await PerformPredictiveMaintenanceAsync(deviceId, data);

            // 5. 存储历史数据
            await StoreHistoricalDataAsync(deviceId, data);
        }
        catch (Exception ex)
        {
            Console.WriteLine($"处理设备 {deviceId} 数据时出错: {ex.Message}");
        }
    }

    // 在AML模型中查找设备
    private InternalElementType FindDeviceInModel(string deviceId)
    {
        return _factoryModel.CAEXFile.InstanceHierarchy
            .Descendants<InternalElementType>()
            .FirstOrDefault(e => e.ID == deviceId);
    }

    // 验证传感器数据
    private bool ValidateSensorData(InternalElementType device, SensorData data)
    {
        // 从设备配置中获取量程信息
        var minRange = device.Attribute.FirstOrDefault(a => a.Name.Contains("量程下限"));
        var maxRange = device.Attribute.FirstOrDefault(a => a.Name.Contains("量程上限"));

        if (minRange != null && maxRange != null)
        {
            double min = double.Parse(minRange.Value);
            double max = double.Parse(maxRange.Value);

            return data.Value >= min && data.Value <= max;
        }

        return true; // 如果没有配置量程，认为数据有效
    }

    // 预测性维护分析
    private async Task PerformPredictiveMaintenanceAsync(string deviceId, SensorData data)
    {
        // 简单的趋势分析
        var historicalData = await GetHistoricalDataAsync(deviceId, TimeSpan.FromHours(24));

        if (historicalData.Count >= 10)
        {
            var trend = CalculateTrend(historicalData);
            if (Math.Abs(trend) > 0.1) // 趋势变化显著
            {
                await ScheduleMaintenanceAsync(deviceId, "趋势异常");
            }
        }
    }

    private double CalculateTrend(List<SensorData> data)
    {
        // 简单的线性回归趋势计算
        var n = data.Count;
        var sumX = data.Sum(d => d.Timestamp.Ticks);
        var sumY = data.Sum(d => d.Value);
        var sumXY = data.Sum(d => d.Timestamp.Ticks * d.Value);
        var sumX2 = data.Sum(d => d.Timestamp.Ticks * d.Timestamp.Ticks);

        var slope = (n * sumXY - sumX * sumY) / (n * sumX2 - sumX * sumX);
        return slope;
    }

    // 其他辅助方法
    private async Task TriggerAlarmAsync(string deviceId, string message) { /* 实现省略 */ }
    private void UpdateDeviceStatus(string deviceId, SensorData data) { /* 实现省略 */ }
    private async Task StoreHistoricalDataAsync(string deviceId, SensorData data) { /* 实现省略 */ }
    private async Task<List<SensorData>> GetHistoricalDataAsync(string deviceId, TimeSpan period) { /* 实现省略 */ }
    private async Task ScheduleMaintenanceAsync(string deviceId, string reason) { /* 实现省略 */ }
}

public class SensorData
{
    public string DeviceId { get; set; }
    public double Value { get; set; }
    public DateTime Timestamp { get; set; }
    public string Unit { get; set; }
}

public class DeviceData
{
    public string DeviceId { get; set; }
    public string Type { get; set; }
    public Dictionary<string, object> Configuration { get; set; }
    public List<SensorData> RecentData { get; set; } = new();
}
```

### 教程3：创建自定义设备库

**目标：** 建立可重用的设备模板

```xml
<SystemUnitClassLib Name="我的设备库">
  <!-- 机器人模板 -->
  <SystemUnitClass Name="工业机器人模板" ID="INDUSTRIAL_ROBOT">
    <Attribute Name="通用属性">
      <Attribute Name="品牌">
        <Value>未指定</Value>
      </Attribute>
      <Attribute Name="型号">
        <Value>未指定</Value>
      </Attribute>
      <Attribute Name="负载能力">
        <Value>0</Value>
        <Unit>kg</Unit>
      </Attribute>
      <Attribute Name="工作半径">
        <Value>0</Value>
        <Unit>mm</Unit>
      </Attribute>
    </Attribute>

    <!-- 控制器子组件 -->
    <InternalElement Name="机器人控制器" ID="CONTROLLER">
      <Attribute Name="CPU型号">
        <Value>未指定</Value>
      </Attribute>
      <Attribute Name="内存">
        <Value>0</Value>
        <Unit>MB</Unit>
      </Attribute>
    </InternalElement>

    <!-- 工具接口 -->
    <InternalElement Name="工具接口" ID="TOOL_INTERFACE">
      <Attribute Name="接口类型">
        <Value>ISO 9409-1-A</Value>
      </Attribute>
    </InternalElement>
  </SystemUnitClass>

  <!-- PLC 模板 -->
  <SystemUnitClass Name="PLC控制器模板" ID="PLC_CONTROLLER">
    <Attribute Name="基本信息">
      <Attribute Name="品牌">
        <Value>未指定</Value>
      </Attribute>
      <Attribute Name="系列">
        <Value>未指定</Value>
      </Attribute>
      <Attribute Name="I/O点数">
        <Value>0</Value>
      </Attribute>
    </Attribute>
  </SystemUnitClass>
</SystemUnitClassLib>
```

---

## 🚀 扩展应用

### 1. 与工业物联网 (IIoT) 集成

**场景：** 实时监控工厂设备状态

```xml
<!-- AML 描述的物联网设备 -->
<InternalElement Name="智能传感器网络" ID="IOT_NETWORK001">
  <RoleRequirements>
    <RoleRequirement RefBaseRoleClassPath="AutomationMLBaseRoleClassLib/AutomationMLBaseRole/FieldDevice">
      <Attribute Name="通信协议">
        <Value>MQTT</Value>
      </Attribute>
      <Attribute Name="云平台">
        <Value>Azure IoT Hub</Value>
      </Attribute>
    </RoleRequirement>
  </RoleRequirements>

  <!-- 温度传感器 -->
  <InternalElement Name="温度传感器1" ID="TEMP001">
    <Attribute Name="设备ID">
      <Value>temp_sensor_001</Value>
    </Attribute>
    <Attribute Name="数据更新频率">
      <Value>1</Value>
      <Unit>Hz</Unit>
    </Attribute>
  </InternalElement>
</InternalElement>
```

**C# IIoT 集成实现：**

```csharp
using MQTTnet;
using MQTTnet.Client;
using Aml.Engine;
using Aml.Engine.CAEX;
using System.Text.Json;
using System.Collections.Concurrent;

public class IIoTIntegrationService
{
    private readonly IMqttClient _mqttClient;
    private readonly CAEXDocument _factoryModel;
    private readonly ConcurrentDictionary<string, DeviceTelemetry> _deviceStates = new();

    public IIoTIntegrationService(CAEXDocument factoryModel)
    {
        _factoryModel = factoryModel;
        _mqttClient = new MqttFactory().CreateMqttClient();
        ConfigureMqttClient();
    }

    private void ConfigureMqttClient()
    {
        var options = new MqttClientOptionsBuilder()
            .WithClientId("AML_IIoT_Client")
            .WithTcpServer("localhost", 1883)
            .WithCleanSession()
            .Build();

        _mqttClient.ConnectedAsync += OnConnected;
        _mqttClient.ApplicationMessageReceivedAsync += OnMessageReceived;
    }

    public async Task StartAsync()
    {
        try
        {
            await _mqttClient.ConnectAsync(
                new MqttClientOptionsBuilder()
                    .WithClientId("AML_IIoT_Client")
                    .WithTcpServer("localhost", 1883)
                    .Build());

            // 订阅所有设备主题
            var devices = _factoryModel.CAEXFile.InstanceHierarchy
                .Descendants<InternalElementType>()
                .Where(d => d.Attribute.Any(a => a.Name == "设备ID"));

            foreach (var device in devices)
            {
                var deviceId = device.Attribute.First(a => a.Name == "设备ID").Value;
                await _mqttClient.SubscribeAsync($"factory/devices/{deviceId}/telemetry");
            }

            Console.WriteLine("✅ IIoT 集成服务已启动");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"❌ IIoT 服务启动失败: {ex.Message}");
        }
    }

    private Task OnConnected(MqttClientConnectedEventArgs arg)
    {
        Console.WriteLine("已连接到 MQTT 代理");
        return Task.CompletedTask;
    }

    private async Task OnMessageReceived(MqttApplicationMessageReceivedEventArgs arg)
    {
        try
        {
            var topic = arg.ApplicationMessage.Topic;
            var payload = arg.ApplicationMessage.Payload;

            // 解析设备ID
            var topicParts = topic.Split('/');
            if (topicParts.Length >= 4 && topicParts[3] != null)
            {
                var deviceId = topicParts[3];
                var telemetry = JsonSerializer.Deserialize<DeviceTelemetry>(
                    Encoding.UTF8.GetString(payload));

                // 更新设备状态
                await UpdateDeviceStateAsync(deviceId, telemetry);

                // 检查是否需要触发告警
                await CheckForAlarmsAsync(deviceId, telemetry);
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"处理MQTT消息时出错: {ex.Message}");
        }
    }

    private async Task UpdateDeviceStateAsync(string deviceId, DeviceTelemetry telemetry)
    {
        _deviceStates[deviceId] = telemetry;

        // 在AML模型中查找设备并更新属性
        var device = FindDeviceById(deviceId);
        if (device != null)
        {
            UpdateDeviceAttributes(device, telemetry);
        }

        // 广播状态更新到Web客户端
        await BroadcastStateUpdateAsync(deviceId, telemetry);
    }

    private InternalElementType FindDeviceById(string deviceId)
    {
        return _factoryModel.CAEXFile.InstanceHierarchy
            .Descendants<InternalElementType>()
            .FirstOrDefault(d => d.Attribute.Any(a =>
                a.Name == "设备ID" && a.Value == deviceId));
    }

    private void UpdateDeviceAttributes(InternalElementType device, DeviceTelemetry telemetry)
    {
        // 更新温度
        if (telemetry.Temperature.HasValue)
        {
            UpdateOrCreateAttribute(device, "当前温度",
                telemetry.Temperature.Value.ToString("F1"), "°C");
        }

        // 更新振动
        if (telemetry.Vibration.HasValue)
        {
            UpdateOrCreateAttribute(device, "当前振动",
                telemetry.Vibration.Value.ToString("F3"), "mm/s");
        }

        // 更新状态
        UpdateOrCreateAttribute(device, "运行状态", telemetry.Status.ToString());

        // 更新最后更新时间
        UpdateOrCreateAttribute(device, "最后更新时间",
            telemetry.Timestamp.ToString("yyyy-MM-dd HH:mm:ss"));
    }

    private void UpdateOrCreateAttribute(InternalElementType element, string name,
                                       string value, string unit = null)
    {
        var attribute = element.Attribute.FirstOrDefault(a => a.Name == name);
        if (attribute == null)
        {
            attribute = element.Attribute.Append(name);
            if (!string.IsNullOrEmpty(unit))
                attribute.Unit = unit;
        }
        attribute.Value = value;
    }

    private async Task CheckForAlarmsAsync(string deviceId, DeviceTelemetry telemetry)
    {
        var device = FindDeviceById(deviceId);
        if (device == null) return;

        // 检查温度告警
        if (telemetry.Temperature.HasValue)
        {
            var maxTemp = GetAttributeValue(device, "温度上限");
            if (maxTemp.HasValue && telemetry.Temperature.Value > maxTemp.Value)
            {
                await TriggerAlarmAsync(deviceId, "温度过高",
                    $"当前温度 {telemetry.Temperature.Value}°C 超过上限 {maxTemp.Value}°C");
            }
        }

        // 检查振动告警
        if (telemetry.Vibration.HasValue)
        {
            var maxVib = GetAttributeValue(device, "振动上限");
            if (maxVib.HasValue && telemetry.Vibration.Value > maxVib.Value)
            {
                await TriggerAlarmAsync(deviceId, "振动异常",
                    $"当前振动 {telemetry.Vibration.Value}mm/s 超过上限 {maxVib.Value}mm/s");
            }
        }
    }

    private double? GetAttributeValue(InternalElementType device, string attributeName)
    {
        var attribute = device.Attribute.FirstOrDefault(a => a.Name == attributeName);
        if (attribute != null && double.TryParse(attribute.Value, out double value))
        {
            return value;
        }
        return null;
    }

    private async Task TriggerAlarmAsync(string deviceId, string alarmType, string message)
    {
        var alarm = new
        {
            DeviceId = deviceId,
            Type = alarmType,
            Message = message,
            Timestamp = DateTime.UtcNow,
            Severity = "High"
        };

        // 发送告警到MQTT主题
        var alarmMessage = new MqttApplicationMessageBuilder()
            .WithTopic($"factory/alarms/{deviceId}")
            .WithPayload(JsonSerializer.Serialize(alarm))
            .Build();

        await _mqttClient.PublishAsync(alarmMessage);

        Console.WriteLine($"🚨 设备 {deviceId} 触发告警: {alarmType} - {message}");
    }

    private async Task BroadcastStateUpdateAsync(string deviceId, DeviceTelemetry telemetry)
    {
        var update = new
        {
            DeviceId = deviceId,
            Telemetry = telemetry,
            Timestamp = DateTime.UtcNow
        };

        var message = new MqttApplicationMessageBuilder()
            .WithTopic("factory/updates")
            .WithPayload(JsonSerializer.Serialize(update))
            .Build();

        await _mqttClient.PublishAsync(message);
    }

    public async Task PublishCommandAsync(string deviceId, DeviceCommand command)
    {
        var commandMessage = new MqttApplicationMessageBuilder()
            .WithTopic($"factory/devices/{deviceId}/commands")
            .WithPayload(JsonSerializer.Serialize(command))
            .Build();

        await _mqttClient.PublishAsync(commandMessage);
    }

    public DeviceTelemetry GetDeviceState(string deviceId)
    {
        return _deviceStates.TryGetValue(deviceId, out var state) ? state : null;
    }

    public IEnumerable<KeyValuePair<string, DeviceTelemetry>> GetAllDeviceStates()
    {
        return _deviceStates;
    }
}

public class DeviceTelemetry
{
    public double? Temperature { get; set; }
    public double? Vibration { get; set; }
    public double? Current { get; set; }
    public double? Voltage { get; set; }
    public string Status { get; set; }
    public DateTime Timestamp { get; set; }
}

public class DeviceCommand
{
    public string Type { get; set; } // "start", "stop", "reset", "calibrate"
    public Dictionary<string, object> Parameters { get; set; }
    public string RequestedBy { get; set; }
    public DateTime Timestamp { get; set; }
}

// 使用示例
public class IIoTExample
{
    public static async Task RunExampleAsync()
    {
        // 加载工厂模型
        var factoryModel = CAEXDocument.LoadFromFile("智能制造工厂.aml");

        // 创建IIoT集成服务
        var iotService = new IIoTIntegrationService(factoryModel);

        // 启动服务
        await iotService.StartAsync();

        // 模拟发送设备命令
        var command = new DeviceCommand
        {
            Type = "calibrate",
            Parameters = new Dictionary<string, object> { { "mode", "automatic" } },
            RequestedBy = "system",
            Timestamp = DateTime.UtcNow
        };

        await iotService.PublishCommandAsync("TEMP001", command);

        // 监控设备状态
        while (true)
        {
            var allStates = iotService.GetAllDeviceStates();
            Console.WriteLine($"当前监控设备数量: {allStates.Count()}");

            foreach (var state in allStates)
            {
                var telemetry = state.Value;
                Console.WriteLine($"设备 {state.Key}: 温度={telemetry.Temperature}°C, " +
                    $"振动={telemetry.Vibration}mm/s, 状态={telemetry.Status}");
            }

            await Task.Delay(5000); // 每5秒更新一次
        }
    }
}
```

### 2. 数字孪生 (Digital Twin) 应用

**场景：** 创建虚拟工厂进行仿真

```xml
<InstanceHierarchy Name="数字孪生工厂">
  <InternalElement Name="虚拟生产线" ID="VIRTUAL_LINE001">
    <RoleRequirements>
      <RoleRequirement RefBaseRoleClassPath="AutomationMLBaseRoleClassLib/AutomationMLBaseRole/ProductionSystem">
        <Attribute Name="孪生类型">
          <Value>数字孪生</Value>
        </Attribute>
        <Attribute Name="同步频率">
          <Value>10</Value>
          <Unit>Hz</Unit>
        </Attribute>
      </RoleRequirement>
    </RoleRequirements>
  </InternalElement>
</InstanceHierarchy>
```

### 3. 人工智能集成

**场景：** 使用 AI 优化生产过程

```xml
<InternalElement Name="AI优化系统" ID="AI_SYSTEM001">
  <RoleRequirements>
    <RoleRequirement RefBaseRoleClassPath="AutomationMLBaseRoleClassLib/AutomationMLBaseRole/ControlSystem">
      <Attribute Name="AI类型">
        <Value>机器学习</Value>
      </Attribute>
      <Attribute Name="优化目标">
        <Value>生产效率</Value>
      </Attribute>
      <Attribute Name="学习算法">
        <Value>强化学习</Value>
      </Attribute>
    </RoleRequirement>
  </RoleRequirements>
</InternalElement>
```

**C# 人工智能集成实现：**

```csharp
using Microsoft.ML;
using Microsoft.ML.Data;
using Aml.Engine;
using Aml.Engine.CAEX;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;

public class AIPredictiveMaintenanceService
{
    private readonly MLContext _mlContext;
    private readonly CAEXDocument _factoryModel;
    private ITransformer _predictionModel;
    private readonly Dictionary<string, List<DeviceDataPoint>> _deviceHistory = new();

    public AIPredictiveMaintenanceService(CAEXDocument factoryModel)
    {
        _mlContext = new MLContext();
        _factoryModel = factoryModel;
        LoadOrTrainModel();
    }

    // 设备数据点类
    public class DeviceDataPoint
    {
        [LoadColumn(0)]
        public float Temperature { get; set; }

        [LoadColumn(1)]
        public float Vibration { get; set; }

        [LoadColumn(2)]
        public float Current { get; set; }

        [LoadColumn(3)]
        public float Voltage { get; set; }

        [LoadColumn(4)]
        public float OperatingHours { get; set; }

        [LoadColumn(5)]
        public bool FailurePredicted { get; set; } // 标签：是否会发生故障
    }

    // 预测结果类
    public class FailurePrediction
    {
        [ColumnName("PredictedLabel")]
        public bool WillFail { get; set; }

        public float Probability { get; set; }

        public float Score { get; set; }
    }

    // 加载或训练预测模型
    private void LoadOrTrainModel()
    {
        try
        {
            // 尝试加载已训练的模型
            _predictionModel = _mlContext.Model.Load("failure_prediction_model.zip", out var _);
            Console.WriteLine("✅ 已加载预训练的故障预测模型");
        }
        catch
        {
            // 如果没有模型，则训练新模型
            Console.WriteLine("🔄 正在训练新的故障预测模型...");
            TrainModel();
        }
    }

    // 训练预测模型
    private void TrainModel()
    {
        // 生成训练数据（在实际应用中，这些数据应该来自历史维护记录）
        var trainingData = GenerateTrainingData();

        // 创建数据视图
        var dataView = _mlContext.Data.LoadFromEnumerable(trainingData);

        // 定义数据处理管道
        var pipeline = _mlContext.Transforms.Concatenate("Features",
                "Temperature", "Vibration", "Current", "Voltage", "OperatingHours")
            .Append(_mlContext.BinaryClassification.Trainers.FastTree(
                labelColumnName: "FailurePredicted",
                featureColumnName: "Features"));

        // 训练模型
        _predictionModel = pipeline.Fit(dataView);

        // 保存模型
        _mlContext.Model.Save(_predictionModel, dataView.Schema, "failure_prediction_model.zip");

        Console.WriteLine("✅ 故障预测模型训练完成并保存");
    }

    // 生成训练数据（示例数据）
    private List<DeviceDataPoint> GenerateTrainingData()
    {
        var data = new List<DeviceDataPoint>();
        var random = new Random(42); // 固定种子以获得可重复的结果

        for (int i = 0; i < 1000; i++)
        {
            var dataPoint = new DeviceDataPoint
            {
                Temperature = (float)(20 + random.NextDouble() * 60), // 20-80°C
                Vibration = (float)(random.NextDouble() * 20), // 0-20 mm/s
                Current = (float)(5 + random.NextDouble() * 15), // 5-20 A
                Voltage = (float)(380 + random.NextDouble() * 40), // 380-420 V
                OperatingHours = (float)(random.NextDouble() * 10000), // 0-10000 小时
            };

            // 基于特征计算故障概率（简化逻辑）
            var failureRisk = CalculateFailureRisk(dataPoint);
            dataPoint.FailurePredicted = random.NextDouble() < failureRisk;

            data.Add(dataPoint);
        }

        return data;
    }

    // 计算故障风险（简化算法）
    private double CalculateFailureRisk(DeviceDataPoint data)
    {
        double risk = 0;

        // 高温增加风险
        if (data.Temperature > 70) risk += 0.3;
        else if (data.Temperature > 50) risk += 0.1;

        // 高振动增加风险
        if (data.Vibration > 15) risk += 0.4;
        else if (data.Vibration > 10) risk += 0.2;

        // 电流异常增加风险
        if (data.Current > 18 || data.Current < 7) risk += 0.2;

        // 电压异常增加风险
        if (data.Voltage > 410 || data.Voltage < 390) risk += 0.1;

        // 运行时间增加风险
        risk += data.OperatingHours / 10000 * 0.2;

        return Math.Min(risk, 0.8); // 最大风险80%
    }

    // 预测设备故障
    public async Task<FailurePrediction> PredictFailureAsync(string deviceId, DeviceDataPoint currentData)
    {
        try
        {
            // 添加到历史数据
            if (!_deviceHistory.ContainsKey(deviceId))
                _deviceHistory[deviceId] = new List<DeviceDataPoint>();
            _deviceHistory[deviceId].Add(currentData);

            // 保持最近100个数据点
            if (_deviceHistory[deviceId].Count > 100)
                _deviceHistory[deviceId].RemoveAt(0);

            // 创建预测引擎
            var predictionEngine = _mlContext.Model.CreatePredictionEngine<DeviceDataPoint, FailurePrediction>(_predictionModel);

            // 进行预测
            var prediction = predictionEngine.Predict(currentData);

            // 如果预测会发生故障，触发维护建议
            if (prediction.WillFail && prediction.Probability > 0.7)
            {
                await GenerateMaintenanceRecommendationAsync(deviceId, currentData, prediction);
            }

            return prediction;
        }
        catch (Exception ex)
        {
            Console.WriteLine($"预测设备 {deviceId} 故障时出错: {ex.Message}");
            return new FailurePrediction { WillFail = false, Probability = 0, Score = 0 };
        }
    }

    // 生成维护建议
    private async Task GenerateMaintenanceRecommendationAsync(string deviceId,
        DeviceDataPoint data, FailurePrediction prediction)
    {
        var device = FindDeviceById(deviceId);
        if (device == null) return;

        var recommendation = new MaintenanceRecommendation
        {
            DeviceId = deviceId,
            DeviceName = device.Name,
            RiskLevel = prediction.Probability > 0.8 ? "高" : "中",
            PredictedFailureTime = DateTime.Now.AddDays(7), // 简化预测
            SuggestedActions = GenerateSuggestedActions(data),
            Timestamp = DateTime.Now
        };

        // 保存到AML模型中
        await SaveRecommendationToAMLAsync(recommendation);

        // 发送通知
        await SendMaintenanceNotificationAsync(recommendation);

        Console.WriteLine($"🔧 为设备 {deviceId} 生成维护建议，风险等级: {recommendation.RiskLevel}");
    }

    // 生成建议的维护动作
    private List<string> GenerateSuggestedActions(DeviceDataPoint data)
    {
        var actions = new List<string>();

        if (data.Temperature > 70)
            actions.Add("检查冷却系统，清理散热器");

        if (data.Vibration > 15)
            actions.Add("检查轴承和传动部件，校准设备");

        if (data.Current > 18)
            actions.Add("检查电机负载，验证电源稳定性");

        if (data.Voltage < 390 || data.Voltage > 410)
            actions.Add("检查电源质量，校准电压");

        if (data.OperatingHours > 8000)
            actions.Add("安排定期维护保养");

        if (actions.Count == 0)
            actions.Add("进行常规设备检查");

        return actions;
    }

    // 保存维护建议到AML模型
    private async Task SaveRecommendationToAMLAsync(MaintenanceRecommendation recommendation)
    {
        var maintenanceSystem = _factoryModel.CAEXFile.InstanceHierarchy
            .Descendants<InternalElementType>()
            .FirstOrDefault(e => e.Name.Contains("维护"));

        if (maintenanceSystem == null)
        {
            // 如果没有维护系统，创建一个
            var factory = _factoryModel.CAEXFile.InstanceHierarchy.First();
            maintenanceSystem = factory.InternalElement.Append("AI维护系统");
            maintenanceSystem.ID = "AI_MAINTENANCE_001";
        }

        // 创建维护建议元素
        var recElement = maintenanceSystem.InternalElement.Append($"维护建议_{recommendation.DeviceId}");
        recElement.ID = $"MAINT_REC_{recommendation.DeviceId}_{DateTime.Now:yyyyMMddHHmmss}";

        AddAttribute(recElement, "设备ID", recommendation.DeviceId);
        AddAttribute(recElement, "风险等级", recommendation.RiskLevel);
        AddAttribute(recElement, "预测故障时间", recommendation.PredictedFailureTime.ToString("yyyy-MM-dd"));
        AddAttribute(recElement, "建议维护时间", DateTime.Now.AddDays(3).ToString("yyyy-MM-dd"));
        AddAttribute(recElement, "状态", "待处理");

        // 添加建议动作
        for (int i = 0; i < recommendation.SuggestedActions.Count; i++)
        {
            AddAttribute(recElement, $"建议动作{i + 1}", recommendation.SuggestedActions[i]);
        }
    }

    // 发送维护通知
    private async Task SendMaintenanceNotificationAsync(MaintenanceRecommendation recommendation)
    {
        var notification = new
        {
            Type = "MaintenanceRecommendation",
            DeviceId = recommendation.DeviceId,
            DeviceName = recommendation.DeviceName,
            RiskLevel = recommendation.RiskLevel,
            Actions = recommendation.SuggestedActions,
            Timestamp = recommendation.Timestamp
        };

        // 这里可以集成邮件、短信、企业微信等通知方式
        Console.WriteLine($"📧 发送维护通知: {recommendation.DeviceName} 需要维护");
    }

    // 在AML模型中查找设备
    private InternalElementType FindDeviceById(string deviceId)
    {
        return _factoryModel.CAEXFile.InstanceHierarchy
            .Descendants<InternalElementType>()
            .FirstOrDefault(d => d.Attribute.Any(a =>
                a.Name == "设备ID" && a.Value == deviceId));
    }

    // 工具方法：添加属性
    private void AddAttribute(InternalElementType element, string name, string value)
    {
        var attribute = element.Attribute.Append(name);
        attribute.Value = value;
    }

    // 实时监控和预测
    public async Task StartRealTimeMonitoringAsync()
    {
        while (true)
        {
            // 获取所有设备当前状态（在实际应用中，这会从传感器网络获取）
            var devices = _factoryModel.CAEXFile.InstanceHierarchy
                .Descendants<InternalElementType>()
                .Where(d => d.Attribute.Any(a => a.Name == "设备ID"));

            foreach (var device in devices)
            {
                var deviceId = device.Attribute.First(a => a.Name == "设备ID").Value;

                // 模拟获取当前设备数据
                var currentData = await GetCurrentDeviceDataAsync(deviceId);

                // 进行故障预测
                var prediction = await PredictFailureAsync(deviceId, currentData);

                // 更新设备状态
                UpdateDeviceStatusInAML(device, prediction);
            }

            await Task.Delay(TimeSpan.FromMinutes(5)); // 每5分钟预测一次
        }
    }

    // 获取设备当前数据（在实际应用中会从传感器获取）
    private async Task<DeviceDataPoint> GetCurrentDeviceDataAsync(string deviceId)
    {
        // 这里应该是从实时传感器数据获取
        // 为演示目的，生成模拟数据
        var random = new Random();
        return new DeviceDataPoint
        {
            Temperature = (float)(25 + random.NextDouble() * 40),
            Vibration = (float)(random.NextDouble() * 10),
            Current = (float)(8 + random.NextDouble() * 8),
            Voltage = (float)(385 + random.NextDouble() * 20),
            OperatingHours = _deviceHistory.ContainsKey(deviceId) ?
                _deviceHistory[deviceId].LastOrDefault()?.OperatingHours + 1 ?? 0 : 0
        };
    }

    // 更新设备状态到AML模型
    private void UpdateDeviceStatusInAML(InternalElementType device, FailurePrediction prediction)
    {
        AddAttribute(device, "故障预测", prediction.WillFail ? "是" : "否");
        AddAttribute(device, "故障概率", prediction.Probability.ToString("P1"));
        AddAttribute(device, "健康状态", GetHealthStatus(prediction.Probability));
        AddAttribute(device, "最后预测时间", DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss"));
    }

    // 根据故障概率获取健康状态
    private string GetHealthStatus(float probability)
    {
        if (probability < 0.3) return "良好";
        if (probability < 0.6) return "一般";
        if (probability < 0.8) return "警告";
        return "危险";
    }

    // 保存AML模型
    public void SaveModel()
    {
        _factoryModel.SaveToFile("智能工厂_AI维护系统.aml");
        Console.WriteLine("✅ AI维护系统模型已保存");
    }
}

public class MaintenanceRecommendation
{
    public string DeviceId { get; set; }
    public string DeviceName { get; set; }
    public string RiskLevel { get; set; }
    public DateTime PredictedFailureTime { get; set; }
    public List<string> SuggestedActions { get; set; }
    public DateTime Timestamp { get; set; }
}

// 使用示例
public class AIPredictiveMaintenanceExample
{
    public static async Task RunExampleAsync()
    {
        Console.WriteLine("=== AI 预测性维护系统 ===\n");

        // 加载工厂模型
        var factoryModel = CAEXDocument.LoadFromFile("智能制造工厂.aml");

        // 创建AI维护服务
        var aiService = new AIPredictiveMaintenanceService(factoryModel);

        // 模拟设备数据
        var deviceData = new AIPredictiveMaintenanceService.DeviceDataPoint
        {
            Temperature = 75.5f,
            Vibration = 12.3f,
            Current = 16.8f,
            Voltage = 392.0f,
            OperatingHours = 6500f
        };

        // 进行故障预测
        var prediction = await aiService.PredictFailureAsync("ROBOT_001", deviceData);

        Console.WriteLine($"设备 ROBOT_001 故障预测结果:");
        Console.WriteLine($"  - 会发生故障: {prediction.WillFail}");
        Console.WriteLine($"  - 故障概率: {prediction.Probability:P1}");

        // 启动实时监控
        Console.WriteLine("\n启动实时监控...");
        var monitoringTask = aiService.StartRealTimeMonitoringAsync();

        // 运行10分钟后停止
        await Task.Delay(TimeSpan.FromMinutes(10));

        // 保存更新后的模型
        aiService.SaveModel();

        Console.WriteLine("\n✅ AI 预测性维护演示完成");
    }
}
```

### 4. 跨企业协作

**场景：** OEM 与供应商之间的数据交换

```xml
<!-- OEM 提供的规范 -->
<InstanceHierarchy Name="OEM规范">
  <InternalElement Name="质量要求" ID="QUALITY_SPEC001">
    <Attribute Name="尺寸公差">
      <Value>±0.05</Value>
      <Unit>mm</Unit>
    </Attribute>
    <Attribute Name="表面粗糙度">
      <Value>1.6</Value>
      <Unit>μm</Unit>
    </Attribute>
  </InternalElement>
</InstanceHierarchy>

<!-- 供应商的实现 -->
<InstanceHierarchy Name="供应商实现">
  <InternalElement Name="加工设备" ID="MACHINE001">
    <Attribute Name="符合规范">
      <Value>OEM规范.质量要求</Value>
    </Attribute>
  </InternalElement>
</InstanceHierarchy>
```

---

## 📚 学习资源

### 1. 官方网站
- [AutomationML 官网](https://www.automationml.org/) - 官方标准和规范
- [CAEX 规范文档](https://www.dke.de/en/standards-committees/caex) - 底层技术规范

### 2. GitHub 资源
- [AMLEngine2.1](https://github.com/automationml/AMLEngine2.1) - .NET API 源代码
- [AMLToolkit](https://github.com/automationml/AMLToolkit) - UI 组件库
- [AutomationMLEditor](https://github.com/automationml/AutomationMLEditor) - 官方编辑器

### 3. 社区资源
- [AutomationML 论坛](https://www.automationml.org/forum/) - 技术讨论社区
- [Stack Overflow](https://stackoverflow.com/questions/tagged/automationml) - 编程问题解答

### 4. 相关标准
- **IEC 62714** - AutomationML 国际标准
- **OPC UA** - 工业通信标准
- **PLCopen** - PLC 编程标准

### 5. 推荐书籍
- 《工业4.0：智能工厂指南》
- 《OPC UA 实战指南》
- 《XML 技术基础教程》

---

## ❓ 常见问题

### Q1: AutomationML 和 CAD 文件有什么区别？
**A:** CAD 文件描述的是物理几何形状，而 AML 描述的是功能结构和系统关系。简单说，CAD 告诉您"这个东西长什么样"，AML 告诉您"这个东西怎么工作"。

### Q2: 我可以用 Excel 或者 Word 创建 AML 文件吗？
**A:** 不推荐！虽然 AML 是 XML 格式，但它有严格的结构要求。最好使用专门的编辑器或编程方式创建。

### Q3: AutomationML 支持中文吗？
**A:** 完全支持！XML 支持 Unicode 编码，您可以用中文命名设备、写注释等。

### Q4: 学习 AutomationML 需要什么基础知识？
**A:** 
- XML 基础语法（看完本教程就够了！）
- 了解基本的工厂自动化概念
- 如果要编程，学一点 C# 或其他 .NET 语言

### Q5: AutomationML 会替代现有的 PLC 编程吗？
**A:** 不会！AML 是数据描述格式，不是编程语言。它可以描述 PLC 程序的结构，但不能替代 PLC 编程。

### Q6: 大型工厂用 AML 会不会很复杂？
**A:** 确实会比较复杂，但这是好事！复杂性反映了现实世界的复杂性。AML 的层次结构正好适合描述复杂系统。

### Q7: AML 文件能用在仿真软件中吗？
**A:** 当然可以！很多仿真软件（如 MATLAB/Simulink、AnyLogic）都支持导入 AML 文件进行系统仿真。

---

## 🎉 结语

亲爱的朋友们，恭喜您完成了 AutomationML 的学习之旅！

现在您已经掌握了：
- ✅ AutomationML 的基本概念
- ✅ 如何创建和编辑 AML 文件
- ✅ 使用各种开发工具
- ✅ 扩展应用到实际项目中

记住：**实践是最好的老师**！不要害怕尝试，从一个简单的设备描述开始，逐步构建您的自动化系统模型。

如果您在学习过程中遇到问题，欢迎：
- 在 [AutomationML 论坛](https://www.automationml.org/forum/) 提问
- 查看 [GitHub 仓库](https://github.com/automationml) 的示例代码
- 加入 AutomationML 社区与其他工程师交流

**工业4.0 的未来，由您来创造！🚀**

---

