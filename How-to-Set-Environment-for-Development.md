# OS 및 기본 SW 설치
## Ubuntu 16.04.04 LTS 설치
* 기존 윈도우 시스템의 안정적인 운용을 위해 별도의 하드에 우분투를 설치하는 것이 안정적인 운용이 가능하다.
* 데스크탑용 우분투를 다운로드한다. [[다운로드 사이트](https://www.ubuntu.com/download/desktop)]
* 우분투 설치를 위해 USB를 부팅가능하도록 만든다. [[참고 사이트](https://tutorials.ubuntu.com/tutorial/tutorial-create-a-usb-stick-on-windows?_ga=2.252068618.2004108082.1514558137-364398367.1514558137#0)]
* USB로 부팅하여 설치를 진행한다.
  * 'Installation type'에너 'Something else'를 선택한다.
  * 설치할 때 '/boot' 영역은 500MB, 'Swap' 영역은 32GB, '/' 영역은 50GB, '/home' 영역은 드라이브의 나머지를 할당한다.
  * 'Device for boot loader installation'에서는 Ubuntu를 설치하는 드라이브를 선택한다.
* 설치가 완료되면 Ubuntu에서 한글입력이 가능하도록 설정한다. [[참고 사이트](http://hochulshin.com/ubuntu-1604-hangul/)]

## 시간대 설정하기
[바로가기](https://github.com/teoac/DeepLearningOnJetson/wiki/How-to-Use-Ubuntu-for-Beginners#%EC%8B%9C%EA%B0%84%EB%8C%80-%EC%84%A4%EC%A0%95-%EC%B0%B8%EA%B3%A0)

## 업데이트 옵션 변경 및 초기 업그레이드
* System Setting > Software & Updates > Updates 로 이동
* 안정적인 시스템 운용을 위해 Unsupported updates (xenial-backports) 체크 해제
```
sudo apt-get update
sudo apt-get upgrade
```

## Chrome 설치
아래 명령어를 터미널 창에서 수행한다.
```
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo dpkg -i google-chrome-stable_current_amd64.deb
```

## 그래픽 드라이버 설치
```
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt-get update
sudo apt-get install nvidia-384
```

## Docker CE 설치
[[참고 사이트](https://docs.docker.com/install/linux/docker-ce/ubuntu/)]
* Repository 셋업
  * 패키지 인덱스 업데이트
  ```
  sudo apt-get update
  ```
  * https 기반 repository의 apt 설치를 인가하기 위한 패키지 설치
  ```
  sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
  ```
  * Docker 공식 GPG key 추가
  ```
  curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
  ```
  * 안정적인 repository를 설정한다.
  ```
  sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
  ```
* Docker CE 설치
  * 패키지 인덱스 업데이트
  ```
  sudo apt-get update
  ```
  * 최신 버전 Docker CE 설치
  ```
  sudo apt-get install docker-ce
  ```
  * 'hello-world' 이미지를 통해서 설치 검증
  ```
  sudo docker run --rm hello-world
  ```

## NVIDIA-Docker v2.0 설치
[[참고 사이트1](https://github.com/NVIDIA/nvidia-docker)]
[[참고 사이트2](http://haanjack.github.io/docker/2017/12/01/nvidia-docker-ngc.html)]
* 패키지 repository 추가
```
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list
sudo apt-get update
```
* NVIDIA-docker v2.0 설치
```
sudo apt-get install -y nvidia-docker2
sudo pkill -SIGHUP dockerd
```
* 설치 검증
```
sudo docker run --runtime=nvidia --rm nvidia/cuda:9.2-base nvidia-smi
```

## git 설치
* GitHub, Unreal Engine, AirSim 등을 활용하기 위하여 우분투에 git을 설치한다.
  ```
  sudo apt-get update
  sudo apt-get install git
  ```

## Pycharm 설치
* Python IDE로 유명한 Pycharm을 설치한다. (markdown도 지원하는 plugin이 공개되어 github 사용에도 유리하다.)
* 터미널 창에서 아래와 같이 입력하여 설치한다. [참고사이트](https://www.jetbrains.com/help/pycharm/install-and-set-up-pycharm.html#linux)
  ```
  sudo snap install pycharm-community --classic
  pycharm-community
  ```

***
# DIGITS 개발환경 구축 (도커 기반)
* [NVIDIA GPU CLOUD](https://ngc.nvidia.com/registry/)에 로그인
  * 가입 후 개인 API Key를 얻어야 각종 도커 이미지를 다운로드할 수 있다.
  * 해당 컴퓨터로 1회 해놓으면 향후 별도 로그인은 불필요하다.
* 아래 명령어를 통해 NVIDIA에서 제공하는 DIGITS 기반 학습환경 컨테이너 생성
  ```
  sudo docker run --runtime=nvidia --name digits -d -p 5000:5000 -v /home/teoac/extStrg1:/data nvcr.io/nvidia/digits:18.08
  ```
* 포트 5000으로 연결해놓았으므로 Chrome 등을 통해서 0.0.0.0:5000에 접속
* 주요 명령어 정리
  ```
  sudo docker stop digits # 컨테이너 중지
  sudo docker start digits # 컨테이너 시작
  sudo docker exec -it digits bash # 컨테이너 내부 쉘 명령 창
  ```

***
# TensorFlow 개발환경 구축 (도커 기반)
* [NVIDIA GPU CLOUD](https://ngc.nvidia.com/registry/)에 로그인
  * 가입 후 개인 API Key를 얻어야 각종 도커 이미지를 다운로드할 수 있다.
  * 해당 컴퓨터로 1회 해놓으면 향후 별도 로그인은 불필요하다.
* 아래 명령어를 통해 NVIDIA에서 제공하는 TensorFlow 기반 학습환경 컨테이너 생성
  ```
  sudo docker run -it --runtime=nvidia --name tensorflow -v /home/teoac/extStrg1:/data nvcr.io/nvidia/tensorflow:18.08-py3
  ```
* 설치여부 확인
  * 가산환경 활성화 여부 확인 후 `python` 실행
  * 아래 명령어 코딩
    ```
    import tensorflow as tf
    hello = tf.constant('Hello, TensorFlow!')
    sess = tf.Session()
    print(sess.run(hello))
    ```
  * `Hello, TensorFlow!` 출력되는 지 확인
* 주요 명령어 정리
  ```
  sudo docker stop tensorflow # 컨테이너 중지
  sudo docker start tensorflow # 컨테이너 시작
  ```
* tensorflow:18.08-py3 이미지에 포함된 내용
  * Note: Container image 18.08-py2 contains Python 2.7; 18.08-py3 contains Python 3.5.
  * NVIDIA CUDA 9.0.176 (see Errata section and 2.1) including CUDA® Basic Linear Algebra Subroutines library™ (cuBLAS) 9.0.425
  * NVIDIA CUDA® Deep Neural Network library™ (cuDNN) 7.2.1
  * NCCL 2.2.13 (optimized for NVLink™ )
  * Horovod™ 0.12.1
  * OpenMPI™ 3.0.0
  * TensorBoard 1.9.0
  * MLNX_OFED 3.4
  * OpenSeq2Seq v0.5 at commit 83e96551.
  * TensorRT 4.0.1
  * DALI 0.1.2 Beta
* Keras 환경이 TensorFlow 컨테이너에 아래 절차에 따라 설치 (virtualenv 환경 가정)
  * 설치 안내 원본: https://keras.io/#installation
  * HDF5, h5py 설치하기
    ```
    (ENVNAME) pip3 install h5py
    ```
  * Graphviz, pydot 설치
    ```
    (ENVNAME) pip3 install graphviz pydot
    ```
  * Keras 설치
    ```
    (ENVNAME) pip3 install keras
    ```

***
# Jetson TX2 개발을 위한 Jetpack 설치
* 컨테이너 생성
  ```
  sudo docker run -it --runtime=nvidia --name jetpack -v /home/teoac/extStrg1/docker_airsim:/airsim nvidia/cuda:9.0-base-ubuntu16.04
  ```
* 최신 버전(3.2 L4T)을 다운로드 받는다. [링크](https://developer.nvidia.com/embedded/jetpack)
  * JetPaqck 3.2 L4T 기준 설명
  * HOST PC 설치 항목
    * Tegra Graphics Debugger v2.5
    * NVIDIA System Profiler v4.0
    * JetPack Documentation 3.2
    * DevTools Documentation 3.2
    * OpenCV 3.3.1
    * Vision Works 1.6
    * CUDA Toolkit 9.0
  * Jetson TX2 설치 항목
    * VisionWorks 1.6
    * CUDA Toolkit 9.0
    * Compile CUDA Samples 9.0
    * cuDNN Package 7.0
    * TensorRT 3.0
    * OpenCV 3.3.1
    * Multimedia API package 28.2
* [설치안내 링크](https://docs.nvidia.com/jetpack-l4t/index.html#developertools/mobile/jetpack/l4t/3.2/jetpack_l4t_install.htm)에 따라 설치한다.
  * Jetpack을 설치하고 나면 `sudo apt-get update` 수행 시에 오류가 발생한다. 이는 JetPack이 Jetson TX2를 지원하기 위해서 arm64를 지원하도록 ppa를 지정했기 때문으로 보인다. 아직 이 문제는 해결되지 않았으나 NVIDIA에서는 기능상 문제는 없다고 얘기하고 있다. [참고](https://devtalk.nvidia.com/default/topic/1002140/jetson-tx2/apt-get-update-errors/post/5163362/#5163362)
  * arm64 아키텍쳐와 관련된 설정들을 삭제하기 위해서 아래 명령어를 실행한다.
    ```
    sudo dkpg --force-architecture --remove-architecture arm64
    sudo apt-get -f install
    ```


***
# AirSim 설치
* [GitHub Mirosoft/AirSim 참고](https://github.com/Microsoft/AirSim/blob/master/docs/build_linux.md)
* NVIDIA-Docker 기반으로 AirSim을 위한 GPU 활용이 가능한 컨테이너 생성
  ```
  sudo docker run -it --runtime=nvidia --name airsim -v /home/teoac/extStrg1/docker_airsim:/airsim nvidia/cuda:9.0-base-ubuntu16.04
  ```
* 만약 Jetpack을 먼저 설치해서 arm64 아키텍쳐와 관련된 패키지들이 설치 되었다면 아래 명령을 수행하여 이를 삭제한다.
  ```
  sudo dkpg --force-architecture --remove-architecture arm64
  sudo apt-get -f install
  ```