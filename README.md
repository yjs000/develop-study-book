# 개발 공부 노트

공부한 내용을 Markdown으로 정리해 공유하는 자료실입니다.
아래 목차에서 자료를 선택하면 GitHub에서 바로 읽을 수 있습니다.

## 자료 목차

아직 등록된 자료가 없습니다. 자료를 올린 뒤 여기에 링크를 추가합니다.

<!-- 자료를 등록하면 위 문장을 지우고 다음 형식으로 링크를 추가합니다.
- [자료 제목](notes/파일명.md)
-->

## 폴더 구조

```text
README.md    자료 목차와 등록 안내
notes/       공부 자료 (.md)
assets/      자료에서 사용하는 이미지
templates/   선택해서 사용할 노트 양식
```

## 자료 추가하기

1. `notes/`에서 **Add file → Upload files**로 MD 파일을 올립니다.
2. 이미지가 있다면 `assets/`에 올립니다.
3. 이 README의 자료 목차에 링크 한 줄을 추가합니다.

이미 작성한 MD는 그대로 올리면 됩니다. 새로 작성할 때는 [노트 템플릿](templates/study-note.md)을 복사해서 사용할 수 있습니다. 양식을 따를 필요는 없습니다.

목차 링크 예시:

```markdown
- [자료 제목](notes/example.md)
```

`notes/`의 MD에서 이미지를 넣는 예시:

```markdown
![이미지 설명](../assets/example.png)
```

예시 파일명은 실제 업로드한 파일명으로 바꿉니다.
MD 파일은 원문 그대로 등록하며, 수정할 때는 해당 파일을 교체합니다.
별도의 버전 관리 기능이나 웹 편집기는 운영하지 않습니다.
GitHub 자체의 커밋 기록은 남습니다.

## 방문 통계 확인

[방문 통계 열기](https://github.com/yjs000/develop-study-book/graphs/traffic) 또는 저장소에서 **Insights → Traffic**을 엽니다. 저장소에 쓰기 권한이 있는 사람이 확인할 수 있습니다.

- 최근 14일의 조회·고유 방문자·복제 통계
- 인기 자료와 일부 유입 사이트

독서 시간·스크롤·방문자 신원은 확인하지 않습니다.
GitHub 기본 통계만 사용하며, 분석 코드나 외부 추적 도구는 추가하지 않습니다.
장기 비교가 필요하면 14일 이내 간격으로 통계를 따로 기록합니다.

[GitHub Traffic 공식 안내](https://docs.github.com/en/repositories/viewing-activity-and-data-for-your-repository/viewing-traffic-to-a-repository)
