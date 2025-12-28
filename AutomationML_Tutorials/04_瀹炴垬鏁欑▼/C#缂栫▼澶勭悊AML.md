# C# 编程处理 AML 文件

## 🎯 学习目标

学完本节，您将能够：
- 使用 C# 和 AMLEngine 读取 AML 文件
- 创建和修改 AML 文档结构
- 实现常用的 AML 处理功能
- 掌握错误处理和最佳实践

---

## 🛠️ 开发环境准备

### 创建项目

1. **打开 Visual Studio**
2. **创建新项目**：控制台应用 (.NET Core)
3. **项目名称**：`AMLProcessor`
4. **添加 NuGet 包**：

```bash
Install-Package Aml.Engine
```

### 项目结构

```
AMLProcessor/
├── AMLProcessor.csproj
├── Program.cs (主程序)
├── AMLHelper.cs (AML处理工具类)
├── Models/ (数据模型)
└── Examples/ (示例代码)
```

---

## 📖 基本概念

### AMLEngine 架构

AMLEngine 提供以下核心功能：

1. **文档管理**：创建、加载、保存 AML 文档
2. **元素操作**：添加、修改、删除 AML 元素
3. **查询功能**：使用 LINQ 查询 AML 数据
4. **验证功能**：检查 AML 文件的正确性
5. **序列化**：XML 格式的读写

### 核心类介绍

- **CAEXDocument**：AML 文档的根对象
- **InstanceHierarchyType**：实例层次结构
- **InternalElementType**：内部元素（设备）
- **AttributeType**：属性
- **RoleRequirementsType**：角色要求

---

## 🚀 教程1：读取 AML 文件

### 创建读取程序

```csharp
using System;
using System.IO;
using Aml.Engine;
using Aml.Engine.CAEX;

namespace AMLProcessor
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("=== AML 文件读取示例 ===\n");

            // 示例1：读取基本信息
            ReadBasicInfo();

            // 示例2：遍历所有设备
            TraverseDevices();

            // 示例3：查询特定设备
            QueryDevices();

            Console.WriteLine("\n按任意键退出...");
            Console.ReadKey();
        }

        static void ReadBasicInfo()
        {
            try
            {
                // 加载 AML 文件
                CAEXDocument document = CAEXDocument.LoadFromFile("我的第一个工厂.aml");

                // 显示基本信息
                Console.WriteLine("📄 文件基本信息：");
                Console.WriteLine($"文件名: {document.CAEXFile.FileName}");
                Console.WriteLine($"CAEX版本: {document.CAEXFile.SchemaVersion}");
                Console.WriteLine($"创建时间: {document.CAEXFile.Timestamp}");
                Console.WriteLine();
            }
            catch (Exception ex)
            {
                Console.WriteLine($"读取文件时出错: {ex.Message}");
            }
        }

        static void TraverseDevices()
        {
            try
            {
                CAEXDocument document = CAEXDocument.LoadFromFile("我的第一个工厂.aml");

                Console.WriteLine("🏭 工厂设备列表：");

                // 遍历所有实例层次结构
                foreach (var hierarchy in document.CAEXFile.InstanceHierarchy)
                {
                    TraverseHierarchy(hierarchy, 0);
                }
                Console.WriteLine();
            }
            catch (Exception ex)
            {
                Console.WriteLine($"遍历设备时出错: {ex.Message}");
            }
        }

        static void TraverseHierarchy(InstanceHierarchyType hierarchy, int level)
        {
            string indent = new string(' ', level * 2);

            // 显示层次结构名称
            Console.WriteLine($"{indent}📁 {hierarchy.Name}");

            // 遍历所有内部元素
            foreach (var element in hierarchy.InternalElement)
            {
                TraverseElement(element, level + 1);
            }
        }

        static void TraverseElement(InternalElementType element, int level)
        {
            string indent = new string(' ', level * 2);

            // 显示元素信息
            Console.WriteLine($"{indent}🔧 {element.Name} (ID: {element.ID})");

            // 显示属性
            foreach (var attribute in element.Attribute)
            {
                Console.WriteLine($"{indent}  📊 {attribute.Name}: {attribute.Value} {attribute.Unit}");
            }

            // 递归遍历子元素
            foreach (var childElement in element.InternalElement)
            {
                TraverseElement(childElement, level + 1);
            }
        }

        static void QueryDevices()
        {
            try
            {
                CAEXDocument document = CAEXDocument.LoadFromFile("我的第一个工厂.aml");

                Console.WriteLine("🔍 查询结果：");

                // 查询所有机器人
                var robots = document.CAEXFile.InstanceHierarchy
                    .Descendants<InternalElementType>()
                    .Where(e => e.Name.Contains("机器人"));

                Console.WriteLine($"找到 {robots.Count()} 台机器人：");
                foreach (var robot in robots)
                {
                    var payload = robot.Attribute.FirstOrDefault(a => a.Name == "负载能力");
                    Console.WriteLine($"  🤖 {robot.Name}: 负载 {payload?.Value ?? "未知"} {payload?.Unit ?? ""}");
                }

                // 查询高负载设备
                var heavyDevices = document.CAEXFile.InstanceHierarchy
                    .Descendants<InternalElementType>()
                    .Where(e => e.Attribute.Any(a =>
                        a.Name == "负载能力" &&
                        double.TryParse(a.Value, out double load) &&
                        load > 15));

                Console.WriteLine($"找到 {heavyDevices.Count()} 台高负载设备：");
                foreach (var device in heavyDevices)
                {
                    var payload = device.Attribute.First(a => a.Name == "负载能力");
                    Console.WriteLine($"  💪 {device.Name}: {payload.Value} {payload.Unit}");
                }
                Console.WriteLine();
            }
            catch (Exception ex)
            {
                Console.WriteLine($"查询设备时出错: {ex.Message}");
            }
        }
    }
}
```

