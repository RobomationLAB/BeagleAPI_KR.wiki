
#### 이 문서의 내용

[라이다 시작](#라이다-시작)<br>
[라이다 측정](#라이다-측정)<br>
[라이다 시각화](#라이다-시각화)<br>

이 문서에서는 비글 상단에 연결되어 있는 ToF방식의 nano LiDar를 활용하여 라이다를 시각화 할 수 있고 360도 모든 방향으로의 거리를 측정하여 자율주행 프로그래밍을 할 수 있습니다.

<br>



# 라이다 시작


## start_lidar()

라이다를 시작합니다.

시작한 후 실제 값이 들어오기까지 초기화 시간이 소요됩니다.

### 코드

```python
from roboid import *

beagle = Beagle()

# 라이다를 시작합니다.
beagle.start_lidar()
```


---

<br><br><br><br>

## stop_lidar()

라이다를 종료합니다.

### 코드

```python
from roboid import *

beagle = Beagle()

# 라이다를 종료합니다.
beagle.stop_lidar()
```


---

<br><br><br><br>

## is_lidar_ready()

라이다가 준비되었는지 (센서 값을 얻는 상태가 되었는지) 여부를 반환합니다.

### 반환 값

| Return | Description |
| ------ | ----------- |
| True   | 라이다가 준비된 상태일 때 |
| False  | 라이다가 아직 준비되지 않은 상태일 때 |

### 코드

```python
from roboid import *

beagle = Beagle()
beagle.start_lidar()

# 라이다가 준비되었는지 확인합니다.
value = beagle.is_lidar_ready()
print(value)
```

---

<br><br><br><br>



## wait_until_lidar_ready()

라이다가 준비될 때까지 기다립니다.

### 코드

```python
from roboid import *

beagle = Beagle()
beagle.start_lidar()

# 라이다가 준비될 때까지 기다립니다.
beagle.wait_until_lidar_ready()
```



---

<br><br><br><br>

---
---

<br><br><br><br>

# 라이다 측정


## lidar()

라이다 센서 값을 반환합니다.

### 반환 값

| Return | Range | Dimension |
| -- | -- | -- |
| LiDar 센서 값 | (1도 간격, 360개 정수의 리스트)<br> 각 값의 정상 범위 : (0~65534) <br> 센서 값이 유하지 않으면 65535 | [mm] |

### 코드

```python
from roboid import *

beagle = Beagle()
beagle.start_lidar()

beagle.wait_until_lidar_ready()

# 라이다 센서 값을 얻습니다.
values = beagle.lidar()
print(values)
```
---

<br><br><br><br>


## left_lidar()

라이다 센서의 왼쪽 영역 (인덱스 68부터 112까지) 값들의 평균 값을 반환합니다.

### 반환 값

| Value Range         | Dimension | Description                      |
|---------------------|-----------|----------------------------------|
| 0 ~ 65534           | mm        | 정상적인 센서 값의 평균           |
| 65535               | -         | 센서 값이 유효하지 않음          |

### 코드

```python
from roboid import *

beagle = Beagle()
beagle.start_lidar()

beagle.wait_until_lidar_ready()

# 라이다 센서의 왼쪽 영역 평균 값을 얻습니다.
value = beagle.left_lidar()
print(value)
```

---

<br><br><br><br>


## right_lidar()

라이다 센서의 오른쪽 영역 (인덱스 248부터 292까지) 값들의 평균 값을 반환합니다.

### 반환 값

| Value Range         | Dimension | Description                      |
|---------------------|-----------|----------------------------------|
| 0 ~ 65534           | mm        | 정상적인 센서 값의 평균           |
| 65535               | -         | 센서 값이 유효하지 않음          |

### 코드

```python
from roboid import *

beagle = Beagle()
beagle.start_lidar()

beagle.wait_until_lidar_ready()

# 라이다 센서의 오른쪽 영역 평균 값을 얻습니다.
value = beagle.right_lidar()
print(value)
```



---

<br><br><br><br>

## front_lidar()

라이다 센서의 앞쪽 영역 (인덱스 0부터 22까지와 338부터 359까지) 값들의 평균 값을 반환합니다.

### 반환 값

| Value Range         | Dimension | Description                      |
|---------------------|-----------|----------------------------------|
| 0 ~ 65534           | mm        | 정상적인 센서 값의 평균           |
| 65535               | -         | 센서 값이 유효하지 않음          |

### 코드

```python
from roboid import *

beagle = Beagle()
beagle.start_lidar()

beagle.wait_until_lidar_ready()

# 라이다 센서의 앞쪽 영역 평균 값을 얻습니다.
value = beagle.front_lidar()
print(value)
```

---

<br><br><br><br>





## rear_lidar()

라이다 센서의 뒤쪽 영역 (인덱스 158부터 202까지) 값들의 평균 값을 반환합니다.

### 반환 값

| Value Range         | Dimension | Description                      |
|---------------------|-----------|----------------------------------|
| 0 ~ 65534           | mm        | 정상적인 센서 값의 평균           |
| 65535               | -         | 센서 값이 유효하지 않음          |

### 코드

```python
from roboid import *

beagle = Beagle()
beagle.start_lidar()

beagle.wait_until_lidar_ready()

# 라이다 센서의 뒤쪽 영역 평균 값을 얻습니다.
value = beagle.rear_lidar()
print(value)
```

---

<br><br><br><br>



## left_front_lidar()

라이다 센서의 왼쪽 앞 영역 (인덱스 23부터 67까지) 값들의 평균 값을 반환합니다.

### 반환 값

| Value Range         | Dimension | Description                      |
|---------------------|-----------|----------------------------------|
| 0 ~ 65534           | mm        | 정상적인 센서 값의 평균           |
| 65535               | -         | 센서 값이 유효하지 않음          |

### 코드

```python
from roboid import *

beagle = Beagle()
beagle.start_lidar()

beagle.wait_until_lidar_ready()

# 라이다 센서의 왼쪽 앞 영역 평균 값을 얻습니다.
value = beagle.left_front_lidar()
print(value)
```

---

<br><br><br><br>




## right_front_lidar()

라이다 센서의 오른쪽 앞 영역 (인덱스 293부터 337까지) 값들의 평균 값을 반환합니다.

### 반환 값

| Value Range         | Dimension | Description                      |
|---------------------|-----------|----------------------------------|
| 0 ~ 65534           | mm        | 정상적인 센서 값의 평균           |
| 65535               | -         | 센서 값이 유효하지 않음          |

### 코드

```python
from roboid import *

beagle = Beagle()
beagle.start_lidar()

beagle.wait_until_lidar_ready()

# 라이다 센서의 오른쪽 앞 영역 평균 값을 얻습니다.
value = beagle.right_front_lidar()
print(value)
```

---

<br><br><br><br>


## left_rear_lidar()

라이다 센서의 왼쪽 뒤 영역 (인덱스 113부터 157까지) 값들의 평균 값을 반환합니다.

### 반환 값

| Value Range         | Dimension | Description                      |
|---------------------|-----------|----------------------------------|
| 0 ~ 65534           | mm        | 정상적인 센서 값의 평균           |
| 65535               | -         | 센서 값이 유효하지 않음          |

### 코드

```python
from roboid import *

beagle = Beagle()
beagle.start_lidar()

# 라이다 센서의 왼쪽 뒤 영역 평균 값을 얻습니다.
value = beagle.left_rear_lidar()
print(value)
```

---

<br><br><br><br>







## right_rear_lidar()

라이다 센서의 오른쪽 뒤 영역 (인덱스 203부터 247까지) 값들의 평균 값을 반환합니다.

### 반환 값

| Value Range         | Dimension | Description                      |
|---------------------|-----------|----------------------------------|
| 0 ~ 65534           | mm        | 정상적인 센서 값의 평균           |
| 65535               | -         | 센서 값이 유효하지 않음          |

### 코드

```python
from roboid import *

beagle = Beagle()
beagle.start_lidar()

beagle.wait_until_lidar_ready()

# 라이다 센서의 오른쪽 뒤 영역 평균 값을 얻습니다.
value = beagle.right_rear_lidar()
print(value)
```

---

<br><br><br><br>

---
---

<br><br><br><br>


# 라이다 시각화

## resolution()

라이다 센서의 해상도 값을 반환합니다.<br>
현재는 1도로 고정되어 있습니다.


### 반환 값

| Return | Range | Dimension |
| ------ | ----- | --------- |
| 해상도 값 | (정수, 0 ~ 90, 초기 값: 0) | 도 |

해상도 값 = 1 도


### 코드

```python
from roboid import *

beagle = Beagle()
beagle.start_lidar()

beagle.wait_until_lidar_ready()

# 라이다 센서의 해상도 값을 얻습니다.
value = beagle.resolution()
print(value)
```

---

<br><br><br><br>

## lidar_chart()

라이다 센서 값들을 차트로 보여줍니다.

```python
from roboid import *

beagle = Beagle()
beagle.start_lidar()

beagle.wait_until_lidar_ready()

# 라이다 센서 값들을 차트로 보여줍니다.
beagle.lidar_chart()

# Ctrl+C 으로 종료합니다.
wait(-1)
```

---

<br><br><br><br>

## lidar_mode(mode)

라이다 센서의 모드를 설정합니다. 라이다 센서의 모드를 따로 설정하지 않으면 기본 모드(raw)로 설정되어 있습니다.

### Parameters

| Mode | Description |
| ------ | ----------- | 
| raw    | 센서에서 측정된 데이터 그대로 사용한다 |
| zero      | 센서 중심에서 일정 거리(80mm) 이내의 아주 가까운 거리 값을 0으로 한다 | 
| turnc      | 센서 중심에서 일정 거리(80mm) 이내의 아주 가까운 거리 값을 경계 값(80mm)으로 한다 | 

*대소문자 구분하지 않음*

  

### 코드

```python
from roboid import *

beagle = Beagle()
beagle.lidar_mode('zero')
beagle.start_lidar()
```

---