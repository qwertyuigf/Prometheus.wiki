## 目标检测模块教程-相机标定

相机标定操作如下（以使用USB相机为例）：

```shell
# 首先启动相机节点，如下命令启动相机ID=0
roslaunch prometheus_detection web_cam0.launch
# 然后利用ros自带的标定程序对相机进行标定
rosrun camera_calibration cameracalibrator.py --size 8x6 --square 0.0245 image:=/prometheus/camera/rgb/image_raw
```

- 其中：`size`为标点板尺寸，`square`为每个方格宽度（m），`image:=`相机话题
- 注意需要让标定板在**不同距离**、**不同角度**呈现在相机中，等所有指标都变为**绿色**后，点击标定
- 将得到的参数写入如下文件：

```shell
Prometheus/Modules/object_detection/shell/calib_webcam_640x480.yaml
```

### 附录

棋盘格标定板下载地址：[Chessboard](http://jario.ren/images/2005/qipangebiaoding.jpg)

标定板样张如下：

![](http://jario.ren/images/2005/chessboard.jpg)