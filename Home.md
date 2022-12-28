
## docker安装
`https://github.com/PaddlePaddle/PaddleOCR/blob/release/2.0/doc/doc_ch/quickstart.md`
`https://github.com/PaddlePaddle/PaddleOCR/tree/release/2.0/deploy/hubserving`


## CPU版的PaddlePaddle：
`docker pull registry.baidubce.com/paddlepaddle/paddle:2.3.0`
PaddlePaddle 安装
`docker run --name paddle_docker -it -v $PWD:/paddle registry.baidubce.com/paddlepaddle/paddle:2.3.0 /bin/bash`
`docker run --name paddle_docker -it -v /data/paddle:/paddle registry.baidubce.com/paddlepaddle/paddle:2.3.0 /bin/bash`

## 更新系统
`apt-get update`
`apt-get install -y git`

## paddleOCR安装
`python -m pip install --upgrade pip -i http://mirrors.aliyun.com/pypi/simple/`
`cd /home`
`git clone https://github.com/PaddlePaddle/PaddleOCR`
`cd /home/PaddleOCR`
`pip3 install -r requirements.txt`


## paddlehub安装
`pip3 install paddlehub --upgrade -i https://pypi.tuna.tsinghua.edu.cn/simple`

### 下载模型:
`cd /home/PaddleOCR/deploy`
`mkdir inference`
`cd /home/PaddleOCR/deploy/inference`
### 下载推理模型(废弃:识别效果不好)`
`wget https://paddleocr.bj.bcebos.com/dygraph_v2.0/ch/ch_ppocr_server_v2.0_det_infer.tar`
`wget https://paddleocr.bj.bcebos.com/dygraph_v2.0/ch/ch_ppocr_mobile_v2.0_cls_infer.tar`
`wget https://paddleocr.bj.bcebos.com/dygraph_v2.0/ch/ch_ppocr_server_v2.0_rec_infer.tar`
`tar xf ch_ppocr_server_v2.0_det_infer.tar`
`tar xf ch_ppocr_mobile_v2.0_cls_infer.tar`
`tar xf ch_ppocr_server_v2.0_rec_infer.tar`

### 使用v3版本推理模型
`wget https://paddleocr.bj.bcebos.com/PP-OCRv3/chinese/ch_PP-OCRv3_det_infer.tar`
`wget https://paddleocr.bj.bcebos.com/dygraph_v2.0/ch/ch_ppocr_mobile_v2.0_cls_infer.tar`
`wget https://paddleocr.bj.bcebos.com/PP-OCRv3/chinese/ch_PP-OCRv3_rec_infer.tar`
`tar xf ch_PP-OCRv3_det_infer.tar`
`tar xf ch_ppocr_mobile_v2.0_cls_infer.tar`
`tar xf ch_PP-OCRv3_rec_infer.tar`

### 修改配置文件
`cfg.det_model_dir = 模型解压后文件夹绝对路径`
`cfg.rec_model_dir = 模型解压后文件夹绝对路径`
`cfg.cls_model_dir = 模型解压后文件夹绝对路径`

## 以下操作的为ocr_system/params.py 的配置文件, 如果使用别的服务需要修改对应的配置文件



`cd /home/PaddleOCR/deploy/hubserving/ocr_system/`
`vim params.py (v2配置文件文件)`
`# Copyright (c) 2022 PaddlePaddle Authors. All Rights Reserved.`
`#`
`# Licensed under the Apache License, Version 2.0 (the "License");`
`# you may not use this file except in compliance with the License.`
`# You may obtain a copy of the License at`
`#`
`#     http://www.apache.org/licenses/LICENSE-2.0`
`#`
`# Unless required by applicable law or agreed to in writing, software`
`# distributed under the License is distributed on an "AS IS" BASIS,`
`# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.`
`# See the License for the specific language governing permissions and`
`# limitations under the License.`

`from __future__ import absolute_import`
`from __future__ import division`
`from __future__ import print_function`


`class Config(object):`
    `pass`


