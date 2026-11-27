# Matrix

## Matrix (행렬)의 기본 개념

행렬은 숫자를 행(Row)과 열(Column)로 정리한 구조

*ex 다음은 2행 2열 행렬*

$$
A =
\begin{bmatrix}
1 & 2\\
3 & 4
\end{bmatrix}
$$

- Row(행): 가로 방향
- Column(열): 세로 방향

그리고 그래픽스에서 자주 사용하는 4×4 행렬은 **Identity Matrix(단위 행렬)**

$$
M =
\begin{bmatrix}
1 & 0 & 0 & 0\\
0 & 1 & 0 & 0\\
0 & 0 & 1 & 0\\
0 & 0 & 0 & 1
\end{bmatrix}
$$

### 1. 그래픽스에서 왜 4×4 행렬을 사용할까?

**이동 변환과 원근 투영을 선형 행렬 곱셈 하나로 통합해 다룰 수 있기 때문**

Vector를 배울 때 3D 좌표를 `(x, y, z)`로 표현했는데 그래픽스에서는 좌표를 다음처럼 확장해서 사용

$$
P =
\begin{bmatrix}
x\\
y\\
z\\
1
\end{bmatrix}
$$

이것을 **Homogeneous Coordinates(동차 좌표)** 라 함

### 2. 왜 4번째 값인 `w`를 추가할까?

**가장 중요한 이유는 이동(Translation)을 포함한 여러 변환을 행렬 곱셈 하나의 형태로 통일하기 위해서**

*ex. 3D 좌표를 이동시키려면 다음과 같이 계산하면*

$$
P'=(x+t_x,\ y+t_y,\ z+t_z)
$$

이를 4×4 행렬로 표현하면

$$
T =
\begin{bmatrix}
1 & 0 & 0 & t_x\\
0 & 1 & 0 & t_y\\
0 & 0 & 1 & t_z\\
0 & 0 & 0 & 1
\end{bmatrix}
$$

그리고 좌표에 곱하면 됌

$$
P'=TP
$$

이렇게 하면 이동뿐 아니라 회전과 크기 조절도 같은 행렬 연산 형태로 표현

### 3. DirectX 코드에서는 어떻게 표현할까?

```cpp
#include <DirectXMath.h>

using namespace DirectX;

XMMATRIX matrix = XMMatrixIdentity();
```

`XMMatrixIdentity()` 는 단위 행렬을 생성하는 함수

---

## Translation Matrix (이동 행렬)

Translation Matrix는 **객체를 특정 방향으로 이동시키는 행렬**

$$
T=
\begin{bmatrix}
1&0&0&t_x\\
0&1&0&t_y\\
0&0&1&t_z\\
0&0&0&1
\end{bmatrix}
$$

M 행렬을 통해 좌표를 곱하면

| X축으로 `t` 이동 | Y축으로 `t` 이동 | Z축으로 `t` 이동 |
| :---: | :---: | :---: |
| $M_x=\begin{bmatrix}1&0&0&t\\0&1&0&0\\0&0&1&0\\0&0&0&1\end{bmatrix}$ | $M_y=\begin{bmatrix}1&0&0&0\\0&1&0&t\\0&0&1&0\\0&0&0&1\end{bmatrix}$ | $M_z=\begin{bmatrix}1&0&0&0\\0&1&0&0\\0&0&1&t\\0&0&0&1\end{bmatrix}$ |

### DirectXMath 코드

```cpp
DirectX::XMMATRIX translation =
    DirectX::XMMatrixTranslation(5.0f, 3.0f, 2.0f);
```

이 함수는 지정한 X, Y, Z 이동량을 가진 행렬을 생성

---

## Scale Matrix (크기 변환 행렬)

**Scale Matrix는 X, Y, Z축별로 객체의 크기를 조절**

$$
S=
\begin{bmatrix}
s_x&0&0&0\\
0&s_y&0&0\\
0&0&s_z&0\\
0&0&0&1
\end{bmatrix}
$$

