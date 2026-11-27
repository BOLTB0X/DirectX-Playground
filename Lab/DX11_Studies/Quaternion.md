# 쿼터니언 (Quaternion)

쿼터니언은 3D 공간에서 회전을 표현하는 수학적 방법

일반적으로 3D 회전을 표현하는 2가지 방법

- Euler Angle (오일러 각)
- Quaternion (쿼터니언)

쿼터니언은 4개의 성분으로 구성

$$
Q=(x,y,z,w)
$$

- $x$, $y$, $z$: 회전축과 관련된 성분
- $w$: 회전 각도와 관련된 성분

정확히는 회전축과 회전 각도를 이용해 다음과 같이 표현

<div style="text-align: center;">
<img src="https://www.euclideanspace.com/maths/algebra/realNormedAlgebra/quaternions/geometric/axisAngle/axisAngle2.png" alt="Example Image" width="80%">
   <br/> 이미지 출처: https://www.euclideanspace.com/maths/algebra/realNormedAlgebra/quaternions/notations/scalarAndVector
</div>


$$
Q=
\left(
u_x\sin\frac{\theta}{2},
u_y\sin\frac{\theta}{2},
u_z\sin\frac{\theta}{2},
\cos\frac{\theta}{2}
\right)
$$

여기서 $\vec{u}$는 정규화된 회전축이고, $\theta$는 회전 각도

**핵심은 하나의 회전축과 회전 각도를 기반으로 3D 회전을 표현한다는 것**

## Euler Angle과 Quaternion의 차이

Euler Angle은 $X$, $Y$, $Z$ 각 축을 기준으로 회전량을 표현하는 방식

*ex. 다음과 같이 표현할 수 있음*

$$
Rotation=(30^\circ,45^\circ,90^\circ)
$$

<div style="text-align: center;">
<img src="https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.amazonaws.com%2F0%2F254442%2Ff04a3a55-9991-364d-0201-b98a344f0a67.png?ixlib=rb-4.1.1&auto=format&gif-q=60&q=75&w=1400&fit=max&s=b3e77cf24daa3fa15691f884155f3022" alt="Example Image" width="80%">
   <br/> 이미지 출처: https://qiita.com/srs/items/6044686a2a734f7c4c50 <br/>

   각 축을 기준으로 회전한 각도를 나타내는 것
</div>

이와 다르게, Quaternion은 하나의 회전축과 회전 각도를 이용해 회전을 표현

| 구분 | Euler Angle | Quaternion |
| :--- | :--- | :--- |
| 표현 | $X$, $Y$, $Z$ 회전 각도 | $x$, $y$, $z$, $w$ |
| 성분 수 | 3개 | 4개 |
| 직관성 | 사람이 이해하기 쉬움 | 상대적으로 어려움 |
| 회전 보간 | 주의할 점이 있음 | Slerp 활용 가능 |
| 짐벌락 | 발생 가능 | 표현 자체에서는 회피 가능 |

*cf. Euler Angle은 사람이 회전을 이해하기 쉽고, Quaternion은 컴퓨터에서 3D 회전을 안정적으로 다루는 데 유리*

### 짐벌락 (Gimbal Lock)

**짐벌락은 Euler Angle을 사용하는 회전 시스템에서 특정 각도에 도달했을 때 두 회전축이 같은 방향으로 겹치면서 회전 자유도 하나를 잃는 현상**

*ex $XYZ$ 회전에서 $Y$축을 90도 회전시키면 $X$축과 $Z$축의 회전축이 겹치는 상황이 발생할 수 있음*

<div style="text-align: center;">
<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdna%2FbWPYXC%2FbtqV2VQi3rD%2FAAAAAAAAAAAAAAAAAAAAADR9Kz9uH1alKYBNxC5a78aBMyz8AP7qtVXuF3qB_f45%2Fimg.png%3Fcredential%3DyqXZFxpELC7KVnFOS48ylbz2pIh7yKj8%26expires%3D1796050799%26allow_ip%3D%26allow_referer%3D%26signature%3DHaHf%252BHa3ziIXkNXpKwrGcJqwQPY%253D" alt="Example Image" width="80%">
   <br/> 이미지 출처: https://pasus.tistory.com/85
</div>

이때 원래 독립적으로 제어할 수 있었던 두 회전축이 같은 방향을 가리키게 됌

- 그 결과 원하는 방향으로 회전을 제어하기 어려워지는 문제가 발생

Quaternion은 회전을 회전축과 각도로 표현하므로 이러한 Euler Angle의 축 정렬 문제를 피할 수 있음

