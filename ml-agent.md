https://zhuanlan.zhihu.com/p/82617680

先按照这个知乎的安装

因为最新版本的必须要安装pytorch

https://www.bilibili.com/video/BV1qB4y1T7TG

执行nvidia-smi 看cuda version版本 11.3

所以在按这个视频安装pytorch

安装pytorch选择 https://pytorch.org/get-started/locally/ pip安装，速度比较快

复制basic.yaml，把unity的行为名字改成basic，执行
mlagents-learn Basic.yaml --run-id=1 --resume

网页查看
conda activate ml-agents

tensorboard --logdir results --port 12345

