# 컴퓨터의 기본 구조
* 하드웨어(hardware) 
  - 컴퓨터에서 정보를 처리하는 물리적 실체

* 소프트웨어(software) 
  - 정보처리의 종류와 수행 시간을 지정해주는 명령(command)의 집합. 
  - 소프트웨어는 하드웨어에 의존적이기 때문에 얼마나 다양한 기능들을 어느 정도의 속도로 수행해줄 수 있는지는 하드웨어에 달려 있다. 
  - 소프트웨어의 질에 따라 하드웨어의 사용 효율이 더 향상되거나 좀 더 편리한 사용 환경이 제공될 수 있다.

* 컴퓨터는 프로그램 코드를 실행(execute)할 때, 1. 필요한 데이터를 읽어서(**read**) 2.처리(**processing**)하고, 3. 결과를 저장(**store**)한다.

![CPU, Memory, I/O Devices](https://www.tutorialspoint.com/operating_system/images/memory_mapped_io.jpg)
* 중앙처리장치(CPU)
  - 프로세서(processor)라고도 불리며, '데이터 처리'를 담당한다.
  - CPU가 한번에 처리하는 데이터의 길이(비트 수)에 따라 32-비트 컴퓨터, 64-비트 컴퓨터 등으로 분류된다.
  - CPU가 처리할 프로그램 코드들과 데이터는 기억장치(memory)에 저장되는데, memory는 주기억장치와 보조저장장치로 나눠진다.

* 주기억장치(main memory)
  - CPU 가까이에 위치해 고속 액세스가 가능하지만, 가격이 비싸고 면적을 많이 차지하기 때문에 저장 용량에 한계가 있다.
  - 영구 저장 능력이 없기 때문에 프로그램 실행 중에 일시적으로만 사용된다.

* 보조저장장치(secondary memory)
  - 하드디스크(hard disk)나 CD-ROM과 같은 영구저장 능력을 가진 기억장치를 말한다.
  - 저장 밀도가 높고 비트당 가격이 낮지만 기계적인 장치가 포함되기 때문에 속도가 느리다.
  - 주변장치(peripheral device)로 분류되는데, 이유는 CPU에 직접 액세스되지 못하고 입출력장치들과 마찬가지로 별도의 제어기(controller)를 통해 액세스되기 떄문이다.

# 정보의 표현과 저장
* 컴퓨터가 받아들이고 처리하는 정보의 종류로는 **프로그램 코드(program code)**와 **데이터(data)**가 있다.( 이런 정보들은 모두 2진수(binary number)로 표현됨 )
* high-level language로 작성된 프로그램들은 사람이 이해하기는 쉽지만, 컴퓨터 하드웨어는 이해하지 못한다. 따라서 이를 **compiler**라고 불리는 소프트웨어에 의해 하드웨어가 이해할 수 있는 언어( **기계어(machine language)** 혹은 **기계코드(machine code)** )로 번역된다.

* 하지만 CPU의 내부구조마다 각각의 하드웨어가 이해할 수 있는 언어도 달라지게 되고, 이런 문제점을 해결하기 위해 high-level language와 machine language사이에 중간 언어로 **어셈블리 언어(assembly language)**가 있다. 

* high-level language -> assembly language -> machine language
![high-level to machine level](http://cfile23.uf.tistory.com/image/9928083359F46EF22F8486)
* Z = X + Y( high-level ) 처리하기
  - Assembly program
    - LOAD A, X : 기억장치 X번지의 내용을 읽어 레지스터 A에 load해라.
    - ADD A, Y : 기억장치 Y번지의 내용을 읽어 레지스터 A에 load된 값과 더하고, 다시 A에 load해라.
    - STOR Z, A : 레지스터 A의 내용을 기억장치 Z번지에 저장(store)해라.
* 니모닉스(mnemonics) : 'LOAD', 'ADD', 'STORE'처럼 어셈블리 명령어가 수행할 동작을 간단하게 나타낸 기호.
![연산코드, 오퍼랜드](http://cfile6.uf.tistory.com/image/991A083359F46FD12FDC9F)
( LOAD A, X명령어에 대한 기계어의 예시 )
* **연산코드 필드(op code field)**에 저장된 001은 '레지스터 A로 적재하라'는 연산을 지정해주는 비트들이다.
* *오퍼랜드 필드(operand field)**의 00101은 적재될 데이터가 저장되어 있는 기억장치 주소를 가리킨다.( 위의 예시는 5번지 ) 
* 종합적으로 '기억장치 5번지의 내용을 읽어서 레지스터 A에 저장해라'는 명령을 의미한다.
* 번역된 기계어들은 순서대로 기억장치에 저장되는데, 기계어들은 0번지부터 저장되어 있고, 계산에 사용될 데이터들은 X번지와 Y번지에 저장되어 있다.
* **단어(word)** : CPU에 의해 한 번에 처리될 수 있는 비트들의 그룹.(하드웨어 구조에 따라 8비트, 16비트, 32비트, 64비트 등 )


# 시스템의 구성
![CPU와 시스템 버스](https://img1.daumcdn.net/thumb/R720x0.q80/?scode=mtistory&fname=http%3A%2F%2Fcfile1.uf.tistory.com%2Fimage%2F256A834E52C564C5260EB7)
* 시스템 버스(system bus) : CPU와 다른 요소들 간의 정보교환 통로
  - 주소 버스(address bus) 
    - CPU가 주소 정보를 외부로 전송하는 신호선들의 집합이다.
    - 주소 선들의 수는 CPU와 접속될 수 있는 최대 기억장치 용량을 결정해준다.
    - CPU가 내보내는 주소 비트 수를 버스의 폭(width)라고 하는데, 만약 16비트라면 최대 
![equation](https://latex.codecogs.com/gif.latex?2%5E%7B16%7D%20%3D%2065%2C536)개(즉, 64K개)의 기억 장소들의 주소를 지정해줄 수 있다.
    - 단방향(uni-directional) : CPU -> Memory, I/O device
  - 데이터 버스(data bus) : CPU가 기억장치 혹은 I/O 장치와의 사이에 데이터를 전송하기 위한 신호 선들의 집합
    - 데이터 버스가 32비트인 시스템에서는 CPU가 기억장치로부터 한 번에 32비트씩 읽어올 수 있다.
    - 양방향(bi-directional transfer)
  - 제어 버스(control bus) : CPU가 시스템 내의 각종 요소들의 동작을 제어하는데 필요한 선들의 집합.
    - 기본적으로 memory read/write 신호와 I/O read/write 신호가 있다.

* 액세스(access) : CPU가 데이터를 기억 장치의 특정 장소에 저장하거나 이미 저장되어 있는 내용을 읽는 동작을 의미

![CPU와  IO장치들 간의 접속](https://mblogthumb-phinf.pstatic.net/20121005_101/james_parku_1349425593656aUqYP_JPEG/43.jpg?type=w2)

# 컴퓨터 구조의 발전 과정
