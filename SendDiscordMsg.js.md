## 🔹 setDiscordHook()

### 📝 설명
서버가 처음 시작될 때, Azure 서버에 저장된 **Discord Webhook URL**을 불러와 초기화합니다.  
비동기(async) 함수이므로 반드시 `await` 키워드와 함께 사용해야 합니다.  

---

### ⚙️ 매개변수
- 없음

---

### 💻 사용 예시
```js
await setDiscordHook();
```



## 🔹 SendDiscordMsg(description, options)

### 📝 설명
Discord Webhook을 통해 임베드(embed) 메시지를 전송합니다.  
메시지 본문(`description`)과 추가 옵션(`options`)을 지정할 수 있으며, 옵션을 통해 제목, 링크, 이미지, 색상 등을 커스터마이징할 수 있습니다.  
비동기(async) 함수이므로 반드시 `await`와 함께 사용해야 합니다.  

---

### ⚙️ 매개변수
- `description <string>` : 출력할 메시지 내용 (본문 텍스트)  
- `options <object>` : 메시지 옵션 객체  
  - `Title <string>` : 임베드 제목 (기본값 `'알림'`)  
  - `Url <string>` : 제목에 하이퍼링크 추가  
  - `Image <string>` : 임베드 이미지 URL  
  - `Color <string>` : 테두리 색상 (`"red"`, `"blue"` 같은 사전 정의 값 또는 `"#ff0000"` 같은 Hex 값)  

---

### 🔄 반환값
- `<Promise<void>>` : 성공 시 Discord 채널에 메시지를 전송하며, 별도의 반환값은 없습니다.  

---

### 💻 사용 예시
```js
await SendDiscordMsg('서버 에러 발생', {
  Title: 'Alert!',
  Color: '#ff0000',
  Url: 'https://example.com',
  Image: 'https://example.com/error.png'
});
```