`def read_params():`
    `cfg = Config()`

    `#params for text classifier`
    `cfg.cls_model_dir = "./inference/ch_ppocr_mobile_v2.0_cls_infer/"`
    `cfg.cls_image_shape = "3, 48, 192"`
    `cfg.label_list = ['0', '180']`
    `cfg.cls_batch_num = 30`
    `cfg.cls_thresh = 0.9`

    `cfg.use_pdserving = False`
    `cfg.use_tensorrt = False`

    `return cfg`
`λ 4bbd0a58ab1e /home/PaddleOCR/deploy/hubserving ls -al`
`total 24K`
`drwxr-xr-x.  8 root root 153 Jun 20 02:03 ./`
`drwxr-xr-x. 15 root root 254 Jun 20 02:55 ../`
`drwxr-xr-x.  3 root root  97 Jun 22 07:06 ocr_cls/`
`drwxr-xr-x.  2 root root  78 Jun 20 02:03 ocr_det/`
`drwxr-xr-x.  2 root root  78 Jun 20 02:03 ocr_rec/`
`drwxr-xr-x.  3 root root  97 Jun 22 07:08 ocr_system/`
`-rwxr-xr-x.  1 root root 12K Jun 20 02:03 readme_en.md`
`-rwxr-xr-x.  1 root root 11K Jun 20 02:03 readme.md`
`drwxr-xr-x.  2 root root  78 Jun 20 02:03 structure_system/`
`drwxr-xr-x.  2 root root  78 Jun 20 02:03 structure_table/`
`λ 4bbd0a58ab1e /home/PaddleOCR/deploy/hubserving more ocr_system/`

`*** ocr_system/: directory ***`

`λ 4bbd0a58ab1e /home/PaddleOCR/deploy/hubserving more ocr_system/`
`config.json  __init__.py  module.py    params.py    __pycache__/ `
`λ 4bbd0a58ab1e /home/PaddleOCR/deploy/hubserving more ocr_system/params.py `
`# Copyright (c) 2022 PaddlePaddle Authors. All Rights Reserved.`
`#`
`# Licensed under the Apache License, Version 2.0 (the "License");`
`# you may not use this file except in compliance with the License.`
`# You may obtain a copy of the License at`
`#`
`#     http://www.apache.org/licenses/LICENSE-2.0`
`#`
`# Unless required by applicable law or agreed to in writing, software`
`# distributed under the License is distributed on an "AS IS" BASIS,`
`# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.`
`# See the License for the specific language governing permissions and`
`# limitations under the License.`

`from __future__ import absolute_import`
`from __future__ import division`
`from __future__ import print_function`


`class Config(object):`
    `pass`


`def read_params():`
    `cfg = Config()`

    `#params for text detector`
    `cfg.det_algorithm = "DB"`
    `cfg.det_model_dir = "/home/PaddleOCR/deploy/inference/ch_ppocr_server_v2.0_det_infer"`
    `cfg.det_limit_side_len = 960`
    `cfg.det_limit_type = 'max'`

    `#DB parmas`
    `cfg.det_db_thresh = 0.3`
    `cfg.det_db_box_thresh = 0.5`
    `cfg.det_db_unclip_ratio = 1.6`
    `cfg.use_dilation = False`
    `cfg.det_db_score_mode = "fast"`

    `#EAST parmas`
    `cfg.det_east_score_thresh = 0.8`
    `cfg.det_east_cover_thresh = 0.1`
    `cfg.det_east_nms_thresh = 0.2`

    `#params for text recognizer`
    `cfg.rec_algorithm = "CRNN"`
    `cfg.rec_model_dir = "/home/PaddleOCR/deploy/inference/ch_ppocr_server_v2.0_rec_infer/"`

    `cfg.rec_image_shape = "3, 48, 320"`
    `cfg.rec_batch_num = 6`
    `cfg.max_text_length = 25`

    `cfg.rec_char_dict_path = "./ppocr/utils/ppocr_keys_v1.txt"`
    `cfg.use_space_char = True`

    `#params for text classifier`
    `cfg.use_angle_cls = True`
    `cfg.cls_model_dir = "/home/PaddleOCR/deploy/inference/ch_ppocr_mobile_v2.0_cls_infer"`
    `cfg.cls_image_shape = "3, 48, 192"`
    `cfg.label_list = ['0', '180']`
    `cfg.cls_batch_num = 30`
    `cfg.cls_thresh = 0.9`

    `cfg.use_pdserving = False`
    `cfg.use_tensorrt = False`
    `cfg.drop_score = 0.5`

    `return cfg`

