# OAuth 로그인 과정

![image](https://github.com/woowacourse-teams/2023-emmsale/assets/71651608/ca39fd35-1a37-40d9-86fa-eaa22005e19c)

# 깃허브 설정

## 깃허브 앱 생성을 통한 키 발급
Settings → Developer Settings → GtiHub Apps → New GitHub App
![image](https://github.com/woowacourse-teams/2023-emmsale/assets/71651608/b11f86c2-e74a-4759-8c95-e81b838f84e6)

## 상세 설정 페이지에서 Homepage URL과 Callback URL 설정
![image](https://github.com/woowacourse-teams/2023-emmsale/assets/71651608/61545719-e13e-4690-8062-8c291910f935)

## 스프링 환경 변수 설정

```yaml
github:
  client:
    id: Iv1*****
    secret: 73b*****
  url:
    access-token: github-access-token-url
    profile: github-user-profile-url
```

## 깃허브 로그인 클라이언트 구현

위 로그인 과정에서 스프링 서버로 사용자의 CODE와 함께 요청이 들어왔을 때 GitHub에 Access Token을 요청하고 이 Access Token을 기반으로 사용자의 계정 정보를 요청할 깃허브 클라이언트를 구현합니다.
```python
def requestAccessToken(code):
  response = request.post('access-token-request-url')
    .header(code)
    .header(clientId)
    .header(clientSecret)
  return response.extractAccessToken()

def requestGitHubProfile(accessToken):
  response = request.get('profile-request-url').header(accessToken)
  return response.extractProfile()
```