### 运行程序

1. **将之前创建的 AML 文件复制到项目目录**
2. **按 F5 运行程序**
3. **查看输出结果**

---

## ✏️ 教程2：创建和修改 AML 文件

### 创建新文档

```csharp
using System;
using Aml.Engine;
using Aml.Engine.CAEX;

namespace AMLProcessor.Examples
{
    public class AMLCreator
    {
        public static CAEXDocument CreateFactoryDocument()
        {
            // 创建新的 CAEX 文档
            CAEXDocument document = CAEXDocument.New_CAEXDocument();

            // 设置文档基本信息
            document.CAEXFile.FileName = "智能制造工厂";
            document.CAEXFile.SchemaVersion = "3.0";
            document.CAEXFile.Timestamp = DateTime.Now;

            return document;
        }

        public static void AddFactoryStructure(CAEXDocument document)
        {
            // 创建工厂层次结构
            InstanceHierarchyType factory = document.CAEXFile.InstanceHierarchy.Append("智能制造工厂");

            // 添加生产线
            var productionLine = factory.InternalElement.Append("主装配线");
            productionLine.ID = "LINE_001";

            // 设置生产线属性
            AddAttribute(productionLine, "产能", "100", "件/小时");
            AddAttribute(productionLine, "占地面积", "200", "平方米");
            AddAttribute(productionLine, "自动化程度", "95", "%");

            // 添加工作站
            var workstation1 = productionLine.InternalElement.Append("装配工作站1");
            workstation1.ID = "WS_001";
            AddAttribute(workstation1, "位置X", "0", "mm");
            AddAttribute(workstation1, "位置Y", "0", "mm");

            var workstation2 = productionLine.InternalElement.Append("装配工作站2");
            workstation2.ID = "WS_002";
            AddAttribute(workstation2, "位置X", "2000", "mm");
            AddAttribute(workstation2, "位置Y", "0", "mm");
        }

        public static void AddDevices(CAEXDocument document)
        {
            var factory = document.CAEXFile.InstanceHierarchy.First();
            var workstation1 = factory.Descendants<InternalElementType>()
                .First(e => e.ID == "WS_001");

            // 添加机器人
            var robot = workstation1.InternalElement.Append("ABB_IRB2600");
            robot.ID = "ROBOT_001";

            AddAttribute(robot, "品牌", "ABB");
            AddAttribute(robot, "型号", "IRB 2600");
            AddAttribute(robot, "负载能力", "20", "kg");
            AddAttribute(robot, "工作半径", "1650", "mm");
            AddAttribute(robot, "重复定位精度", "0.05", "mm");

            // 添加PLC
            var plc = workstation1.InternalElement.Append("Siemens_S7_1500");
            plc.ID = "PLC_001";

            AddAttribute(plc, "品牌", "Siemens");
            AddAttribute(plc, "系列", "S7-1500");
            AddAttribute(plc, "CPU型号", "CPU 1511-1 PN");
            AddAttribute(plc, "内存", "2", "MB");
        }

        private static void AddAttribute(InternalElementType element, string name, string value, string unit = null)
        {
            var attribute = element.Attribute.Append(name);
            attribute.Value = value;
            if (!string.IsNullOrEmpty(unit))
            {
                attribute.Unit = unit;
            }
        }

        public static void SaveDocument(CAEXDocument document, string fileName)
        {
            try
            {
                document.SaveToFile(fileName);
                Console.WriteLine($"✅ AML 文件已保存: {fileName}");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"❌ 保存文件失败: {ex.Message}");
            }
        }

        public static void RunExample()
        {
            Console.WriteLine("=== 创建 AML 文档示例 ===\n");

            // 创建文档
            var document = CreateFactoryDocument();

            // 添加结构
            AddFactoryStructure(document);

            // 添加设备
            AddDevices(document);

            // 保存文件
            SaveDocument(document, "智能制造工厂.aml");

            Console.WriteLine("📊 文档统计:");
            var elementCount = document.CAEXFile.InstanceHierarchy
                .Descendants<InternalElementType>().Count();
            var attributeCount = document.CAEXFile.InstanceHierarchy
                .Descendants<AttributeType>().Count();

            Console.WriteLine($"元素数量: {elementCount}");
            Console.WriteLine($"属性数量: {attributeCount}");
            Console.WriteLine();
        }
    }
}
```