### vim params.py (v3配置文件)
`# Copyright (c) 2022 PaddlePaddle Authors. All Rights Reserved.`
`#`
`# Licensed under the Apache License, Version 2.0 (the "License");`
`# you may not use this file except in compliance with the License.`
`# You may obtain a copy of the License at`
`#`
`#     http://www.apache.org/licenses/LICENSE-2.0`
`#`
`# Unless required by applicable law or agreed to in writing, software`
`# distributed under the License is distributed on an "AS IS" BASIS,`
`# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.`
`# See the License for the specific language governing permissions and`
`# limitations under the License.`

`from __future__ import absolute_import`
`from __future__ import division`
`from __future__ import print_function`


`class Config(object):`
    `pass`


`def read_params():`
    `cfg = Config()`

    `#params for text detector`
    `cfg.det_algorithm = "DB"`
    `cfg.det_model_dir = "/home/PaddleOCR/deploy/inference/ch_PP-OCRv3_det_infer"`
    `cfg.det_limit_side_len = 960`
    `cfg.det_limit_type = 'max'`

    `#DB parmas`
    `cfg.det_db_thresh = 0.3`
    `cfg.det_db_box_thresh = 0.5`
    `cfg.det_db_unclip_ratio = 1.6`
    `cfg.use_dilation = False`
    `cfg.det_db_score_mode = "fast"`

    `#EAST parmas`
    `cfg.det_east_score_thresh = 0.8`
    `cfg.det_east_cover_thresh = 0.1`
    `cfg.det_east_nms_thresh = 0.2`

    `#params for text recognizer`
    `cfg.rec_algorithm = "CRNN"`
    `cfg.rec_model_dir = "/home/PaddleOCR/deploy/inference/ch_PP-OCRv3_rec_infer"`

    `cfg.rec_image_shape = "3, 48, 320"`
    `cfg.rec_batch_num = 6`
    `cfg.max_text_length = 25`

    `cfg.rec_char_dict_path = "./ppocr/utils/ppocr_keys_v1.txt"`
    `cfg.use_space_char = True`

    `#params for text classifier`
    `cfg.use_angle_cls = True`
    `cfg.cls_model_dir = "/home/PaddleOCR/deploy/inference/ch_ppocr_mobile_v2.0_cls_infer"`
    `cfg.cls_image_shape = "3, 48, 192"`
    `cfg.label_list = ['0', '180']`
    `cfg.cls_batch_num = 30`
    `cfg.cls_thresh = 0.9`

    `cfg.use_pdserving = False`
    `cfg.use_tensorrt = False`
    `cfg.drop_score = 0.5`

    `return cfg`


安装检测服务模
# 安装检测服务模块：  
 cd /home/PaddleOCR
hub install deploy/hubserving/ocr_det/

# 或，安装分类服务模块：  
hub install deploy/hubserving/ocr_cls/

# 或，安装识别服务模块：  
hub install deploy/hubserving/ocr_rec/

# 或，安装检测+识别串联服务模块：  
hub install deploy/hubserving/ocr_system/


 自定义hub服务配置文件
cd /home/PaddleOCR
vim config.json
confg.json
ocr_det 检测服务 配置文件
{
    "modules_info":{
        "ocr_det":{
            "init_args":{
                "version":"1.0.0",
                "use_gpu":false
            },
            "predict_args":{

            }
        }
    },
    "port":8865,
    "use_multiprocess":false,
    "workers":2
}
ocr_det 检测服务 测试
cd /home/PaddleOCR
hub serving start -c config.json
python tools/test_hubserving.py --server_url http://127.0.0.1:8865/predict/ocr_det --image_dir ./deploy/inference/1.jpg
[2022/06/22 07:00:36] ppocr INFO: Predict time of ./deploy/inference/1.jpg: 4.629s
[2022/06/22 07:00:36] ppocr INFO: [{'text_region': [[38, 240], [242, 240], [242, 274], [38, 274]]}, {'text_region': [[228, 70], [621, 70], [621, 280], [228, 280]]}]
[2022/06/22 07:00:36] ppocr INFO: avg time cost: 4.62859320640564
hub serving stop -p 8865


