## 轻量级主动说话人检测模型
[![PWC](https://img.shields.io/endpoint.svg?url=https://paperswithcode.com/badge/a-light-weight-model-for-active-speaker/audio-visual-active-speaker-detection-on-ava)](https://paperswithcode.com/sota/audio-visual-active-speaker-detection-on-ava?p=a-light-weight-model-for-active-speaker)

本仓库包含我们 [论文](https://openaccess.thecvf.com/content/CVPR2023/papers/Liao_A_Light_Weight_Model_for_Active_Speaker_Detection_CVPR_2023_paper.pdf)（CVPR 2023）的代码和模型权重：

> A Light Weight Model for Active Speaker Detection
> Junhua Liao, Haihan Duan, Kanghui Feng, Wanbing Zhao, Yanbing Yang, Liangyin Chen

扩展版本（[LR-ASD: 轻量鲁棒的主动说话人检测网络](https://junhua-liao.github.io/Junhua-Liao/publications/papers/IJCV_2025.pdf)，IJCV 2025，[代码](https://github.com/Junhua-Liao/LR-ASD)）


***
### 在 AVA-ActiveSpeaker 数据集上评估

#### 数据准备
使用以下代码下载并预处理 AVA 数据集：
```
python train.py --dataPathAVA AVADataPath --downloadAVA
```
AVA 数据集及标签将下载至 `AVADataPath`。

#### 训练
可使用以下命令在 AVA 数据集上训练模型：
```
python train.py --dataPathAVA AVADataPath
```
`exps/exps1/score.txt`：输出分数文件，`exps/exp1/model/model_00xx.model`：训练好的模型，`exps/exps1/val_res.csv`：验证集预测结果。

#### 测试
模型权重已放置在 `weight` 文件夹中，在验证集上的表现为 `mAP: 94.06%`。可使用以下命令进行验证：
```
python train.py --dataPathAVA AVADataPath --evaluation
```


***
### 在 Columbia ASD 数据集上评估

#### 测试
在 AVA 数据集上训练的模型权重已放置在 `weight` 文件夹中，运行以下代码：
```
python Columbia_test.py --evalCol --colSavePath colDataPath
```
Columbia ASD 数据集及标签将下载至 `colDataPath`，可得到如下 F1 结果：
| 名称 |  Bell  |  Boll  |  Lieb  |  Long  |  Sick  |  平均  |
|----- | ------ | ------ | ------ | ------ | ------ | ------ |
|  F1  |  82.7% |  75.7% |  87.0% |  74.5% |  85.4% |  81.1% |

我们还提供了在 TalkSet 数据集上微调的模型权重（论文中因篇幅限制未展示）。运行以下代码：
```
python Columbia_test.py --evalCol --pretrainModel weight/finetuning_TalkSet.model --colSavePath colDataPath
```
可得到如下 F1 结果：
| 名称 |  Bell  |  Boll  |  Lieb  |  Long  |  Sick  |  平均  |
|----- | ------ | ------ | ------ | ------ | ------ | ------ |
|  F1  |  97.7% |  86.3% |  98.2% |  99.0% |  96.3% |  95.5% |


***
### 使用预训练 Light-ASD 模型的演示

将原始视频（支持 `.mp4` 和 `.avi`）放入 `demo` 文件夹，例如 `0001.mp4`：
```
python Columbia_test.py --videoName 0001 --videoFolder demo
```
默认加载在 AVA-ActiveSpeaker 数据集上训练的权重。若要加载在 TalkSet 上微调的权重，执行：
```
python Columbia_test.py --videoName 0001 --videoFolder demo --pretrainModel weight/finetuning_TalkSet.model
```
输出视频为 `demo/0001/pyavi/video_out.avi`，其中主动说话人用绿框标注，非主动说话人用红框标注。


***
### 引用

如果您使用了本代码或模型权重，请引用我们的论文：

```
@InProceedings{Liao_2023_CVPR,
    author    = {Liao, Junhua and Duan, Haihan and Feng, Kanghui and Zhao, Wanbing and Yang, Yanbing and Chen, Liangyin},
    title     = {A Light Weight Model for Active Speaker Detection},
    booktitle = {Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
    month     = {June},
    year      = {2023},
    pages     = {22932-22941}
}
```
```
@article{Liao_2025_IJCV,
  title     = {LR-ASD: Lightweight and Robust Network for Active Speaker Detection},
  author    = {Liao, Junhua and Duan, Haihan and Feng, Kanghui and Zhao, Wanbing and Yang, Yanbing and Chen, Liangyin and Chen, Yanru},
  journal   = {International Journal of Computer Vision},
  pages     = {1--21},
  year      = {2025},
  publisher = {Springer}
}
```


***
### 致谢
感谢 TaoRuijie 的开源[仓库](https://github.com/TaoRuijie/TalkNet-ASD)对本研究的支持。