### 修改现有文档

```csharp
using System;
using Aml.Engine;
using Aml.Engine.CAEX;

namespace AMLProcessor.Examples
{
    public class AMLModifier
    {
        public static void UpdateDeviceInfo()
        {
            try
            {
                // 加载现有文档
                CAEXDocument document = CAEXDocument.LoadFromFile("智能制造工厂.aml");

                Console.WriteLine("=== 更新设备信息 ===\n");

                // 查找机器人
                var robot = document.CAEXFile.InstanceHierarchy
                    .Descendants<InternalElementType>()
                    .FirstOrDefault(e => e.Name.Contains("ABB_IRB2600"));

                if (robot != null)
                {
                    Console.WriteLine($"找到机器人: {robot.Name}");

                    // 更新属性
                    UpdateAttribute(robot, "负载能力", "25");
                    UpdateAttribute(robot, "工作半径", "1700");
                    AddAttribute(robot, "安装日期", DateTime.Now.ToString("yyyy-MM-dd"));
                    AddAttribute(robot, "维护周期", "6", "月");

                    Console.WriteLine("✅ 机器人信息已更新");
                }

                // 为所有设备添加序列号
                var devices = document.CAEXFile.InstanceHierarchy
                    .Descendants<InternalElementType>()
                    .Where(e => e.InternalElement.Any()); // 有子元素的设备

                foreach (var device in devices)
                {
                    if (!device.Attribute.Any(a => a.Name == "序列号"))
                    {
                        AddAttribute(device, "序列号", GenerateSerialNumber(device));
                    }
                }

                // 保存修改
                document.SaveToFile("智能制造工厂_更新.aml");
                Console.WriteLine("✅ 文件已保存为: 智能制造工厂_更新.aml");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"更新设备信息时出错: {ex.Message}");
            }
        }

        public static void AddNewWorkstation()
        {
            try
            {
                CAEXDocument document = CAEXDocument.LoadFromFile("智能制造工厂.aml");

                Console.WriteLine("=== 添加新工作站 ===\n");

                var factory = document.CAEXFile.InstanceHierarchy.First();
                var productionLine = factory.InternalElement.First();

                // 创建新工作站
                var newWorkstation = productionLine.InternalElement.Append("质量检测工作站");
                newWorkstation.ID = "WS_003";

                AddAttribute(newWorkstation, "位置X", "4000", "mm");
                AddAttribute(newWorkstation, "位置Y", "0", "mm");
                AddAttribute(newWorkstation, "检测类型", "视觉检测");
                AddAttribute(newWorkstation, "检测精度", "0.1", "mm");

                // 添加检测设备
                var camera = newWorkstation.InternalElement.Append("工业相机");
                camera.ID = "CAM_001";
                AddAttribute(camera, "分辨率", "1920x1080", "像素");
                AddAttribute(camera, "帧率", "30", "fps");

                var light = newWorkstation.InternalElement.Append("环形光源");
                light.ID = "LIGHT_001";
                AddAttribute(light, "颜色", "白色");
                AddAttribute(light, "功率", "50", "W");

                document.SaveToFile("智能制造工厂_扩展.aml");
                Console.WriteLine("✅ 新工作站已添加并保存");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"添加新工作站时出错: {ex.Message}");
            }
        }

        private static void UpdateAttribute(InternalElementType element, string attributeName, string newValue)
        {
            var attribute = element.Attribute.FirstOrDefault(a => a.Name == attributeName);
            if (attribute != null)
            {
                var oldValue = attribute.Value;
                attribute.Value = newValue;
                Console.WriteLine($"  {attributeName}: {oldValue} → {newValue}");
            }
        }

        private static void AddAttribute(InternalElementType element, string name, string value, string unit = null)
        {
            var attribute = element.Attribute.Append(name);
            attribute.Value = value;
            if (!string.IsNullOrEmpty(unit))
            {
                attribute.Unit = unit;
            }
        }

        private static string GenerateSerialNumber(InternalElementType device)
        {
            // 简单的序列号生成逻辑
            var timestamp = DateTime.Now.ToString("yyyyMMddHHmmss");
            var deviceType = device.Name.Split('_')[0]; // 取设备名称前缀
            return $"{deviceType}_{timestamp}_{device.ID}";
        }

        public static void RunExamples()
        {
            UpdateDeviceInfo();
            Console.WriteLine();
            AddNewWorkstation();
            Console.WriteLine();
        }
    }
}
```