ocr_cls 检测服务 配置文件
{
    "modules_info":{
        "ocr_cls":{
            "init_args":{
                "version":"1.0.0",
                "use_gpu":false
            },
            "predict_args":{

            }
        }
    },
    "port":8866,
    "use_multiprocess":false,
    "workers":2
}
ocr_cls 检测服务 测试
cd /home/PaddleOCR
hub serving start -c config.json
python tools/test_hubserving.py --server_url http://127.0.0.1:8866/predict/ocr_cls --image_dir ./deploy/inference/1.jpg


ocr_rec 识别服务 配置文件
{
    "modules_info":{
        "ocr_rec":{
            "init_args":{
                "version":"1.0.0",
                "use_gpu":false
            },
            "predict_args":{

            }
        }
    },
    "port":8867,
    "use_multiprocess":false,
    "workers":2
}

cr_rec 识别服务 测试
cd /home/PaddleOCR
hub serving start -c config.json
python tools/test_hubserving.py --server_url http://127.0.0.1:8867/predict/ocr_rec --image_dir ./deploy/inference/1.jpg


ocr_system 检测+分类+识别 配置文件
{
    "modules_info": {
        "ocr_system": {
            "init_args": {
                "version": "1.0.0",
                "use_gpu": false
            },
            "predict_args": {
            }
        }
    },
    "port": 8868,
    "use_multiprocess": false,
    "workers": 2
}

cr_system 检测+分类+识别 测试
cd /home/PaddleOCR
hub serving start -c config.json
python tools/test_hubserving.py --server_url http://127.0.0.1:8868/predict/ocr_system --image_dir ./deploy/inference/1.jpg


自定义Docker 镜像

#创建文件夹
mkdir ocr
cd ocr 

从容器内拷贝修改后的配置文件 
docker cp 4bbd0a58ab1e:/home/PaddleOCR/deploy/hubserving/ocr_system/params.py /root/ocr/
docker cp 4bbd0a58ab1e:/home/PaddleOCR/config.json /root/ocr/

创建sources.list
在容器内查看 ubuntu版本选择合适的镜像仓库
lsb_release -a

No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 18.04.5 LTS
Release:        18.04
Codename:       bionic
阿里云镜像https://developer.aliyun.com/mirror/
阿里云镜像ubuntu https://developer.aliyun.com/mirror/ubuntu?spm=a2c6h.13651102.0.0.3e221b11LF5IbQ

cd ocr/
vim sources.list
在Dockerfile中使用方式
 ADD sources.list /etc/apt/

deb http://mirrors.aliyun.com/ubuntu/ bionic main restricted universe multiverse
deb-src http://mirrors.aliyun.com/ubuntu/ bionic main restricted universe multiverse

deb http://mirrors.aliyun.com/ubuntu/ bionic-security main restricted universe multiverse
deb-src http://mirrors.aliyun.com/ubuntu/ bionic-security main restricted universe multiverse

deb http://mirrors.aliyun.com/ubuntu/ bionic-updates main restricted universe multiverse
deb-src http://mirrors.aliyun.com/ubuntu/ bionic-updates main restricted universe multiverse

# deb http://mirrors.aliyun.com/ubuntu/ bionic-proposed main restricted universe multiverse
# deb-src http://mirrors.aliyun.com/ubuntu/ bionic-proposed main restricted universe multiverse

deb http://mirrors.aliyun.com/ubuntu/ bionic-backports main restricted universe multiverse
deb-src http://mirrors.aliyun.com/ubuntu/ bionic-backports main restricted universe multiverse



