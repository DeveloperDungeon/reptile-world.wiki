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