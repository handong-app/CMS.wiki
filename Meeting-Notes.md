# 📝 Meeting Notes

이 페이지는 프로젝트 진행 중 모든 회의 내용을 정리한 공간입니다.  
주간 회의, 데일리 스크럼, 기획 회의 등 주요 논의와 결정사항을 체계적으로 기록합니다.

---

## 📅 회의록 목록

<table>
  <thead>
    <tr>
      <th width="120px">날짜</th>
      <th>회의명</th>
      <th width="80px">작성자</th>
      <th width="85px">링크</th>
      <th>결정사항</th>
    </tr>
  </thead>
  <tbody>
   <tr>
  <td align="center">2025-06-05</td>
  <td>최종 회의</td>
  <td align="center">전소명</td>
  <td align="center"><a href="./Meeting-Notes‐20250605">바로가기</a></td>
  <td>
    <ul>
      <li>마지막 결정사항</li>
    </ul>
  </td>
</tr>
   <tr>
  <td align="center">2025-06-01</td>
  <td>완성 단계에서 진행 상황 공유 및 피드백</td>
  <td align="center">이승현</td>
  <td align="center"><a href="./Meeting-Notes‐20250601">바로가기</a></td>
  <td>
    <ul>
      <li>진행 상황 공유</li>
      <li>마감 일정 확정</li>
    </ul>
  </td>
</tr>
    <tr>
  <td align="center">2025-05-25</td>
  <td>개발 킥오프 회의</td>
  <td align="center">유정섭</td>
  <td align="center"><a href="./Meeting-Notes‐20250525">바로가기</a></td>
  <td>
    <ul>
      <li>프로젝트 구조 설계 및 API/DB 구성 논의</li>
      <li>노드 구조 설계 및 메타데이터 처리 방식 확정</li>
      <li>역할 분담 완료 및 마감 일정 설정</li>
    </ul>
  </td>
</tr>
    <tr>
  <td align="center">2025-05-23</td>
  <td>유저/동아리 플랫폼 기능 설계 회의</td>
  <td align="center">유정섭</td>
  <td align="center"><a href="./Meeting-Notes‐20250523">바로가기</a></td>
  <td>
    <ul>
      <li>초기 회원가입 흐름 및 필수 입력 정보 결정 (학번, 이메일, 전화번호 등)</li>
      <li>JWT 토큰 기반 인증 채택, 로컬 스토리지 활용</li>
      <li>동아리, 프로그램, 코스, 노드 구조 정의 및 API 명세 분담</li>
      <li>댓글 기능 및 이모지 기반 카테고리 설계 완료</li>
      <li>관리자 페이지는 간단한 입력창 UI와 PATCH 방식으로 구현 예정</li>
    </ul>
  </td>
</tr>
    <tr>
      <td align="center">2025-05-16</td>
      <td>유저 시나리오/스토리 공유 및 프로젝트 Requirements(요구사항) 작성</td>
      <td align="center">유정섭</td>
      <td align="center"><a href="./Meeting‐Notes‐20250516">바로가기</a></td>
      <td>
        <ul>
          <li>각 파트에 맞게 요구사항 문서 제작</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td align="center">2025-05-07</td>
      <td>어드민 기능 구성 및 페이지 플로우 설계 논의</td>
      <td align="center">유정섭</td>
      <td align="center"><a href="./Meeting‐Notes‐20250507">바로가기</a></td>
      <td>
        <ul>
          <li>역할 분담 완료</li>
          <li>기능 구조 설계: 첫 주 작업 목표로 설정</li>
          <li>와이어프레임 작업 항목 확정</li>
          <li>주요 기능별 요구 데이터 및 흐름 정의 시작</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td align="center">2025-04-27</td>
      <td>유저 시나리오/스토리 공유 및 프로젝트 Requirements(요구사항) 작성</td>
      <td align="center">박은주</td>
      <td align="center"><a href="./Meeting‐Notes‐20250427">바로가기</a></td>
      <td>
        <ul>
          <li>요구사항 결정: Functional Requirements, Non-Functional Requirements</li>
          <li>요구사항 문서 작성: 4/30(수) 자정 전까지 작성 후 제출</li>
          <li>와이어프레임 작성: 5/4(일) 다음 회의 전까지</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td align="center">2025-04-13</td>
      <td>Answer 팀 협업 종료 및 UI 개발 전략 논의</td>
      <td align="center">김예찬</td>
      <td align="center"><a href="./Meeting-Notes‐20250413">바로가기</a></td>
      <td>
        <ul>
          <li>Answer 팀 협업 종료 및 UI 자체 개발 결정</li>
          <li>프런트: 와이어프레임 중심 병행 개발, 더미 데이터 기반 진행</li>
          <li>레포지토리 CMS.handong.app에 생성 예정</li>
          <li>시험 후 개발 시작 (9주차: 와이어프레임, 10주차: 본격 개발)</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td align="center">2025-04-06</td>
      <td>TDD 개발론 공유 및 개발환경 세팅 회의</td>
      <td align="center">최예라</td>
      <td align="center"><a href="./Meeting-Notes‐20250406">바로가기</a></td>
      <td>
        <ul>
          <li>TDD 개발론 결정 : (BE)Mockito + SpringBootTest, (FE)Vitest + React Testing Library</li>
          <li>개발환경 : (BE)Spring Boot (FE)React+Typescript.</li>
          <li>커밋컨벤션 : <a href="https://www.conventionalcommits.org/">Conventional Commits</a></li>
          <li>프로젝트 관리 : Github Projects</li>
          <li>코드리뷰 : AI 코드리뷰(coderabit) 후 PR 리뷰 요청</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td align="center">2025-03-30</td>
      <td>주간 킥오프 회의</td>
      <td align="center">유정섭</td>
      <td align="center"><a href="./Meeting-Notes‐20250330">바로가기</a></td>
      <td>
        <ul>
          <li>TDD 개발론 적극활용 (백엔드 필수, 프론트엔드 최대한)</li>
          <li>회의록: 노션에 먼저 적고 깃허브 위키로 정리</li>
          <li>리포 관리: 하나의 공간에서 모든 내용을 정리할 수 있도록 <code>mono-repo</code> 채택</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

> 📌 최신 회의가 가장 위에 오도록 작성해주세요.

---

## ✍️ 회의록 작성 가이드

- **파일명 규칙**: `Meeting-Notes‐YYYYMMDD.md`  
  예시: `Meeting-Notes‐20250330.md`
- **필수 항목**:
  - 회의 일시
  - 참석자
  - 회의 안건
  - 논의 내용
  - 결정 사항
  - Action Items (다음 할 일)
- **권장 마크다운 구조**:

```markdown
## 📌 회의 정보
- **일시**: 2025년 0월 00일 (일) 오후 7시
- **참석자**: 유정섭, 이승현, 최예라, 박은주, 전소명, 김예찬

## 📝 회의 안건
1. 프로젝트 목표 확정
2. 역할 분담

## 💬 논의 내용
- 각자 원하는 역할에 대한 이야기 나눔
- 일정에 따른 업무 분배 고려

## ✅ 결정 사항
- 역할 분담 완료
- 첫 주 목표: 기능 구조 설계

## 🔜 Action Items
- [ ] Yeara: UI 스케치 공유
- [ ] ejPark: 폴더 구조 초안 만들기