创建Dockerfile 文件
vim Dockerfile
Dockerfile (v2版本)
FROM registry.baidubce.com/paddlepaddle/paddle:2.3.0
MAINTAINER Fanbin Kong "zhmk_cn@163.com"
ADD sources.list /etc/apt/
WORKDIR /home
RUN apt-get update
run apt-get install -y git
RUN python -m pip install --upgrade pip -i http://mirrors.aliyun.com/pypi/simple/
RUN git clone https://github.com/PaddlePaddle/PaddleOCR
WORKDIR /home/PaddleOCR
RUN pip3 install -r requirements.txt
RUN pip3 install paddlehub --upgrade -i https://pypi.tuna.tsinghua.edu.cn/simple
WORKDIR /home/PaddleOCR/deploy
RUN mkdir inference
WORKDIR /home/PaddleOCR/deploy/inference
RUN wget https://paddleocr.bj.bcebos.com/dygraph_v2.0/ch/ch_ppocr_server_v2.0_det_infer.tar
RUN wget https://paddleocr.bj.bcebos.com/dygraph_v2.0/ch/ch_ppocr_mobile_v2.0_cls_infer.tar
RUN wget https://paddleocr.bj.bcebos.com/dygraph_v2.0/ch/ch_ppocr_server_v2.0_rec_infer.tar
RUN tar xf ch_ppocr_server_v2.0_det_infer.tar
RUN tar xf ch_ppocr_mobile_v2.0_cls_infer.tar
RUN tar xf ch_ppocr_server_v2.0_rec_infer.tar
WORKDIR /home/PaddleOCR/deploy/hubserving/ocr_system/
COPY params.py params.py
RUN chmod 777 params.py
WORKDIR /home/PaddleOCR
RUN hub install deploy/hubserving/ocr_det/
RUN hub install deploy/hubserving/ocr_cls/
RUN hub install deploy/hubserving/ocr_rec/
RUN hub install deploy/hubserving/ocr_system/
COPY config.json config.json
RUN chmod 777 config.json
EXPOSE 8868
CMD ["hub","serving","start","-c","./config.json"]

Dockerfile v3
FROM registry.baidubce.com/paddlepaddle/paddle:2.3.0
MAINTAINER Fanbin Kong "zhmk_cn@163.com"
ADD sources.list /etc/apt/
WORKDIR /home
RUN apt-get update
run apt-get install -y git
RUN python -m pip install --upgrade pip -i http://mirrors.aliyun.com/pypi/simple/
RUN git clone https://github.com/PaddlePaddle/PaddleOCR
WORKDIR /home/PaddleOCR
RUN pip3 install -r requirements.txt
RUN pip3 install paddlehub --upgrade -i https://pypi.tuna.tsinghua.edu.cn/simple
WORKDIR /home/PaddleOCR/deploy
RUN mkdir inference
WORKDIR /home/PaddleOCR/deploy/inference
RUN wget https://paddleocr.bj.bcebos.com/PP-OCRv3/chinese/ch_PP-OCRv3_det_infer.tar
RUN wget https://paddleocr.bj.bcebos.com/dygraph_v2.0/ch/ch_ppocr_mobile_v2.0_cls_infer.tar
RUN wget https://paddleocr.bj.bcebos.com/PP-OCRv3/chinese/ch_PP-OCRv3_rec_infer.tar
RUN tar xf ch_PP-OCRv3_det_infer.tar
RUN tar xf ch_ppocr_mobile_v2.0_cls_infer.tar
RUN tar xf ch_PP-OCRv3_rec_infer.tar
WORKDIR /home/PaddleOCR/deploy/hubserving/ocr_system/
COPY params.py params.py
RUN chmod 777 params.py
WORKDIR /home/PaddleOCR
RUN hub install deploy/hubserving/ocr_det/
RUN hub install deploy/hubserving/ocr_cls/
RUN hub install deploy/hubserving/ocr_rec/
RUN hub install deploy/hubserving/ocr_system/
COPY config.json config.json
RUN chmod 777 config.json
EXPOSE 8868
CMD ["hub","serving","start","-c","./config.json"]

构建镜像
 docker build -t ppocr:v1 .

docker images  | grep none | awk '{print $3}' | xargs docker rmi
#清除 <none> 镜像
docker image prune

启动容器
docker run -d --name=bmsocr -p 8868:8868 -v /data/paddle:/paddle ppocr:v1



