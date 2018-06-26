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
    docker images
    ```