---

## 🔍 教程3：高级查询和分析

### 统计分析

```csharp
using System;
using System.Linq;
using Aml.Engine;
using Aml.Engine.CAEX;

namespace AMLProcessor.Examples
{
    public class AMLAnalyzer
    {
        public static void AnalyzeFactory()
        {
            try
            {
                CAEXDocument document = CAEXDocument.LoadFromFile("智能制造工厂.aml");

                Console.WriteLine("=== 工厂分析报告 ===\n");

                // 基本统计
                var stats = CalculateBasicStats(document);
                PrintBasicStats(stats);

                // 设备分类统计
                var deviceCategories = CategorizeDevices(document);
                PrintDeviceCategories(deviceCategories);

                // 性能分析
                var performanceMetrics = AnalyzePerformance(document);
                PrintPerformanceMetrics(performanceMetrics);

                // 维护建议
                var maintenanceRecommendations = GenerateMaintenanceRecommendations(document);
                PrintMaintenanceRecommendations(maintenanceRecommendations);
            }
            catch (Exception ex)
            {
                Console.WriteLine($"分析工厂时出错: {ex.Message}");
            }
        }

        private static FactoryStats CalculateBasicStats(CAEXDocument document)
        {
            var allElements = document.CAEXFile.InstanceHierarchy
                .Descendants<InternalElementType>();

            var allAttributes = document.CAEXFile.InstanceHierarchy
                .Descendants<AttributeType>();

            return new FactoryStats
            {
                TotalElements = allElements.Count(),
                TotalAttributes = allAttributes.Count(),
                HierarchyDepth = CalculateMaxDepth(document.CAEXFile.InstanceHierarchy.First()),
                WorkstationCount = allElements.Count(e => e.Name.Contains("工作站")),
                DeviceCount = allElements.Count(e => !e.InternalElement.Any() && !e.Name.Contains("工作站"))
            };
        }

        private static int CalculateMaxDepth(InstanceHierarchyType hierarchy)
        {
            return CalculateElementDepth(hierarchy.InternalElement.FirstOrDefault(), 1);
        }

        private static int CalculateElementDepth(InternalElementType element, int currentDepth)
        {
            if (element == null) return currentDepth - 1;

            var childDepths = element.InternalElement
                .Select(e => CalculateElementDepth(e, currentDepth + 1));

            return childDepths.Any() ? childDepths.Max() : currentDepth;
        }

        private static Dictionary<string, int> CategorizeDevices(CAEXDocument document)
        {
            var devices = document.CAEXFile.InstanceHierarchy
                .Descendants<InternalElementType>()
                .Where(e => !e.InternalElement.Any()); // 叶子节点设备

            var categories = new Dictionary<string, int>();

            foreach (var device in devices)
            {
                var category = ClassifyDevice(device);
                if (!categories.ContainsKey(category))
                    categories[category] = 0;
                categories[category]++;
            }

            return categories;
        }

        private static string ClassifyDevice(InternalElementType device)
        {
            var name = device.Name.ToLower();

            if (name.Contains("机器人")) return "工业机器人";
            if (name.Contains("plc") || name.Contains("控制器")) return "PLC控制器";
            if (name.Contains("相机") || name.Contains("传感器")) return "传感器";
            if (name.Contains("电机")) return "执行器";
            if (name.Contains("传送") || name.Contains("传输")) return "传输设备";

            return "其他设备";
        }

        private static PerformanceMetrics AnalyzePerformance(CAEXDocument document)
        {
            var robots = document.CAEXFile.InstanceHierarchy
                .Descendants<InternalElementType>()
                .Where(e => e.Name.Contains("机器人"));

            var totalPayload = 0.0;
            var robotCount = 0;

            foreach (var robot in robots)
            {
                var payloadAttr = robot.Attribute.FirstOrDefault(a => a.Name == "负载能力");
                if (payloadAttr != null && double.TryParse(payloadAttr.Value, out double payload))
                {
                    totalPayload += payload;
                    robotCount++;
                }
            }

            return new PerformanceMetrics
            {
                RobotCount = robotCount,
                TotalPayload = totalPayload,
                AveragePayload = robotCount > 0 ? totalPayload / robotCount : 0
            };
        }

        private static List<string> GenerateMaintenanceRecommendations(CAEXDocument document)
        {
            var recommendations = new List<string>();

            // 检查是否有设备缺少维护信息
            var devicesWithoutMaintenance = document.CAEXFile.InstanceHierarchy
                .Descendants<InternalElementType>()
                .Where(e => !e.Attribute.Any(a => a.Name.Contains("维护") || a.Name.Contains("保养")));

            if (devicesWithoutMaintenance.Any())
            {
                recommendations.Add($"发现 {devicesWithoutMaintenance.Count()} 台设备缺少维护信息，建议补充。");
            }

            // 检查机器人负载
            var robots = document.CAEXFile.InstanceHierarchy
                .Descendants<InternalElementType>()
                .Where(e => e.Name.Contains("机器人"));

            foreach (var robot in robots)
            {
                var payloadAttr = robot.Attribute.FirstOrDefault(a => a.Name == "负载能力");
                if (payloadAttr != null && double.TryParse(payloadAttr.Value, out double payload))
                {
                    if (payload > 50)
                    {
                        recommendations.Add($"机器人 {robot.Name} 负载能力较高 ({payload}kg)，建议定期检查减速器。");
                    }
                }
            }

            return recommendations;
        }

        private static void PrintBasicStats(FactoryStats stats)
        {
            Console.WriteLine("📊 基本统计:");
            Console.WriteLine($"  总元素数: {stats.TotalElements}");
            Console.WriteLine($"  总属性数: {stats.TotalAttributes}");
            Console.WriteLine($"  层次深度: {stats.HierarchyDepth}");
            Console.WriteLine($"  工作站数: {stats.WorkstationCount}");
            Console.WriteLine($"  设备总数: {stats.DeviceCount}");
            Console.WriteLine();
        }

        private static void PrintDeviceCategories(Dictionary<string, int> categories)
        {
            Console.WriteLine("📋 设备分类:");
            foreach (var category in categories.OrderByDescending(c => c.Value))
            {
                Console.WriteLine($"  {category.Key}: {category.Value} 台");
            }
            Console.WriteLine();
        }

        private static void PrintPerformanceMetrics(PerformanceMetrics metrics)
        {
            Console.WriteLine("⚡ 性能指标:");
            Console.WriteLine($"  机器人数量: {metrics.RobotCount} 台");
            Console.WriteLine($"  总负载能力: {metrics.TotalPayload:F1} kg");
            Console.WriteLine($"  平均负载能力: {metrics.AveragePayload:F1} kg/台");
            Console.WriteLine();
        }

        private static void PrintMaintenanceRecommendations(List<string> recommendations)
        {
            if (recommendations.Any())
            {
                Console.WriteLine("🔧 维护建议:");
                foreach (var recommendation in recommendations)
                {
                    Console.WriteLine($"  • {recommendation}");
                }
                Console.WriteLine();
            }
        }

        public static void RunAnalysis()
        {
            AnalyzeFactory();
        }
    }

    public class FactoryStats
    {
        public int TotalElements { get; set; }
        public int TotalAttributes { get; set; }
        public int HierarchyDepth { get; set; }
        public int WorkstationCount { get; set; }
        public int DeviceCount { get; set; }
    }

    public class PerformanceMetrics
    {
        public int RobotCount { get; set; }
        public double TotalPayload { get; set; }
        public double AveragePayload { get; set; }
    }
}
```

