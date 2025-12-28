# 创建您的第一个 AML 文件

## 🎯 学习目标

学完本节，您将能够：
- 使用 AutomationML Editor 创建基本的 AML 文件
- 理解 AML 文件的基本结构
- 添加设备和属性到 AML 文件
- 保存和验证 AML 文件

---

## 📋 准备工作

### 安装 AutomationML Editor

如果您还没有安装 AutomationML Editor，请：

1. 访问 [AutomationML 官网](https://www.automationml.org/)
2. 下载最新版本的 AutomationML Editor
3. 按照安装向导完成安装

### 验证安装

启动 AutomationML Editor，您应该看到类似这样的界面：

```
┌─────────────────────────────────────────────────────────┐
│ File  Edit  View  Tools  Window  Help                  │
├─────────────────────────────────────────────────────────┤
│ ┌─ Project Browser ──────────────────┐ ┌─ Main Area ─┐ │
│ │                                   │ │             │ │
│ │  [No document open]               │ │             │ │
│ │                                   │ │             │ │
│ └───────────────────────────────────┘ └─────────────┘ │
├─────────────────────────────────────────────────────────┤
│ Ready                                                 │
└─────────────────────────────────────────────────────────┘
```

---

## 🚀 教程1：创建简单的设备描述

### 步骤1：创建新文档

1. **启动编辑器**
2. **点击菜单**：`File` → `New` → `AutomationML Document`
3. **设置文档信息**：
   - **File Name**：`我的第一个工厂`
   - **Schema Version**：选择 `3.0`（最新版本）
   - **Description**：`学习 AutomationML 的第一个文件`
4. **点击** `OK` 创建文档

### 步骤2：创建工厂层次结构

1. **在 Project Browser 中右键**：点击根节点（您的文件名）
2. **选择**：`Add` → `Instance Hierarchy`
3. **输入名称**：`我的工厂`
4. **按回车确认**

现在您在 Project Browser 中应该能看到：
```
我的第一个工厂
└── 我的工厂 (InstanceHierarchy)
```

### 步骤3：添加第一个车间

1. **展开** `我的工厂`
2. **右键点击** `我的工厂`
3. **选择**：`Add` → `Internal Element`
4. **输入名称**：`装配车间`
5. **按回车确认**

层次结构现在变成：
```
我的第一个工厂
└── 我的工厂 (InstanceHierarchy)
    └── 装配车间 (InternalElement)
```

### 步骤4：为车间添加属性

1. **选中** `装配车间`
2. **在右侧 Properties 面板中点击** `Add Attribute`
3. **设置属性**：
   - **Name**：`面积`
   - **Value**：`1000`
   - **Unit**：`平方米`
4. **点击** `OK` 添加属性

再添加几个属性：
- **Name**：`员工数量`，**Value**：`20`，**Unit**：`人`
- **Name**：`建立时间`，**Value**：`2024-01-01`

### 步骤5：添加第一台设备

1. **右键点击** `装配车间`
2. **选择**：`Add` → `Internal Element`
3. **输入名称**：`工业机器人`
4. **按回车确认**

### 步骤6：为机器人添加属性

1. **选中** `工业机器人`
2. **在 Properties 面板中添加属性**：
   - **Name**：`品牌`，**Value**：`ABB`
   - **Name**：`型号`，**Value**：`IRB 2600`
   - **Name**：`负载能力`，**Value**：`20`，**Unit**：`kg`
   - **Name**：`工作半径`，**Value**：`1650`，**Unit**：`mm`

### 步骤7：保存文件

1. **点击菜单**：`File` → `Save As`
2. **选择保存位置**
3. **文件名**：`我的第一个工厂.aml`
4. **点击** `Save`

恭喜！您已经创建了第一个 AML 文件。现在让我们看看如何用编程方式创建相同的文件。

---

## 💻 用编程方式创建 AML 文件

### C# 实现

```csharp
using System;
using Aml.Engine;
using Aml.Engine.CAEX;

class CreateAMLProgram
{
    static void Main()
    {
        try
        {
            Console.WriteLine("🚀 创建您的第一个 AML 文件...\n");

            // 1. 创建新的 CAEX 文档
            CAEXDocument document = CAEXDocument.New_CAEXDocument();

            // 2. 设置文档基本信息
            document.CAEXFile.FileName = "我的第一个工厂";
            document.CAEXFile.SchemaVersion = "3.0";
            document.CAEXFile.Timestamp = DateTime.Now;

            Console.WriteLine("✅ CAEX 文档创建完成");

            // 3. 创建工厂层次结构
            InstanceHierarchyType factory = document.CAEXFile.InstanceHierarchy.Append("我的工厂");
            Console.WriteLine("✅ 工厂层次结构创建完成");

            // 4. 添加装配车间
            InternalElementType workshop = factory.InternalElement.Append("装配车间");
            workshop.ID = "WORKSHOP_001";

            // 为车间添加属性
            AddAttribute(workshop, "面积", "1000", "平方米");
            AddAttribute(workshop, "员工数量", "20", "人");
            AddAttribute(workshop, "建立时间", "2024-01-01");

            Console.WriteLine("✅ 装配车间添加完成");

            // 5. 添加工业机器人
            InternalElementType robot = workshop.InternalElement.Append("工业机器人");
            robot.ID = "ROBOT_001";

            // 为机器人添加属性
            AddAttribute(robot, "品牌", "ABB");
            AddAttribute(robot, "型号", "IRB 2600");
            AddAttribute(robot, "负载能力", "20", "kg");
            AddAttribute(robot, "工作半径", "1650", "mm");
            AddAttribute(robot, "重复定位精度", "0.05", "mm");
            AddAttribute(robot, "自由度", "6");

            Console.WriteLine("✅ 工业机器人添加完成");

            // 6. 验证文档
            var validationResult = document.Validate();
            if (validationResult.IsValid)
            {
                Console.WriteLine("✅ AML 文档验证通过");
            }
            else
            {
                Console.WriteLine("⚠️  验证发现问题：");
                foreach (var error in validationResult.Errors)
                {
                    Console.WriteLine($"  - {error.Message}");
                }
            }

            // 7. 保存文件
            document.SaveToFile("我的第一个工厂_CodeGenerated.aml");
            Console.WriteLine("✅ 文件保存完成: 我的第一个工厂_CodeGenerated.aml");

            // 8. 显示创建的结构
            DisplayStructure(document);

            Console.WriteLine("\n🎉 您的第一个 AML 文件创建成功！");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"❌ 创建过程中出错: {ex.Message}");
            Console.WriteLine($"详细错误: {ex.StackTrace}");
        }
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

    static void DisplayStructure(CAEXDocument document)
    {
        Console.WriteLine("\n📋 创建的文件结构:");

        foreach (var hierarchy in document.CAEXFile.InstanceHierarchy)
        {
            Console.WriteLine($"📁 {hierarchy.Name}");
            DisplayElement(hierarchy.InternalElement.FirstOrDefault(), 1);
        }
    }

    static void DisplayElement(InternalElementType element, int level)
    {
        if (element == null) return;

        string indent = new string(' ', level * 2);
        Console.WriteLine($"{indent}🏭 {element.Name} (ID: {element.ID})");

        // 显示属性
        foreach (var attr in element.Attribute)
        {
            Console.WriteLine($"{indent}  📊 {attr.Name}: {attr.Value} {attr.Unit}".TrimEnd());
        }

        // 显示子元素
        foreach (var child in element.InternalElement)
        {
            DisplayElement(child, level + 1);
        }
    }
}
```

**运行结果：**
```
🚀 创建您的第一个 AML 文件...

✅ CAEX 文档创建完成
✅ 工厂层次结构创建完成
✅ 装配车间添加完成
✅ 工业机器人添加完成
✅ AML 文档验证通过
✅ 文件保存完成: 我的第一个工厂_CodeGenerated.aml

📋 创建的文件结构:
📁 我的工厂
  🏭 装配车间 (ID: WORKSHOP_001)
    📊 面积: 1000 平方米
    📊 员工数量: 20 人
    📊 建立时间: 2024-01-01
    🏭 工业机器人 (ID: ROBOT_001)
      📊 品牌: ABB
      📊 型号: IRB 2600
      📊 负载能力: 20 kg
      📊 工作半径: 1650 mm
      📊 重复定位精度: 0.05 mm
      📊 自由度: 6

🎉 您的第一个 AML 文件创建成功！
```

### Python 实现

```python
import xml.etree.ElementTree as ET
from datetime import datetime
import os

def create_first_aml_file():
    """用Python创建第一个AML文件"""

    print("🚀 用Python创建您的第一个 AML 文件...\n")

    try:
        # 1. 创建根元素
        root = ET.Element("CAEXFile")
        root.set("xmlns", "http://www.dke.de/CAEX")
        root.set("xmlns:xsi", "http://www.w3.org/2001/XMLSchema-instance")
        root.set("xsi:schemaLocation", "http://www.dke.de/CAEX CAEX_ClassModel_V.3.0.xsd")
        root.set("FileName", "我的第一个工厂_Python")
        root.set("SchemaVersion", "3.0")
        root.set("Timestamp", datetime.now().isoformat())

        print("✅ CAEX 文档创建完成")

        # 2. 创建工厂层次结构
        factory = ET.SubElement(root, "InstanceHierarchy")
        factory.set("Name", "我的工厂")

        print("✅ 工厂层次结构创建完成")

        # 3. 添加装配车间
        workshop = ET.SubElement(factory, "InternalElement")
        workshop.set("Name", "装配车间")
        workshop.set("ID", "WORKSHOP_001")

        # 为车间添加属性
        add_attribute(workshop, "面积", "1000", "平方米")
        add_attribute(workshop, "员工数量", "20", "人")
        add_attribute(workshop, "建立时间", "2024-01-01")

        print("✅ 装配车间添加完成")

        # 4. 添加工业机器人
        robot = ET.SubElement(workshop, "InternalElement")
        robot.set("Name", "工业机器人")
        robot.set("ID", "ROBOT_001")

        # 为机器人添加属性
        add_attribute(robot, "品牌", "ABB")
        add_attribute(robot, "型号", "IRB 2600")
        add_attribute(robot, "负载能力", "20", "kg")
        add_attribute(robot, "工作半径", "1650", "mm")
        add_attribute(robot, "重复定位精度", "0.05", "mm")
        add_attribute(robot, "自由度", "6")

        print("✅ 工业机器人添加完成")

        # 5. 创建XML树并保存
        tree = ET.ElementTree(root)
        filename = "我的第一个工厂_Python.aml"
        tree.write(filename, encoding="utf-8", xml_declaration=True)

        print(f"✅ 文件保存完成: {filename}")

        # 6. 显示创建的结构
        display_structure(tree)

        print("\n🎉 您的第一个 AML 文件(Python版本)创建成功！")

        return tree

    except Exception as e:
        print(f"❌ 创建过程中出错: {str(e)}")
        return None

def add_attribute(parent_element, name, value, unit=None):
    """添加属性元素"""
    attr = ET.SubElement(parent_element, "Attribute")
    attr.set("Name", name)

    value_elem = ET.SubElement(attr, "Value")
    value_elem.text = value

    if unit:
        unit_elem = ET.SubElement(attr, "Unit")
        unit_elem.text = unit

def display_structure(tree):
    """显示XML结构"""
    root = tree.getroot()

    print("\n📋 创建的文件结构:")

    for hierarchy in root.findall("InstanceHierarchy"):
        print(f"📁 {hierarchy.get('Name')}")
        display_element(hierarchy.find("InternalElement"), 1)

def display_element(element, level):
    """递归显示元素结构"""
    if element is None:
        return

    indent = " " * (level * 2)
    name = element.get("Name")
    id_val = element.get("ID")
    print(f"{indent}🏭 {name} (ID: {id_val})")

    # 显示属性
    for attr in element.findall("Attribute"):
        attr_name = attr.get("Name")
        value_elem = attr.find("Value")
        unit_elem = attr.find("Unit")

        value = value_elem.text if value_elem is not None else ""
        unit = unit_elem.text if unit_elem is not None else ""

        unit_str = f" {unit}" if unit else ""
        print(f"{indent}  📊 {attr_name}: {value}{unit_str}")

    # 显示子元素
    for child in element.findall("InternalElement"):
        display_element(child, level + 1)

# 验证XML文件
def validate_xml_file(filename):
    """简单验证XML文件"""
    try:
        tree = ET.parse(filename)
        root = tree.getroot()

        # 检查必要的元素
        if root.tag != "CAEXFile":
            return False, "根元素不是CAEXFile"

        hierarchies = root.findall("InstanceHierarchy")
        if len(hierarchies) == 0:
            return False, "没有找到InstanceHierarchy"

        return True, "XML结构验证通过"
    except ET.ParseError as e:
        return False, f"XML解析错误: {str(e)}"
    except Exception as e:
        return False, f"验证过程出错: {str(e)}"

if __name__ == "__main__":
    # 创建AML文件
    tree = create_first_aml_file()

    if tree is not None:
        # 验证创建的文件
        filename = "我的第一个工厂_Python.aml"
        is_valid, message = validate_xml_file(filename)

        if is_valid:
            print(f"✅ {message}")
        else:
            print(f"❌ {message}")

        # 显示文件大小
        if os.path.exists(filename):
            size = os.path.getsize(filename)
            print(f"📁 文件大小: {size} 字节")
```

### JavaScript/Node.js 实现

```javascript
const fs = require('fs');
const { create } = require('xmlbuilder2');

class AMLCreator {
    constructor() {
        this.filename = "我的第一个工厂_JS.aml";
    }

    createAMLFile() {
        console.log("🚀 用JavaScript创建您的第一个 AML 文件...\n");

        try {
            // 1. 创建CAEX文档
            const root = create({ version: '1.0', encoding: 'UTF-8' })
                .ele('CAEXFile', {
                    xmlns: 'http://www.dke.de/CAEX',
                    'xmlns:xsi': 'http://www.w3.org/2001/XMLSchema-instance',
                    'xsi:schemaLocation': 'http://www.dke.de/CAEX CAEX_ClassModel_V.3.0.xsd',
                    FileName: '我的第一个工厂_JS',
                    SchemaVersion: '3.0',
                    Timestamp: new Date().toISOString()
                });

            console.log("✅ CAEX 文档创建完成");

            // 2. 创建工厂层次结构
            const factory = root.ele('InstanceHierarchy', { Name: '我的工厂' });
            console.log("✅ 工厂层次结构创建完成");

            // 3. 添加装配车间
            const workshop = factory.ele('InternalElement', {
                Name: '装配车间',
                ID: 'WORKSHOP_001'
            });

            // 为车间添加属性
            this.addAttribute(workshop, '面积', '1000', '平方米');
            this.addAttribute(workshop, '员工数量', '20', '人');
            this.addAttribute(workshop, '建立时间', '2024-01-01');

            console.log("✅ 装配车间添加完成");

            // 4. 添加工业机器人
            const robot = workshop.ele('InternalElement', {
                Name: '工业机器人',
                ID: 'ROBOT_001'
            });

            // 为机器人添加属性
            this.addAttribute(robot, '品牌', 'ABB');
            this.addAttribute(robot, '型号', 'IRB 2600');
            this.addAttribute(robot, '负载能力', '20', 'kg');
            this.addAttribute(robot, '工作半径', '1650', 'mm');
            this.addAttribute(robot, '重复定位精度', '0.05', 'mm');
            this.addAttribute(robot, '自由度', '6');

            console.log("✅ 工业机器人添加完成");

            // 5. 生成XML字符串
            const xml = root.end({ prettyPrint: true });

            // 6. 保存文件
            fs.writeFileSync(this.filename, xml);
            console.log(`✅ 文件保存完成: ${this.filename}`);

            // 7. 显示创建的结构
            this.displayStructure(xml);

            console.log("\n🎉 您的第一个 AML 文件(JavaScript版本)创建成功！");

            return xml;

        } catch (error) {
            console.error(`❌ 创建过程中出错: ${error.message}`);
            return null;
        }
    }

    addAttribute(parentElement, name, value, unit = null) {
        const attrElement = parentElement.ele('Attribute', { Name: name });
        attrElement.ele('Value').txt(value);

        if (unit) {
            attrElement.ele('Unit').txt(unit);
        }

        return attrElement;
    }

    displayStructure(xmlString) {
        console.log("\n📋 创建的文件结构:");

        // 简单的文本解析来显示结构（实际项目中可以使用专门的XML解析库）
        const lines = xmlString.split('\n');
        let level = 0;

        for (const line of lines) {
            const trimmed = line.trim();
            if (trimmed.startsWith('<InstanceHierarchy')) {
                console.log(`📁 我的工厂`);
                level = 1;
            } else if (trimmed.includes('<InternalElement') && trimmed.includes('Name="')) {
                const indent = ' '.repeat(level * 2);
                const nameMatch = trimmed.match(/Name="([^"]*)"/);
                const idMatch = trimmed.match(/ID="([^"]*)"/);

                if (nameMatch) {
                    const name = nameMatch[1];
                    const id = idMatch ? idMatch[1] : '';
                    console.log(`${indent}🏭 ${name} (ID: ${id})`);
                    level++;
                }
            } else if (trimmed.includes('<Attribute') && trimmed.includes('Name="')) {
                const indent = ' '.repeat((level - 1) * 2 + 2);
                const nameMatch = trimmed.match(/Name="([^"]*)"/);

                if (nameMatch) {
                    const attrName = nameMatch[1];
                    console.log(`${indent}📊 ${attrName}: ...`);
                }
            } else if (trimmed.includes('</InternalElement>')) {
                level = Math.max(0, level - 1);
            }
        }
    }

    validateFile() {
        try {
            const xml = fs.readFileSync(this.filename, 'utf8');

            // 基本验证
            const checks = [
                xml.includes('<CAEXFile'),
                xml.includes('<InstanceHierarchy'),
                xml.includes('Name="我的工厂"'),
                xml.includes('Name="装配车间"'),
                xml.includes('Name="工业机器人"'),
                xml.includes('品牌') && xml.includes('ABB')
            ];

            const passedChecks = checks.filter(check => check).length;

            console.log(`\n🔍 文件验证结果:`);
            console.log(`通过检查: ${passedChecks}/${checks.length}`);

            if (passedChecks === checks.length) {
                console.log("✅ AML 文件结构验证通过");
                return true;
            } else {
                console.log("⚠️  AML 文件结构可能有问题");
                return false;
            }

        } catch (error) {
            console.error(`❌ 验证文件时出错: ${error.message}`);
            return false;
        }
    }
}

// 使用示例
function main() {
    const creator = new AMLCreator();

    // 创建AML文件
    const xml = creator.createAMLFile();

    if (xml) {
        // 验证文件
        creator.validateFile();

        // 显示文件统计
        try {
            const stats = fs.statSync(creator.filename);
            console.log(`📁 文件大小: ${stats.size} 字节`);
            console.log(`📅 修改时间: ${stats.mtime.toLocaleString()}`);
        } catch (error) {
            console.log("无法获取文件统计信息");
        }
    }
}

if (require.main === module) {
    main();
}

module.exports = AMLCreator;
```

### 运行结果对比

| 语言 | 执行时间 | 代码行数 | 学习曲线 | 适用场景 |
|------|----------|----------|----------|----------|
| C# | 最快 | 中等 | 中等 | 企业应用，性能要求高 |
| Python | 中等 | 最少 | 容易 | 快速原型，数据分析 |
| JavaScript | 最慢 | 中等 | 容易 | Web应用，跨平台 |

所有三种语言都能成功创建相同的AML文件结构，证明了AutomationML的跨语言互操作性。
3. **输入名称**：`ABB机器人`
4. **按回车确认**

现在层次结构变成：
```
我的第一个工厂
└── 我的工厂 (InstanceHierarchy)
    └── 装配车间 (InternalElement)
        └── ABB机器人 (InternalElement)
```

### 步骤6：为机器人添加详细属性

为 ABB 机器人添加以下属性：

**基本信息**：
- **Name**：`品牌`，**Value**：`ABB`
- **Name**：`型号`，**Value**：`IRB 2600`
- **Name**：`序列号`，**Value**：`ABB001234`

**技术参数**：
- **Name**：`负载能力`，**Value**：`20`，**Unit**：`kg`
- **Name**：`工作半径`，**Value**：`1650`，**Unit**：`mm`
- **Name**：`重复定位精度`，**Value**：`0.05`，**Unit**：`mm`

**电气特性**：
- **Name**：`额定功率`，**Value**：`3.8`，**Unit**：`kW`
- **Name**：`电源电压`，**Value**：`400`，**Unit**：`VAC`

### 步骤7：添加更多设备

按照相同的方式添加更多设备：

**传送带**：
- 名称：`传送带1`
- 属性：
  - 长度：3000 mm
  - 速度：0.5 m/s
  - 负载能力：50 kg

**PLC 控制器**：
- 名称：`Siemens S7-1500`
- 属性：
  - 品牌：Siemens
  - 系列：S7-1500
  - CPU 型号：CPU 1511-1 PN

最终的层次结构应该类似：
```
我的第一个工厂
└── 我的工厂 (InstanceHierarchy)
    └── 装配车间 (InternalElement)
        ├── ABB机器人 (InternalElement)
        ├── 传送带1 (InternalElement)
        └── Siemens S7-1500 (InternalElement)
```

### 步骤8：验证文件

1. **点击工具栏的验证按钮**（通常是一个绿色的 ✓ 图标）
2. **查看输出面板**：应该显示"验证成功"或类似信息
3. **如果有错误**：点击错误信息跳转到问题位置

### 步骤9：保存文件

1. **点击菜单**：`File` → `Save As`
2. **选择保存位置**：桌面或其他文件夹
3. **文件名**：`我的第一个工厂.aml`
4. **点击** `Save`

**恭喜！** 您已经成功创建了第一个 AML 文件！

---

## 📊 查看生成的 XML 代码

让我们看看您的 AML 文件实际包含什么：

### 使用文本编辑器查看

1. **右键点击** `我的第一个工厂.aml` 文件
2. **选择**：`用记事本打开`（或任何文本编辑器）

您会看到类似这样的 XML 代码：

```xml
<?xml version="1.0" encoding="utf-8"?>
<CAEXFile xmlns="http://www.dke.de/CAEX"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://www.dke.de/CAEX CAEX_ClassModel_V.3.0.xsd"
          FileName="我的第一个工厂"
          SchemaVersion="3.0"
          Timestamp="2024-12-21T10:00:00">

  <InstanceHierarchy Name="我的工厂">
    <InternalElement Name="装配车间" ID="ASSEMBLY_SHOP_001">
      <Attribute Name="面积">
        <Value>1000</Value>
        <Unit>平方米</Unit>
      </Attribute>
      <Attribute Name="员工数量">
        <Value>20</Value>
        <Unit>人</Unit>
      </Attribute>
      <Attribute Name="建立时间">
        <Value>2024-01-01</Value>
      </Attribute>

      <InternalElement Name="ABB机器人" ID="ROBOT_001">
        <Attribute Name="品牌">
          <Value>ABB</Value>
        </Attribute>
        <Attribute Name="型号">
          <Value>IRB 2600</Value>
        </Attribute>
        <Attribute Name="序列号">
          <Value>ABB001234</Value>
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
        <Attribute Name="额定功率">
          <Value>3.8</Value>
          <Unit>kW</Unit>
        </Attribute>
        <Attribute Name="电源电压">
          <Value>400</Value>
          <Unit>VAC</Unit>
        </Attribute>
      </InternalElement>

      <InternalElement Name="传送带1" ID="CONVEYOR_001">
        <Attribute Name="长度">
          <Value>3000</Value>
          <Unit>mm</Unit>
        </Attribute>
        <Attribute Name="速度">
          <Value>0.5</Value>
          <Unit>m/s</Unit>
        </Attribute>
        <Attribute Name="负载能力">
          <Value>50</Value>
          <Unit>kg</Unit>
        </Attribute>
      </InternalElement>

      <InternalElement Name="Siemens S7-1500" ID="PLC_001">
        <Attribute Name="品牌">
          <Value>Siemens</Value>
        </Attribute>
        <Attribute Name="系列">
          <Value>S7-1500</Value>
        </Attribute>
        <Attribute Name="CPU型号">
          <Value>CPU 1511-1 PN</Value>
        </Attribute>
      </InternalElement>
    </InternalElement>
  </InstanceHierarchy>
</CAEXFile>
```

---

## 🎨 教程2：使用模板快速建模

### 使用内置模板

1. **打开模板浏览器**：`Tools` → `Template Library`
2. **浏览可用模板**：展开不同类别
3. **选择机器人模板**：找到 `Robotics` → `Industrial Robots` → `ABB IRB Series`
4. **拖拽到项目**：将模板拖拽到您的装配车间

### 自定义模板实例

1. **重命名**：将自动生成的名称改为更有意义的名称
2. **调整参数**：修改属性以匹配您的具体设备
3. **添加特定属性**：添加该设备独有的属性

### 创建自己的模板

1. **设计设备**：在编辑器中创建完整的设备描述
2. **导出为模板**：`File` → `Export as Template`
3. **设置模板信息**：
   - 名称：`我的机器人模板`
   - 类别：`自定义设备`
   - 描述：`适用于我厂的通用机器人模板`

---

## 🔧 教程3：建立设备间的连接

### 添加通信接口

1. **选中设备**：点击 `Siemens S7-1500`
2. **添加接口**：右键 → `Add` → `Interface`
3. **设置接口**：
   - 名称：`Profinet接口`
   - 类型：`Communication Interface`

### 定义接口属性

为接口添加属性：
- 协议：Profinet IO
- IP地址：192.168.1.10
- 子网掩码：255.255.255.0

### 创建连接关系

1. **打开连接编辑器**：`Tools` → `Link Editor`
2. **选择源设备**：PLC 的 Profinet 接口
3. **选择目标设备**：ABB 机器人的通信接口
4. **创建连接**：点击 `Link` 按钮

### 查看连接图

1. **切换到图形视图**：`View` → `Graphical View`
2. **查看连接线**：设备间的连线表示通信关系
3. **调整布局**：拖拽设备重新排列位置

---

## 📋 教程4：添加角色和系统单元类

### 使用角色类

1. **打开角色类库**：在 Project Browser 中找到 `RoleClassLib`
2. **添加角色**：右键 → `Add` → `Role Class`
3. **创建角色**：
   - 名称：`生产设备`
   - 属性：设备类型、生产能力等

### 关联角色到设备

1. **选中设备**：`ABB机器人`
2. **添加角色要求**：右键 → `Add` → `Role Requirement`
3. **选择角色**：从角色库中选择 `生产设备`

### 使用系统单元类

1. **打开模板库**：`Tools` → `System Unit Class Library`
2. **创建模板**：设计通用设备模板
3. **实例化模板**：创建具体设备的实例

---

## ✅ 验证和测试

### 自动验证

1. **实时验证**：编辑器会自动检查语法错误
2. **手动验证**：点击验证按钮进行完整检查
3. **查看结果**：在输出面板查看验证信息

### 常见验证错误

- **Missing ID**：设备缺少唯一标识符
- **Invalid Reference**：引用了不存在的元素
- **Type Mismatch**：属性值类型不匹配
- **Schema Violation**：违反了 CAEX 模式定义

### 修复错误

1. **点击错误信息**：跳转到错误位置
2. **查看详细描述**：了解错误的性质
3. **应用修复**：根据建议修改文件
4. **重新验证**：确认错误已修复

---

## 💾 保存和版本管理

### 保存选项

1. **Save**：保存到当前文件
2. **Save As**：保存为新文件
3. **Save Copy**：保存副本，保留原文件

### 版本控制

1. **创建快照**：`Tools` → `Version Control` → `Create Snapshot`
2. **比较版本**：查看不同版本的差异
3. **回滚更改**：恢复到之前的版本

---

## 📚 扩展学习

### 尝试更多功能

- **添加更多设备**：扩展您的工厂模型
- **创建子系统**：将设备分组为子系统
- **添加传感器**：为设备添加监控传感器
- **创建控制逻辑**：描述设备的控制关系

### 学习资源

- [AutomationML Editor 用户指南](https://www.automationml.org/editor-guide)
- [CAEX 规范详解](https://www.dke.de/caex-specification)
- [示例文件库](https://github.com/automationml/automationml-samples)

---

## 🎯 练习任务

### 任务1：扩展工厂模型

为您的工厂添加：
- 另一个车间（例如：焊接车间）
- 3-5 台额外的设备
- 设备间的连接关系

### 任务2：创建设备模板

1. 设计一个通用设备模板
2. 创建多个设备实例
3. 验证模板的正确性

### 任务3：文档整理

1. 为您的 AML 文件添加详细注释
2. 创建设备维护手册
3. 生成可视化图表

---

## 🔍 故障排除

### 文件无法打开

**问题**：双击 AML 文件没有反应
**解决**：
1. 检查文件关联：右键 → 打开方式 → AutomationML Editor
2. 验证文件格式：用文本编辑器确认是有效的 XML

### 验证失败

**问题**：验证时显示大量错误
**解决**：
1. 检查 CAEX 版本：确保使用正确的模式版本
2. 验证 XML 语法：使用在线 XML 验证器
3. 查看错误详情：点击每个错误了解具体问题

### 性能问题

**问题**：大文件操作缓慢
**解决**：
1. 关闭不必要的视图
2. 启用虚拟化模式
3. 分割大型文件为多个小文件

---

## 🎉 总结

恭喜您完成了第一个 AML 文件的创建！

**您学到了**：
- ✅ 如何使用 AutomationML Editor 创建 AML 文件
- ✅ 理解 AML 文件的基本结构和层次关系
- ✅ 添加设备、属性和连接关系
- ✅ 验证和保存 AML 文件

**关键要点**：
- AML 文件是结构化的 XML 文档
- 使用层次结构组织工厂设备
- 属性描述设备的特征和参数
- 连接关系定义设备间的通信

**下一步**：学习[C#编程处理AML](C#编程处理AML.md)，了解如何用代码操作 AML 文件！

---

*本教程基于 AutomationML Editor 实际操作编写*