| X축으로 `s` 스케일 | Y축으로 `s` 스케일 | Z축으로 `s` 스케일 |
| :---: | :---: | :---: |
| $S_x=\begin{bmatrix}s&0&0&0\\0&1&0&0\\0&0&1&0\\0&0&0&1\end{bmatrix}$ | $S_y=\begin{bmatrix}1&0&0&0\\0&s&0&0\\0&0&1&0\\0&0&0&1\end{bmatrix}$ | $S_z=\begin{bmatrix}1&0&0&0\\0&1&0&0\\0&0&s&0\\0&0&0&1\end{bmatrix}$ |

### DirectXMath 코드

```cpp
DirectX::XMMATRIX scale =
    DirectX::XMMatrixScaling(2.0f, 3.0f, 1.0f);
```

---

## Rotation Matrix (회전 행렬)

| X축 회전 | Y축 회전 | Z축 회전 |
| :---: | :---: | :---: |
| $R_x=\begin{bmatrix}1&0&0&0\\0&\cos\theta&-\sin\theta&0\\0&\sin\theta&\cos\theta&0\\0&0&0&1\end{bmatrix}$ | $R_y=\begin{bmatrix}\cos\theta&0&\sin\theta&0\\0&1&0&0\\-\sin\theta&0&\cos\theta&0\\0&0&0&1\end{bmatrix}$ | $R_z=\begin{bmatrix}\cos\theta&-\sin\theta&0&0\\\sin\theta&\cos\theta&0&0\\0&0&1&0\\0&0&0&1\end{bmatrix}$ |

### DirectXMath 회전 함수

```cpp
using namespace DirectX;

XMMATRIX rotationX = XMMatrixRotationX(XMConvertToRadians(45.0f));
XMMATRIX rotationY = XMMatrixRotationY(XMConvertToRadians(45.0f));
XMMATRIX rotationZ = XMMatrixRotationZ(XMConvertToRadians(45.0f));
```

`XMConvertToRadians()`를 사용하는 이유는 DirectXMath의 회전 함수가 라디안(Radian)을 입력받기 때문

---



## MVP Matrix

MVP는 세 가지 행렬의 약자

- **M (Model Matrix):** 물체를 월드 공간에 배치
- **V (View Matrix):** 카메라를 기준으로 월드 공간을 변환
- **P (Projection Matrix):** 카메라 공간을 화면에 투영할 수 있는 Clip Space로 변환

<div style="text-align: center;">
<img src="https://jaiverma.github.io/assets/2019-02-24-ac-hack/render.png" alt="Example Image" width="70%">
   <br/> 이미지 출처: https://jaiverma.github.io/blog/ac-hack
</div>

DirectXMath의 Row Vector 방식에서는 다음과 같이 표현

$$
P_{clip}=P_{object}\times M\times V\times P
$$

## Model Matrix

위 세 가지 변환이 Model Matrix의 기본 구성 요소

$$
M_{model}=T \cdot R \cdot S
$$

다만 이 곱셈 순서는 행렬을 어떤 convention으로 사용하고 벡터를 어느 쪽에 곱하는지에 따라 달라짐

현재는 앞서 사용한 열 벡터(Column Vector), 행렬을 왼쪽에서 곱하는 방식을 기준으로 한 순서

이 방식에서는 정점에 **Scale → Rotation → Translation 순서로 적용 됌**

$$
P_{world}=T \cdot R \cdot S \cdot P_{object}
$$

### DirectXMath로 구현

```cpp
using namespace DirectX;

XMMATRIX scale =
    XMMatrixScaling(2.0f, 2.0f, 2.0f);

XMMATRIX rotation =
    XMMatrixRotationY(XMConvertToRadians(45.0f));

XMMATRIX translation =
    XMMatrixTranslation(5.0f, 0.0f, 0.0f);

// Scale → Rotation → Translation
XMMATRIX modelMatrix = scale * rotation * translation;
```

`DirectXMath` 는 **일반적으로 Row Vector 방식으로 행렬을 적용하는 convention을 사용해**

따라서 위 코드에서는 정점이 다음처럼 계산이 됌

$$
P_{world}=P_{object}\cdot S\cdot R\cdot T
$$

앞서 우리가 학습한 Column Vector 방식과 곱셈 방향이 반대

즉, 행렬을 읽는 방향과 곱셈 순서를 혼동하지 않는 주의 필요

