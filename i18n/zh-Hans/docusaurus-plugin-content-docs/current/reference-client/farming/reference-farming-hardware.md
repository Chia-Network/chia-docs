---
title: Reference Farming Hardware
slug: /reference-client/farming/reference-farming-hardware
---

# 参考耕种（Farming）硬件 - 适用于任何规模的耕种

## 好奇者

开始Chia耕种的最简单方法是将USB硬盘连接到台式计算机，或者安装SATA硬盘。耕种所需的最小存储量仅为一个地块(Plot)！初学者应该从几个硬盘开始，使耕种运行值得，每月赚取几美元。 You can use your desktop computer to create the plots (see plotting). 还有一些公司（如Evergreen），通过提供预先生成地块的硬盘和移动应用程序，简化了生成地块的过程。对于好奇的农民来说，生成地块可能是限制因素，因为他们的台式计算机或笔记本可能没有足够的计算资源和适合生成地块的临时SSD存储，但即使对于初学者来说，用地块填满一个硬盘也相当容易。

<img src="/img/farming-hardware/hard-drive.png" alt="Illustration of a single 3.5-inch hard drive" width="300" />

## 爱好者

当您拥有几百TB的存储空间时，考虑使用专用的台式计算机用于Chia耕种，或者使用NAS或外部存储盒。一个经验法则是要查看每个插槽（每个硬盘）的成本，以免为了存储磁盘而花费比磁盘本身更多的钱！

<img src="/img/farming-hardware/nas.png" alt="Illustration of a multi-bay NAS enclosure" width="300" />

### NAS

NAS（网络附加存储）是一种专用设备，通过硬盘槽位、轻量级CPU和DRAM提供存储服务。 NAS通过网络提供存储（与直连存储DAS相对）。 NAS在较小的空间中拥有大量硬盘，非常高效节能。唯一的缺点是它们通常比原始存储盒更昂贵，因为它们是为消费者存储和应用而设计的。

### 多硬盘的外部存储（USB）

使用USB的外部存储盒可以通过单个USB电缆连接5-8个硬盘，并具有集成电源和散热（风扇）。这对于爱好者来说是一个很好的选择，可以扩展他们目前的计算机硬件。

### 带有大量硬盘的台式计算机

标准的全塔式台式计算机可以容纳8-12个3.5英寸硬盘。这些机箱对于那些已经组建过标准台式计算机的人来说非常友好，安装硬盘只需用SATA数据线和ATX电源就可以，不需要大量专业计算机经验。

## 专业用户

专业用户的存储目标是超过1PB，这时更高级的策略开始发挥作用。这些策略包括GPU绘图、HBA（主机总线适配器）和使用的企业级存储服务器。使用过的企业级存储设备是一个很好的起点，因为可以在eBay等二手市场上找到价格便宜的高硬盘计数的服务器。旧的JBOD（仅有一堆硬盘）可以容纳24-45个硬盘，可以在二手市场上找到几百美元的价格。尽管这些设备成本较低，但农民需要了解企业级存储协议和基础设施，比如SAS。专业用户通常混合使用消费者和企业级设备，以在购买时以无情的成本效益。

<img src="/img/farming-hardware/desktop-farmer.png" alt="Illustration of a full tower desktop computer with internal drive bays" width="300" />

## 专业农民

致力于多个PB的严肃的Chia农民将不得不进入服务器机架的世界。幸运的是，世界各地的数据中心已经为在服务器机架中存储极大量的数据设计出了最佳方式。严肃的农民将使用JBODs。 JBOD（仅有一堆磁盘）是一种专用设备，用于容纳大量硬盘，并不包含任何集成的计算资源。 JBOD通常由一个机箱、标识每个硬盘的机箱插槽、SAS扩展器和背板、风扇和电源组成。 JBOD中的所有磁盘可以通过连接到主机服务器或台式计算机的单个SAS电缆来访问，该电缆通过HBA（主机总线适配器）将PCIe插槽转换为SAS接口。严肃的农民将在机架中放置许多这样的JBOD，以获得非常高密度的存储，使用现代JBOD和高容量HDD，单个机架可以达到超过10PB的存储容量。

<img src="/img/farming-hardware/server-rack.png" alt="Illustration of a server rack filled with JBOD storage enclosures" width="300" />
