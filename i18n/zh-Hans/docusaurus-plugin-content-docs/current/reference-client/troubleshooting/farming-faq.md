---
title: Farming FAQ
slug: /reference-client/troubleshooting/farming-faq
---

## 如何判断 Chia 耕种(Farming) 是否正常运行？

如果是首次使用 Chia 并想知道软件是否正常工作时，以下是一些建议，可以帮助到你。

首先，需要修改配置以进行额外的日志记录。 The configurations can be found in `config.yaml`. This file is usually located in `~/.chia/mainnet/config/config.yaml`.

The location of the `.chia` folder varies, On windows you'll want to look in `C:/Users/(your username)/.chia/mainnet/config/config.yaml`. On Mac, this file is located in `/Users/(your username)/.chia/mainnet/config/config.yaml`.

在修改配置之前，请关闭 Chia。 Open `config.yaml` and edit the first `log_level`, setting it `INFO` instead of `WARNING`. 保存文件。

现在，重新启动 Chia。等待20分钟让它运行。

在 Chia 运行时打开日志文件，将看到额外的消息。 You can find `debug.log` in the `log` directory right next to `config` directory accessed earlier.

日志文件包含许多信息。 Once a log fills to roughly 50mb another is created. 如果有太多日志文件，可以删除其中一些。

Inside what you are looking for are these lines:

```
_2026-11-20T07:02:41.663 2.7.5 harvester chia.harvester.harvester: INFO challenge_hash: f53c496e80 ...1 plots were eligible for farming challengeFound 0 V1 proofs and 0 V2 qualities. Time: 0.00500 s. Total 8 plots_
```

这表示 Chia 正在工作。初筛系统有2个部分。 Chia 发现1个地块通过了第一部分，现在它会查看内部是否有一个预先计算的“证明”，可以在最快的时间内进行交易（2-3秒）。 If it finds one in your plot, that proof still has to compete with the proofs other farmers found before you win a block; see the "Checking for proofs" section of [Checking Farm Health](/reference-client/troubleshooting/checking-farm-health). Many times it will say 0 V1 proofs. 但是它意味着已经在正常工作了。 (`V2 qualities` counts candidates from plots in the new (v2) proof format, which can only win blocks after the Chia 3.0 hard fork; the farmer turns them into full proofs.) 这是运气和时间的因素。在该行的末尾，它将指示软件包含了多少地块。

:::info
Another way to ensure your farm is operational is checking against a pool. 定期收到的部分币会给您带来安心。相比之下，独自耕种可能需要等待数天、数周或数月才能获胜，而在此期间您会一直在想是否正确设置了一切。 Checkout [pool-farming](/reference-client/farming/pool-farming).
:::

## 日志文件中的正常信息是什么？

以下是日志文件中的正常信息副本：

---

_9:32:00.322 full_node full_node_server : INFO \<- new_signage_point_or_end_of_sub_slot from peer 68b376e5846696df3510822ea527d0899ac6183f261e8858119235cd24903720 193.91.103.92._-

---

_9:32:00.278 farmer farmer_server : INFO \<- new_signage_point from peer 62d37909657e183dcd702b66d0e694474f907361f5981eceaba00878e84419c4 127.0.0.1._

---

_09:32:01.806 full_node full_node_server : INFO -> respond_peers to peer 202.185.44.200 e5b7f06ba6ece8698917e0e22971aef8602972de81efe379d693b2baa0dffc24._

---

_09:32:08.063 full_node full_node_server : INFO -> request_signage_point_or_end_of_sub_slot to peer 74.138.106.114 b567363c3a96c13366ef2dbff2e080da77f310875a8beda7c1c07246173c3a06._

---

_09:32:08.202 harvester harvester_server : INFO \<- new_signage_point_harvester from peer 5bfd9af9bc76270cf76746255db9a435dca56b9adb37f5d1daec71e3c699c807 192.168.0.44._

---

_2026-11-20T09:32:08.211 2.7.5 harvester chia.harvester.harvester: INFO challenge_hash: fec1fff66e ...0 plots were eligible for farming challengeFound 0 V1 proofs and 0 V2 qualities. Time: 0.00200 s. Total 8 plots._

---

最后一行显示在当前时间 09:32:08.211 有 8 个地块正在进行耕种，其中 0 个地块符合条件。这仍然意味着软件已识别出地块并正在进行耕种。
