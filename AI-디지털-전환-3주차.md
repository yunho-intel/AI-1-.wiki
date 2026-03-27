Activity: 포켓몬 타입 분류 AI 만들기
- 불 / 물 / 풀 타입 이미지를 수집 하여 AI 모델을 학습
![포켓몬 구분 활동](https://github.com/user-attachments/assets/020e85f2-e04d-4993-a6a1-21848b71af0b)
![구분 활동](https://github.com/user-attachments/assets/aa6666d4-3421-4598-b681-b84da3d1138c)
![구분](https://github.com/user-attachments/assets/e87beed7-0f78-4d02-83ca-42cbc1d3b9f1)


Q. AI가 어떻게 타입을 구분 했을까?

AI는 포켓몬의 색상과 형태 패턴을 기반으로 타입을 구분 한 것으로 보인다. 불 타입은 주로 빨강, 주황색, 물 타입은 파란색, 풀 타입은 초록색 계열이 많이 때문에 이러한 특징을 학습하여 분류하였다.
또한 AI는 이미지의 전반적인 형태나 특징도 고려했을 가능성도 있다.

Activity: 과일 분류 AI 만들기
- 사
![사과 구분](https://github.com/user-attachments/assets/d29d5fd2-3386-4eeb-ac61-36a84c9bde9f)
과, 바나나, 오렌지 이미지를 수집 하여 AI 모델을 학습

![바나나 구분](https://github.com/user-attachments/assets/17e70726-70a4-41ef-9cbc-ac16fb611f02)
thub.co
![오렌지 구분](https://github.com/user-attachments/assets/83223745-6e65-4663-bb54-8e042412fca4)
m/user-attachments/assets/81e73870-c33c-4978-b0ea-62805ceb254c)

도전
- 귤, 레몬 이미지로 테스트 하면 어떻게 될까?
![귤 찾기](https://github.com/user-attachments/assets/af57b797-81e4-4431-8b34-0b9831a791e8)
![레몬 찾기](https://github.com/user-attachments/assets/a6313ea7-6113-4ba6-ac90-ecbe6066b5d0)

문제 분석

레몬은 바나나와 색상이 비슷하여 오류나는 부분이 있다.
귤은 오랜지와 형태가 비슷하여 구분이 어렵다.

개선 방법

레몬과, 바나나, 귤과 오렌지, 레몬과 오렌지의 구분을 더 잘 할 수 잇도록 더 많은 데이터를 추가한다.
![귤 구분 2](https://github.com/user-attachments/assets/1025b47f-f9d7-49e4-b190-de14d5ccd4ff)
![레몬 구분 2](https://github.com/user-attachments/assets/37c6a6c3-1b6d-4381-a05b-0074f01a998e)

마무리

Q1. 어떤 AI를 만들었나요?

포켓몬 타입 분류 AI와 과일 분류 AI를 만들었다. 포켓몬은 불, 물, 풀 타입 이미지를 학습해서 분류하도록 만들었고, 과일 AI는 사과, 바나나, 오렌지 이미지를 학습해서 분류하도록 만들었다.

Q2. 정확도는 어땠나요?

학습한 이미지와 비슷한 사진은 비교적 잘 맞췄다. 하지만 학습에 넣지 않은 새로운 이미지나 비슷한 색과 모양을 가진 이미지는 틀리는 경우가 많았다.

Q3. 어떤 경우에 AI가 틀렸나요?

포켓몬 AI는 색이 비슷하거나 형태가 헷갈리는 경우 틀리는 경우가 있었고, 과일 AI는 레몬이나 귤처럼 학습하지 않은 과일을 넣었을때 오렌지나 바나나 등으로 잘못 분류 했다. AI는 색상과 형태가 비슷하면 헷갈리 수 있다는 것을 확인 가능하다.


토론

Q1. 이 AI가 지도학습인 이유는?

Q2. 포켓몬 AI가 과일 AI보다 정확했다면 왜 그럴까?

Q3. 실제 마트에서 과일 분류 AI를 만들려면?