---

## 🛡️ 错误处理和验证

### 完善的错误处理

```csharp
using System;
using Aml.Engine;
using Aml.Engine.CAEX;
using Aml.Engine.CAEX.Extensions;

namespace AMLProcessor.Utilities
{
    public class AMLProcessor
    {
        private readonly ILogger _logger;

        public AMLProcessor(ILogger logger = null)
        {
            _logger = logger ?? new ConsoleLogger();
        }

        public Result<CAEXDocument> LoadDocument(string filePath)
        {
            try
            {
                _logger.LogInfo($"开始加载 AML 文件: {filePath}");

                if (!File.Exists(filePath))
                {
                    var error = $"文件不存在: {filePath}";
                    _logger.LogError(error);
                    return Result<CAEXDocument>.Failure(error);
                }

                var document = CAEXDocument.LoadFromFile(filePath);

                // 验证文档
                var validationResult = ValidateDocument(document);
                if (!validationResult.IsValid)
                {
                    var errors = string.Join("; ", validationResult.Errors.Select(e => e.Message));
                    var warning = $"文档验证失败: {errors}";
                    _logger.LogWarning(warning);
                    // 注意：这里返回成功但包含警告
                }

                _logger.LogInfo("AML 文件加载成功");
                return Result<CAEXDocument>.Success(document);
            }
            catch (UnauthorizedAccessException ex)
            {
                var error = $"访问被拒绝: {ex.Message}";
                _logger.LogError(error);
                return Result<CAEXDocument>.Failure(error);
            }
            catch (IOException ex)
            {
                var error = $"文件 I/O 错误: {ex.Message}";
                _logger.LogError(error);
                return Result<CAEXDocument>.Failure(error);
            }
            catch (Exception ex)
            {
                var error = $"加载文件时发生意外错误: {ex.Message}";
                _logger.LogError(error, ex);
                return Result<CAEXDocument>.Failure(error);
            }
        }

        public Result<bool> SaveDocument(CAEXDocument document, string filePath)
        {
            try
            {
                _logger.LogInfo($"开始保存 AML 文件: {filePath}");

                // 创建备份
                if (File.Exists(filePath))
                {
                    var backupPath = Path.ChangeExtension(filePath, ".bak");
                    File.Copy(filePath, backupPath, true);
                    _logger.LogInfo("已创建备份文件");
                }

                document.SaveToFile(filePath);
                _logger.LogInfo("AML 文件保存成功");
                return Result<bool>.Success(true);
            }
            catch (Exception ex)
            {
                var error = $"保存文件失败: {ex.Message}";
                _logger.LogError(error, ex);
                return Result<bool>.Failure(error);
            }
        }

        public ValidationResult ValidateDocument(CAEXDocument document)
        {
            try
            {
                return document.Validate();
            }
            catch (Exception ex)
            {
                _logger.LogError($"验证过程出错: {ex.Message}", ex);
                return new ValidationResult { IsValid = false };
            }
        }

        public Result<InternalElementType> FindElementById(CAEXDocument document, string id)
        {
            try
            {
                var element = document.CAEXFile.InstanceHierarchy
                    .Descendants<InternalElementType>()
                    .FirstOrDefault(e => e.ID == id);

                if (element == null)
                {
                    return Result<InternalElementType>.Failure($"未找到ID为 {id} 的元素");
                }

                return Result<InternalElementType>.Success(element);
            }
            catch (Exception ex)
            {
                var error = $"查找元素时出错: {ex.Message}";
                _logger.LogError(error, ex);
                return Result<InternalElementType>.Failure(error);
            }
        }
    }

    public class Result<T>
    {
        public bool IsSuccess { get; private set; }
        public T Value { get; private set; }
        public string Error { get; private set; }

        private Result(bool isSuccess, T value, string error)
        {
            IsSuccess = isSuccess;
            Value = value;
            Error = error;
        }

        public static Result<T> Success(T value) => new Result<T>(true, value, null);
        public static Result<T> Failure(string error) => new Result<T>(false, default, null);
    }

    public interface ILogger
    {
        void LogInfo(string message);
        void LogWarning(string message);
        void LogError(string message, Exception ex = null);
    }

    public class ConsoleLogger : ILogger
    {
        public void LogInfo(string message) => Console.WriteLine($"ℹ️  {message}");
        public void LogWarning(string message) => Console.WriteLine($"⚠️  {message}");
        public void LogError(string message, Exception ex = null)
        {
            Console.WriteLine($"❌ {message}");
            if (ex != null)
            {
                Console.WriteLine($"   详情: {ex.StackTrace}");
            }
        }
    }
}
```