---

## View Matrix

**View Matrix는 월드 공간을 카메라 기준으로 변환하는 행렬**

### 1. View Matrix가 필요한 이유

- 카메라 위치: `(10, 0, 0)`
- 카메라가 바라보는 방향: +Z
- 물체의 월드 위치: (10, 0, 10)

<div style="text-align: center;">
<img src="https://ronniej.sfuhost.com/wp-content/uploads/2026/06/view-matrix-camera-world-space-explanation-directx-game-math.jpg" alt="Example Image" width="80%">
   <br/> 이미지 출처: https://ronniej.sfuhost.com/view-matrix-in-game-development/view-matrix-camera-world-space-explanation-directx-game-math/
</div>

카메라가 움직이는 대신 세상을 반대로 이동시켜도 상대적 위치 관계는 같으므로 화면에 보이는 결과는 동일

- **카메라가 이동하면 물체의 월드 좌표가 바뀌는 게 아니라, 카메라를 기준으로 바라본 물체의 좌표가 바뀌는 것**

- **카메라를 움직이는 대신 월드 전체를 반대 방향으로 변환한다고 생각하면 이해하기 쉽다는 것**

### 2. View Matrix는 어떻게 만들어질까?

<div style="text-align: center;">
<img src="https://cs1230.graphics/labs/lab3/cameraAxes.png" alt="Example Image" width="80%">
   <br/> 이미지 출처: https://cs1230.graphics/labs/lab3/\#camera-view-matrix
</div>

- **Right:** 카메라의 오른쪽 방향
- **Up:** 카메라의 위쪽 방향
- **Forward:** 카메라가 바라보는 방향

**DirectX의 왼손 좌표계에서는 일반적으로 카메라가 바라보는 방향을 +Z로 설정**

세 방향 벡터와 카메라 위치를 사용해서 View Matrix를 구성할 수 있음

카메라의 위치를 $E$, 바라보는 목표 지점을 $T$, 월드의 위쪽 방향을 $WorldUp$ 이라고 하면

#### Forward 벡터

$$
Forward=Normalize(T-E)
$$

카메라 위치에서 목표 지점으로 향하는 방향

#### Right 벡터

$$
Right=Normalize(WorldUp\times Forward)
$$

카메라의 오른쪽 방향을 계산

#### Up 벡터

$$
Up=Forward\times Right
$$

카메라의 위쪽 방향을 계산

### 3. DirectXMath에서는?

```cpp
XMVECTOR eye = XMVectorSet(
    3.0f, 0.0f, 0.0f, 1.0f
);

XMVECTOR target = XMVectorSet(
    3.0f, 0.0f, 1.0f, 1.0f
);

XMVECTOR up = XMVectorSet(
    0.0f, 1.0f, 0.0f, 0.0f
);

XMMATRIX viewMatrix = XMMatrixLookAtLH(eye, target, up);
```
- eye: 카메라 위치
- target: 카메라가 바라보는 목표 위치
- up: 카메라의 위쪽 기준 방향
- LH: Left-Handed 좌표계

*cf. `Forward` 와 `Right` 가 불필요한 것이 아니라, `XMMatrixLookAtLH`가 `eye`와 `target`으로부터 대신 구해 주는 것*

`XMMatrixLookAtLH`은 카메라의 위치와 방향을 기반으로 World Space를 View Space로 변환하는 행렬을 만들어줌 

**View Matrix는 카메라 자체의 월드 위치를 표현하는 행렬이 아니라, 카메라 기준으로 월드 좌표를 변환하는 행렬**

---

## Projection Matrix — 3D 공간을 화면에 투영하기

View Matrix가 카메라 기준 좌표를 만드는 역할이라면, **Projection Matrix는 그 좌표를 화면에 표현하기 위한 투영을 담당**

### 1. Perspective Projection

현실에서 물체를 바라보면 다음과 같은 특징이 있음

- 가까운 물체는 크게 보인다.
- 먼 물체는 작게 보인다.
- 평행한 선도 멀리 갈수록 한 점으로 모이는 것처럼 보인다.

이것이 원근감(Perspective)인데

