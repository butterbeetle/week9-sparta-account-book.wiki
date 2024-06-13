# 📌 API

## ✔️ api
- `class`를 이용한 직관적이고 읽기쉬운 코드
- .env 파일을 이용해 환경변수 숨김처리

## 💻 Code

<details>
  <summary>api.js</summary>
  <br/>

```javascript
const AUTH_BASE_URL = import.meta.env.VITE_AUTH_BASE_URL;
const RECORD_BASE_URL = import.meta.env.VITE_RECORD_BASE_URL;

class API {
  #authClient;
  #recordClient;

  auth;
  record;
  constructor() {
    this.#authClient = axios.create({ baseURL: AUTH_BASE_URL });
    this.#recordClient = axios.create({ baseURL: RECORD_BASE_URL });

    this.auth = new AuthAPI(this.#authClient);
    this.record = new RecordAPI(this.#recordClient);
  }
}
const api = new API();

export default api;
```
</details>
<details>
  <summary>aush.api.js</summary>
  <br/>

```javascript
class AuthAPI {
  #client;

  constructor(client) {
    this.#client = client;
  }
  // 회원가입
  async signUp(signUpUserInfo) {
    const response = await this.#client.post("/register", signUpUserInfo);
    return response;
  }
  // 로그인
  async logIn(loginUserInfo) {
    const response = await this.#client.post(
      "/login?expiresIn=10m",
      loginUserInfo
    );
    return response;
  }
  // 유저 정보 가져오기
  async getUserInfo(accessToken) {
    try {
      const response = await this.#client.get("/user", {
        headers: {
          Authorization: `Bearer ${accessToken}`,
        },
      });
      if (response?.data) {
        useLoginStore.setState(() => ({
          user: response.data,
          isLoggedIn: true,
        }));
      }
      return response.data;
    } catch (error) {
      localStorage.removeItem("token");
      useLoginStore.setState(() => ({ user: null, isLoggedIn: false }));
      console.log("GET USER INFO___", error);
      return error;
    }
  }
  // 유저 정보 업데이트
  async updateUserInfo(accessToken, updatedUserInfo) {
    const response = await this.#client.patch("/profile", updatedUserInfo, {
      headers: {
        "Content-Type": "multipart/form-data",
        Authorization: `Bearer ${accessToken}`,
      },
    });

    return response;
  }
}
```
</details>
<details>
  <summary>record.api.js</summary>
  <br/>

```javascript
class RecordAPI {
  #client;

  constructor(client) {
    this.#client = client;
  }
  // Record Data 생성
  async createRecord(newRecordData) {
    const response = await this.#client.post("/expenses", newRecordData);
    return response;
  }
  // Record Data 가져오기(단일 데이터 - 디테일 페이지)
  async getRecord(recordId) {
    const response = await this.#client.get(`/expenses/${recordId}`);
    return response.data;
  }
  // Records Data 가져오기(복수 데이터 - 홈 페이지)
  async getRecords() {
    const response = await this.#client.get("/expenses");
    return response.data;
  }
  // Record Data 수정
  async updateRecord(newRecordData) {
    const response = await this.#client.patch(
      `/expenses/${newRecordData.id}`,
      newRecordData
    );
    return response.data;
  }

  // Record Data 삭제
  async deleteRecord(deletedRecordId) {
    const response = await this.#client.delete(`/expenses/${deletedRecordId}`);
    return response.data;
  }
}
```
</details>