브리더의 정보를 나타내는 데이터

```ts
{
  id: string,
  name: string,

  // 프로필 이미지
  imageSrc: string,

  // 소개 글
  description: string,

  // 브리더 정보에 표시할 내용.
  // 경력: 12년, 브리딩 수: 150마리 등
  facts: {
    fact: string,
    value: string,
  }[],
}
```