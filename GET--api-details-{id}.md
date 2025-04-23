개체에 대한 자세한 정보를 제공하기 위한 API.

# 요청
* `id`: string
  - 쿼리 파라미터로 전달
  - 개체의 고유 식별 번호

# 응답 (상태코드별)
* `401`: `id`가 전달되지 않았을 때
* `404`: `id`에 대응하는 개체가 없을 때
* `200`
```ts
{
  // 모든 EntityDetails가 생성된 개체 정보
  entity: EntityData,

  // 배너에 표시할 이미지 리스트
  bannerImages: string[],

  // 브리더 정보
  breeder: BreederData,

  // 가계도 (최상위 개체 기준)
  familyTree: FamilyMemberData,
}
```

## 데이터 타입 링크
* [EntityData](https://github.com/DeveloperDungeon/reptile-world/wiki/EntityData)
* [BreederData](https://github.com/DeveloperDungeon/reptile-world/wiki/BreederData)
* [FamilyMemberData](https://github.com/DeveloperDungeon/reptile-world/wiki/FamilyMemberData)

## 가계도 생성 시
가계도에 포함되어 있는 개체 중 최상위 개체 기준으로 반환

![스크린샷 2025-04-23 111331](https://github.com/user-attachments/assets/a3038bb9-7041-4a83-9c3f-344353ece385)

형제의 짝짓기는 관심 없음

![아트보드 1](https://github.com/user-attachments/assets/7a1a8353-63e3-455a-a02e-17e2624dffa3)