- 주의할 점은 Quaternion도 회전 보간이나 회전 표현에서 다른 주의사항이 있다는 것이므로 모든 회전 문제가 사라지는 것은 아님

### Slerp (Spherical Linear Interpolation)

**Slerp는 두 Quaternion 사이의 회전을 부드럽게 보간하는 방법**

예를 들어 캐릭터가 현재 바라보는 방향에서 목표 방향으로 회전한다고 생각해 보면

<div style="text-align: center;">
<img src="https://mdpi-res.com/sensors/sensors-15-19302/article_deploy/html/images/sensors-15-19302-g004-1024.png" alt="Example Image" width="80%">
   <br/> 이미지 출처: https://www.mdpi.com/1424-8220/15/8/19302
</div>

현재 회전을 $Q_0$, 목표 회전을 $Q_1$이라고 하면,

$$
Q(t)=Slerp(Q_0,Q_1,t)
$$

여기서 t는 보간 비율

| t | 의미 |
| :--- | :--- |
| 0 | 현재 회전 |
| 0.5 | 중간 회전 |
| 1 | 목표 회전 |

Slerp는 단순히 각 성분을 선형 보간하는 것이 아니라, 단위 쿼터니언 구면 위에서 회전을 보간

1. **DirectX 12 (DirectXMath):** DirectXMath에서는 `XMQuaternionSlerp()`를 제공

    ```cpp
    #include <DirectXMath.h>
    using namespace DirectX;

    XMVECTOR startRotation = XMQuaternionIdentity();

    XMVECTOR targetRotation = XMQuaternionRotationAxis(
        XMVectorSet(0, 1, 0, 0),
        XMConvertToRadians(90.0f)
    );

    // 회전 보간 비율
    float t = 0.5f;

    // Quaternion Slerp
    XMVECTOR result = XMQuaternionSlerp(
        startRotation,
        targetRotation,
        t
    );
    ```

    | 함수 | 역할 |
    | :--- | :--- |
    | `XMQuaternionIdentity()` | 회전이 없는 기본 Quaternion |
    | `XMQuaternionRotationAxis()` | 특정 축을 기준으로 회전 생성 |
    | `XMConvertToRadians()` | 각도를 라디안으로 변환 |
    | `XMQuaternionSlerp()` | 두 Quaternion 사이의 구면 보간 |

    *cf. `XMVECTOR`는 SIMD 연산을 위한 자료형이고, Quaternion을 표현할 때도 사용*

2. HLSL: Quaternion Slerp 내장 함수가 없어. 필요한 경우 직접 구현해서 사용함

    ```cpp
    float4 QuaternionSlerp(float4 q0, float4 q1, float t) {
        // 두 Quaternion의 내적
        float dotValue = dot(q0, q1);

        // 가장 짧은 회전 경로 선택
        if (dotValue < 0.0f)
        {
            q1 = -q1;
            dotValue = -dotValue;
        }

        // 두 회전이 매우 가까우면 Lerp 사용
        if (dotValue > 0.9995f)
        {
            return normalize(lerp(q0, q1, t));
        }

        float theta = acos(dotValue);
        float sinTheta = sin(theta);

        float weight0 = sin((1.0f - t) * theta) / sinTheta;
        float weight1 = sin(t * theta) / sinTheta;

        return q0 * weight0 + q1 * weight1;
    }
    ```

    - `dot()` : 두 Quaternion의 방향 관계를 계산
    - `acos()` : 두 회전 사이의 각도를 계산
    - `sin()` : 구면 보간에 필요한 가중치를 계산

3. DirectX와 HLSL 비교

    | 구분 | DirectXMath | HLSL |
    | :--- | :--- | :--- |
    | 자료형 | `XMVECTOR` | `float4` |
    | 내적 | `XMQuaternionDot` | `dot` |
    | 정규화 | `XMQuaternionNormalize` | `normalize` |
    | Slerp | `XMQuaternionSlerp` | 직접 구현 |
    | 실행 위치 | CPU | GPU |

---


## 참고

- [euclideanspace: Maths - Quaternion Notations - As a Scalar and Vector](https://www.euclideanspace.com/maths/algebra/realNormedAlgebra/quaternions/notations/scalarAndVector)

- [qiita 이미지 참고](https://qiita.com/srs/items/6044686a2a734f7c4c50)

- [tistory - Deep Campus:항공우주/동역학](https://pasus.tistory.com/85)

- [공식문서 - XMQuaternionSlerp 함수(directxmath.h)](https://learn.microsoft.com/ko-kr/windows/win32/api/directxmath/nf-directxmath-xmquaternionslerp)