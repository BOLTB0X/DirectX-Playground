# Rendering Pipeline (Basic)

**렌더링 파이프라인은 3D 공간에 존재하는 물체를 2D 화면에 출력하기까지의 처리 과정**

*ex 게임에서 3D 캐릭터를 화면에 출력한다고 생각해 보면,* *캐릭터의 정점 데이터와 카메라 정보, 재질, 조명 등의 정보를 이용해 최종 픽셀을 만들어 내는 것*

<p align="center">
   
   <img src="https://camo.githubusercontent.com/518a7d14f305139d126ca2d7ad94886c257fc11d80a3f102d12901e359ab16f5/68747470733a2f2f696d67323032342e636e626c6f67732e636f6d2f626c6f672f313734303039332f3230323430332f313734303039332d32303234303332313130323635383531372d313836363134303532382e706e67" alt="Example Image" width="90%"> 
   <br/> 이미지 출처: https://www.cnblogs.com/code-fun/p/18086633
  
</p>

기본적인 흐름은 다음과 같음

<p align="center">
   <img src="https://github.com/BOLTB0X/DirectX-Playground/blob/main/DemoGIF/RenderingPipeline.png?raw=true" alt="Example Image" width="90%">
   <br/> AI 생성 이미지
</p>

*실제 GPU 파이프라인에는 Input Assembler, Tessellation, Geometry Shader, Output Merger 등 더 많은 단계가 있지만 이번에는 기본 흐름에 집중*

## CPU와 GPU의 역할

| 구분 | CPU | GPU |
| :--- | :--- | :--- |
| 주요 역할 | 작업 준비 및 명령 전달 | 그래픽 연산 및 렌더링 |
| 대표 작업 | 게임 로직, 물리, 렌더링 명령 생성 | 정점 처리, 픽셀 처리 |
| 처리 방식 | 범용적인 연산 | 대량의 병렬 연산 |

게임에서 CPU와 GPU는 대략 다음과 같이 협력

<p align="center">
   <img src="https://thumb.wikimedia.org/wikipedia/commons/thumb/e/e6/Division_of_labor_cpu_and_gpu.svg/1920px-Division_of_labor_cpu_and_gpu.svg.png?utm_source=commons.wikimedia.org&utm_campaign=index&utm_content=thumbnail&_=20160707165529" alt="Example Image" width="90%">
   <br/> 이미지 출처: https://commons.wikimedia.org/wiki/File%3ADivision_of_labor_cpu_and_gpu.svg
</p>

```
[CPU: 프레임 준비]
게임 로직 및 씬 업데이트
  → 보일 오브젝트 선별 (CPU 컬링)
  → 리소스·PSO·Root Signature 준비
  → Command List에 렌더링 명령 기록
  → Command Queue에 Command List 제출
```

```
[GPU: 명령 실행 및 렌더링]
정점·인덱스 데이터 읽기 (Input Assembler)
  → Vertex Shader
  → Rasterizer (프래그먼트 생성 및 보간)
  → Pixel Shader
  → Output Merger (Depth/Stencil 및 Blending)
  → Render Target에 결과 기록
  → Present로 화면에 표시
```

**중요한 점은 CPU가 화면의 모든 픽셀을 직접 계산하는 것이 아니라, GPU가 처리할 작업을 준비하고 전달한다는 것**

### in DirectX 12

- `ID3D12Device`: GPU 리소스 및 객체 생성
- `ID3D12GraphicsCommandList:` GPU에서 실행할 명령 기록
- `ID3D12CommandQueue`: 명령 제출 및 실행 관리

즉, CPU가 GPU에 작업을 전달하기 위한 구조

---

## Vertex Shader와 Pixel Shader

| 구분 | Vertex Shader | Pixel Shader |
| :--- | :--- | :--- |
| 처리 대상 | 정점 | Fragment |
| 주요 역할 | 좌표 변환 | 색상 계산 |
| 대표 입력 | `POSITION`, `NORMAL`, `UV` | 보간된 정점 데이터 |
| 대표 출력 | `SV_POSITION` | `SV_TARGET` |

### Vertex Shader

> 꼭짓점 셰이더 단계는 하나의 꼭짓점을 입력으로 사용하고 하나의 꼭짓점을 출력

- 정점의 좌표 변환
- 정점 데이터 전달
- 필요에 따른 정점 단위 연산

모델의 정점은 Local Space에 존재할 수 있음

<p align="center">
   <img src="https://miro.medium.com/v2/resize:fit:1400/format:webp/0*q9Hk3AEEDnOYG8PJ.png" alt="Example Image" width="90%">
   <br/> 이미지 출처: https://developer.unigine.com/en/docs/2.15/code/fundamentals/matrices/
</p>

