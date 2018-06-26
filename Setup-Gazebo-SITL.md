* [redtail Docker 참고사이트](https://github.com/NVIDIA-Jetson/redtail/wiki/testing-in-sim)

***

* Docker 이미지 빌드
  * [다운로드 TensorRT 3.0.4 for Ubuntu 16.04 and CUDA 9.0 tar package](https://developer.nvidia.com/nvidia-tensorrt3-download)
  * redtail 이미지 빌드
    ```
    sudo ./redtail/tools/simulation/docker/build_redtail_image.sh <path to TensorRT-3.0.4 tar file>
    ```
  * 빌드 결과 확인
    ```
    sudo docker images
    ```
* 백그라운드에서 아래 명령어 실행
  ```
  sudo nvidia-docker-plugin
  ```
* contailner 생성
  * `redtail/tools/simulation` 폴더로 이동 
  * 아래 명령어 실행
    ```
    sudo ./run_redtail_docker.sh [container_name] [host_data_dir] [container_data_dir] 
    ```
    * `container_name` container 이름 (예: `redtail-sim`)
    * `host_data_dir` 호스트에서 container를 마운트하기 위한 디렉토리 전체경로 (예: `/data_host`)
    * `container_data_dir` host_data_dir가 매핑될 디렉토리 전체경로 (예: `/data_container`)
* 구성요소(component) 빌드
  ```
  ./build_redtail.sh /data_host/src/redtail
  ./build_redtail.sh /data_container/src/redtail
  ```
* 구성요소 실행
  * Gazebo 실행
    ```
    cd ~/px4/Firmware/
    make posix_sitl_default gazebo
    ```
  * MAVROS 실행
    ```
    cd ${CATKIN_WS}/
    roslaunch mavros px4.launch fcu_url:="udp://:14540@127.0.0.1:14557" gcs_url:="udp://@172.17.0.1"
    ```