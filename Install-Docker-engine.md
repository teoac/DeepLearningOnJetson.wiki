* 최신 패키지 리스트 받기
  ```
  sudo apt-get update
  ```

* GPG 키를 docker repository에 추가
  ```
  sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
  ```

* apt source list에 추가하기
  ```
  sudo gedit /etc/apt/sources.list.d/docker.list
  deb https://apt.dockerproject.org/repo ubuntu-xenial main
  ```

* 저장하고 나와서 최신 패키지 리스트 업데이트
  ```
  sudo apt-get update
  ```

* 아래 명령서 실행
  ```
  sudo apt-get install linux-image-extra-$(uname -r)
  ```

* Docker-engine 설치
  ```
  sudo apt-get install docker-engine
  ```

* [참고사이트](https://linoxide.com/linux-how-to/install-docker-engine-ubuntu-16-04-lts-xenial/)