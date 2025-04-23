파충류 한 개체를 나타내는 데이터

# EntityData
```ts
{
  // 해당 개체의 고유 식별 번호
  id: string,

  // 개체의 이름
  name: string,

  // 개체의 종
  species: string,

  // 개체의 성별. 다음 값 중 하나
  // "MALE": 수컷
  // "FEMALE": 암컷
  // "UNKNOWN": 미정 (너무 어릴 경우)
  gender: string,

  // 해당 개체에 대한 설명
  description: string,

  // 개체의 대표 이미지
  imageSrc: string,

  // 개체의 상세 정보. 필요한 부분만 생성.
  details?: EntityDetails,
}
```

# EntityDetails
```ts
{
  // 크기: 밀리미터 단위로 반환 (180 = 18cm)
  size?: {
    minMm: number,
    maxMm: number,
  },
  
  // 수명: 일 단위로 반환 (365 = 1년)
  lifespan?: {
    minDays: number,
    maxDays: number,
  },

  // 서식지 (열대, 교목성 등)
  habitat?: string[],

  // 환경 온도
  temperature?: {
    minCelcius: number,
    maxCelcius: number,
  },

  // 환경 습도
  humidity?: {
    // 0 ~ 100 사이의 값 (80 = 80%)
    min: number,
    max: number,
  },

  // 가격 범위
  price?: {
    minWon: number,
    maxWon: number,
  },

  // 사육 난이도: 1 ~ 5
  difficulty?: number,
}
```