<div style="text-align: center;">
<img src="https://sungcheol-kim.gitbook.io/tech/~gitbook/image?url=https%3A%2F%2F1342417599-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-legacy-files%2Fo%2Fassets%252F-LYv3ZitxP_28EBChbiF%252F-LajeF_cpTfSzog99Grg%252F-LajfgH_2yKcgaakxE53%252Ftut_gluperspective.jpg%3Falt%3Dmedia%26token%3D4b3e1b9c-6397-4083-96ee-02b360a99218&width=768&dpr=2&quality=100&sign=7b55eef3b2d8d13bb09f919674ffc8be&sv=3" alt="Example Image" width="80%">
   <br/> 이미지 출처: https://sungcheol-kim.gitbook
</div>

이를 컴퓨터 그래픽스에서는 **Perspective Projection(원근 투영)** 으로 구현

카메라를 기준으로 일정한 **시야각(FOV)** 을 가지는 공간을 만들고 이 공간을 Frustum이라고 부름

- Near Plane: 가까운 쪽의 경계
- Far Plane: 먼 쪽의 경계
- Left / Right Plane: 좌우 경계
- Top / Bottom Plane: 상하 경계

### 2. FOV와 Aspect Ratio

Projection Matrix를 구성할 때 중요한  두 가지 값

<div style="text-align: center;">
<img src="https://image3.slideserve.com/6602517/setting-up-a-perspective-projection-cont2-l.jpg" alt="Example Image" width="80%">
   <br/> 이미지 출처: https://www.slideserve.com/haley-blair/new-lecture-and-lab-information
</div>

#### FOV (Field of View)

카메라가 얼마나 넓은 영역을 바라볼지 결정해
- FOV가 작으면: 좁은 영역을 확대해서 보는 느낌
- FOV가 크면: 넓은 영역을 바라보는 느낌

#### Aspect Ratio

화면의 가로와 세로 비율

$$
AspectRatio=\frac{Width}{Height}
$$

ex 1920×1080 해상도라면:

$$
AspectRatio=\frac{1920}{1080}\approx1.777
$$

이 값이 필요한 이유는 화면 비율에 맞게 투영 영역을 조절해야 물체가 가로 또는 세로로 왜곡되지 않기 때문

### 3. Near Plane과 Far Plane

<div style="text-align: center;">
<img src="https://mobie.github.io/tutorials/tutorial_images/bvv/bvv_frustum.png" alt="Example Image" width="80%">
   <br/> 이미지 출처: https://mobie.github.io/tutorials/bigvolumeviewer.html
</div>

이 두 값은 카메라의 깊이 범위를 결정

```cpp
XMMATRIX projectionMatrix =
    XMMatrixPerspectiveFovLH(
        XMConvertToRadians(60.0f),
        16.0f / 9.0f,
        0.1f,
        1000.0f
    );
```
- Near Plane: 0.1
- Far Plane: 1000

카메라로부터 너무 가까운 영역과 너무 먼 영역은 투영 및 클리핑 과정에서 화면에 표시되지 않도록 처리

### 4. Perspective Divide는 왜 필요할까?

이 부분이 Projection Matrix를 이해할 때 가장 중요한 내용

Projection Matrix를 통과한 정점은 Clip Space에 위치하게 되는데

이때 좌표는 일반적인 `(x, y, z)`가 아니라 `(x, y, z, w) `형태

이후 Perspective Divide를 수행

$$
x_{ndc}=\frac{x_{clip}}{w_{clip}} \\

y_{ndc}=\frac{y_{clip}}{w_{clip}} \\

z_{ndc}=\frac{z_{clip}}{w_{clip}}
$$

왜 나눠야 할까? -> **바로 원근감이 나타나도록 하기 위해서**

동일한 크기의 물체라도 카메라에서 멀리 있을수록 Clip Space의 $w$ 값이 커지고,

Perspective Divide 이후 화면에서 차지하는 크기가 작아지는 효과가 발생

<div style="text-align: center;">
<img src="https://image.slideserve.com/1030749/homogeneous-visualization-l.jpg" alt="Example Image" width="80%">
   <br/> 이미지 출처: https://www.slideserve.com/cirila/the-graphics-pipeline-projective-transformations-powerpoint-ppt-presentation
