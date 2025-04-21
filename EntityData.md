파충류 한 개체를 나타내는 데이터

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
}
```