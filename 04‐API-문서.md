<주요 API 구조 및 호출 예시>

## 웹 사이트 접속시 사용하는 이브 ESI API 권한은 아래와 같습니다.
1. public data: 공개 정보 접근
2. read_skills: 캐릭터의 스킬 현황 조회
3. ui.open_window: 인게임 창 열기 기능 (데이터 읽기 불가)
4. esi-characters.read_corporation_roles.v1 코퍼레이션 직책 확인


# 프론트엔드 아티팩트 최신화 API

## 개요
프론트엔드가 새로 빌드되면 GitHub Actions에서 백엔드 서버에 요청을 보내  
최신 아티팩트를 다운로드하고 `/public/frontend`에 배포합니다.

<details>
<summary>요청 정보</summary>

- URL: POST /github/downloadLatestArtifact  
- 예시:  
  http://<BACKEND_IP>:3000/github/downloadLatestArtifact  
- Headers:  
  - x-api-key: GitHub Secrets에 저장한 ARTIFACT_API_KEY  
  - Content-Type: application/json  
- Body: 없음  

</details>

<details>
<summary>응답</summary>

### 성공
{
  "message": "아티팩트 다운로드 및 배포 완료",
  "deployedVersion": "frontend-export-20250803143751"
}

### 실패
- 403: 인증 실패  
- 404: 아티팩트 없음  
- 500: 다운로드/압축 해제 오류  

</details>

<details>
<summary>GitHub Actions 사용 예시</summary>

- name: Trigger Backend Artifact Update  
  run: |  
      curl -X POST http://${{ secrets.BACKEND_IP }}:3000/github/downloadLatestArtifact \  
           -H "x-api-key: ${{ secrets.ARTIFACT_API_KEY }}" \  
           -H "Content-Type: application/json"  

</details>