</div>

Perspective Divide 이후에는 NDC(Normalized Device Coordinates)가 만들어짐

| 축 | NDC 범위 |
| :--- | :--- |
| **X** | `-1 ~ 1` |
| **Y** | `-1 ~ 1` |
| **Z** | `0 ~ 1` |

이후 Viewport Transform을 통해 실제 화면 픽셀 좌표로 변환이 됌

---

## View Matrix도 Model Matrix처럼 역순으로 적용할까 in DX

Model Matrix는 DirectXMath의 Row Vector 방식에서는 다음과 같음

$$
M=S\times R\times T \\
P_{world}=P_{object}\times S\times R\times T
$$

그렇다면 View Matrix는 ?

카메라가 월드 공간에서 다음과 같이 변환되었다고 가정해 보면

$$
C=T\times R
$$

- *$C$는 카메라의 월드 변환을 나타내는 행렬*

카메라 기준 좌표를 구하려면 카메라의 변환을 역으로 적용하면

$$
V=C^{-1} \\
V=(T\times R)^{-1} \\

V=R^{-1}\times T^{-1}
$$

카메라의 월드 변환을 역순으로 되돌리는 것

**Model Matrix**

```
Object Space → Scale → Rotation → Translation → World Space
```

**View Matrix**

```
World Space → 카메라 Translation 역변환 → 카메라 Rotation 역변환 → View Space
```

---

## DirectXMath와 HLSL 사이의 행렬 전치

**DirectXMath는 일반적으로 Row Vector 방식으로 행렬을 사용하고, HLSL의 기본 행렬 저장 방식은 Column-major**

- Row Vector / Column Vector: 행렬과 벡터의 곱셈 방향에 관한 개념

- Row-major / Column-major: 행렬 원소를 메모리에 저장하는 방식에 관한 개념

### 1. DirectXMath에서 행렬 생성

```cpp
XMMATRIX model = XMMatrixScaling(2, 2, 2)
               * XMMatrixRotationY(XMConvertToRadians(45))
               * XMMatrixTranslation(5, 0, 0);
```

DirectXMath에서는 다음처럼 계산 하는데

$$
P'=P\times M
$$

### 2. HLSL에서 행렬 사용

```cpp
float4 worldPosition =
    mul(float4(position, 1.0f), gModel);
```

이것도 Row Vector 방식

그렇다면 C++에서 생성한 행렬을 그대로 HLSL에 전달하면 될까?

기본적인 설정에서는 전치 처리가 필요할 수 있음

- *ex HLSL의 기본 column_major 행렬에 DirectXMath 행렬 데이터를 그대로 복사하면, 메모리 배치가 의도한 행렬 해석과 달라질 수 있음*

### 방법 1: C++에서 Transpose

```cpp
XMMATRIX transposedModel = XMMatrixTranspose(model);
```

**전치한 행렬을 상수 버퍼에 전달하고 HLSL에서는 Row Vector 방식 사용할수 있음**

### 방법 2: HLSL에서 row_major 지정

```cpp
cbuffer ObjectData : register(b0)
{
    row_major float4x4 gModel;
};
```

HLSL에서 행렬을 Row-major 방식으로 해석하도록 지정할 수 있음

---

## ref

- [ronniej - 게임 엔진 프레임워크](https://ronniej.sfuhost.com/view-matrix-in-game-development/view-matrix-camera-world-space-explanation-directx-game-math/)

- [tistory - openmynotepad:뷰 변환 ( View Transformation, Camera Transformation )](https://openmynotepad.tistory.com/101)

- [cs1230 - Lab 3: Transforms and Parsing](https://cs1230.graphics/labs/lab3/)

- [slideserve - Computer Graphics Lecture: Perspective Projections](https://www.slideserve.com/haley-blair/new-lecture-and-lab-information)

- [github - mobie](https://mobie.github.io/tutorials/bigvolumeviewer.html)

- [slideserve - The Graphics Pipeline: Projective Transformations](https://www.slideserve.com/cirila/the-graphics-pipeline-projective-transformations-powerpoint-ppt-presentation?)