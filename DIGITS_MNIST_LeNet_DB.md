* [참고사이트](https://docs.nvidia.com/deeplearning/digits/digits-container-getting-started/index.html)

***

* DIGITS 도커 실행 후 명령어 입력 모드로 진입
  ```
  sudo docker start DIGITS_CONTAINER
  sudo docker exec -it DIGITS_CONTAINER bash
  ```  
* 이미지 파일 다운로드할 디렉토리 `/DIRECTORY` 생성
* 해당 디렉토리로 가서 아래 명령어 실행
  ```
  python -m digits.download_data mnist /DIRECTORY
  ```

* DIGITS GUI >> `Datasets` 탭 >> `New Dataset` >> `Classification` 선택
![](https://github.com/teoac/DeepLearningOnJetson/blob/master/wiki_images/DIGITS_MNIST_LeNet_Datasets01.png)
  
* 아래와 같이 설정하고 `Create` 선택
![](https://github.com/teoac/DeepLearningOnJetson/blob/master/wiki_images/DIGITS_MNIST_LeNet_Datasets02.png)

* DB 구축 중
![](https://github.com/teoac/DeepLearningOnJetson/blob/master/wiki_images/DIGITS_MNIST_LeNet_Datasets03.png)

* DIGITS GUI >> 'Datasets` 탭에서 DB 구축 결과 확인
![](https://github.com/teoac/DeepLearningOnJetson/blob/master/wiki_images/DIGITS_MNIST_LeNet_Datasets04.png)