---

## 📊 主程序整合

### 完整的示例程序

```csharp
using System;
using AMLProcessor.Examples;
using AMLProcessor.Utilities;

namespace AMLProcessor
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("🚀 AML 文件处理程序\n");

            var processor = new AMLProcessor(new ConsoleLogger());

            try
            {
                // 创建示例文档
                Console.WriteLine("1️⃣ 创建示例文档...");
                AMLCreator.RunExample();

                // 修改文档
                Console.WriteLine("2️⃣ 修改文档...");
                AMLModifier.RunExamples();

                // 分析文档
                Console.WriteLine("3️⃣ 分析文档...");
                AMLAnalyzer.RunAnalysis();

                Console.WriteLine("✅ 所有操作完成！");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"❌ 程序执行出错: {ex.Message}");
            }

            Console.WriteLine("\n按任意键退出...");
            Console.ReadKey();
        }
    }
}
```

---

## 💡 最佳实践

### 1. 代码组织

```csharp
// 推荐的项目结构
namespace AMLProcessor
{
    // 核心业务逻辑
    public class AMLService
    {
        private readonly AMLProcessor _processor;

        public AMLService()
        {
            _processor = new AMLProcessor();
        }

        public CAEXDocument CreateFactoryModel(string factoryName)
        {
            // 创建工厂模型的逻辑
        }
    }

    // 数据传输对象
    public class DeviceDTO
    {
        public string Id { get; set; }
        public string Name { get; set; }
        public Dictionary<string, object> Properties { get; set; }
    }

    // 扩展方法
    public static class CAEXExtensions
    {
        public static InternalElementType FindById(this CAEXDocument document, string id)
        {
            return document.CAEXFile.InstanceHierarchy
                .Descendants<InternalElementType>()
                .FirstOrDefault(e => e.ID == id);
        }
    }
}
```

