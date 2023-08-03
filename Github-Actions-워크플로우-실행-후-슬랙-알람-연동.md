일련의 설정 후, Github Actions 스크립트 파일(yml)에 다음 내용을 추가해준다.

```sql
- name: send slack message
	uses: 8398a7/action-slack@v3
	with:
    mention: 'here'
    if_mention: failure    // (1)
    status: ${{ job.status }}
    fields: workflow,job,commit,message,ref,author,took    //(2)
  env:
    SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}    //(3)
  if: always()    // (4)
```

1. job의 실행 결과(status)가 실패(failure)라면 연동된 채널에 `@here`로 멘션을 보낸다.
2. 메세지에 표시되는 필드는 workflow, job, commit(커밋 식별자), message(커밋 메세지), ref(브랜치), author(커밋 작성자), took(소요 시간)이다.
3. SLACK_WEBHOOK_URL의 값으로 Github secrets에 저장해둔 슬랙 채널의 웹 훅 링크를 받아온다. 
4. status가 success가 아닐 때에도 동작한다.(=슬랙에 알람을 보낸다.)

https://github.com/8398a7/action-slack

[General use case - action-slack](https://action-slack.netlify.app/usecase/01-general/)

[Fields - action-slack](https://action-slack.netlify.app/usage/fields/)

![image](https://github.com/woowacourse-teams/2023-emmsale/assets/81465068/ad6bdf42-3f6b-47c1-995d-1ef0701a77f2)

- 워크플로우 실행 실패 시 메시지
    
    ![image](https://github.com/woowacourse-teams/2023-emmsale/assets/81465068/79119b5f-edae-4835-811b-d72f7e8d7327)

    
- 워크플로우 실행 성공 시 메시지
    
    ![image](https://github.com/woowacourse-teams/2023-emmsale/assets/81465068/d5a8b053-9ef9-42e2-a23d-d29442f2f5b5)