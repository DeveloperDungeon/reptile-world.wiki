개체에 대한 자세한 정보를 제공하기 위한 API.

# 요청
* `id`: string
  - 쿼리 파라미터로 전달
  - 개체의 고유 식별 번호

# 응답 (상태코드별)
* `401`: `id`가 전달되지 않았을 때
* `404`: `id`에 대응하는 개체가 없을 때
* `200`
```json
{
  entity: {
    id: string,
    name: string,
    species: string,
    gender: string,

    // 배너에 표시할 이미지 리스트
    bannerImages: string[],

    // 브리더 정보
    breeder: {
      id: string,
      name: string,
      description: string,

      // 브리더 정보에 표시할 내용.
      // 경력: 12년, 브리딩 수: 150마리 등
      facts: {
        fact: string,
        value: string,
      }[],
    },

    stats: {
      // 크기: 밀리미터 단위로 반환 (180 = 18cm)
      size: {
        minMm: number,
        maxMm: number,
      },

      // 수명: 일 단위로 반환 (365 = 1년)
      lifespan: {
        minDays: number,
        maxDays: number,
      },

      // 서식지 (열대, 교목성 등)
      habitat: string[],

      // 환경 온도
      temperature: {
        minCelcius: number,
        maxCelcius: number,
      },

      // 환경 습도
      humidity: {
        // 0 ~ 1 사이의 값 (0.8 = 80%)
        min: number,
        max: number,
      },

      // 가격 범위
      price: {
        minWon: number,
        maxWon: number,
      },

      // 사육 난이도: 1 ~ 5
      difficulty: number,
    },
  },
}
```