### 2. 性能优化

```csharp
public class OptimizedAMLProcessor
{
    // 使用缓存避免重复查询
    private readonly Dictionary<string, InternalElementType> _elementCache = new();

    public InternalElementType GetElementCached(CAEXDocument document, string id)
    {
        if (!_elementCache.TryGetValue(id, out var element))
        {
            element = document.FindById(id);
            if (element != null)
            {
                _elementCache[id] = element;
            }
        }
        return element;
    }

    // 分批处理大量数据
    public void ProcessLargeDocument(CAEXDocument document)
    {
        const int batchSize = 100;
        var allElements = document.CAEXFile.InstanceHierarchy
            .Descendants<InternalElementType>()
            .ToList();

        for (int i = 0; i < allElements.Count; i += batchSize)
        {
            var batch = allElements.Skip(i).Take(batchSize);
            ProcessBatch(batch);
        }
    }

    private void ProcessBatch(IEnumerable<InternalElementType> batch)
    {
        foreach (var element in batch)
        {
            // 处理单个元素
        }
    }
}
```

### 3. 单元测试

```csharp
using NUnit.Framework;
using Aml.Engine;
using Aml.Engine.CAEX;

[TestFixture]
public class AMLServiceTests
{
    private AMLService _service;

    [SetUp]
    public void Setup()
    {
        _service = new AMLService();
    }

    [Test]
    public void CreateFactoryModel_ShouldCreateValidDocument()
    {
        // Arrange & Act
        var document = _service.CreateFactoryModel("测试工厂");

        // Assert
        Assert.IsNotNull(document);
        Assert.AreEqual("测试工厂", document.CAEXFile.InstanceHierarchy.First().Name);
    }

    [Test]
    public void AddDevice_ShouldAddDeviceWithCorrectId()
    {
        // Arrange
        var document = CreateTestDocument();

        // Act
        var device = _service.AddDevice(document, "测试设备", "DEV001");

        // Assert
        Assert.AreEqual("测试设备", device.Name);
        Assert.AreEqual("DEV001", device.ID);
    }

    private CAEXDocument CreateTestDocument()
    {
        var document = CAEXDocument.New_CAEXDocument();
        document.CAEXFile.InstanceHierarchy.Append("测试工厂");
        return document;
    }
}
```

---

## 📚 相关链接

- [AMLEngine GitHub 仓库](https://github.com/automationml/AMLEngine2.1)
- [C# 编程指南](https://docs.microsoft.com/dotnet/csharp/)
- [LINQ 查询表达式](https://docs.microsoft.com/dotnet/csharp/programming-guide/concepts/linq/)
- [.NET API 文档](https://docs.microsoft.com/dotnet/api/)

---

## 🎯 小结

恭喜您掌握了使用 C# 编程处理 AML 文件的技能！

**关键要点**：
- ✅ 使用 AMLEngine 加载和保存 AML 文件
- ✅ 掌握 LINQ 查询语法搜索 AML 元素
- ✅ 学会创建和修改 AML 文档结构
- ✅ 理解错误处理和验证的重要性

**下一步**：学习[自定义设备库](自定义设备库.md)，了解如何创建和管理设备模板库！

---

*本教程基于 AMLEngine 2.1 API 编写*
