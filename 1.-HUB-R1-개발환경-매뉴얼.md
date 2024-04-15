# 1. Install linux Image 
리눅스 이미지 다운로드 후 작업 순서는 아래와 같습니다.

## 기본 디바이스 라이브러리 다운로드
1. 	sudo apt update 
2. 	sudo apt install git 
3. 	cd /home/orangepi/ 
4. 	git clone --recursive https://github.com/orangepi-xunlong/wiringOP-Python.git 

## C 기반 wiringOP 라이브러리를 먼저 빌드
5.	cd wiringOP-Python/wiringOP 
6.	./build clean 
7.	./build 

## wiringOP-Python을 사용하기 위한 빌드
8.	cd wiringOP-Python/
9.	sudo apt-get install swig python3-dev python3-setuptools
10.	python3 generate-bindings.py > bindings.i
11.	sudo python3 setup.py install
