---
title: 移动地块
slug: /reference-client/plotting/moving-plots
---

地块以文件形式存储。它们可以从一个目录移动到另一个目录，甚至可以移动到另一台机器(操作系统无关紧要)。 Back in 2021, plots took many hours to create with the original ChiaPoS plotter. A typical plotting process went something like this: A typical plotting process went something like this:

1. ChiaPoS Phases 1-3: Create a plot on an SSD (1-8 hours)
2. ChiaPoS Phase 4: Move the new plot to an HDD (10-15 minutes)

Repeat steps 1-2 until the HDD is full. Finally, restart the plotter manually, pointing to a new HDD. This was reasonable at the time -- when it took 8 hours to create a plot, waiting an extra 15 minutes for it to be moved wasn't a big deal.

However, with the release of newer plotters such as BladeBit CUDA, it now only takes a few minutes to create a plot. If the plotting software waited for the plot to be copied to an HDD before creating the next plot, the plotter would be idle nearly 90% of the time! If the plotting software waited for the plot to be copied to an HDD before creating the next plot, the plotter would be idle nearly 90% of the time!

Luckily, a few community members have created scripts to automate the plot-moving process. This page will show you how to use these tools. If you still prefer a manual process, we will cover that as well. This page will show you how to use these tools. If you still prefer a manual process, we will cover that as well.

## Automated

Two community scripts move finished plots off the plotting SSD for you: Plow moves plots to a set of HDDs as they are created, and Plotman manages the whole plotting pipeline, including moving plots.

### Plow

- [GitHub link](https://github.com/lmacken/plow)
- [Video tutorial from JM](https://www.youtube.com/watch?v=0xjqQ9paHq0)

Plow is a Python script developed by Luke Macken. It will automatically move files from an SSD to multiple HDDs. As long as you supply the script with enough HDDs, the SSD will never become full. Instead, either the plotter, or possibly the local network's latency, will become the bottleneck. Plow allows you to create upwards of 100 TB of plots per day from a single machine. It will automatically move files from an SSD to multiple HDDs. As long as you supply the script with enough HDDs, the SSD will never become full. Instead, either the plotter, or possibly the local network's latency, will become the bottleneck. Plow allows you to create upwards of 100 TB of plots per day from a single machine.

### Plotman

- [GitHub link](https://github.com/ericaltendorf/plotman)

Plotman, by Eric Altendorf, is another tool for automating the plot creation process. It comes with a plethora of features, including the automatic spawning of new plotting processes, moving plots, and monitoring each plotting job. It comes with a plethora of features, including the automatic spawning of new plotting processes, moving plots, and monitoring each plotting job.

## Manual

If you are only plotting a small farm, or if your plot times are greater than 15 minutes or so, then manually moving is a fine option.

### 新目录

:::tip
To prevent the harvester seeing a large plot as incomplete while it is being moved, append `-mv` to the file extension before moving the file. 在文件移动完成之后，将其重新命名为原始文件扩展名。
:::

将地块移动到新目录后，必须将其添加到配置中。

如果是使用命令行，请运行以下命令以添加目录：

```bash
chia plots add -d '/path/to/directory'
```

On the GUI, you can do this by going to the **Farmer** tab and clicking **Add Plots**. 选择新目录以添加它。

在完成这些步骤并重新启动耕种（farmer）软件后，新的地块应该就能看见了。

## 新机器

:::note
This will not work unless the farmer on the new machine has access to the same keys.
:::

在新机器上安装Chia之后，需要导入先前农民使用的相同密钥。

如果是使用命令行，请运行以下命令以获取助记词（mnemonic）：

```bash
chia keys show --show-mnemonic-seed
```

在GUI中，您可以通过注销并在钱包上点击选项按钮来完成此操作。 Click **Details** and reveal the seed phrase.

Next, import the mnemonic phrase on the new machine through the GUI or by using the following command, then paste the 24 words at the prompt:

```bash
chia keys add
```

If you saved the mnemonic phrase to a file, pass the file instead of typing the phrase at the prompt:

```bash
chia keys add -f /path/to/mnemonic.txt
```

最后，您需要将地块移动到新机器并将该目录添加到配置中。

如果是使用命令行，请运行以下命令以添加目录：

```bash
chia plots add -d '/path/to/directory'
```

On the GUI, you can do this by going to the **Farmer** tab and clicking **Add Plots**. 选择新目录以添加它。

在完成这些步骤并重新启动耕种（farmer）软件后，新的地块应该就能看见了。

## 检查地块

定期检查地块以确保它们未损坏是一个不错的主意。

可以通过运行以下命令来检查它们是否正常工作：

```bash
chia plots check
```

这也可以通过在GUI中检查地块是否在列表中可见来完成。
