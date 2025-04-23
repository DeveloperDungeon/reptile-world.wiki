파충류 한 개체를 나타내는 데이터 타입.

```ts
EntityData & { 
  // 짝짓기 상대들 리스트
  mates?: {
    // 짝짓기 상대
    mate: FamilyMemberData,
    // 해당 상대와 생산한 후손 리스트
    children?: FamilyMemberData[],
  }[],
}
```

## 데이터 타입 링크
* [EntityData](https://github.com/DeveloperDungeon/reptile-world/wiki/EntityData)