**이를 Model, View, Projection 변환을 거쳐 Clip Space로 변환하는 작업이 Vertex Shader에서 이루어짐**

```cpp
// HLSL ex
struct VSInput
{
    float3 position : POSITION;
};

struct VSOutput
{
    float4 position : SV_POSITION;
};

VSOutput VSMain(VSInput input)
{
    VSOutput output;

    output.position = mul(
        float4(input.position, 1.0f),
        MVP
    );

    return output;
}
```

여기서 `SV_POSITION`은 파이프라인에서 정점의 Clip Space 위치를 나타내는 시스템 값

### Pixel Shader (PS)

Rasterization을 통해 생성된 Fragment를 입력으로 받아 픽셀 색상을 계산하는 Shader

- Texture Sampling
- 조명 계산
- 재질에 따른 색상 계산
- 최종 색상 출력

<p align="center">
   <img src="https://miro.medium.com/v2/resize:fit:1400/format:webp/1*dH87YnXhSpOjteyp3RDMng.png" alt="Example Image" width="90%">
   <br/> 이미지 출처: https://miro.medium.com/v2/resize:fit:1400
</p>

```cpp
// 이 코드는 빨간색을 출력하는 간단한 Pixel Shader
float4 PSMain() : SV_TARGET
{
    return float4(1, 0, 0, 1);
}
```

`SV_TARGET`은 픽셀 Shader의 출력 색상이 렌더 타깃으로 전달된다는 의미

---

## Depth Test, Blending, Culling

> GPU가 실제로 화면에 출력하는 과정

### Depth Test (깊이 테스트)

**Depth Test는 새로운 Fragment가 기존에 기록된 픽셀보다 카메라에 가까운지 판단하는 과정**

<p align="center">
   <img src="https://images.contentful.com/lpm57et4ut1g/55wP7Nrlm0WoY8qCcMmQYY/405e4f32e5ecce2d3a5b83e8e40b1beb/2016June14_CPU-GPU_CPU-DSP_TA_12.jpg" alt="Example Image" width="90%">
   <br/> 이미지 출처: https://www.ednchina.com/news/201606141002.html
</p>

- A 물체의 깊이: 0.3
- B 물체의 깊이: 0.7

일반적인 Depth 설정에서 작은 값이 더 가까운 경우라면 A가 앞에 있으므로 B는 가려져야 함

- **GPU는 Depth Buffer에 깊이 정보를 저장하고 비교**

즉 카메라에서 더 가까운 Fragment가 화면에 보이도록 처리하는 기술

---

### Blending (블렌딩)

Blending은 새롭게 출력하려는 색상과 기존 Render Target의 색상을 혼합하는 기능

<p align="center">
<img src="https://layerfusion.github.io/static/images/transparent.png" alt="Example Image" width="90%">
   <br/> 이미지 출처: https://layerfusion.github.io/
</p>

ex 투명도 50%인 빨간색을 기존 파란색 위에 출력한다고 생각해 보면

일반적인 Alpha Blending 공식은 다음과 같음

$$
C_{out}=\alpha C_{src}+(1-\alpha)C_{dst}
$$

- $C_{src}$: 새롭게 출력할 색상
- $C_{dst}$: 기존 화면 색상
- $alpha$: 투명도

**두 색상을 정해진 비율로 혼합하는 기능**

---

### Culling (컬링)

Culling은 렌더링할 필요가 없는 대상을 제외하는 작업을 의미

---

### Draw Call

**Draw Call은 CPU가 GPU에 렌더링 작업을 요청하는 명령**

```cpp
commandList->DrawInstanced(
    3,  // VertexCountPerInstance
    1,  // InstanceCount
    0,  // StartVertexLocation
    0   // StartInstanceLocation
);
```

Draw Call 자체가 GPU에서 실제 렌더링을 수행하는 코드가 아님

**CPU가 GPU에 작업을 제출하는 명령**

또한 Draw Call이 많아지면 CPU의 명령 준비 및 제출 비용이 증가할 수 있음

## 참고

- [공식문서 - 렌더링 파이프라인](https://learn.microsoft.com/ko-kr/windows-hardware/drivers/display/rendering-pipeline)

- [wikipedia - 그래픽스 파이프라인](https://ko.wikipedia.org/wiki/%EA%B7%B8%EB%9E%98%ED%94%BD%EC%8A%A4_%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8)

- [cnblogs 이미지 참고](https://www.cnblogs.com/code-fun/p/18086633)

- [tistory - steadycodist: 렌더링파이프라인](https://steadycodist.tistory.com/entry/%EB%A9%B4%EC%A0%91-%EC%A4%80%EB%B9%84Graphics-%EB%A0%8C%EB%8D%94%EB%A7%81-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8Rendering-Pipeline)
