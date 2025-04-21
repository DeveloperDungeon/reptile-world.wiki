파충류 한 개체를 나타내는 데이터 타입.

```
{
  // 해당 개체의 고유 식별 번호
  id: string,

  // 개체의 이름
  name: string,

  // 개체의 성별. 다음 값 중 하나
  // "MALE": 수컷
  // "FEMALE": 암컷
  // "UNKNOWN": 미정 (너무 어릴 경우)
  gender: string,

  // 개체의 대표 이미지 (가계도, 검색 페이지 등에서 사용)
  imageSrc: string,
  
  // 짝짓기 상대들 리스트
  mates: {
    // 짝짓기 상대
    mate: FamilyMemberData,
    // 해당 상대와 생산한 후손 리스트
    children?: FamilyMemberData[],
  }[],
}
```