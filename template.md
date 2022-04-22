**마크다운 형식을 사용하기 위한 템플릿입니다.** <br>
**이 문서의 api는 사용을 위한 것이 아닙니다** <br>
---

## API name
* **URL**
  `/test/query-string/login`

- **Method** 
  `GET`

*  **URL Params**
   **Required:**
   `userId=[String]`
   `pw=[String]`

* **Data Params**
  `None`

* **Success Response:**
  * **success:** true<br />
    **message:** "/test/query-string/login" <br />
    **Content:** `{ userId : "sample id", pw: "sample pw" }`
 
* **Error Response:**
  * **success:** false <br />
    **error:** `{ code : "--", message : "에러 메시지" }`

* **Sample Call:**
  ```text
    // URL 예시
    "...:8080/test/query-string/login?userId=qqq&pw=123123"
  ```
***

<br>
## 로그인 기능
로그인을 하고 accessToken을 리턴한다. 

* **URL**

  /api/signIn

- **Method** 

  `POST`

*  **URL Params**

   **Required:**
 
   `id=[integer]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ id : 12, name : "Michael Bloom" }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "User doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/users/1",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```
