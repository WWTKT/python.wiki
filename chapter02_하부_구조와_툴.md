<!-- page_number: true -->
# 2. 하부 구조와 툴

Jerome@kakao**bank**
Tony@kakao**bank**
Kenny@kakao**bank**

---
## 2-1 파이썬 설치
### 2-1-1 아나콘다(Anaconda)
아나콘다 Download - http://continuum.io/downloads

- 라이브러리와 패키지
- 오픈소스
- 크로스 플랫폼
- 기존의 파이썬과 분리 설치
- 자동 업데이트
- conda 패키지 관리자

---
#### Install
```bash
$ bash Anaconda-1.x.x-MacOSX-x86_64.sh
```
#### Spyder
```bash
$ spyder
```
#### Python
```bash
$ python
```
#### Conda
```bash
$ conda info
$ conda search pytables
$ conda list ^pyt
$ conda list ^p.*les$
```
###### 참고 : 정규표현식(Regular expression) : https://wikidocs.net/1642
---
#### Conda 패키지 관리 명령어
설치
```bash
$ conda install scipy
```
업데이트
```bash
$ conda update pandas
```
삭제
```bash
$ conda remove scipy
```
삭제 - 예비실행(--dry-run)
```bash
$ conda remove --dry-run scipy
```
---
#### 추가 환경(다중버전) 관리하기
설정하기
```bash
$ conda create -n 환경명 package명=버전
$ conda create -n py27test astropy=1.3 python=2.7 numpy=1.11
```
구동하기
```bash
$ source activate 환경명
$ source activate py27test
```
해제하기
```bash
$ source deactivate
```
추가환경에 설치/업데이트/삭제하기
```bash
$ conda install/update/remove -n 환경명 package명
$ conda install -n py27test scipy
```
---
#### 다중버전 Python 환경 예시
```bash
$ conda create -n py27test anaconda=4.3.1 python=2.7.13 numpy=1.12.0
Fetching package metadata ...........
Solving package specifications: .


UnsatisfiableError: The following specifications were found to be in conflict:
  - anaconda 4.3.1* -> astropy 1.3 np111py27_0 -> numpy 1.11* -> mkl 11.3.1
  - numpy 1.12.0*
Use "conda info <package>" to see the dependencies for each package.
```
```bash
$ conda create -n py27test astropy=1.3 python=2.7 numpy=1.11 
```
```python
Jeromeui-MacBook-Pro:~ jerome$ source activate py27test
(py27test) Jeromeui-MacBook-Pro:~ jerome$ python
Python 2.7.13 |Continuum Analytics, Inc.| (default, Dec 20 2016, 23:05:08) 
```
```bash
$ source deactivate
```
---
### 2-1-2 파이썬 퀀트 플랫폼
_* 파이썬퀀트 플랫폼 - 웹브라우저 상에서 금융 분석과 협동작업을 할 수 있도록 [Python Quants GmbH](http://www.pythonquants.com/)사에서 제작한 플랫폼_
- 웹기반(설치x, 고성능의 원격 하드웨어, 협업)
- 파일관리자
- 리눅스 터미널
- 아나콘다
- 파이썬 shell
- IPython shell
- **IPython 노트북** - IPython의 웹브라우저 버전
- 대화방과 게시판
- 고급 분석 기능
- 표준 API

---
## 2-2 파이썬 툴
### 2-2-1 기본 파이썬 인터프리터
```bash
$ python
Python 3.6.0 |Anaconda 4.3.0 (x86_64)| (default, Dec 23 2016, 13:19:00) 
[GCC 4.2.1 Compatible Apple LLVM 6.0 (clang-600.0.57)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>>
```
###### * Python이 기본적으로 제공하는 대화형 파이썬 인터프리터
---
### 2-2-2 IPython
1. Shell
```bash
$ ipython
```
2. QT콘솔
```bash
$ipython qtconsole [--pylab inline]
```
###### * --pylab 옵션 : NumPy와 같은 과학기술 자료 분석 라이브러리 모임을 미리 이름공간 안에 임포트한다.
###### ** inline 옵션 : 모든 그래픽을 콘솔 안에서 출력하도록 해준다. 

 3. IPython 노트북
```bash
$ ipython notebook
```
###### * IPython notebook 프로젝트는 jupyter notebook 프로젝트로 이름이 변경됨.
###### ** 이하 IPython 노트북에 대한 자세한 설명은 생략한다.
---
#### IPython 모든옵션 보기
```bash
$ ipython --h
```
#### IPython 매직명령
```python
In [3]: %magic
In [4]: %lsmagic
In [5]: %time np.sin(np.arange(1000000))
In [6]: %prun np.sin(np.arange(1000000))
In [7]: %timeit np.sin(np.arange(1000000))
```
####IPython 시스템 shell 명령
```bash
In [7]: !mkdir python4finance
In [8]: cd python4finance/
/Users/jerome/python4finance
In [9]: cd ..
/Users/jerome
In [10]: rm -rf python4finance/
```
---
### 2-2-3 Spyder
IPython은 파이썬 기본 인터프리터에 비해 강력한 기능을 갖추었지만 자체 편집기 기능이 없다. 반면 Sypder는 모든 기능을 갖춘편집기, 프로젝트 관리기능, 디버그 기능, 객체 및 변수 검사기, **IPython shell** 까지 갖추었다.
```bash
$ spyder
```
#### Spyder 특징
- 문법 강조표시, 내부검사, 코드 브라우저
- 프로젝트 관리
- 즉각적인 코드체크, 디버깅
- 콘솔
- 변수 탐색기, 객체 검사기
- 기타 기능 (히스토리 로그, 행렬편집기, 온라인 도움말 등)

#### JetBrains - PyCharm [Download](https://www.jetbrains.com/pycharm/download/)

---
## 2-3 결론
 1. 몇몇 단계만 거치면 파이썬을 시작하는 것은 매우 쉬운 일
 2. 아나콘다와 같은 적당한 파이썬 배포판을 설치 정기적인 업데이트가 가능하고 일관적인 파이썬 환경을 갖춘다.
 3. IPython 같은 툴을 사용하여 대화형으로 실무자료/금융자료 분석을 하거나, ~~Spyder~~PyCharm를 사용하여 전통적인 구현-테스트-디버깅 방식으로 대규모 애플리케이션을 개발할 수 있다.

## 2-4 참고문헌
- 아나콘다 http://docs.continuum.io/anaconda/
- conda http://conda.pydata.org/docs/
- IPython http://ipython.org/ipython-doc/stable/
- 마크다운 언어 http://daringfireball.net/projects/markdown/
- Spyder http://code.google.com/p/spyderlib